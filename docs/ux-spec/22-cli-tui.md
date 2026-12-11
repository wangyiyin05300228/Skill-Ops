# 22 · 终端 CLI 与 TUI 交互规范

> **设计人格：CLI 设计专家（CLIG / GitHub CLI / ripgrep 视角）**
>
> "一条好命令同时伺候两位读者：屏幕前赶时间的工程师，和凌晨三点在 CI 里无人值守跑脚本的管道。它绝不把报错和进度条倒进 `stdout` 污染下游，绝不用退出码 `0` 掩饰半截失败，也绝不在没有 TTY 的时候卡死等一个永远不会来的回车。把人读的简洁与机读的稳定焊死在同一套任务编号、状态字典和动作词表上——终端就是 Workbench 最诚实、最锋利的那一面。"

---

## 1. 本章边界与前序承接

本章是 Enterprise Workbench 开发者终端交互面（`wb` CLI / TUI）的工程级交互专章，吸收人类反馈 #2（[`inputs/2026-12-10-ux-review-framework.md`](inputs/2026-12-10-ux-review-framework.md) 第三节「终端特有 UX 重点」及第一/四节相关项），并严格承接以下已定稿规则，**不重复定义，只做工程落地与补全**：

| 前序章节 | 已定稿规则 | 本章承接与深化方向 |
| --- | --- | --- |
| `01-scope-matrix.md` §6B | `SCOPE-016`、`SCOPE-018`、`SCOPE-019` | 终端面向开发者/运维/IT 管理员，业务决定永不进终端，一切能力可无人值守 → 本章细化非交互护栏、退出码与 Agent 建议命令边界 |
| `02-personas-mental-models.md` 附录 B | `MENTAL-014`、`MENTAL-015` | 退出码与输出不谎报成败；开发者面可看错误码/trace 但不回流业务面 → 本章给出完整退出码表、错误输出模板与 `--debug` 隔离 |
| `04-information-architecture.md` | `IA-002`、`IA-003`、`IA-005`、`IA-006`、`IA-007`、`IA-013` | `wb <对象> <动作>` 语法、任务编号、状态字典 v1、动作词表与保留业务决定词、`--web` 深链 → 本章细化全局参数表、别名机制与 `--json` Schema |
| `06-color.md` / `07-typography-iconography.md` | `COLOR-010`、`TYPO-005`、`ICON-002`、`VIS-001` | ANSI 16 色语义映射、`NO_COLOR`、Unicode 东亚宽度 `wcwidth` 对齐、极简符号 `●`/`○`/`✓`/`!`/`×`/`·`、无花哨 ASCII 框 → 本章定义色彩/分页/静默优先级链路 |
| `08-layout-frames.md` | `LAYOUT-008`、`LAYOUT-009` | TUI 只做 `≤ 3` 选项补参和单任务 `watch`、`❯ ` 非色彩焦点、统一快捷键、`< 80` 列纵向堆叠、不刷屏 → 本章细化 Alt-Screen 边界与读屏友好模式 |
| `11-events-states.md` / `14-agent-collaboration.md` | `EVENT-008`、`EVENT-009`、`AGENT-009` | `Ctrl+C` 退出码 `130`、高危 `--dry-run`、`wb task logs <ID>` 人话日志 → 本章补全 `SIGINT`/`SIGTERM`/`SIGPIPE`、网络超时与非交互确认契约 |

---

## 2. 双流分离：`stdout` / `stderr` 与输出纪律

终端可组合性的第一铁律是 **数据流与消息流彻底分离**（CLIG *The Basics* [1]）。只要脚本执行 `wb task list --json | jq ...` 或 `id=$(wb task list -q | head -n1)`，任何混入 `stdout` 的人类寒暄、进度动画、升级提示或警告都会立刻炸毁下游管道。

| 输出内容 | 目标流 | 形态要求 |
| --- | --- | --- |
| 主数据（任务详情、列表行、`--json`/`--jsonl`、预演 JSON、任务 ID） | **`stdout`** | 干净、无装饰、可重定向与管道消费 |
| 错误信息（`现状 + 原因 + 一步修复 + 错误码/trace_id`） | **`stderr`** | 永不进 `stdout`；高信噪比，结论放末尾 |
| 进度条 / 原地重绘状态 / 等待提示 / 交互式询问（TTY） | **`stderr`** | 非 TTY 自动静默；不污染被重定向的 `stdout` |
| 警告（如临近弃用、部分字段回退、dry-run 人类摘要提示） | **`stderr`** | 默认不加 `WARN`/`ERR` 日志级前缀（CLIG [1]） |
| 诊断日志（`--debug`：HTTP 耗时、重试、trace、Agent 诊断） | **`stderr`**（或 `--log-file <path>`） | 仅显式开启时输出，绝不污染 `stdout` |
| 帮助文本（`-h` / `--help` / `wb help`） | 显式请求走 **`stdout`**；因用法错误触发的简短提示走 **`stderr`** | 方便 `wb task --help | less` 或 `grep` |

> **关键细节**：`stdout` 与 `stderr` **必须分别做 `isatty` 检测**（CLIG *Output* [1]）。当用户执行 `wb task list --json > out.json` 时，`stdout` 不是 TTY（输出纯 JSON 无色），但 `stderr` 仍连着终端（仍可显示清晰的单行进度与带色报错）。

---

## 3. 确定性退出码规范（Exit Codes）

退出码是脚本与 CI 判断成败的唯一机器接口。遵循 POSIX / Bash 惯例 [2]、BSD `sysexits.h` [3] 与 GitHub CLI 实践 [4]，`wb` 锁定以下紧凑、无歧义的退出码表（发布后向后兼容，绝不占用 `126`/`127` 与 `128+N` 系统保留段）：

| 退出码 | 常量名 | 含义 | 典型场景 | 脚本建议行为 |
| --- | --- | --- | --- | --- |
| **`0`** | `OK` | **本命令本身完全成功** | 查询命中、单个重试成功、`--dry-run` 预演通过、`-h`/`--help` | 继续后续流水线 |
| **`1`** | `ERR_RUNTIME` | 一般运行时 / 远端服务 / 网络失败 | 上游超时、5xx、渲染农场不可用、未分类失败 | 记录告警，按策略重试 |
| **`2`** | `ERR_USAGE` | 命令行用法 / 参数校验错误 | 未知子命令或 flag、缺少必填参数、非合法任务编号/状态 key、非 TTY 缺必填确认项 | 修正调用参数（**0 重试**） |
| **`3`** | `ERR_AUTH` | 未认证或凭证过期 | 未登录、Token 失效、SSO 会话过期 | 触发 `wb auth login` 或刷新 CI Token |
| **`4`** | `ERR_PERMISSION` | 权限不足（已认证但无权） | 试图访问他人任务、无生产运维权限、无 `--debug` 诊断权限 | 联系管理员授权（**0 重试**） |
| **`5`** | `ERR_NOT_FOUND` | 目标对象不存在（或不可见） | `wb task view EXP-999999-0001` 未找到 | 核对编号或环境（`--env`） |
| **`6`** | `ERR_STATE_OR_POLICY` | 状态冲突 / 策略阻断 / **保留业务决定词拒绝** | 对已 `paid` 任务重试、状态机非法迁移、在 CLI 中调用 `wb task approve`（`IA-006`/`SCOPE-018`） | 查当前状态或转 IM 卡片由决定人操作 |
| **`7`** | `ERR_PARTIAL` | **批量操作部分失败**（`MENTAL-014`） | 批量重试 10 条中 8 成功 2 失败 | 解析 `stdout` 失败 ID 清单做局部补救 |
| **`130`** | `ERR_SIGINT` | 用户按 `Ctrl+C`（`128 + SIGINT(2)`）干净中断 | 中断 `wb task watch` 或长批量作业（`EVENT-008`） | 视为人工中止，不自动重试 |
| **`143`** | `ERR_SIGTERM` | 收到 `SIGTERM`（`128 + SIGTERM(15)`）优雅终止 | CI 超时或容器调度终止 | 清理退出 |

> **空列表约定**：`wb task list --state failed` 若查询本身成功但命中 0 条任务，退出码为 **`0`**（`--json` 输出 `[]`，人类模式在 `stderr` 提示「没有符合条件的任务」），与 `ERR_NOT_FOUND (5)`（显式指定不存在的单条 ID）明确区分。

---

## 4. 管道、重定向与智能 TTY 适配

借鉴 `ripgrep` [5] 与 GitHub CLI [4] 的「人对人、机对机」默认体验，同一条命令根据输入/输出是否为 TTY 自动切换最佳形态，无需用户背诵一堆样板 flag：

| 场景 | 检测条件 | 自动行为 |
| --- | --- | --- |
| **人类直看** | `isatty(stdout) == true` | 对齐表格（`wcwidth` 东亚宽度 `TYPO-005`）、ANSI 16 色语义（未设 `NO_COLOR`）、超屏自动调用分页器（`PAGER` / `less -FRSX`）、首行任务定位（`IA-003`） |
| **输出进管道 / 文件** | `isatty(stdout) == false` | 自动关闭颜色与动效、禁用分页器、切换为稳定制表符分隔（TSV）或紧凑单行（每行一条记录，便于 `awk`/`cut`/`grep`），显式 `--json` 时输出合法 JSON |
| **输入来自管道** | `isatty(stdin) == false` 或传入 `-` | 支持逐行读取任务 ID（忽略空行与 `#` 注释）或流式读取 CSV/JSON（如 `wb task list --state failed -q \| wb task retry --dry-run -`） |
| **期待管道但连着 TTY** | 命令需 `stdin` 且 `isatty(stdin) == true` 且无参数 | **绝不像 `cat` 一样静默挂起**；立即向 `stderr` 打印 1 句用法 + 1 条示例并退出 `2`（CLIG *Interactivity* [1]） |
| **CI / 无人值守** | `!isatty(stdin)` 或 `CI=true` 或 `WB_NO_INPUT=1` 或 `--no-input` | 彻底禁用所有交互式 TUI 询问与确认提示；缺参或高危缺显式确认 flag 时立即失败（退出码 `2`）并给出精确修复命令 |

---

## 5. 自包含帮助系统（`--help`、`wb help`、`man`）

开发者学习新命令最快的路径不是翻网页文档，而是 **看一条能直接复制修改的示例**（CLIG *Help* [1]）。

1. **三层帮助入口**：
   - **简短帮助**：不带参数运行 `wb` 或缺少必填参数的子命令（如 `wb task view`）时，输出：一句话用途 + 用法行 + 1–2 条示例 + `运行 --help 查看完整选项`。
   - **完整帮助**：任意位置追加 `-h` 或 `--help`（优先级最高，忽略其他不完整参数，退出码 `0`）输出至 `stdout`。
   - **离线手册**：`wb help <object> <verb>` 与标准 `man wb-<object>-<verb>`（安装随包生成），覆盖完整退出码、环境变量与 JSON 字段说明。
2. **标准 `--help` 版式（示例优先、高频在前）**：

```console
$ wb task retry --help
重试失败的识别、转换或渲染步骤（幂等，不触及业务决定）

用法:
  wb task retry <task-id>... [flags]
  wb task retry - [flags]              从 stdin 逐行读取任务编号

示例:
  # 先预演，确认影响范围再执行
  wb task retry EXP-261210-0039 --dry-run

  # 重试单条识别失败的报销任务并持续跟随进度
  wb task retry EXP-261210-0039 --watch

  # 管道批量重试今日全部失败任务（输出 JSON 供脚本解析）
  wb task list --state failed -q | wb task retry - --confirm --json

常用选项:
  -n, --dry-run         仅预演影响范围，不产生任何副作用
      --confirm         非交互/批量模式下的显式确认
      --watch           提交重试后跟随任务进度
      --json [fields]   以稳定 JSON 格式输出（可选逗号分隔字段列表）
  -q, --quiet           仅输出核心结果（适合脚本与管道）
      --web             在浏览器中打开对应任务页面

全局选项:
      --env <name>      目标环境（prod | staging，默认读取当前配置）
      --color <when>    颜色策略（auto | always | never）
      --no-input        禁用所有交互提示（等同 WB_NO_INPUT=1）
  -d, --debug           在 stderr 输出诊断日志与 trace_id
  -h, --help            显示本帮助

更多说明: wb help exit-codes · wb help formatting · https://docs.workbench.example/cli
```

3. **拼写容错**：输入近似错词（如 `wb task veiw` 或 `--stauts`）时，在 `stderr` 给出 1 句 `未知命令 "veiw"，你是不是想输入 "wb task view"？` 并退出 `2`。

---

## 6. `--json` 机器可读输出与 Schema 稳定性

对标 GitHub CLI `gh --json` / `--jq` [4]，让 CLI 成为 CI、运维脚本与 Personal Agent 工具调用的一等公民：

1. **稳定契约（主版本 SemVer 保护）**：
   - 在 `v1.x` 主版本内，已发布的 JSON 字段名、数据类型与状态字典 v1 枚举值（`IA-005` 16 个 key）**只增不删、绝不改名**；废弃字段保留并标注 `deprecated` 直至下一个主版本。
   - **数值与时间精度**：金额一律采用**十进制字符串** + ISO 4217 `currency`（如 `"amount": "45.00", "currency": "CNY"`），杜绝 JSON 浮点精度丢失；时间一律采用带时区的 **RFC 3339**（如 `"2026-12-10T20:45:00+08:00"`）。
2. **字段投影与流式输出**：
   - `--json` 无参输出完整标准对象；`--json task_id,state,amount` 按需投影指定字段（减少管道体积与解析成本）；支持内置轻量 `--jq <expr>`（可选，便于无本地 `jq` 环境）。
   - 列表与批量命令默认输出 JSON 数组 `[]`；当结果集大或需要流式消费（如 `wb task logs <ID> --jsonl`、`wb task list --jsonl`）时，提供 `--jsonl`（每行一个独立 JSON 对象，NDJSON）。
3. **标准单任务 JSON 示例**：

```json
{
  "schema_version": "1",
  "task_id": "EXP-261210-0042",
  "version": 1,
  "scenario": "expense",
  "moment": "decide",
  "state": "awaiting_approval",
  "state_label": "待王经理审批",
  "handler": "王经理",
  "eta": "2026-12-11T12:00:00+08:00",
  "amount": "45.00",
  "currency": "CNY",
  "web_url": "https://wb.example.com/t/EXP-261210-0042?v=1",
  "updated_at": "2026-12-10T20:15:30+08:00"
}
```

4. **批量结果 JSON 契约（承接 `MENTAL-014`）**：固定包含 `summary: { total, succeeded, failed }` 与 `results: [{ task_id, ok, state, error_code?, message? }]`，部分失败时 `stdout` 仍输出完整合法 JSON 且退出码为 **`7`**。

---

## 7. 色彩、静默、分页与全局参数/配置优先级

### 7.1 色彩判定优先级（遵循 `no-color.org` [6] 与 `CLICOLOR_FORCE` [7]）

从高到低依次判定（命中即止）：
1. 命令行显式参数：`--no-color` / `--color=never`（禁色）或 `--color=always`（强制有色）
2. 环境变量 `NO_COLOR` 存在且**非空字符串**（无论值为 `1`、`true` 还是 `0`，按 no-color.org 规范一律禁色 [6]）
3. 环境变量 `TERM=dumb`（禁色）
4. 环境变量 `CLICOLOR_FORCE` 存在且非空、非 `0`（强制有色，常用于 CI 日志着色或管道进 `less -R` [7]）
5. 目标输出流是否为 TTY：`isatty(stream) == true` → 启用标准 ANSI 16 色（`COLOR-010`）；`false` → 禁色。

> 注意：按 `no-color.org` 约定，`NO_COLOR` 仅禁用 ANSI 颜色码，不影响纯文本符号（`●`/`○`/`✓`/`!`/`×`/`·`）与缩进对齐；且 `--json` 输出**永远不含**任何 ANSI 转义序列。

### 7.2 静默模式（`-q` / `--quiet`）与分页器（`PAGER`）

- **`-q` / `--quiet`**：压制一切面向人类的标题、表格边框、提示语与进度条（`stderr` 仅在出错时输出）；在列表类命令（如 `wb task list -q`）中，仅向 `stdout` 每行输出一个 `task_id`，专为管道串联与命令替换设计。
- **分页器**：仅在 `isatty(stdout) == true`、非 `--json`/`--quiet` 且输出超过当前终端高度时启用；按 `WB_PAGER > PAGER > less -FRSX` 顺序解析；支持 `--no-pager` 或 `WB_PAGER=cat` 关闭。

### 7.3 全局保留参数与配置分层

承接 `IA-007`（同名参数全局同义），所有子命令共享以下保留参数，**严禁在任何子命令中挪作他用**：

| 短参 | 长参 | 语义 | 备注 |
| --- | --- | --- | --- |
| `-h` | `--help` | 显示帮助 | 永不重载（CLIG [1]） |
| — | `--version` | 显示 `wb` 版本与构建信息 | **不分配 `-v`**（避免 verbose/version 歧义） |
| `-d` | `--debug` | 开启诊断模式（trace/耗时/原始错误） | 替代 `-v`，输出至 `stderr`（`MENTAL-015`） |
| `-q` | `--quiet` | 静默模式（仅核心输出或 ID） | 脚本/管道友好 |
| `-n` | `--dry-run` | 零副作用预演 | 所有写/批量/外发命令必配（`EVENT-009`） |
| — | `--confirm` | 非交互显式确认 | 绝不提供隐式默认同意 |
| — | `--json [fields]` | 稳定 JSON 输出 | 可配合 `--jq` / `--jsonl` |
| — | `--web` | 用系统浏览器打开同任务/同视角深链 | 复用 `IA-013` 稳定 URL |
| — | `--color <when>` | `auto` / `always` / `never` | 同义别名 `--no-color` |
| — | `--no-input` | 禁止交互提示 | 等同 `WB_NO_INPUT=1` |
| — | `--env <name>` | 指定环境（`prod` / `staging`） | 防止跨环境误操作 |

**配置优先级**：`命令行参数 > 环境变量（WB_* / 标准变量） > 当前目录项目配置（.wb.yml，仅非敏感项） > 用户配置（$XDG_CONFIG_HOME/wb/config.yml） > 内置默认值`。凭证严禁明文写入命令参数（防止 `ps` 与 shell history 泄露），须走 OS Keychain、`WB_TOKEN` 环境变量或 `--token-stdin`。

### 7.4 用户自定义别名与 Shell 补全

承接 `IA-007`（不提供易锁死命名空间的隐式缩写），通过 `wb alias`（对标 `gh alias` [4]）满足专家提速需求：
- `wb alias set <name> <expansion>`（支持 `$1` 位置占位符与 `--shell` 管道组合）、`wb alias list`、`wb alias delete <name>`、`wb alias export/import`（YAML，便于团队共享）。
- 提供 `wb completion bash|zsh|fish` 自动补全对象名、动作词、全局 flag 与状态字典 v1 枚举值。

---

## 8. 信号处理、中断恢复与高危/非交互保护

### 8.1 信号与网络健壮性（细化 `EVENT-008`）

| 信号 / 异常 | 必须执行的清理与反馈 | 退出码 |
| --- | --- | --- |
| 首次 **`SIGINT`（`Ctrl+C`）** | 立即取消正在阻塞的 HTTP/gRPC Context（不卡在网络 I/O）→ 释放本地文件锁 → 恢复终端 raw mode / 退出 alt-screen / 恢复光标可见 → 向 `stderr` 输出 **1 行诚实状态 + 恢复命令**（如 `已中断本地跟随，任务 DSN-261210-0007 仍在后台渲染。随时运行 wb task watch DSN-261210-0007 查看。`） | `130` |
| 二次 **`SIGINT`** | 放弃清理等待，立刻强退 | `130` |
| **`SIGTERM`** | 与首次 `SIGINT` 同路径优雅退出 | `143` |
| **`SIGPIPE`**（下游提前关闭，如 `\| head -n 5`） | 静默干净退出，**严禁**打印 `BrokenPipeError` 堆栈污染 `stderr` | `0`（或标准静默终止） |
| 网络请求 | 所有远端调用必须设置显式连接超时（默认 `10s`）与读取超时（默认 `30s`，`watch` 流式心跳保活），写操作必带幂等键（`EVENT-002`） | 超时返回 `1` |

### 8.2 非交互高危护栏与保留业务决定词（承接 `SCOPE-018`、`IA-006`、`EVENT-009`）

1. **业务决定词红线（永不执行）**：在 CLI 中执行 `wb task approve`、`wb expense submit`、`wb design confirm` 等 6 个保留业务决定词时，**零状态变更**，输出 IM 接力路径与深链，退出码 **`6`**：

```console
$ wb task approve EXP-261210-0042
! 业务决定无法在终端执行（SCOPE-018）：审批必须由决定人在 IM 卡片确认。
  任务：EXP-261210-0042 · 报销 ¥45.00 · 待王经理审批
  前往卡片：https://wb.example.com/t/EXP-261210-0042?v=1（或加 --web 打开）
```

2. **有后果运维操作三步门禁（`void`、`remind`、`replay`、批量 `retry`/重渲染）**：
   - **第 1 步（预演）**：均支持零副作用 `--dry-run`（含 `--json`），明确列出**目标编号、数量、环境（`prod`/`staging`）与下游渠道影响**。
   - **第 2 步（TTY 确认）**：在交互 TTY 下省略 `--confirm` 时，展示上述影响摘要并询问 `确认执行？[y/N]`（**默认 `N`**，回车即取消并退出 `130`；对 `prod` 批量或不可逆 `void`，要求键入任务编号或数量核对）。
   - **第 3 步（非 TTY / CI 强显式）**：在管道/CI 下**绝不静默放行或超时同意**；未传 `--confirm`（以及 `void` 未传 `--reason "<原因>"`）立即失败退出 `2`，并提示完整可执行的显式命令。
3. **Agent 在终端中执行建议命令的边界（回应 `01-` §6B.6 留待论证项）**：
   - **L0 只读诊断**（如 `wb task view`/`logs`）：允许 Agent 直接调用并附证据链。
   - **L1/L2 运维写操作**（如 `retry`/`remind`/`void`）：第一阶段**仅输出可复制命令（默认带 `--dry-run`）与原因说明，不自动执行**；后续若开启受控执行，也必须先跑 `--dry-run` 展示影响面，再由人类按键显式确认，绝不自动注入 `--confirm`。
   - **L3 业务决定**：任何阶段**永不**生成或执行终端批准命令。

---

## 9. TUI 工程纪律（焦点、快捷键、Alt-Screen 与读屏友好）

承接 `01-` §6B.5 与 `LAYOUT-008` / `LAYOUT-009`，TUI 严格克制在 **两项唯一职责** 内：

| TUI 场景 | 屏幕模式 | 退出后主屏残留 | 统一键位 |
| --- | --- | --- | --- |
| **① TTY 补参 / 消歧选择**（每次 `≤ 3` 选项） | **主屏内联（Inline）**，不切 alt-screen | 清除选择框，保留 1 行已选结论（如 `已选择：EXP-261210-0042`） | `↑`/`↓` 或 `j`/`k` 移动、`Enter` 确认、`Esc`/`q`/`Ctrl+C` 取消 |
| **② 单任务 `watch`（`wb task watch <ID>`）** | 短任务（仅单行进度）：**主屏原地 `\r` 重绘**；长日志流（`--logs`）：**Alt-Screen 固定视口** | 退出 alt-screen 并恢复光标，在主屏打印 **1 行最终摘要**（任务编号 + 当前状态 + 耗时 + 下一步/恢复命令） | `↑`/`↓`/`j`/`k`/`PgUp`/`PgDn` 滚动（带顶/底边界提示）、`f` 切换自动跟随最新、`o` 浏览器打开、`q`/`Ctrl+C` 退出 |

- **底栏恒定提示**：交互 TUI 底部固定留 **1 行** 弱对比键位提示（`↑↓ 选择 · Enter 确认 · q 退出`），减少记忆负担。
- **读屏友好模式（为 R19 铺路）**：对标 GitHub CLI `GH_ACCESSIBLE_PROMPTER` [4]，提供 `WB_ACCESSIBLE_PROMPTER=1`（或 `--accessible`）：关闭 `\r` 重绘 spinner 与光标移动重绘，改为线性纯文本编号选择（`1) ... 2) ... 输入编号:`）与阶段节点逐行播报，让屏幕阅读器与盲文终端无障碍操作。

---

## 10. 规范规则（CLI-001 ~ CLI-010）

### `CLI-001` · `stdout` / `stderr` 严格分轨与干净日志 — **MUST**
- **规则**：命令主数据与所有机器可读内容（单任务详情、列表、任务 ID、`--json`/`--jsonl`）必须输出至 `stdout`；错误、警告、进度条、交互提示、人类版 `--dry-run` 说明与 `--debug` 诊断日志必须输出至 `stderr`。默认模式下严禁在 `stderr` 打印面向开发者的 `INFO`/`DEBUG` 刷屏日志。
- **理由**：CLIG 核心准则 [1]；保证任意命令均可无损接入管道（`| jq`、`| xargs`）与重定向（`> out.json`），同时不丢失给人类看的状态与报错反馈。
- **反例**：`wb task list --json` 先向 `stdout` 打印一句 `正在拉取任务列表...` 再输出 JSON，导致下游 `jq` 解析报错。
- **适用**：终端 CLI / TUI · 全场景（W1/S1 起）

### `CLI-002` · 确定性退出码契约（POSIX + 业务语义）— **MUST**
- **规则**：所有 `wb` 命令必须严格按 §3 退出码表返回状态码：`0` 完全成功、`1` 运行/网络失败、`2` 参数/用法错误、`3` 未认证、`4` 无权限、`5` 对象未找到、`6` 状态冲突或保留业务决定词拒绝、`7` 批量部分失败、`130` `Ctrl+C` 中断、`143` `SIGTERM`。查询成功但结果为空列表时返回 `0`。严禁占用 `126`/`127`/`128+N` 保留段，严禁失败或部分失败时返回 `0`（承接 `CLI-002`）。
- **理由**：POSIX 与 `sysexits.h` 工程惯例 [2][3]；让 CI 与运维脚本能用 `$?` 精确区分「参数写错（不重试）」「网络抖动（可重试）」「权限不足（找管理员）」与「部分失败（读清单补救）」。
- **反例**：批量重试 10 条失败 3 条却返回 `0`；或认证过期与参数拼错混用同一个模糊退出码 `1`，导致 CI 盲目重试 5 次把账号锁死。
- **适用**：终端 CLI / TUI · 全场景

### `CLI-003` · 逐流 TTY 探测、管道可组合与无挂起输入 — **MUST**
- **规则**：CLI 必须分别对 `stdin`、`stdout`、`stderr` 执行 `isatty` 探测：`stdout` 非 TTY 时自动关闭颜色、动画与分页器，输出稳定行格式或 JSON；支持通过 `-` 从 `stdin` 逐行读取任务编号或批量数据流；当命令期待管道输入但 `stdin` 为交互 TTY 且未传参数时，立即向 `stderr` 输出简短用法并退出 `2`，严禁静默挂起（承接 `CLI-003`）。
- **理由**：借鉴 `ripgrep` 与 `gh` 的无感适配 [4][5]，同一条命令对人类美观易读、对管道零污染，且杜绝 CI 流水线无声卡死。
- **反例**：`wb task list | grep EXP` 因未检测 `stdout` 非 TTY 而把分页器 `less` 和 ANSI 颜色码一起塞进管道；或裸敲 `wb task retry` 无限卡在等待 `stdin` EOF。
- **适用**：终端 CLI / TUI · 脚本与 CI

### `CLI-004` · 自包含、示例优先的 `--help` / `wb help` / `man` — **MUST**
- **规则**：根命令与全部子命令必须支持 `-h` 与 `--help`（`-h` 永不重载，加在任意命令末尾即出帮助至 `stdout` 并退出 `0`），并提供 `wb help <object> <verb>` 与离线 `man` 页。帮助文案必须按「一句话用途 → 用法 → 2–4 条带真实任务编号的常见示例 → 高频选项 → 全局选项与退出码指针」组织；缺必填参数运行时输出简短帮助 + 1 条示例并退出 `2`；拼写错误须给出相近命令建议。
- **理由**：CLIG *Help* [1] 与人类反馈 #2「帮助自包含，带示例，而不是只列参数」；开发者通过复制修改示例上手，学习成本最低。
- **反例**：`wb task retry --help` 只按字母顺序倾倒 30 个参数的干瘪定义，零示例，且 `-h` 被挪作 `--host` 导致用户敲 `wb task view -h` 报错。
- **适用**：终端 CLI · 全场景

### `CLI-005` · `--json` 机器可读输出与主版本 Schema 稳定性 — **MUST**
- **规则**：所有查询、列表、预演与批量命令必须支持 `--json [fields]`（按需字段投影，可选 `--jq`），大结果集与日志流提供 `--jsonl`（NDJSON）。`state` 仅取状态字典 v1 的 16 个英文 key（`IA-005`），金额用十进制字符串 + ISO 4217 `currency`，时间用 RFC 3339，固定包含 `schema_version`、`task_id`、`version` 与 `web_url`。主版本内 JSON 字段只增不删不改名；批量结果固定包含 `summary (total/succeeded/failed)` 与 `results[]`。
- **理由**：对标 GitHub CLI `gh --json` [4]，保证自动化脚本、监控集成与 Personal Agent 工具调用在版本升级后零静默破坏。
- **反例**：小版本升级把 `--json` 里的 `state` 从 `"awaiting_approval"` 改成 `"pending_manager"`，或用 JSON Number 输出 `45.10000000000001` 导致财务对账脚本崩溃。
- **适用**：终端 CLI · 脚本 / CI / Agent 工具调用

### `CLI-006` · 色彩、静默与分页的严格优先级链路 — **MUST**
- **规则**：ANSI 色彩判定必须严格遵循 `--no-color`/`--color=never` > `--color=always` > `NO_COLOR`（非空即禁色，no-color.org [6]） > `TERM=dumb` > `CLICOLOR_FORCE`（非空非 0 强制有色 [7]） > `isatty(stream)`；`--json` 永不含 ANSI 码。提供 `-q`/`--quiet` 抑制非必要人类文案（列表类仅每行输出 `task_id`）。超屏分页仅在 TTY 且非 `--json`/`--quiet` 时触发，遵守 `WB_PAGER > PAGER > less -FRSX` 并支持 `--no-pager`。
- **理由**：统一行业两大色彩标准（`NO_COLOR` 与 `CLICOLOR_FORCE`）与 `COLOR-010`，兼顾无障碍用户、CI 彩色日志和纯粹脚本抓取。
- **反例**：用户已设 `NO_COLOR=1`，但工具只认 `--no-color` 忽略环境变量；或设 `NO_COLOR=""`（空串）被误判为禁色。
- **适用**：终端 CLI / TUI · 全场景

### `CLI-007` · 全局保留参数、配置分层与用户自定义别名 — **MUST**
- **规则**：承接 `IA-007`，所有子命令共享 §7.3 全局保留参数表（`-h`/`--help`、`--version`、`-d`/`--debug`、`-q`/`--quiet`、`-n`/`--dry-run`、`--confirm`、`--json`、`--web`、`--color`、`--no-input`、`--env`），禁止分配有歧义的 `-v`。配置遵循 `命令行参数 > 环境变量 WB_* > 项目配置 .wb.yml > XDG 用户配置 > 默认值`，凭证严禁走命令行参数传递。不内置隐式缩写子命令，通过 `wb alias set/list/delete/import` 与 `wb completion`（bash/zsh/fish）满足专家提速。
- **理由**：CLIG *Arguments and flags* / *Configuration* [1] 与 `gh alias` [4]；消除跨子命令记忆负担，保护凭证不进 shell 历史，让专家自定义高效捷径。
- **反例**：`wb task list` 用 `-v` 表示 verbose、`wb --version` 又用 `-v`；或用 `wb auth --token sk_live_xxx` 把密钥明文留在 `ps` 和 `.zsh_history` 里。
- **适用**：终端 CLI · 开发者 / 运维

### `CLI-008` · 信号处理、进程清理与网络超时健壮性 — **MUST**
- **规则**：细化 `EVENT-008`——必须捕获 `SIGINT`（首次立即取消阻塞 I/O、释放锁、恢复终端状态、向 `stderr` 打印 1 行诚实状态与恢复命令并退出 `130`；二次强退）、`SIGTERM`（同路径退出 `143`）与 `SIGPIPE`（静默退出不打堆栈）。所有网络调用必须配置显式连接/读取超时与写操作幂等键（`EVENT-002`），错误输出始终遵循 `MENTAL-008`/`MENTAL-015`（`现状 + 原因 + 一步修复`，后附可复制的 `error_code` 与 `trace_id`）。
- **理由**：CLIG *Signals and control characters* / *Robustness* [1]；保障终端永不被「玩坏」、流水线不因上游断管吐堆栈、运维中断后立刻知道远端状态。
- **反例**：`wb task list | head -n 1` 在 `stderr` 抛出一屏 `BrokenPipeError` Python/Go traceback；或网络黑洞时 `wb task view` 永久挂起且 `Ctrl+C` 无响应。
- **适用**：终端 CLI / TUI · 全场景

### `CLI-009` · 非交互高危安全护栏与保留业务决定红线 — **MUST**
- **规则**：承接 `TRUST-001`、`IA-006`、`TRUST-001`——所有有后果的运维写操作（`void`、`remind`、`replay`、批量 `retry`/重渲染）必须支持零副作用 `--dry-run`（含 `--json`）；TTY 交互确认必须明示对象、数量与环境且默认 **`N`**；非 TTY/CI 下未显式传入 `--confirm`（不可逆 `void` 须附 `--reason`）立即失败退出 `2`，严禁默认同意或超时放行。调用 6 个保留业务决定词（`submit`/`approve`/`return`/`withdraw`/`confirm`/`feedback`）时零执行、打印 IM 接力路径与深链并退出 `6`。Agent 在终端辅助诊断时，仅 L0 只读可直接执行；L1/L2 写操作第一阶段只输出带 `--dry-run` 的建议命令，绝不自动带 `--confirm` 执行。
- **理由**：守住 `PRIN-002` 与 `AGENT-003` 底线，防止脚本误射生产环境或把终端变成绕过人工审批的后门。
- **反例**：运维脚本漏写 `--env staging` 直接命中生产 `void` 且默认 `Y` 执行；或 Agent 在终端里替用户自动跑了 `wb task remind --all --confirm`。
- **适用**：终端 CLI / TUI · 运维 / CI / Agent 联动

### `CLI-010` · TUI 工程纪律：两项唯一职责、Alt-Screen 边界与读屏模式 — **MUST**
- **规则**：承接 `VIS-001`、`VIS-001`——TUI 严格限定于「TTY 补参选择（每次 `≤ 3` 选项，主屏内联，选后留 1 行结论）」与「单任务 `watch`（单行进度主屏 `\r` 重绘；长日志流进 alt-screen 固定视口，退出恢复终端并在主屏留 1 行最终摘要）」，永不做多面板监控台。交互 TUI 必须保留 1 行底部快捷键提示并支持 `WB_ACCESSIBLE_PROMPTER=1`（线性编号与节点播报，禁光标重绘 spinner，便于读屏器）；非 TTY、`--no-input`、`--json`、`--quiet` 下自动彻底禁用 TUI。TUI 使用非颜色焦点前缀 `❯ `（`NO_COLOR` 友好）、统一键位（`↑↓`/`jk`/`Enter`/`q`/`Ctrl+C`）及 `< 80` 列窄终端纵向键值降级（原 `LAYOUT-008`）。
- **理由**：兼顾终端交互的克制美学（`VIS-001`）、不刷屏纪律、脚本可组合性以及无障碍读屏兼容（对标 `GH_ACCESSIBLE_PROMPTER` [4]，衔接 R19）。
- **反例**：`wb task watch` 启动一个四分屏监控大盘，退出 alt-screen 后屏幕一片空白，工程师还得再敲一遍 `wb task view` 才知道刚才那个任务到底成功没有。
- **适用**：终端 TUI · PC 终端 / SSH（W2/S2）

---

## 11. 工程验证清单

| 验证项 | 对应规则 | 验收标准 |
| --- | --- | --- |
| 管道纯净度 | `CLI-001`、`CLI-003` | `wb task list --json \| jq '.[0].task_id'` 退出码 `0`，`stdout` 零杂音、零 ANSI 码 |
| 退出码矩阵 | `CLI-002`、`CLI-009` | 分别触发成功/网络错/缺参/未登录/无权/未找到/调 `approve`/批量部分失败/`Ctrl+C`，核对退出码依次为 `0`/`1`/`2`/`3`/`4`/`5`/`6`/`7`/`130` |
| 色彩与静默优先级 | `CLI-006` | `NO_COLOR=1 wb task view <ID>` 零 ANSI 码；`NO_COLOR="" wb task view <ID>`（TTY）正常有色；`CLICOLOR_FORCE=1 wb task view <ID> \| cat` 保留 ANSI 码 |
| 帮助与防挂起 | `CLI-003`、`CLI-004` | 任意命令末尾加 `-h` 返回 `0` 且含真实示例；TTY 下裸跑需 stdin 的命令立即退出 `2` 不挂起 |
| `SIGPIPE` 与 `Ctrl+C` | `CLI-008` | `wb task list \| head -n 1` 零堆栈报错；`wb task watch <ID>` 按 `Ctrl+C` 退出 `130`，光标正常可见，主屏留 1 行恢复指引 |
| 非交互高危门禁 | `CLI-009` | `echo "" \| wb task void EXP-261210-0042` 在无 `--confirm`/`--reason` 时立刻退出 `2` 且零数据变更 |
| 读屏与窄终端 | `CLI-010`、`TYPO-005` | `WB_ACCESSIBLE_PROMPTER=1` 下零光标重绘；`68` 列终端 + `NO_COLOR=1` 排版无错位无截断 |

---

## 12. 参考资料

1. Aanand Prasad, Ben Firshman, Carl Tashian, Eva Parish — *Command Line Interface Guidelines (CLIG)*（stdout/stderr 分离、退出码、帮助与示例、交互性、信号、配置与参数命名）：https://clig.dev/
2. The Open Group Base Specifications Issue 7 (POSIX.1-2017) & Bash Reference Manual — *Exit Status & Special Exit Codes*（`0`/`1`/`2`/`126`–`128+N` 约定）：https://pubs.opengroup.org/onlinepubs/9699919799/utilities/V3_chap02.html 与 https://tldp.org/LDP/abs/html/exitcodes.html
3. Linux / BSD Manual Pages — `sysexits.h(3head)`（标准化退出码语义参考）：https://man7.org/linux/man-pages/man3/sysexits.h.3head.html
4. GitHub CLI Manual — `gh help formatting`（`--json`/`--jq`）、`gh help environment`（`GH_PROMPT_DISABLED`、`GH_ACCESSIBLE_PROMPTER`、`GH_SPINNER_DISABLED`）、`gh alias`：https://cli.github.com/manual/
5. BurntSushi / `ripgrep` — *FAQ & Smart TTY/Pipe Color/Format Detection*（非 TTY 自动降级纯文本与 `--color=auto|always|never`）：https://github.com/BurntSushi/ripgrep/blob/master/FAQ.md
6. `NO_COLOR` Informal Standard — *Disabling ANSI color output by default*（非空即禁色与命令行覆写优先级）：https://no-color.org/
7. Bixense — *Standard for ANSI Colors in Terminals (`CLICOLOR` / `CLICOLOR_FORCE`)*：https://bixense.com/clicolors/
8. GNU Coding Standards — *Standards for Command Line Interfaces*（`--help`、`--version` 与选项约定）：https://www.gnu.org/prep/standards/html_node/Command_002dLine-Interfaces.html

---

## 变更记录

| 日期 | 轮次 | 变更说明 |
| --- | --- | --- |
| 2026-12-10 | R17d | 初版（CLI 设计专家 · CLIG / GitHub CLI / ripgrep 视角）：建立终端 CLI / TUI 工程交互规范，承接 `SCOPE-016`~`019`、`MENTAL-014`~`015`、`IA-002`/`005`~`007`/`013`、`COLOR-010`、`TYPO-005`、`LAYOUT-008`~`009`、`EVENT-008`~`009` 与 `AGENT-009` 零重复；产出 `CLI-001`~`010`（stdout/stderr 分轨、确定性退出码表 `0`–`7`/`130`/`143`、逐流 TTY 探测与管道、示例优先 `--help`/`man`、`--json`/`--jsonl` 主版本 Schema 稳定、色彩/静默/分页优先级、全局保留参数/配置分层/`wb alias`、`SIGINT`/`SIGTERM`/`SIGPIPE` 与网络超时、非交互 `--dry-run`/`--confirm` 与保留业务决定词红线、Agent 终端建议命令边界、TUI Alt-Screen 与 `WB_ACCESSIBLE_PROMPTER` 读屏模式）。本轮无新增视觉令牌文件（复用 `tokens/color.json`/`typography.json`/`motion.json`） |
| 2026-12-10 | R23 | Steve Jobs R23 终审（砍掉 ≥20% 冗余规则）：吸收合并关键细节至 `CLI-010`。 |
