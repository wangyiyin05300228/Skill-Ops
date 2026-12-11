# 17 · 内容设计、状态文案与中英本地化（Content Design & i18n）

> 主导人格：**内容设计师（Content Designer · UX Writing & i18n）** · 轮次：R20 · 状态：Draft

> *"界面里超过一半的面积都是文字。如果一句报错让员工猜了十秒钟，或一个生造的内部术语让业主不敢点下确认，再精致的配色与动效也救不回来。好文案不是上线前润色的漂亮话，而是设计本身——用人话说清事实、用示例代替教程、用克制的语气托住焦急的人，并在中文与英文、飞书与 WhatsApp、报销与装修之间保持同一份笃定。"*

---

## 1. 这一章回答什么

承接 `00-vision.md`（`VISION-003`、`PRIN-005`、`PRIN-006`）、`04-information-architecture.md`（状态字典 v1、动作词表 `IA-006`）、`07-typography-iconography.md`（W3C CLREQ、`tabular-nums`）、`09-channel-adapters.md`（WhatsApp 20 字符按钮与 Utility 模板）、`12-conversational-voice.md`（自然口语）与 `22-cli-tui.md`（`CLI-004`/`008`），本章正式关闭 R18 启发式审计移交的三项缺口（**`AUDIT-05`** 按需帮助与示例、**`AUDIT-06`** 双语本地化与三态文案模板、**`AUDIT-10`** 正文与按钮词表边界），并吸收 [`inputs/2026-12-10-ux-review-framework.md`](inputs/2026-12-10-ux-review-framework.md) 中「不发明术语、有帮助与示例、报错 = 原因 + 修复建议」的要求：

1. **品牌声音与情境语气**：全端统一的声音特质，以及随四时刻与受众变化的语气刻度。
2. **统一术语、禁用词典与动作词边界**：不发明内部术语，建立可进 CI 扫描的禁用词表，定稿动作词表英文并划清「正文 vs 按钮」界限。
3. **错误、空状态与加载状态模板**：开箱即用的中英双语三态标准句式（报错 = 发生了什么 + 为什么 + 一步修复）。
4. **无引导轮播的按需帮助与示例**：覆盖冷启动、IM 对话 `?` 直答、Web/小程序一致帮助（WCAG 2.2 SC 3.2.6）与字段轻解释。
5. **中英双语、ICU MessageFormat 与 WhatsApp 合规文案**：按观看者 Locale 渲染、杜绝字符串拼接、英文膨胀适配、WhatsApp 20 字符与 Utility 模板红线。
6. **货币、日期、时区与空间单位本地化**：CLDR / ISO 4217 / RFC 3339 规范与 CAD 工程单位防误换算红线。

---

## 2. 品牌声音与情境语气（Voice & Tone）

参照 Shopify Polaris [3]、Material Design Writing [2]、Apple HIG [1] 与 NN/g 语气四维度 [4]：**声音（Voice）是产品的性格，跨渠道与终端恒定不变；语气（Tone）是面对不同情境与受众时的说话分寸。**

### 2.1 恒定声音（Four Voice Pillars）

| 声音特质 | 含义 | 正例 | 反例 |
| --- | --- | --- | --- |
| **冷静可靠（Calm）** | 像一位靠谱的资深同事：笃定、克制，不制造焦虑，也不讨好卖萌 | 「已批准，预计 12 月 15 日到账。」 | 「太棒啦🎉审批火速通过！小助手为你点赞！」 |
| **讲人话（Plain）** | 用用户日常业务语言，绝不暴露工程架构、AI 模型或流程节点名 | 「发票照片有点反光，金额没看清。」 | 「OCR 引擎置信度 0.61，字段解析异常。」 |
| **直奔重点（Concise）** | 结论和数字先行，删掉客套话与废话，每一句都服务于下一步行动 | 「待你审批 · 张三打车报销 ¥45.00」 | 「您好！系统温馨提示您有一条新的待办流程需要您尽快处理。」 |
| **尊重边界（Respectful）** | 坦诚边界、绝不责怪用户、绝不用紧迫感话术催促或诱导点击 | 「已提交，正在等王经理审批（通常 4 小时内）。」 | 「您输入的格式非法！请立即重新填写！」 |

### 2.2 情境语气矩阵（Tone by Moment & Audience）

| 情境 / 受众 | 语气基调 | 写作要点 | 中文示例 | English 示例（Sentence case） |
| --- | --- | --- | --- | --- |
| **发起 / 进行**（Ask / Working） | 利落、有预期 | 交代「已收到 + 谁在办 + 大概多久」 | 已收到 · 正在核验发票，约 10 秒。 | Received · Verifying receipt, about 10 s. |
| **决定**（Decide） | 清晰、中立 | 按 `事实 → 影响 → 行动` 排布；不替人催促 | 批准张三的打车报销 ¥45.00 · 超市内交通标准 ¥5.00 | Approve Zhang San's taxi expense CN¥45.00 · CN¥5.00 over city limit |
| **完成**（Done） | 平实、笃定 | 直接给最终结果（钱到账 / 竣工一致数） | 已到账 ¥45.00 · 尾号 8821 银行卡 | Paid CN¥45.00 · Card ending 8821 |
| **错误 / 异常**（Error） | 冷静、共情、可修 | 绝不责怪用户；说清「什么错 + 为什么 + 怎么修」 | 这张发票已经报过（EXP-261210-0018），无需重复提交。 | This receipt was already claimed (EXP-261210-0018). No need to submit again. |
| **外部业主 / 客户** | 温和、生活化 | 零内部缩写、零工程参数；称「方案 v3」而非 `DSN-...` | 客厅和厨房的新方案（v3）已出图，点开即可查看效果并确认。 | Your updated living room & kitchen plan (v3) is ready to review and confirm. |
| **开发者 CLI / TUI** | 极简、技术准确 | 人话原因 + 修复命令在前，`error_code`/`trace_id` 在后 | `× 无法重试：任务已批准。查看详情：wb task view EXP-261210-0042` | `× Cannot retry: task already approved. Run: wb task view EXP-261210-0042` |

> **英文大小写规范（Sentence case）**：参考 Apple HIG 与 Material Design [1][2]，所有英文标题、卡片文案、字段标签与按钮统一采用 **Sentence case**（仅首词与专有名词大写，如 `Confirm plan`、`View details`、`Awaiting your approval`），禁止 Title Case（`Confirm Plan`）与全大写呐喊（`CONFIRM PLAN`）。

---

## 3. 统一术语表、禁用内部术语词典与动作词边界

### 3.1 统一业务术语对照表（不发明术语）

全产品（IM 卡片、Web/小程序、语音、CLI 文档）必须共享以下标准称谓，严禁在不同页面为同一概念发明新词：

| 概念 | 中文标准词 | English 标准词 | 使用边界与说明 |
| --- | --- | --- | --- |
| 单笔待办对象 | 任务（场景内直呼「报销」或「方案」） | Task（场景内 `expense` / `plan`） | 外部业主永远称「方案」，不称「工单/流程实例」 |
| 修订版本 | `v2` / 方案 `v3` | `v2` / Plan `v3` | 小写 `v` + 数字，不写 `Ver.3` / `V3.0` |
| 报销凭证 | 发票 / 行程单 | Receipt / Invoice / Itinerary | 面向员工优先用口语化的「发票」；英文差旅小票优先 `receipt`，增值税正式票据用 `invoice` |
| 低置信字段 | 存疑 · 请核对 | Needs review | 永不写「置信度 68%」或「AI 猜测」 |
| 推断预填字段 | 按历史习惯预填 / 已预填 | Prefilled from history | 钱与收款人严禁落入此档（`MENTAL-002`） |
| 后台更换审批人 | 已改派（附原→新与原因） | Reassigned | 金额不变时原卡加 1 行说明，不退回重审 |
| 安装前对照 | 对比变化 | Compare changes | 业主端不称「Before/After 渲染帧」 |
| 墙内管线透视 | 查看墙内暗线（次级按需） | View hidden wiring | 业主端禁称「X-Ray 透视 / 工程骨架」 |
| 电气导线（专业端） | 相线（L1/L2/L3）· 零线（N）· 地线（PE） | Phase (L1/L2/L3) · Neutral (N) · Protective Earth (PE) | 严格对应 GB 50303 / IEC 60445 [8]，仅限设计师/施工方 |

### 3.2 禁用内部术语词典（可进 CI 静态扫描 · 落实 `PRIN-006` / `REVIEW-004`）

以下词条在**全部业务面**（IM 卡片、自有页面、小程序、语音、外部通知）中**严禁出现**，CI 静态检查命中即阻断：

| 类别 | 禁用词（业务面黑名单） | 必须改写的人话替代 |
| --- | --- | --- |
| **AI / 模型内部词** | `Prompt`、`Token`、`LLM`、`GPT`、`模型`、`Agent 思考链`、`置信度 0.xx / xx%`、`幻觉`、`RAG` | 「已预填」「没看清，请核对」「按你上次习惯」 |
| **工程 / 协议词** | `Error 500/502/504`、`Null`、`undefined`、`Timeout`、`JSON`、`Schema`、`Payload`、`Webhook`、`Callback`、`UUID`、`DB ID` | 见 §4.1 报错三段式（如「服务暂时繁忙，请稍后重试」） |
| **后台流程黑话** | `工作流实例`、`审批节点`、`流转中`、`单据池`、`状态机`、`幂等拦截`、`灰度` | 「待王经理审批」「已提交」「无需重复操作」 |
| **渠道机器腔** | `模板卡片`、`response_code`、`Flow`、`机器人消息`、`订阅配额` | 直接说动作与结果，或称「助理对话」 |
| **业主面禁露工程词** | `CAD 图层`、`DWG/DXF`、`X-Ray 骨架`、`工程均光`、`5500K / 3000K`、`回路号 WL1`、`标高 1300mm`、`荷载` | 「方案图」「白天 / 晚上」「离地约 1.3 米」「沙发旁插座」 |
| **情绪失当词** | `非法输入`、`操作失败！`、`严禁`、`亲～`、`小主`、`火爆`、`温馨提示您` | 「请填写大于 0 的金额」「暂无法提交」 |

### 3.3 动作词表英文定稿与「正文 vs 按钮」界限（关闭 `AUDIT-10`）

1. **全表英文定稿（全部 `≤ 20` 字符，100% 通过 WhatsApp Reply Button 上限校验）**：

| 动作 `key` | 中文按钮（`≤ 6` 字） | English 按钮（`≤ 20` chars） | 字符数 | 备注 |
| --- | --- | --- | --- | --- |
| `submit` | 提交 | `Submit` | 6 | 发起人提交报销 |
| `approve` | 批准 | `Approve` | 7 | 经理审批通过 |
| `return` | 退回 | `Return` | 6 | 经理退回修改（须选原因） |
| `withdraw` | 撤回 | `Withdraw` | 8 | 决定前发起人撤回 |
| `confirm` | 确认方案 | `Confirm plan` | 12 | 业主确认当前版本方案 |
| `feedback` | 提意见 | `Give feedback` | 13 | 业主提出修改意见 |
| `edit` | 修改 | `Edit` | 4 | 进入编辑/补充字段 |
| `view` | 查看详情 | `View details` | 12 | 打开任务详情页 |
| `list` | 查看全部 | `View all` | 8 | 打开我的任务列表 |
| `open` | 打开页面 / 看 3D | `Open` / `View 3D` | 4 / 7 | 仅空间 3D 入口用 `View 3D` |
| `preview` | 预览 | `Preview` | 7 | 发送前预览 / CLI `--dry-run` |
| `retry` | 重试 | `Retry` | 5 | 幂等重试失败步骤 |
| `remind` | 催办 | `Remind` | 6 | 冷却后提醒当前行动人 |
| `cancel` / `stop` | 取消 / 停止 | `Cancel` / `Stop` | 6 / 4 | 长任务回滚 vs 保留已完成部分 |
| `undo` | 撤销 | `Undo` | 4 | 低风险操作 `≥ 10s` 撤销条 |
| `compare` | 对比变化 | `Compare changes` | 15 | 仅存在毛坯/旧版帧时显示 |

2. **正文叙述 vs UI 按钮铁律（正式关闭 R18 `AUDIT-10`）**：
   - 在文档正文、通知句子或语音回复中，允许使用自然动宾短语交代语境（如「提交报销时若断网，草稿不会丢失」）；
   - **一切 UI 按钮、IM 快捷回复按钮、卡片操作项与 CLI 子命令**必须严格且唯一地从上表与 `IA-006` 取值，**严禁**照抄正文拼成 `[提交报销]`、`[同意通过]`、`[确认并提交方案]`。

---

## 4. 错误、空状态与加载状态标准文案模板（关闭 `AUDIT-06`）

### 4.1 报错三段式模板（What + Why + Fix）

所有报错（卡片内 `M09 ErrorCallout`、字段旁校验提示 `INPUT-009`、语音修复 `VOICE-006`、CLI `stderr` `CLI-008`）必须严格包含三要素，且 **0% 丢失用户输入与已传文件**（`MENTAL-008`、`EVENT-010`）：

```text
[发生了什么（客观陈述）] + [为什么（人话原因，零指责）] + [怎么修（1 步可执行动作）]
```

- **开发者面（CLI / `--debug`）附加段**：在人话三段式下方另起一行附 `error_code`、`trace_id` 与可直接复制的修复命令（`MENTAL-015`、`CLI-008`）；严禁回流到业务卡片。

| 场景 | 中文标准文案（可直接复用） | English 标准文案 | 配套动作 |
| --- | --- | --- | --- |
| **发票模糊 / 反光（局部）** | 金额处有点反光，没看清。原图已保留，请手动确认金额或重拍一张。 | The amount is obscured by glare. Your photo is saved—enter the amount or retake it. | `[修改]` / `[重拍]` |
| **发票号重复（强拦截）** | 这张发票已在 12 月 8 日报过（`EXP-261208-0018`），无需重复提交。 | This invoice was already claimed on Dec 8 (`EXP-261208-0018`). | `[查看原单]` |
| **字段格式校验（表单旁）** | 请输入大于 0 的金额，例如 `45.00`。 | Enter an amount greater than 0, such as `45.00`. | 原地修改，改对即消错 |
| **超出报销政策（可继续）** | 金额超出市内交通标准 ¥5.00，提交后将自动附上超标说明请王经理核准。 | CN¥5.00 over the city transit limit. A note will be included for Manager Wang's review. | `[修改]` / `[提交]`（需确认） |
| **无权限查看** | 你暂时没有查看这条任务的权限。如需核对，请联系发起人张三或财务管理员。 | You don't have access to this task. Ask Zhang San or Finance Admin if you need access. | `[回到对话]` |
| **幕后服务故障 / 超时** | 发票验真服务暂时不可用，已保存你的发票与填写内容，恢复后会自动继续。 | Tax verification is temporarily unavailable. Your receipt is saved and will resume automatically. | `[重试]` |
| **CAD 单位缺失 / 错位** | 这张图纸未标明绘图单位，按毫米换算房门宽异常。请确认图纸单位后再自动布点。 | This drawing has no unit metadata and door widths look off. Confirm the drawing unit to continue. | `[选毫米 mm]` / `[选厘米 cm]` |
| **4G / 3D 降级** | 当前网络加载 3D 较慢，已为你切换为高清效果图，同样可以对比和确认方案。 | 3D is loading slowly on this network. Switched to HD stills—you can still compare and confirm. | `[对比变化]` / `[确认方案]` |

### 4.2 空状态标准模板（拒绝孤立「暂无数据」）

空状态绝不只是空白页，它是**解释当前状态并给出下一步**的最佳位置 [3]。所有空状态必须包含三要素：**说明当前为空 + 简短原因或能力 + 1 条真实可执行示例或单一动作**（无需动作的「已清空待办」除外）：

| 空状态场景 | 中文标准文案 | English 标准文案 | 动作 / 示例 |
| --- | --- | --- | --- |
| **首次冷启动（员工报销列表）** | 还没有报销记录。在聊天里直接拍一张发票或发电子票 PDF，助理会自动帮你填好。 | No expenses yet. Send a receipt photo or e-invoice PDF in chat and your assistant will prefill it. | 示例卡片：`试试发一张打车发票，或说「报销昨天打车 45 元」` |
| **待办全部清空（待我处理 = 0）** | 待你处理的事项都办完了。有新审批或待确认任务时，会在这里和聊天里提醒你。 | You're all caught up. New approvals or items needing your decision will appear here and in chat. | 无主按钮（可选次级 `[查看已办完]`） |
| **搜索 / 筛选无命中** | 没有找到与「上海 500」相关的任务（已搜索你有权限的全部报销与方案）。 | No tasks matching "Shanghai 500" (searched expenses and plans you can access). | `[清空筛选]` 或提示「试试输入单号尾号，如 `0042`」 |
| **业主端暂无方案** | 设计师正在根据你的户型图绘制方案，出图后会在这里和微信通知你。 | Your designer is preparing your plan from the floor plan. You'll be notified once it's ready. | `[回到对话]` |

### 4.3 加载与等待态分档文案（对齐 `EVENT-003`/`004`、`MOTION-003`）

禁止在任何界面使用孤立、无上下文的「加载中… / Loading…」或「正在努力处理中…」。文案随等待时间四档递增：

| 等待时长 | 界面形态 | 文案规范（中文 / English） | 反例 |
| --- | --- | --- | --- |
| **`< 200ms`** | 零加载态、零文案 | —（直接呈现结果，不闪烁） | 闪一下「加载中…」 |
| **`200ms–1s`** | 按钮锁态 / 轻骨架 | 按钮使用对应动作的进行态：`提交中…` / `Submitting…`、`批准中…` / `Approving…` | 按钮文字不变，用户连点 3 次 |
| **`1–10s`** | 原地进度 / 等比骨架 | 必须点名正在做什么 + 对象：`正在识别发票…` / `Reading receipt…`、`正在生成客厅预览…` / `Rendering living room…` | 「正在努力加载，请稍候…」 |
| **`> 10s`** | **停止转圈，切换异步释放** | 必含三要素：**任务编号 + 预计时长 + 无需停留**：<br>「已交后台渲染（`DSN-261210-0007 · v3`），约 40 秒，完成后会发消息通知你，现在可以离开。」<br>`Rendering in background (DSN-261210-0007 · v3). About 40 s—you can close this; we'll notify you when ready.` | 模态框一直转圈写「请勿关闭页面」 |

---

## 5. 无引导轮播的按需帮助与渐进上手（关闭 `AUDIT-05`）

承接 `00-vision.md` 说「不」第 6 条（**不做新手引导轮播**）、人类评审框架 §1.1/§1.4 与 **WCAG 2.2 SC 3.2.6（Consistent Help）**[6]，新手不需要靠弹窗教程猜怎么用，熟手也绝不被新手引导挡路：

### 5.1 四层零打扰帮助体系

| 层级 | 触发位置 | 内容规格 | 熟手免打扰机制 |
| --- | --- | --- | --- |
| **L1 · 首次触达冷启动** | 首次打开与助理对话 / 外部业主首条欢迎消息 | **1 句身份定位 + 1–3 条真实可点示例**（绝非静态菜单，承接 `MENTAL-010`、`AGENT-001`）：<br>「我是你的报销与方案助理。直接发发票照片、电子票，或这样试一句：」<br>• `拍一张打车发票报销`<br>• `查一下我最近的报销进度` | 仅首次会话出现 1 次；一旦用户发起过任意任务即永不再弹 |
| **L2 · IM 即时帮助（`?` / 怎么用）** | 用户在任意 IM 聊天输入 `?`、`help`、「怎么用」「怎么报销」 | **严格 3 行直答**：第 1 行 1 句话说明；第 2 行 2–3 条带真实格式的示例（可直接点击/复制）；第 3 行 1 个兜底出口（`[查看全部]` 或转人工/设计师）。禁止吐出超过 1 屏的说明书 | 按需触发，零主动推送 |
| **L3 · Web / 小程序一致帮助与字段轻解释** | 页面顶部/底栏固定相对位置（WCAG 2.2 SC 3.2.6）；复杂字段旁 `?` 图标 | ① 全站所有自有页面的「帮助 / 联系支持」入口固定在同一相对位置；② 复杂或低频字段（如「成本中心」「查看墙内暗线」「图纸单位」）优先用 **1 行简短内联副标题**解释；仅当超过 1 行时使用可点击/键盘触发的轻量 Popover（`≤ 3` 行 + 1 个示例），**严禁使用仅悬停（`hover`-only）提示**（防触控屏与键盘用户无法查看） | 默认收起，不遮挡主操作 |
| **L4 · 终端 CLI 自包含帮助** | `wb -h` / `--help` / `wb help` / `man wb` | 严格遵循 `CLI-004`：**用途 → 用法 → 2–4 条带真实任务编号的示例 → 常用选项 → 全局选项与退出码**；拼错命令自动给 `Did you mean` 建议 | 永不打断正常命令执行 |

---

## 6. 中英双语架构、ICU MessageFormat 与 WhatsApp 模板合规（关闭 `AUDIT-06`）

### 6.1 语言解析、BCP 47 与观看者本地化

1. **BCP 47 Locale 约定**：首批支持 `zh-CN`（简体中文，国内默认）与 `en-US` / `en-GB`（国际英文，Lark 海外与 WhatsApp 国际客户默认），预留 `zh-TW`、`ja-JP` 扩展位。
2. **按观看者 Locale 渲染同一任务**：后端与 `Abstract Card IR`（`CHANNEL-001`）仅传输结构化语义 key、参数与原始数字，**按每位观看者的语言偏好独立渲染**——例如上海设计师在飞书看中文（`待业主确认 · 方案 v3`），海外业主在 WhatsApp 看英文（`Plan v3 · Awaiting your confirmation`），两端共享同一个 `task_id`、版本号与 16 状态字典（`IA-005`）。
3. **显式切换随时可用**：用户可在设置页切换，或在 IM 对话直接说「Switch to English / 切回中文」，立即生效并记住偏好。

### 6.2 ICU MessageFormat 工程纪律与英文膨胀预留

- **严禁代码拼接句子**：中英文语序、量词与复数规则完全不同（如中文「待你审批的 3 笔报销」vs 英文 `3 expenses awaiting your approval` / `1 expense awaiting your approval`）。所有含变量、复数或视角分支的文案必须使用 **Unicode ICU MessageFormat** [5] 管理：

```icu
// 示例 1：英文复数与中文统一模板
// zh-CN: 待你处理（{count} 项）
// en-US: {count, plural, one {1 item awaiting your action} other {# items awaiting your action}}

// 示例 2：行动人 vs 其他人视角（对应 IA-005 状态字典）
// zh-CN: {viewer, select, actor {待你审批} other {待{actorName}审批}}
// en-US: {viewer, select, actor {Awaiting your approval} other {Awaiting {actorName}'s approval}}
```

- **英文膨胀率与 280px 压测**：英文翻译通常比简体中文长 **1.5×–2.2×**（如 `提交` 2 字 → `Submit` 6 字符；`已由 v4 替代` 7 字 → `Superseded by v4` 16 字符）。所有卡片、按钮、面包屑与状态徽章在上线前必须通过 **`en-US` 假本地化（Pseudolocalization，+40% 长度）与 `280px` 窄卡片实测**，确保零按钮换行溢出、零重要数字被截断。

### 6.3 WhatsApp 20 字符按钮与 Utility 模板合规红线

承接 `CHANNEL-004` 与 Meta WhatsApp Business Platform 官方规范 [7]：

1. **Reply Button `≤ 20` 字符硬上限**：所有英文按钮必须严格取自 §3.3 词表（最长 `Compare changes` = 15 字符，`Give feedback` = 13 字符，留足安全余量）；禁止在按钮内动态拼接金额或任务编号（如 `Approve ¥45.00` 易超限且破坏词表一致性）。
2. **Utility Template 合规文案准则**（用于 24 小时客服窗口外的主动触达，如隔天审批提醒、渲染完成、到账回执）：
   - **纯事务、零营销**：只陈述具体任务的客观状态与下一步，严禁夹带促销、调研、功能推荐或多余寒暄（否则 Meta 会将模板重分类为 Marketing 类别导致拒审或高额计费）[7]；
   - **变量位置约束**：参数占位符（`{{1}}`、`{{2}}`）不得置于模板正文最开头或最结尾，不得两个变量直接相连（须有自然语词连接）；
   - **中英成对预审**：每条业务通知模板须以同一 `template_key` 成对维护 `zh_CN` 与 `en_US` 两个审核版本：

```text
[Utility Template · expense_awaiting_approval · zh_CN]
报销待你审批：{{1}}提交了{{2}}报销（{{3}}），单号 {{4}}。请点击下方按钮处理。
按钮：[批准] [退回] [查看详情]

[Utility Template · expense_awaiting_approval · en_US]
Approval needed: {{1}} submitted a {{2}} expense for {{3}} ({{4}}). Please review below.
Buttons: [Approve] [Return] [View details]
```

---

## 7. 数字、货币、日期、时区与空间单位本地化（CLDR / ISO）

### 7.1 货币与金额（ISO 4217 + CLDR）

| 规则维度 | 规范要求 | 正例 | 反例 |
| --- | --- | --- | --- |
| **存储与 `--json`** | 十进制字符串 + ISO 4217 三字母码（`CLI-005`） | `{"amount":"45.00","currency":"CNY"}` | `45`（浮点数）或 `"¥45"`（无币种码） |
| **国内单币种展示** | 简短符号 + 两位小数 + `tabular-nums nowrap`（`TYPO-002`） | `¥45.00`、`¥12,800.00` | `RMB 45`、`¥ 45.0` |
| **跨币种 / 英文国际展示** | **强制防歧义货币前缀**（区分 `¥` 中/日元、`$` 美/新/港元） | `CN¥45.00`、`US$128.50`、`S$60.00`、`€80.00`（或 `USD 128.50`） | `$128.50`（跨国差旅分不清美元还是新币） |
| **语音播报** | 按目标语言口语化念出，不念小数点零零（`VOICE-007`） | 中文「四十五元」/ 英文 `"forty-five dollars"` | 「人民币符号四五点零零」 |

### 7.2 日期、时间与跨时区（RFC 3339 + CLDR）

- **存储与 API / CLI `--json`**：一律使用 **RFC 3339 / ISO 8601** 含时区偏移时间戳（如 `2026-12-10T14:20:00+08:00`）。
- **严禁纯数字歧义日期**：**禁止**使用 `04/05/2026` 或 `12/10/26`（美式月/日与英式日/月必然产生误读）。展示层统一采用带文字月份的清晰格式：
  - 中文：同年 `12 月 10 日 14:20` · 跨年 `2026 年 12 月 10 日 14:20`；
  - 英文：同年 `Dec 10, 14:20` · 跨年 `Dec 10, 2026, 14:20`（24 小时制优先；若用户 Locale 为 `en-US` 且系统为 12 小时制，按 `Intl.DateTimeFormat` 自动渲染 `Dec 10, 2:20 PM`）。
- **时区透明**：按观看者本地时区转换；当涉及**跨时区协同或明确截止时间**（如上海员工发给伦敦经理审批、海外业主预约施工交底）时，必须在时间后附明确短时区标识（如 `Dec 10, 18:00 GMT` / `12 月 10 日 18:00 (UTC+8)`）。
- **相对时间 vs 绝对时间**：列表与近期动态（`< 24 小时`）可使用相对时间（「10 分钟前」/ `10m ago`），悬停/详情可查绝对时间；**决定记录、审计日志、到账回执与 CLI `--logs`** 永远展示绝对时间。

### 7.3 空间度量单位与电气标准本地化（防 25.4× 施工事故）

- **界面语言与工程单位彻底解耦**：切换界面语言（中文 ⇄ English）**绝不自动换算** CAD 图纸或施工交底的工程度量单位与电气标准。
- **按项目锁定**：中国大陆项目默认公制（设计师/施工方 `mm`，业主生活化 `米 / 厘米`）+ **GB 50303**；海外项目在建项时明确锁定公制（`mm`/`m`）或英制（`in`/`ft`）+ **IEC 60445**（[8]，`L1` 棕 / `L2` 黑 / `L3` 灰 / `N` 蓝 / `PE` 黄绿条纹），全生命周期不可混用（承接 `COLOR-007`、`CAD-001`）。

---

## 8. 规范规则（`CONTENT-001` ~ `CONTENT-008`）

### `CONTENT-001` · 统一声音特质与情境语气刻度 — **MUST**
- **规则**：Workbench 全渠道与全终端文案必须遵循「冷静可靠、讲人话、直奔重点、尊重边界」四项声音特质，并按四时刻与受众微调语气（发起/进行利落有预期、决定中立克制、完成平实报结果、错误零指责、外部业主生活化、CLI 极简准确）；所有英文界面标题、字段标签与按钮统一使用 **Sentence case**，严禁讨好卖萌腔、官僚斥责腔或全大写呐喊。
- **理由**：一致的声音建立跨端信任（`PRIN-005`），合适的语气在审批、报错和家装决策等高敏时刻降低焦虑，Sentence case 提升英文扫读速度 [1][2][3][4]。
- **反例**：审批卡写「亲～您有急单待办快点处理哦🔥」，或表单校验弹「非法输入！严禁提交！」，或英文按钮写 `CONFIRM PLAN NOW`。
- **适用**：全渠道（飞书 / 企微 / WhatsApp / 微信小程序 / 自有 Web / 语音 / CLI·TUI）；全终端。

### `CONTENT-002` · 统一业务术语、禁内部黑话与按钮词表铁律（关闭 `AUDIT-10`） — **MUST**
- **规则**：全产品必须使用 §3.1 统一业务术语，严禁发明新词或在同一概念上混用多词；业务面严格禁止 §3.2 所列 AI/工程/流程/渠道/业主端工程黑话（纳入 CI 静态扫描，`REVIEW-004`）；正文叙述可使用自然动宾短语，但**一切 UI 按钮、IM 快捷回复与 CLI 动词必须严格取自 `IA-006` 与 §3.3 唯一词表**（中文 `≤ 6` 字，英文 `≤ 20` 字符）。
- **理由**：术语一致是可学习性与可记忆性的基石（Nielsen H2/H4）；把正文叙述与按钮词表边界写死，防止开发照抄正文导致多端按钮分裂。
- **反例**：卡片上露出「OCR 置信度 0.72 / Workflow 节点 3」，业主端出现「X-Ray 骨架 / 5500K」，或按钮做成 `[提交报销申请]` / `[同意通过]`。
- **适用**：全渠道与全终端业务面（开发者面仅按 `MENTAL-015` 保留诊断字段）。

### `CONTENT-003` · 报错三段式文案（What + Why + Fix） — **MUST**
- **规则**：所有错误提示必须包含「发生了什么 + 为什么（人话原因、不责怪用户）+ 一步可执行修复建议」，并 100% 保留用户已填内容与已传文件（`MENTAL-008`、`EVENT-010`）；业务面严禁暴露内部错误码或堆栈；开发者面（CLI / `--debug`）须在人话三段式下方另附 `error_code`、`trace_id` 与可直接复制的修复命令（`CLI-008`）。
- **理由**：只抛错误码或笼统的「操作失败」会把用户困在死胡同里（Nielsen H9）；明确原因与下一步动作可直接把错误转化为恢复路径。
- **反例**：报错只写「请求失败（502）」「系统异常，请稍后再试」或「您上传的文件格式错误」。
- **适用**：全渠道、全终端、语音与终端 CLI/TUI。

### `CONTENT-004` · 空状态三要素与分档加载文案 — **MUST**
- **规则**：所有空状态必须包含「当前为空说明 + 原因/能力 + 1 条真实可执行示例或单一主动作」（待办清空除外），禁止孤立的「暂无数据 / No data」；加载文案严格按时长分档：`< 200ms` 零文案、`200ms–1s` 按钮动名词锁态（`提交中…`）、`1–10s` 点名具体对象与动作（`正在识别发票…`）、`> 10s` 停转并输出「任务编号 + 预计时长 + 无需停留」异步释放文案，禁止空洞的「加载中… / 请勿关闭页面」。
- **理由**：空状态是最自然的零打扰学习时机，具体加载文案与异步释放消除等待不确定性，严格对齐 `EVENT-003`/`004` 与 `MOTION-003`。
- **反例**：首次进入报销列表只显示灰色「暂无数据」；40 秒云渲染只显示转圈与「加载中，请稍候…」。
- **适用**：全渠道卡片、自有 Web/小程序、语音与终端。

### `CONTENT-005` · 无引导轮播的按需帮助与渐进上手（关闭 `AUDIT-05`） — **MUST**
- **规则**：严禁使用强制新手引导轮播或阻断式功能遮罩（`00-` 说「不」第 6 条）；必须提供四层按需帮助：① 首次冷启动 1 句身份 + `1–3` 条真实可点示例（发起 1 次任务后永不再弹，不挡熟手）；② IM 输入 `?`/「怎么用」返回严格 3 行直答（说明 + 2–3 条示例 + 1 个出口）；③ Web/小程序在固定一致位置提供帮助入口（WCAG 2.2 SC 3.2.6 [6]），复杂字段用内联 1 行说明或点击/键盘触发的 `≤ 3` 行轻气泡（禁 `hover`-only）；④ CLI 遵循 `CLI-004` 示例优先 `--help`。
- **理由**：实证表明用户会本能跳过强制引导轮播；把真实示例放在冷启动、空状态和按需触发点，才能兼顾新手零门槛与专家高效率（Nielsen H7/H10）。
- **反例**：首次打开报销小程序必须连滑 4 页功能介绍才能操作；或聊天里问「怎么报销」返回 800 字文档链接；或字段说明只能靠鼠标悬停查看。
- **适用**：全渠道 IM、自有 Web/小程序与终端 CLI。

### `CONTENT-006` · 中英双语 ICU MessageFormat 与膨胀布局适配 — **MUST**
- **规则**：所有面向用户的文本必须通过语义 key 按观看者 BCP 47 Locale（首批 `zh-CN` / `en-US`·`en-GB`）独立渲染，同一任务跨端共享 `task_id` 与状态字典 v1；含变量、复数或视角分支的文案必须采用 Unicode ICU MessageFormat [5]，严禁代码拼接字符串碎片；UI 与卡片必须通过 `en-US`（预留 `1.5×–2.2×` 长度膨胀）及 `280px` 窄屏压测，确保零截断、零按钮溢出。
- **理由**：字符串拼接在跨语序和复数语言中必然产生语法错乱；未预留英文膨胀空间的中文设计在 Lark 海外与 WhatsApp 英文场景下极易爆版。
- **反例**：代码里写 `"待" + actor + "审批"` 翻译成英文变成 `"Awaiting " + actor + " approval"`（缺所有格或复数错位）；或英文按钮在 280px 卡片里折成三行。
- **适用**：全渠道卡片、自有 Web/小程序、语音与 CLI 帮助文本。

### `CONTENT-007` · WhatsApp 20 字符按钮与 Utility 模板合规文案 — **MUST**
- **规则**：WhatsApp Reply Buttons 必须严格取自 §3.3 唯一英文/中文词表，确保 `≤ 20` 字符且按钮间唯一、不动态拼接金额或单号；24 小时窗口外主动推送的 Utility 模板必须保持纯事务、客观、绑定具体任务的语气，严禁混入营销/推广/寒暄内容，变量占位符不得居于模板首尾或连续相邻，且以同一 `template_key` 成对维护 `zh_CN` 与 `en_US` 预审版本。
- **理由**：违反 Meta Utility 模板规范会导致模板被降级为 Marketing 类别拒审或高额计费，超 20 字符按钮会直接触发 API 报错（`CHANNEL-004`）[7]。
- **反例**：WhatsApp Utility 模板开头直接写 `{{1}} 您好！顺便试试我们新上线的差旅功能…`，或按钮写成 `Approve CN¥12,800.00`（超 20 字符）。
- **适用**：WhatsApp Business API（手机 / Desktop / Web）。

### `CONTENT-008` · 货币、日期、时区与空间单位 CLDR 本地化 — **MUST**
- **规则**：货币在数据层存十进制字符串 + ISO 4217 码，跨币种或国际界面必须展示防歧义前缀（如 `CN¥`、`US$`、`S$` 或 ISO 码）并强制 `tabular-nums nowrap`；日期存储用 RFC 3339，展示严禁 `MM/DD/YYYY` 等纯数字歧义格式，跨时区协同与截止时间必须附明确时区标识，审计与决定记录永远展示绝对时间；空间 CAD 工程单位（`mm` vs `in`/`ft`）与电气标准（GB 50303 vs IEC 60445）按项目锁定，严禁随界面语言切换自动换算。
- **理由**：歧义货币与数字日期在跨国报销与审批中极易引发财务误判；界面语言触发工程单位换算会直接酿成 `25.4×` 施工事故（`CAD-001`、`COLOR-007`）。
- **反例**：美国经理在 Lark 看到 `$100.00` 以为是美元实为新加坡元，看到 `04/05/2026` 以为是 4 月 5 日实为 5 月 4 日；或设计师把界面切为英文后 CAD 标高被悄悄转成英寸。
- **适用**：全渠道、全终端、报销与空间设计全场景、CLI `--json` 与人类输出。

---

## 9. 参考资料

1. Apple Human Interface Guidelines — Writing（Tone, Concision, Sentence case & Error messages）：https://developer.apple.com/design/human-interface-guidelines/writing
2. Material Design 3 — Writing / UX Writing Guidelines（Clear, Concise, Useful, Error & Empty states）：https://m3.material.io/foundations/content-design/overview
3. Shopify Polaris — Content Guidelines（Voice & Tone, Actionable Language, Error Messages, Empty States, Help）：https://polaris.shopify.com/content/product-content
4. Nielsen Norman Group — The Four Dimensions of Tone of Voice & Error-Message Guidelines：https://www.nngroup.com/articles/tone-of-voice-dimensions/ · https://www.nngroup.com/articles/error-message-guidelines/
5. Unicode Consortium — ICU MessageFormat & Unicode CLDR（Pluralization, Currency, Date/Time Localization）：https://unicode-org.github.io/icu/userguide/format_parse/messages/ · https://cldr.unicode.org/
6. W3C — Web Content Accessibility Guidelines (WCAG) 2.2 · SC 3.2.6 Consistent Help & W3C CLREQ（中文排版需求）：https://www.w3.org/TR/WCAG22/#consistent-help · https://www.w3.org/TR/clreq/
7. Meta for Developers — WhatsApp Business Platform: Message Template Guidelines (Utility Category) & Interactive Reply Buttons (20-char limit)：https://developers.facebook.com/docs/whatsapp/updates-to-pricing/new-template-guidelines/ · https://developers.facebook.com/documentation/business-messaging/whatsapp/messages/interactive-reply-buttons-messages
8. ISO 4217（Currency Codes）、RFC 3339（Date and Time on the Internet）、BCP 47（Tags for Identifying Languages）、IEC 60445:2021（Conductor Identification）：https://www.rfc-editor.org/rfc/rfc3339 · https://www.iso.org/iso-4217-currency-codes.html

---

## 变更记录

| 日期 | 轮次 | 变更 |
| --- | --- | --- |
| 2026-12-10 | R20 | 初版：确立品牌声音与情境语气矩阵、统一业务术语表与 CI 可扫禁用黑话词典、动作词表英文定稿与「正文 vs 按钮」界限（关闭 `AUDIT-10`）、错误（What+Why+Fix）/空状态/四档加载标准双语模板（关闭 `AUDIT-06`）、无引导轮播四层按需帮助体系（关闭 `AUDIT-05` & WCAG 2.2 SC 3.2.6）、ICU MessageFormat 与 WhatsApp 20 字符/Utility 模板合规、货币/日期/时区/空间单位 CLDR 本地化，产出 `CONTENT-001`~`008`。 |
