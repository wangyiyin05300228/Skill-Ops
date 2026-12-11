# 19 · 设计系统工程、开发交付与可观测性（Dev Handoff & Observability）

> **人格宣言（设计系统工程师）**：
> "停留在文档里的设计规范只是一厢情愿；只有编译成单一数据源的 Tokens、写进类型契约的组件接口、跑在 CI 里的自动门禁，以及出故障时 30 秒就能顺着 `trace_id` 定位的诊断工具，才算真正交付给了工程团队。好设计系统不是给开发者增加官僚流程，而是让做对的事情成为阻力最小的路径，把重复核对交给机器，把人的精力留给真正的产品问题。"

---

## 1. 设计令牌（Tokens）规范化审计与单一数据源

### 1.1 全量 `tokens/*.json` 工程审计结论（R22）

本轮对仓库内全部 6 份令牌文件执行了 W3C Design Tokens Format Module（DTCG）[1] 合规性、跨文件键名一致性、单一数据源（SSOT）同步与 WCAG 2.2 AA 对比度自动化校验，审计与规范化结果如下：

| 令牌文件 | 域与职责 | 权威章节 | R22 审计状态与规范化处理 |
| --- | --- | --- | --- |
| `tokens/surface.json` | `S0–S2` 层级、阴影、同心圆角、媒体不透明度、5 视觉语气映射 | `05-visual-language.md` | ✅ 合法 JSON、标准 `$schema`、全量 `$type`/`$value` 齐全，零冲突 |
| `tokens/color.json` | 中性阶梯、亮/暗 `S0–S2`、品牌深靛蓝、5 语气 + 飞书模板、`mode.onsite`/`tv`、隔离布线基色 | `06-color.md` | ✅ 合法 JSON、全部文本对实测 `≥ 4.5:1`（WCAG 2.2 AA），布线域与 UI 域严格隔离 |
| `tokens/typography.json` | 系统原生 CJK+Latin 字体栈、字重、等宽数字、6 级字阶、`mode.onsite`/`tv`/`watch`/`elderly`、24px 图标网格 | `07-typography-iconography.md`、`16-accessibility.md` | 🔧 **R22 补齐**：新增 `mode.elderly` 适老化字号令牌（`minSize 16px` / `body 18px` / `title 24px` / `kpi 32px`），与 R19 `A11Y-007` 精确对齐 |
| `tokens/spacing.json` | 4px/8px 网格、断点、阅读限宽、热区、`mode.onsite`/`tv`/`watch`/`meetingRoom`/`elderly`、加载与 TUI 几何 | `08-layout-frames.md`、`16-accessibility.md` | 🔧 **R22 补齐**：新增 `mode.elderly` 热区与禁自动消失计时令牌（`touchTargetMin 48px` / `primaryButtonHeight 54px` / `actionGap 12px` / `autoDismissEnabled: false`）；`loading.skeletonDelayMs (200)` / `skeletonMaxMs (10000)` 与 `motion.json` 100% 同步 |
| `tokens/motion.json` | 5 档时长、4 条零过冲曲线、行为响应预算、循环与位移、`mode.*`（6 档）、60fps 性能底线 | `15-motion.md` | 🔧 **R22 修正**：清理 `timing.skeletonDelay.$description` 残留旧表述 `(<300ms)` → `(<200ms)`，彻底消除 R18 `AUDIT-01` 遗留注释漂移 |
| `tokens/wiring-color.json` | 3D 导线 PBR/发光、强弱电管线、X-Ray 透视、回路高亮、ACES 灯光、渲染分级 | `21-rendering-visualization.md` | 🔧 **R22 规范化**：将非标准顶层自定义键 `$sourceOfTruth` 迁入 W3C DTCG 标准扩展命名空间 `$extensions.com.workbench.ssot`；全量 16 组基础色与 `color.json#wiring` 零偏差 |

### 1.2 跨文件模式键（`mode.*`）对齐矩阵

所有物理环境与无障碍模式在 6 份令牌文件中必须共享唯一规范键名，禁止自造别名（如 `tvDarkroom`、`bigFont`、`dark_mode`）：

| 标准键名 | `color.json` | `typography.json` | `spacing.json` | `motion.json` | 触发条件与适用场景 |
| --- | :---: | :---: | :---: | :---: | --- |
| `mode.onsite` | ✅ | ✅ | ✅ | ✅ | 施工现场强光/戴手套（21:1、56px 热区、零装饰动效） |
| `mode.tv` | ✅ | ✅ | ✅ | ✅ | 客厅电视 3 米共看（`#121417`、5% 过扫描、320ms 淡化、零报价/控件） |
| `mode.watch` | — | ✅ | ✅ | ✅ | 手表抬腕（单列、42px 全宽钮、禁无限旋转） |
| `mode.meetingRoom` | — | — | ✅ | — | 会议室 16:9 共享评审（48px 安全边距、≥ 80% 视觉、去敏） |
| `mode.elderly` | — | ✅ | ✅ | — | 适老化关怀模式（`fontSizeSetting ≥ 20` 或手动开启，≥ 18px/48px、零计时消失） |
| `mode.reducedMotion` | — | — | — | ✅ | `prefers-reduced-motion: reduce`（禁位移/缩放/视差、静态骨架） |
| `mode.hostIm` | — | — | — | ✅ | 宿主原生 IM 卡片（`0ms` 零自定义动效，色/字随宿主） |
| `mode.cli` | — | — | — | ✅ | 终端 CLI/TUI（TTY 100ms 节流、非 TTY/`NO_COLOR` 严格 `0ms`） |

### 1.3 跨文件 SSOT 归属规则

1. **布线基色唯一数据源**：`tokens/color.json#wiring`（`gb_50303` / `iec_60445` / `system`）拥有全部导线与强弱电基础色值；`tokens/wiring-color.json` 镜像引用并仅扩展 3D PBR、发光、X-Ray 与 ACES 灯光参数。任何色值修改必须在 `color.json` 先改并由 CI 强制核对同步。
2. **行为时间预算唯一数据源**：`tokens/motion.json#timing` 拥有标准 DTCG `duration` 类型的时间预算（`100ms` / `200ms` / `400ms` / `1000ms` / `2000ms` / `10000ms`）；`tokens/spacing.json#loading` 的纯数值毫秒字段（`skeletonDelayMs` / `skeletonMaxMs`）仅供布局/JS 引擎直接消费，必须与 `motion.json#timing` 数值严格一致。
3. **W3C DTCG 语法约定**：仅允许使用规范保留 `$` 键（`$schema`、`$description`、`$type`、`$value`、`$deprecated`、`$extensions`）；项目自定义元数据统一放进 `$extensions.com.workbench.*`，确保 Style Dictionary v4+ [2] 与 Terrazzo 零警告解析。

---

## 2. Tokens 编译管线与五端目标产物

采用 **单源编译（`tokens/*.json` → Style Dictionary v4 Pipeline → 只读生成产物）** 架构，禁止任何业务仓库手写或复制粘贴裸 Hex / 像素 / 时长常量：

```mermaid
flowchart LR
    S["tokens/*.json (W3C DTCG SSOT)"] --> V["CI Token Validator (Schema + SSOT + WCAG AA)"]
    V --> SD["Style Dictionary v4 Compiler"]
    SD --> T1["Web: tokens.css + tailwind.preset.ts"]
    SD --> T2["WeChat Mini Program: tokens.wxss + mode-elderly.wxss"]
    SD --> T3["IM Adapters: feishu-card-tokens.json"]
    SD --> T4["CLI/TUI: ansi-palette.ts + symbols.ts"]
    SD --> T5["3D Engine (Isolated): wiring-pbr.ts (Three.js / glTF)"]
```

| 目标平台 | 编译产物与命名约定 | 平台转换与隔离要求 |
| --- | --- | --- |
| **Web / 独立工作台 / 飞书网页应用** | `dist/web/tokens.css`（`--wb-*`）+ `tailwind.preset.ts` | 语义令牌输出为 CSS Custom Properties；暗色走 `[data-theme="dark"]` 与 `@media (prefers-color-scheme: dark)`；物理/无障碍模式走 `[data-mode="onsite\|tv\|elderly"]`；减弱动态走 `@media (prefers-reduced-motion: reduce)`；**构建脚本必须排除 `wiring.*` 令牌**，防止电气色流入通用 UI |
| **微信小程序（业主端）** | `dist/mp/tokens.wxss` + `tokens-mp.ts` | 尺寸与字号默认保持逻辑 `px`（而非盲目全转 `rpx`，防止大屏/折叠屏文字失真），仅全宽卡片栅格边距按需转 `rpx`；结合 `wx.getSystemInfoSync().fontSizeSetting ≥ 20` 切换 `.wb-mode-elderly` 类；注入安全区 `env(safe-area-inset-bottom)` 与胶囊避让变量 `--wb-capsule-top/height` |
| **飞书 Card JSON 2.0 适配层** | `dist/im/feishu-tokens.json` | 仅导出白名单映射表：`tone.* → header.template`（`indigo`/`wathet`/`green`/`orange`/`red`/`grey`）与 `typeScale.* → text_size`（`heading-0`/`heading-2`/`heading`/`normal`/`notation`，编译期硬禁 `x-small`） |
| **CLI / TUI（Go / Rust / TS）** | `dist/cli/palette.{go,rs,ts}` | 仅导出标准 ANSI 16 色语义索引 + `typography.json#icon.cliSymbol`（`●`/`○`/`✓`/`!`/`×`/`·`）+ `spacing.json#tui` 常量；运行时必须服从 `CLI-006` 色彩优先级与 `NO_COLOR` 零转义序列输出 |
| **Three.js / glTF 2.0 空间渲染** | `dist/spatial/wiring-pbr.ts`（独立子包 `@workbench/tokens-spatial`） | 从 `tokens/wiring-color.json` 生成 `THREE.Color`（sRGB → linear 转换）、`MeshStandardMaterial` 金属度/粗糙度/自发光预设、PE 螺旋条纹与弱电虚线贴图参数及 ACES Filmic 曝光配置；**禁止通用 UI 包声明对该子包的依赖** |

---

## 3. Abstract Card IR 与组件代码工程约定

### 3.1 `AbstractCardIR` 跨渠道类型契约（对齐 `CHANNEL-001`）

业务服务（报销引擎、空间渲染协调器、Agent 运行时）**严禁拼接任何渠道私有 JSON**，必须统一输出带版本的 `AbstractCardIR`：

```ts
// UX-RULE: CHANNEL-001, IA-002, IA-005, IA-006, VIS-006, COMP-002
export type TaskMoment = 'ask' | 'working' | 'decide' | 'done';
export type VisualTone = 'action' | 'progress' | 'positive' | 'warning' | 'danger' | 'terminated' | 'receded';

export interface AbstractCardIR {
  schemaVersion: '1.0';
  taskId: string;                     // <PREFIX>-<YYMMDD>-<seq>, e.g. EXP-261210-0042 (IA-002)
  version: number;                    // Monotonic integer >= 1 (IA-001)
  locale: 'zh-CN' | 'en-US' | 'en-GB'; // Viewer BCP 47 locale (CONTENT-006)
  moment: TaskMoment;
  stateKey: StateKeyV1;               // Strictly 16 keys from state dictionary v1 (IA-005)
  tone: VisualTone;                   // Maps to 5 visual tones (VIS-006, COLOR-004)
  locationLine: string;               // e.g. "报销 · EXP-261210-0042 · v1" (VIS-005)
  title: string;                      // Concise decision/status title
  kpi?: { formatted: string; rawDecimal: string; currency: string }; // tabular-nums, string decimal
  facts: Array<{ label: string; value: string; confidence?: 'fact' | 'inferred' | 'uncertain' }>;
  media?: { url: string; aspectRatio: '16:9' | '4:3' | '5:4'; alt: string; receded?: boolean };
  actions: Array<{
    verb: ActionLexiconVerb;          // Strictly IA-006 single lexicon (<= 6 CJK / <= 20 Latin)
    label: string;
    emphasis: 'primary' | 'secondary' | 'danger';
    idempotencyKey: string;           // (taskId, version, verb, nonce) (EVENT-002)
    confirm?: { title: string; summary: string; confirmLabel: string }; // M10 / Feishu confirm
  }>;                                 // Max 3 actions (VISION-002, COMP-005)
  deepLink?: { webUrl: string; miniProgramPath?: string; cameraPose?: string };
  correlation: { traceId: string };   // Backstage telemetry ONLY; adapters MUST NOT render on business cards
}
```

### 3.2 Atomic 组件目录、单向依赖与 Slot 约定

1. **目录与 ESLint 依赖边界**：前端与小程序组件库按 `10-components.md` 组织为 `tokens/ → atoms/ (A01–A10) → molecules/ (M01–M10) → organisms/ (O01–O08) → templates/ (T01–T06)`，通过 ESLint `boundaries`（或 `depcruise`）强制执行**严格单向依赖**——Atom 不可导入 Molecule，通用组件不可导入 `@workbench/tokens-spatial`。
2. **Slot 组合优先于布尔爆炸**：`O01 MomentCard`、`O03 TaskPageHeader`、`M10 ConfirmDialog` 等组织/分子组件必须暴露命名插槽（`location` / `header` / `body` / `footer`），严禁出现 `hasSubTitleWithWarningAndExtraFooter` 类布尔属性组合，并在运行时/TypeScript 类型层硬限 `actions.length <= 3` 与禁止 `MomentCard` 嵌套。
3. **代码与 PR 中的规则 ID 溯源约定**：
   - 在实现关键护栏、状态机、无障碍与脱敏逻辑的源码头部或关键分支，使用标准注释 `// UX-RULE: <RULE-ID>[, <RULE-ID>]` 标注依据（例如 `// UX-RULE: EVENT-002, PRIVACY-005`）；
   - 每个触及 UI、IM 卡片、语音、空间或 CLI 的 PR 模板必须内嵌 `23-review-rubric.md` §5 精简打分卡，并勾选关联的规则 ID 与 7 条一句话门禁（G1–G7）。

---

## 4. 开发交付清单与 6 组极端数据夹具（Fixtures）

### 4.1 交付前工程核对清单（Dev Handoff Checklist）

设计稿/需求进入研发排期与 PR 合并前，产品、设计与工程三方须核对以下 6 项硬合同，任一缺失退回补齐：

1. **范围与四时刻标注**：明确渠道、终端、角色、四时刻（Ask/Working/Decide/Done）与状态字典 v1 键值，确认未触碰 `01-scope-matrix.md`「永不」清单。
2. **令牌与双语绑定**：所有视觉样式 100% 指向 `tokens/*.json` 语义变量（零硬编码色/字/距/时长）；所有文案提供 `zh-CN` + `en-US` ICU MessageFormat 键值及 WhatsApp `≤ 20` 字符按钮核验。
3. **异常与降级全态覆盖**：同时交付正常态、空态（带 1 条真实示例）、加载态（`< 200ms` / `200ms–10s` 骨架 / `> 10s` 异步释放）、字段旁报错态、旧版 `superseded` 态与无权限态。
4. **并发、幂等与重认证**：写操作声明 `(task_id, version, action, idempotency_key)` 锁与 `≤ 100ms` 按钮锁宽态；`401`/Step-up 校验前先持久化草稿（`TRUST-003`）。
5. **无障碍与脱敏**：标注 `:focus-visible`、焦点陷阱、读屏 `aria-live`/业务 `alt`、键盘快捷键，以及 `P0–P3` 字段分级与共享端（锁屏/电视/会议室/车机/音箱）脱敏规则。
6. **可观测与诊断埋点**：确认 `trace_id` + `task_id` 透传、结构化错误码映射与 P2/P3 Redactor 挂载。

### 4.2 Storybook 与视觉回归 6 组强制极端数据夹具（落地 `COMP-008`）

所有共享组件（`M*`/`O*`/`T*`）与卡片适配器必须在 Storybook [5] 与 Playwright/Chromatic 视觉回归中通过以下 **6 组固定 JSON 夹具**（放在 `fixtures/ux-stress/`）：

| 夹具 ID | 模拟极端场景 | 验证的核心 UX 规则与通过标准 |
| --- | --- | --- |
| **`FIXTURE-01`** | **280px 窄卡 + 巨额数字 + 中英膨胀**（`¥1,234,567.89`、超长抬头、英文 `en-US` 1.8× 文案） | `LAYOUT-002`, `TYPO-002`, `CONTENT-006`/`007`：零水平滚动条，金额 `tabular-nums` 不折行不截断，WhatsApp 按钮 `≤ 20` 字符 |
| **`FIXTURE-02`** | **三档预填混合 + 金额冲突 + 字段报错**（`fact` + `inferred` + `uncertain` 双源金额冲突 + 失焦报错） | `MENTAL-002`, `INPUT-004`/`009`, `COMP-004`：金额标 `uncertain` 阻断静默提交，报错贴字段下方 `4–8px`（无抖动），双编码图标+文案 |
| **`FIXTURE-03`** | **旧版退让卡片（`v3` 被 `v4` 替代）**（含渲染图与原决定按钮） | `IA-010`, `VIS-007`, `COLOR-004`, `MOTION-004`：顶栏灰化、正文不透明 AA `textReceded`、`opacity.receded (0.60)` 仅作用于图、决定按钮移除、仅留 `[查看 v4]` |
| **`FIXTURE-04`** | **4G 弱网 `> 5s` / `webglcontextlost` 降级**（空间 `T04` 业主页） | `SCOPE-014`, `RENDER-006`/`010`, `LAYOUT-007`：`240ms` 平滑降级至高清静图画廊 + 2D 平面，首图 `aspect-ratio` 锁定 `CLS ≤ 0.1`，保留 `[对比变化]`/`[确认方案]`/`[提意见]` |
| **`FIXTURE-05`** | **多物理与无障碍模式矩阵**（`mode.onsite` / `mode.tv` / `mode.elderly` / `prefers-reduced-motion` / `forced-colors`） | `COLOR-009`, `LAYOUT-003`/`004`, `A11Y-006`/`007`, `MOTION-008`：工地 `21:1`+`56px`；电视 `#121417`+5% 过扫描+零控件/零报价；关怀模式 `≥ 18px`/`48px`+零倒计时；减弱动态零位移 |
| **`FIXTURE-06`** | **68 列窄终端 + `NO_COLOR=1` + 非 TTY 管道 + 读屏模式**（含 10 条批量 2 条失败） | `TYPO-005`, `LAYOUT-008`, `CLI-001`~`006`/`010`, `A11Y-008`：零 ANSI 转义符、`< 80` 列自动竖排、`--json \| jq .` 纯净、退出码 `7`、`WB_ACCESSIBLE_PROMPTER=1` 线性编号零 `\r` 刷屏 |

---

## 5. 可观测性与可调试性（关闭 R18 `AUDIT-08` · 人类框架 §4）

### 5.1 全链路关联契约（W3C Trace Context × `task_id`）

遵循 W3C Trace Context [4] 与 OpenTelemetry（OTel）[3] 语义约定，实现跨 IM 卡片、Web/小程序、Personal Agent、渲染/报销后端与终端 CLI 的全链路无断层关联：

| 关联字段 | 格式与标准 | 传递路径 | 业务面可见性（严格隔离） | 开发者/运维面可见性 |
| --- | --- | --- | --- | --- |
| **`task_id`** | `<PREFIX>-<YYMMDD>-<seq>`（`IA-002`） | 全端 HTTP Header `X-Workbench-Task-Id`、卡片 IR、事件总线、CLI | **显式可见**（卡片定位行、页头、语音尾号） | **显式可见**（`wb task logs/trace` 主索引） |
| **`trace_id`** | W3C `traceparent` 32 位十六进制（128-bit） | IM 回调入口生成或继承 → Agent → 下游服务 → 日志/Span | **严禁展示**（`MENTAL-015`；仅异常兜底时可藏于「复制反馈码」或经 `task_id` 反查） | **显式可见**（`--debug`、`wb task trace`、报错 `stderr` 末尾、运维告警） |
| **`span_id` / `parent_span_id`** | 16 位十六进制（64-bit） | 每段子调用（OCR、验真、CAD 转换、云渲染、通道回写）独立 Span | **严禁展示** | 仅 OTel Trace 瀑布流与 `wb task trace` |
| **`idempotency_key`** | `sha256(task_id:version:verb:actor:window)` | 客户端/适配器提交写请求必带 Header `Idempotency-Key` | **严禁展示** | `--debug` 与审计/重试排障日志 |

### 5.2 结构化日志格式与强制 P2/P3 自动脱敏（对齐 `PRIVACY-005`）

所有服务端组件、渠道适配器与 CLI `--debug` 日志必须输出**单行 JSON（NDJSON）**，并强制经过统一 **Redactor 中间件** 才能写入 `stderr`、本地文件或 OTel Collector：

```json
{
  "timestamp": "2026-12-10T21:15:02.418Z",
  "severity": "ERROR",
  "service": "workbench-channel-feishu",
  "task_id": "EXP-261210-0042",
  "version": 1,
  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",
  "span_id": "00f067aa0ba902b7",
  "event": "card.callback.timeout_fallback",
  "error_code": "FEISHU_CALLBACK_SLOW_PATH",
  "duration_ms": 2140,
  "http_headers": { "authorization": "[REDACTED]", "x-request-id": "req_98a1" },
  "masked_fields": { "bank_account": "****8821", "phone": "138****5678" },
  "remediation": "wb task trace EXP-261210-0042"
}
```

**Redactor 硬性脱敏清单（执行于序列化前，零旁路）**：
- **`P3` 凭据 100% 抹除为 `[REDACTED]`**：`Authorization`、`Cookie`、`Set-Cookie`、`X-Api-Key`、`WB_TOKEN`、OAuth `access_token`/`refresh_token`、签名 URL 中的 `sig=`/`token=`/`X-Amz-Signature=` 查询参数；
- **`P2` 隐私字段按 `PRIVACY-002` 自动遮蔽**：银行卡号仅留后 4 位、身份证号仅留首 3 末 4、手机号 `138****5678`、完整门牌号遮蔽为小区+户型；
- **业务面零泄露**：前端/IM 适配器在消费 `AbstractCardIR` 时，必须忽略 `correlation.traceId` 的界面渲染，仅将其用于前端埋点上报。

### 5.3 诊断模式与三把运维诊断工具（`--debug` / `wb doctor` / `wb task trace`）

承接 `22-cli-tui.md`（`CLI-001`/`008`）与 `14-agent-collaboration.md`（`AGENT-009`），提供统一、无破坏性的诊断工具链：

1. **`--debug`（全局诊断标志）**：
   - 全部诊断事件（HTTP 往返耗时、重试次数、幂等键命中、`trace_id`、Redacted 请求摘要）**仅输出至 `stderr`**，绝不污染 `stdout` 或 `--json` 管道（`CLI-001`）。
2. **`wb doctor`（环境自检命令）**：
   - 一次只读体检并输出结构化检查项（支持 `--json`）：CLI 版本与更新状态、配置层合并来源（flags / env / `.wb.yml` / global）、认证有效性与剩余过期时间（**永不打印明文 Token**）、API/渠道网关连通性与时钟偏移（防止签名过期）、终端 TTY/宽度/`NO_COLOR`/`WB_ACCESSIBLE_PROMPTER` 探测；
   - 全部健康退出 `0`；存在阻塞项退出非 `0`（认证问题 `3`、网络/运行时 `1`）并每项附 1 条可直接复制执行的修复命令。
3. **`wb task trace <TASK_ID>` 与 `wb diagnose bundle <TASK_ID>`**：
   - `wb task trace` 按时间轴拉取该任务跨 IM 回调、Agent 推理/工具调用、验真/云渲染、渠道回写的脱敏 Span 摘要（耗时、状态、触发规则、失败原因与建议修复命令）；
   - `wb diagnose bundle <TASK_ID> -o diag.json` 打包经 Redactor 预脱敏的自包含诊断包（含 `wb doctor` 摘要 + 任务状态快照 + 脱敏 Span 树），导出前在 `stderr` 明确列出包含的文件与已脱敏字段数，供开发者提交工单前肉眼复核。

---

## 6. 自动化 CI 质量门禁规范（落地 `REVIEW-004`）

为防止设计规范在多人协作与 AI Agent 持续迭代中腐化，仓库与消费端工程的 CI 流水线（如 GitHub Actions）必须强制运行以下 **6 类自动化门禁**，任一 `Fail` 阻断合并：

| 门禁编号 | 门禁名称 | 自动检查内容 | 对应规则 ID | 失败处置 |
| --- | --- | --- | --- | --- |
| **`CI-01`** | **Token DTCG 与 SSOT 门禁** | 解析全部 `tokens/*.json`；校验仅使用标准 W3C DTCG `$` 键与合法 `$type`；断言 `color.json#wiring` === `wiring-color.json` 全部基色；断言 `motion.json#timing` === `spacing.json#loading` 毫秒值；校验编译产物 `dist/` 与源 JSON 零漂移；ESLint 禁止非 CAD UI 引入 `@workbench/tokens-spatial` 或裸 Hex/px | `DEV-001`, `DEV-002`, `COLOR-007`, `REVIEW-004` | 阻断合并 |
| **`CI-02`** | **WCAG 2.2 AA 对比度与 `axe-core` 门禁** | 计算 `tokens/color.json` 全量亮/暗文本对（含 `textTertiary`/`textReceded`）`≥ 4.5:1`、图形/焦点环/布线 `≥ 3:1`；在 Storybook 6 组夹具上运行 `axe-core`（zero critical/serious violations） | `COLOR-006`, `A11Y-001`, `A11Y-009` | 阻断合并 |
| **`CI-03`** | **禁用黑话、Emoji 与词表静态扫描** | 扫描 i18n 文案包与源码 UI 字符串：零命中 `17-content-i18n.md` 禁用内部黑话/业主端 CAD 术语；零结构化 UI 彩色 Emoji；动作按钮标签严格命中 `IA-006` 唯一词表且 WhatsApp 按钮 `≤ 20` 字符；`zh-CN`/`en-US` ICU 键 100% 齐备且占位符一致 | `IA-006`, `ICON-002`, `CONTENT-002`/`006`/`007` | 阻断合并 |
| **`CI-04`** | **极端夹具视觉回归与性能门禁** | Playwright / Chromatic 跑通 `FIXTURE-01`~`06` 快照比对；断言 `CLS ≤ 0.1`、280px 窄卡 `scrollWidth <= clientWidth`、无非合成属性（`width`/`height`/`top`/`left`）持续动画 | `COMP-008`, `LAYOUT-007`, `MOTION-009` | 阻断合并 |
| **`CI-05`** | **CLI POSIX、Schema 与脱敏门禁** | 断言 10 类退出码矩阵（`0`–`7`/`130`/`143`）；验证 `wb task list --json \| jq .` 零污染与主版本 Schema 向后兼容；验证 `NO_COLOR=1`/`TERM=dumb`/管道非 TTY/68 列/`WB_ACCESSIBLE_PROMPTER=1`；注入测试 `WB_TOKEN` 断言 `--debug` 输出 100% 替换为 `[REDACTED]` | `CLI-001`~`010`, `PRIVACY-005`, `DEV-006` | 阻断合并 |
| **`CI-06`** | **规范与 `SKILL.md` 完整性门禁** | 校验 `skills/workbench-ux/SKILL.md` YAML frontmatter（`name`/`description`/`version`）、有且仅有 1 个 `## Rules` / `## Never do` / `## Self-check` / `## Source` 标题；校验无未标 `Deprecated` 的已废弃规则残留引用 | `PROTOCOL.md`, `REVIEW-005`, `DEV-008` | 阻断合并 |

---

## 7. 规范规则（`DEV-001` ~ `DEV-008`）

### `DEV-001` · W3C DTCG 令牌单源与跨文件零漂移 — **MUST**
- **规则**：所有视觉、间距、动效与 3D 布线令牌必须以合法 W3C DTCG JSON 存放在 `tokens/*.json`，仅使用标准 `$` 保留键（自定义元数据统一归入 `$extensions.com.workbench.*`），且所有物理/无障碍模式共享唯一键名（`mode.onsite`/`tv`/`watch`/`meetingRoom`/`elderly`/`reducedMotion`/`hostIm`/`cli`）。跨文件镜像值（`color.json#wiring` 与 `wiring-color.json`、`motion.json#timing` 与 `spacing.json#loading`）必须保持 100% 同步，严禁在业务代码中硬编码裸色值、像素或时长。
- **理由**：设计令牌是设计与工程之间唯一无歧义的机器可读合同；一旦允许手工复制或私有扩展键，多端主题和电气安全色会在 2 个迭代内迅速漂移 [1][2]。
- **反例**：前端在某个报销详情页直接写死 `color: #2B4C7E; transition: 350ms ease;`，或在 `wiring-color.json` 单独修改 `L3` 色值却不更新 `color.json`。
- **适用**：`tokens/*.json`、Web、微信小程序、飞书适配层、CLI 与 Three.js 空间工程。

### `DEV-002` · 多端令牌自动编译与布线域构建隔离 — **MUST**
- **规则**：各端消费的 CSS Custom Properties（`--wb-*`）、微信小程序 WXSS、飞书 Card JSON 2.0 映射表、CLI ANSI 16 色表及 Three.js PBR 预设，必须由统一编译管线（如 Style Dictionary v4）从 `tokens/*.json` 自动生成，严禁手工修改生成产物。电气布线令牌（`wiring.*` / `wiring-color.json`）必须输出至独立空间子包，并在编译与 ESLint 阶段阻断通用 UI 组件对其的引用（承接 `COLOR-007`）。
- **理由**：手工维护五端样式副本必然遗漏暗色、适老化或减弱动态变体；构建级隔离能从根源杜绝「随手拿电工红/蓝当按钮色」的安全事故。
- **反例**：工程师直接编辑生成后的 `dist/web/tokens.css` 调深按钮颜色，或在报销状态徽章里导入 `wiring.gb_50303.N`。
- **适用**：全部前端构建流水线、小程序构建、IM 适配服务、CLI 与 3D 渲染包。

### `DEV-003` · 严格 `AbstractCardIR` 边界与单向 Atomic 组合 — **MUST**
- **规则**：业务后端与 Agent 运行时必须仅输出类型受控的 `AbstractCardIR`（`CHANNEL-001`），由各渠道适配器编译为原生载荷；前端/小程序组件库必须通过静态依赖规则强制执行 `Tokens → Atoms → Molecules → Organisms → Templates` 单向依赖，使用命名 Slot 组合并禁止 `MomentCard` 嵌套与布尔属性爆炸（承接 `COMP-001`/`006`）。
- **理由**：把渠道差异锁死在适配层、把组件层级锁死在依赖检查里，才能保证新增审批卡片或空间方案卡片时五端同步上线且不破版。
- **反例**：报销业务代码里写 `if (channel === 'feishu') { ... }` 拼接 200 行私有 JSON，或给 `MomentCard` 加 14 个 `show*` 布尔 prop。
- **适用**：全部服务端业务模块、渠道适配层、Web 与微信小程序组件库。

### `DEV-004` · 代码与 PR 规则 ID 溯源约定 — **SHOULD**
- **规则**：在实现核心 UX 护栏（如幂等锁、脱敏、焦点陷阱、退出码矩阵、CAD 单位校验）的源码注释、测试用例与 PR 描述中，应以统一格式 `UX-RULE: <RULE-ID>` 显式标注所遵循的规范规则 ID，并在涉及交互面的 PR 中附带 `23-review-rubric.md` §5 评审打分卡与 G1–G7 自检勾选。
- **理由**：当半年后有人想「顺手优化」掉某个看似多余的 200ms 骨架延迟或 `--confirm` 校验时，一行规则 ID 注释能立刻告诉他背后的用户代价，同时让 AI Agent 代码审查精准定位依据。
- **反例**：PR 里删掉了 `inputmode="decimal"` 和 `onBlur` 校验改为 `onChange` 实时爆红，评审人不知违背了 `INPUT-007`/`008` 而直接批准合并。
- **适用**：全部业务与组件代码仓库、PR 模板与自动化 Code Review Agent。

### `DEV-005` · 6 组极端数据夹具视觉回归交付门禁 — **MUST**
- **规则**：任何共享分子/组织/模板组件及渠道适配器在交付或升级前，必须在 Storybook 与自动化视觉回归中跑通 §4.2 定义的 6 组标准化极端数据夹具（`FIXTURE-01`~`06`：280px 窄卡巨额双语、三档预填冲突、旧版退让、4G/WebGL 降级、多物理与适老化模式、68 列 `NO_COLOR` 管道与读屏），严禁仅用「张三 · ¥12.00」理想数据截图验收（落地 `COMP-008`）。
- **理由**：企业真实数据充满超长抬头、英文膨胀、金额冲突与弱网断流；把极端夹具固化为可复用测试资产，能以最低成本在合码前暴露 80% 以上的破版与降级缺陷 [5]。
- **适用**：全部共享组件库、卡片适配器、空间页面与 CLI 渲染层。

### `DEV-006` · 全链路 `trace_id` × `task_id` 关联与业务/运维视图隔离 — **MUST**
- **规则**：跨 IM、Web/小程序、Agent、下游服务与 CLI 的每一次请求与异步任务，必须沿 W3C `traceparent` 透传 `trace_id`/`span_id` 并与业务 `task_id`、`version` 及 `idempotency_key` 绑定入结构化 JSON 日志与 OTel Span。业务界面（IM 卡片、员工/业主页面、语音）**严禁直接展示** `trace_id`、`span_id`、内部错误码或堆栈（承接 `MENTAL-015`）；开发者与运维界面（`--debug`、`wb task trace`、告警面板）必须完整呈现并在错误末尾附带一步诊断命令。
- **理由**：统一关联键让运维能把员工报的一句「审批卡住了（尾号 0042）」在 30 秒内映射到精确的慢查询或飞书回调超时 Span，同时保护普通用户不被技术噪音吓退 [3][4]。
- **反例**：业主小程序报错弹窗直接打印 `502 Bad Gateway trace_id=4bf92f35...`，或者运维日志里只有随机 `request_id` 却查不到对应的 `EXP-261210-0042`。
- **适用**：全部微服务、渠道网关、Agent 运行时、前端埋点与 CLI。

### `DEV-007` · 脱敏诊断模式（`--debug` / `wb doctor` / `wb diagnose bundle`） — **MUST**
- **规则**：CLI 必须提供零破坏性的诊断能力：① `--debug` 仅向 `stderr` 输出带 `trace_id` 的结构化诊断日志（永不污染 `stdout`）；② `wb doctor` 执行本地环境、配置层、认证状态、网络连通与终端能力自检（支持 `--json`，失败项给一步修复命令）；③ `wb task trace <ID>` 与 `wb diagnose bundle <ID>` 展示/导出跨端时间轴与诊断包。所有诊断输出、日志与导出包在序列化前必须强制通过统一 Redactor 自动脱敏全部 `P3` 凭据（`[REDACTED]`）与关键 `P2` PII（承接 `PRIVACY-005`）。
- **理由**：可调试性不能以牺牲安全为代价；自带预脱敏的 `doctor` 与 `trace` 工具既大幅降低排障来回沟通成本，又杜绝工程师粘贴报错日志时顺手把生产 Token 发进群里 [6]。
- **反例**：`wb doctor` 打印当前 `WB_TOKEN` 原文，或 `--debug` 把 curl 里的 `Authorization: Bearer ...` 与员工完整银行卡号直接吐进终端和日志文件。
- **适用**：终端 CLI/TUI、服务端日志中间件与客户端错误上报 SDK。

### `DEV-008` · 六类自动化 CI 质量门禁阻断合并 — **MUST**
- **规则**：规范仓库与产品工程仓库的 CI 流水线必须集成 §6 定义的六类自动化门禁（`CI-01` Token DTCG/SSOT/隔离、`CI-02` WCAG AA 与 `axe-core`、`CI-03` 禁用词/Emoji/词表/WhatsApp 长度、`CI-04` 6 组夹具视觉回归与 `CLS ≤ 0.1`、`CI-05` CLI 退出码/`stdout`/Schema/脱敏、`CI-06` `SKILL.md` 结构与废弃引用校验），任一门禁失败默认阻断 PR 合并（落地 `REVIEW-004`）。
- **理由**：把可机械验证的 UX 底线前移到每次 Commit/PR 自动执行，才能让多团队与 AI Agent 高速迭代而不发生体验退化。
- **反例**：CI 只跑单元测试，上线前才靠设计师人工肉眼核对灰字对比度、逐条翻 `SKILL.md` 结构或手工测 CLI 退出码。
- **适用**：Skill-Ops 仓库与所有 Workbench 产品代码仓库的 CI/CD 流水线。

---

## 8. 参考资料

1. W3C Design Tokens Community Group — *Design Tokens Format Module*（`$schema`、`$type`、`$value`、`$extensions` 规范）：https://tr.designtokens.org/format/
2. Style Dictionary v4 — *DTCG Support & Multi-Platform Token Transformation*：https://styledictionary.com/info/dtcg/
3. OpenTelemetry — *Logs, Traces & Semantic Conventions Specification*：https://opentelemetry.io/docs/specs/otel/
4. W3C — *Trace Context Level 1 / Level 2*（`traceparent` / `tracestate` 跨服务透传标准）：https://www.w3.org/TR/trace-context/
5. Storybook & Chromatic — *Component-Driven Development, Visual Regression Testing & Accessibility Addon（axe-core）*：https://storybook.js.org/docs/writing-tests/visual-testing
6. Command Line Interface Guidelines（CLIG）— *Debugging, Logging & Robustness*：https://clig.dev/#errors
7. 本仓库既有上游规范 — `docs/ux-spec/09-channel-adapters.md`（`AbstractCardIR`）、`10-components.md`（Atomic 层级与 `COMP-008`）、`16-accessibility.md`（`A11Y-007`/`009`）、`17-content-i18n.md`（禁用词与 ICU）、`18-privacy-trust.md`（`PRIVACY-002`/`005`）、`22-cli-tui.md`（`CLI-001`~`010`）、`23-review-rubric.md`（`AUDIT-08`、`REVIEW-004`）。

---

## 9. 变更记录

| 日期 | 轮次 | 人格 | 变更内容 |
| --- | --- | --- | --- |
| 2026-12-10 | R22 | 设计系统工程师 | 初版：完成全部 6 份 `tokens/*.json` 的 W3C DTCG 规范化审计与修订（`wiring-color.json` `$sourceOfTruth` → `$extensions.com.workbench.ssot`；`motion.json` 清理 `<300ms` 残留注释；`typography.json` 与 `spacing.json` 补齐 `mode.elderly` 令牌），建立五端编译管线与布线域构建隔离、`AbstractCardIR` 代码契约与规则 ID 溯源约定、开发交付清单与 6 组极端数据夹具（`FIXTURE-01`~`06`）、全链路 `trace_id` × `task_id` 关联与脱敏诊断模式（`--debug`/`wb doctor`/`wb task trace`/`wb diagnose bundle`）及六类自动化 CI 门禁（`CI-01`~`06`），正式关闭 R18 `AUDIT-08` 并新增 `DEV-001`~`008`。 |
