# 09 · 渠道适配层：飞书、WhatsApp 与微信的能力边界与映射（Channel Adapters）

> 主导人格：**渠道平台专家（Channel Platform Specialist）** · 轮次：R11 · 状态：Draft

> *"好的渠道适配不是把四个平台强行捏成同一张皮，而是守住同一颗心脏——相同的四时刻、相同的状态词、相同的任务编号——同时把每个宿主的原生机制用到极致、把每一条平台硬限制提前关进笼子。渠道可以降级，承诺绝不降级。"*
>
> 前十轮确立了 Workbench 的灵魂（`00-`–`04-`）与视觉/框体尺度（`05-`–`08-`）。本章是业务语义与工程落地的翻译层：**把统一抽象卡片精确映射到飞书 Card JSON 2.0、WhatsApp Cloud API（Interactive / Flows / Templates）、企业微信模板卡片与微信小程序，并写清每一条回调超时、更新次数、推送窗口与降级链的硬边界。**

---

## 1. 这一章回答什么

1. **单源编译**：如何用一套渠道无关的抽象卡片模型（Abstract Card IR）同时驱动四大宿主，确保 `PRIN-005`（跨端同语义）与 `SCOPE-003`（按最受限渠道设计）在代码层不漂移？
2. **飞书 Card JSON 2.0**：30 KB / 200 组件 / 3 秒回调超时 / 延迟更新 `token`（30 分钟、最多 2 次）如何承接四时刻、5 语气头色（`COLOR-004`）、6 阶字号（`TYPO-003`）与原生表单？
3. **WhatsApp Cloud API**：24 小时客服窗口、Reply Buttons（≤ 3 按钮 / ≤ 20 字符）、List、CTA URL、Flows 桌面端不稳定，以及**无法原地编辑已发消息**的硬约束下，如何守住零幽灵按钮（`MENTAL-003`）与降级链（`SCOPE-009`）？
4. **企业微信模板卡片**：5 类模板卡片如何对应四时刻？`response_code`（**72 小时有效、仅可消费 1 次**）的生命周期如何规划才不会在二次更新或撤回时失效？
5. **微信小程序与服务通知**：面向业主/外部客户时，一次性订阅消息（`wx.requestSubscribeMessage`）如何铺路（`JOURNEY-008`）？顶栏胶囊避让与「回到对话」如何原生实现（回应 R10 待议 1）？如何守住 10 层页面栈上限？

---

## 2. 统一抽象卡片模型（Abstract Card IR）与四渠道能力全景

### 2.1 抽象卡片模型（Abstract Card IR）

所有业务场景（报销、空间设计及未来场景）**只产出统一的抽象卡片 IR**，不直接拼装任何渠道 JSON。适配器层负责将其编译为宿主原生载荷：

| IR 字段 | 约束与来源规则 | 说明 |
| --- | --- | --- |
| `task_id` / `version` | `IA-002`（如 `EXP-261210-0042` / `v2`） | 全局唯一不变根标识 |
| `moment` | `VISION-001`（`ask` / `working` / `decide` / `done`） | 单卡严格对应唯一时刻 |
| `tone` | `VIS-006` / `COLOR-004`（5 语气） | `action` / `progress` / `positive` / `caution`（`warning`/`danger`/`terminated`） / `receded` |
| `location_line` | `IA-003` / `VIS-005` | 顶边第三阶纯文本：`场景 · 编号 · vN`（外部客户用共享业务标识） |
| `title` / `kpi` | `VISION-004` / `TYPO-002` | 3 秒焦点；金额/编号等宽对齐不折行 |
| `facts[]` | `MENTAL-002` | 键值事实列表，标注 `fact` / `inferred`（附依据） / `uncertain`（高亮） |
| `media` | `SCOPE-014` / `VIS-009` | 可选静态预渲染效果图（≤ 2s 可见，旧版标注 `superseded`） |
| `actions[]` | `VISION-002` / `VISION-003` / `IA-006` | **≤ 3 个**（最多 1 primary + 2 secondary），动词开头，≤ 6 汉字 / ≤ 20 英文字符 |
| `confirm` | `MENTAL-007` | 可选二次确认对象（政策警示、高危决定） |
| `deep_link` | `IA-013` | 稳定深链（含 `task_id` + `version` + 视图，不含敏感数据） |

### 2.2 四大渠道硬能力边界对照表

| 能力维度 | 飞书（Card JSON 2.0） | WhatsApp（Cloud API） | 企业微信（模板卡片） | 微信小程序 + 服务通知 |
| --- | --- | --- | --- | --- |
| **适用人群** | 内部员工 / 经理 / 设计师（W1 首发） | 外部客户 / 海外业主 / 员工（W2） | 内部员工 / 经理 / 施工员（W2） | 外部业主 / 客户（空间设计；内部报销**永不**） |
| **最窄渲染宽** | ~360–420px（按 `280px` 验证） | ~280–340px（`LAYOUT-002` 底线） | ~280–360px | 视口全宽（`compact` 4 列） |
| **卡片内动作上限** | 平台多按钮；**规范限 ≤ 3** | Reply Buttons **硬限 3 个**（≤ 20 字符） | `button_interaction` 平台限 6；**规范限 ≤ 3** | 页面吸底栏 **≤ 3** |
| **原地更新卡片** | ✅ 极强（回调同步更新 / 延迟更新 / `PATCH`） | ❌ **不支持原地编辑已发业务消息** | ⚠️ 受限（`response_code` **72h 有效、仅用 1 次**） | ✅ 页面实时拉取；服务通知消息本身不可更新 |
| **卡片内原生表单** | ✅ 原生 `form` 容器（单次提交多字段） | ⚠️ WhatsApp Flows（桌面/Web 不稳定） | ⚠️ 仅单选/多选/下拉，无完整表单 | ✅ 原生小程序页面表单 |
| **主动推送窗口** | 无 24h 窗口限制（应用可见范围内） | **24h 客服窗口**；窗外必须用预审 Utility 模板 | 无 24h 窗口限制（应用可见范围内） | **一次性订阅**：1 次点击授权 = 1 条推送 |
| **回调响应超时** | **硬限 3 秒**（不可自定义） | Webhook 异步无 3s 锁死；需 ≤ 1s 发已读+typing | 回调须及时返回 HTTP 200；异步调更新接口 | 页面请求遵循 `LAYOUT-007`（1–10s 骨架屏） |
| **L3 置顶能力** | ✅ 1:1 会话 Pin API（`im/v1/pins`） | ❌ 无企业置顶 API（外部无 L3） | ❌ 无应用消息置顶 API（降级为未读汇总卡+角标） | ❌ 无聊天置顶（小程序「我的方案」入口） |

---

## 3. 飞书（Feishu / Lark）Card JSON 2.0 适配规范

飞书是 W1 首发主场，也是原生交互最完整的渠道 [1][2]。

### 3.1 结构与容量硬边界

- **强制声明 `"schema": "2.0"`**（客户端 ≥ v7.20 支持 [3]），统一使用 `config.update_multi: true` 以确保发往多人或转发后的卡片状态一致。
- **硬容量护栏**：单卡整体 JSON（含模板与变量）**必须 ≤ 30 KB**，组件与元素总数 **≤ 200**，平台嵌套上限 5 层 [1][4]（本规范视觉层按 `VIS-003` 进一步约束为 **≤ 2 层**）。
- **防误用条款**：禁止在卡片中使用飞书 `x-small`（10px，违反 `TYPO-003` 12px 中文底线）；禁止混用未注册的 `header.template` 颜色名。

### 3.2 抽象 IR → 飞书 Card JSON 2.0 精确映射

| IR 要素 | 飞书 JSON 2.0 映射 | 对应规范 |
| --- | --- | --- |
| `tone`（5 语气） | `header.template`：`action`→`indigo` · `progress`→`wathet`/`default` · `positive`→`green` · `caution`→`orange`(warning)/`red`(danger)/`grey`(terminated) · `receded`→`grey` | `COLOR-004` |
| `location_line` | `body.elements[0]`：`markdown` 或 `div`（`text_size: "notation"` 12px，中性次级色，无背景胶囊） | `VIS-005` / `TYPO-003` |
| `title` / `kpi` | `header.title`（20px SemiBold）+ `body` 首行大号焦点（`text_size: "heading-0"` 或加粗金额） | `VISION-004` / `TYPO-003` |
| `facts[]` | `column_set` 或紧凑 `markdown` 键值行；`uncertain` 用 `<font color='orange'>` + 文字标「待核对」 | `MENTAL-002` / `COLOR-006` |
| `media`（效果图） | `img` 组件（`preview: true`，16:9 或原图比例，禁止文字遮罩）；旧版加首行「已由 vN 替代」 | `VIS-009` / `SCOPE-014` |
| `actions[]`（≤ 3） | 底部 `column_set` / 按钮组：主动作 `type: "primary"`（或高危 `danger`），次动作 `default`；政策警示挂原生 `confirm` 对象 | `VISION-002` / `MENTAL-007` |
| 多字段修改 | 点击 `[修改]` 后原地切换或弹出含原生 `form` 容器的卡片，预填全部字段一次提交 | `PRIN-001` / `PRIN-004` |
| 旧卡退让（`superseded`） | 原地更新：`header.template: "grey"`，首行写入「已由 vN 替代」，移除决定按钮，仅留单个 `[查看 vN]` 跳转按钮 | `VIS-007` / `IA-010` |

### 3.3 飞书 3 秒回调纪律与延迟更新（落实 `MENTAL-005`、`MENTAL-007`）

飞书 `card.action.trigger` 回调的超时时间为**硬性 3 秒且不可自定义** [4][5]。超时会导致客户端弹出红色报错并诱发用户重复点击：

1. **≤ 2 秒内可完成的操作（如批准、提交、撤回）**：服务端先查幂等锁（`(task_id, version, action)`），校验通过后在 3 秒内返回 HTTP 200，响应体直接携带 `toast`（简短人话确认）+ 更新后的新卡片 JSON（立即锁定/移除按钮，杜绝幽灵按钮）。
2. **> 2 秒的操作（如触发财务接口、重新渲染）**：**严禁等待下游完成后再响应回调**。必须在 3 秒内立刻返回 HTTP 200（带 `toast: "已收到，正在处理"` + 按钮变为禁用态的「进行」卡），后台异步完成后：
   - 30 分钟内且更新 ≤ 2 次：可用回调 `token` 调用延迟更新接口 `POST /open-apis/interactive/v1/card/update` [5]；
   - 超过 30 分钟或需多次进度刷新（如渲染进度、到账回执）：统一调用 `PATCH /open-apis/im/v1/messages/:message_id`（或 CardKit 实体更新接口 [6]）原地刷新同一张卡片。

### 3.4 飞书原生「回到对话」与 L3 置顶

- **回到对话（`IA-004`、`VIS-008`）**：飞书网页应用 / 小程序顶栏的 `← 回到对话` 使用官方 AppLink：`https://applink.feishu.cn/client/bot/open?appId={appId}`（或 `/client/chat/open?openId={openId}`）[7]，在飞书内直接回切与 Personal Agent 的 1:1 会话。
- **L3 置顶（`MENTAL-004`）**：仅在 1:1 会话调用 `POST /open-apis/im/v1/pins` 置顶单张去敏汇总卡 `待你确认（N）`；若遇权限/上限错误（如 `230046` / `230011`），自动降级为在会话底部重发汇总卡；任务办结即调取消置顶或原地减 1。

---

## 4. WhatsApp Business Cloud API 适配规范

WhatsApp 是 W2 海外员工与外部客户/业主的核心渠道，也是**协议限制最严格**的渠道（正是 `SCOPE-003`「按最受限渠道设计」的基准标尺）[8][9]。

### 4.1 交互消息硬边界与映射

| WhatsApp 消息类型 | 平台硬限制 [8][9][10] | Workbench 映射用途 |
| --- | --- | --- |
| **Interactive Reply Buttons** | 最多 **3 个按钮**；标签 **≤ 20 字符**且同消息内唯一；Header 可选（文字 ≤ 60 字符，或图片/文档/视频）；Body **≤ 1,024 字符**；Footer **≤ 60 字符** | **标准「决定」卡**：Header 放空间效果图或标题；Body 首行放定位行 + 核心金额/事实；Footer 放 ETA 或编号；3 按钮放 `批准`/`退回`/`查看详情`（或 `确认方案`/`提意见`/`看 3D`） |
| **Interactive List Message** | 最多 **10 行**（跨 ≤ 10 分组）；入口按钮 **≤ 20 字符**；行标题 **≤ 24 字符**、行描述 **≤ 72 字符**；Header 仅支持文字（≤ 60 字符） | 模糊查找多命中选择（规范限 **≤ 3 项** + `查看全部`）、退回原因预设标签选择 |
| **Call-to-Action URL (`cta_url`)** | 仅 **1 个**外链按钮（≤ 20 字符）；可配图片/文字 Header；**不可与 Reply Buttons 混用** [11] | 单独的跳转卡（如纯查看 3D 渲染页、外部只读详情、旧版替代后的唯一 `[查看 v4]` 链接） |
| **WhatsApp Flows** | 聊天内原生多屏表单与数据回传 [12]；移动端体验佳，**Desktop / Web 端支持不稳定** | 员工 `[修改]` 预填报销单、业主 `[提意见]` 结构化反馈 |

> [!IMPORTANT]
> **Reply Buttons 与外链不可共存的适配决策**：WhatsApp 禁止在同一条消息里同时放 Reply Buttons 和 URL 按钮 [11]。当「决定」卡同时需要业务动作和外链（如空间设计：`确认方案`、`提意见`、`看 3D`）时，适配器将 `看 3D` 作为第 3 个 Reply Button；用户点击后，服务端在 ≤ 1 秒内回复一条带 `cta_url` 的轻量打开链接消息（或在正文附短链），不破坏 3 按钮上限。

### 4.2 24 小时客服窗口与预审模板（落实 `SCOPE-010`、`JOURNEY-008`）

- **窗口内（用户最后一条消息起 24 小时内）**：可自由发送 Interactive Messages、Flows 与即时回执；收到用户消息后 **≤ 1 秒**发送已读回执 + `typing_indicator`（落实 `MENTAL-005`）[9]。
- **窗口外（> 24 小时，如经理隔天审批、渲染完成通知、到账回执）**：Cloud API 严格拦截普通交互消息 [9][13]，必须使用提前提交 Meta 审核通过的 **Utility 类别 Message Template**（固定句式 + 变量，零自由发挥文案，`SCOPE-010`），并携带 Quick Reply 按钮或 Flow 入口；用户一旦点击模板按钮或回复，即重新开启 24 小时窗口。

### 4.3 不可原地更新的防幽灵按钮协议（落实 `MENTAL-003`、`IA-014`）

WhatsApp Cloud API **不支持编辑或撤回已发送的业务交互消息**，旧消息上的按钮在用户聊天记录里仍可被再次点击。适配器必须通过「后端锁 + 新消息收口」补偿：

1. **后端强幂等锁**：每个按钮的 `id` 必须编码 `task_id:version:action`（例如 `EXP-261210-0042:v1:approve`）。首次处理成功后立即将 `(task_id, version)` 标为已决或已替代。
2. **发送精简收口消息**：操作完成后，立即发送一条短文本回执（`✓ 已批准 · EXP-261210-0042 · 预计 12 月 15 日到账`），明确告知用户刚完成的结果。
3. **重击旧按钮的温和兜底**：若用户事后误点旧消息按钮，**严禁重复执行，也严禁静默无反应**；立即回复一条去噪提示（如 `EXP-261210-0042 已于 12 月 10 日 14:20 批准，无需重复操作` 或 `方案 v3 已由 v4 替代` + `[查看 v4]` `cta_url`）。

### 4.4 WhatsApp Flows 三级降级链（落地 `SCOPE-009`）

针对 WhatsApp Desktop / Web 端或旧版客户端无法拉起 Flows 的已知缺陷，适配器必须实现自动降级：
1. **L1（优先）**：WhatsApp Flow 原生预填表单；
2. **L2（客户端不支持 Flow 或触发失败）**：降级为 Reply Buttons（确认/取消）或 List Message（选择预设项）；
3. **L3（复杂字段修改 / 纯文本兜底）**：发送固定格式文本（含定位行、核心事实与唯一状态）+ 带签名的预填 Web 深链（`cta_url` 或明文 URL），打开自有页完成相同决定后在聊天内发回执。

---

## 5. 企业微信（WeCom）模板卡片适配规范

企业微信是 W2 国内内部员工与施工现场人员的核心渠道，支持应用消息发送结构化 `template_card` [14]。

### 5.1 模板卡片类型与四时刻映射

| 时刻 / 场景 | 企业微信 `card_type` | 字段映射要点 |
| --- | --- | --- |
| **发起回执 / 进行 / 完成** | `text_notice`（文本通知型） | `source.desc` 放定位行（`场景 · 编号 · vN`）；`main_title` 放焦点结论/状态；`emphasis_content` 放金额 KPI；`horizontal_content_list` 放关键事实与办理人/ETA；`jump_list` 放 `[查看详情]` |
| **空间设计静态效果图** | `news_notice`（图文展示型） | `card_image` 放服务端预渲染静态效果图（≤ 2s，`SCOPE-014`）；标题含版本号；点击整卡跳转自有 3D/详情页 |
| **决定（审批 / 确认）** | `button_interaction`（按钮交互型） | 平台上限 6 按钮，**本规范硬限 ≤ 3 个**（`VISION-002`）；主动作 `style: 1`（蓝），次动作 `style: 2`（默认），危险退回 `style: 3`（红）；支持 `replace_text` 锁态替换 |
| **退回原因 / 轻选择** | `vote_interaction` 或 `multiple_interaction` | 预设原因单选（≤ 3–5 项）或直接引导至 `button_interaction` 的二次选项 |

### 5.2 `response_code` 72 小时一次性生命周期纪律（关键工程边界）

企业微信更新模板卡片接口（`POST /cgi-bin/message/update_template_card`）依赖 `response_code`，官方文档明确规定：**一个 `response_code` 仅能调用一次更新接口，且有效期为 72 小时** [15]。若不加规划，在「进行 → 决定 → 完成」多步流转中极易耗尽 `response_code` 导致旧卡锁死失败：

1. **发送即省，回调即用**：
   - 发起/进行态若预计 > 2 秒后才出结果，优先发 `text_notice` 回执，真正进入「决定」时刻再发 `button_interaction` 决定卡，**保留该决定卡发送接口返回的初始 `response_code`**（称为 `init_code`）；
   - 当用户点击决定卡按钮时，企业微信事件回调会下发一个**全新的 `callback_code`** [16]：服务端必须立即消费 `callback_code` 将该卡片更新为锁定态/结果态（替换按钮为 `已批准` / `已提交`，消除幽灵按钮）；
   - 若用户尚未点击，但任务在外部被撤回、改派或升版（v2 替代 v1），此时正好消费保留的 `init_code` 将旧卡原地更新为「已由 v2 替代」并移除按钮。
2. **耗尽或超 72 小时的强制降级**：若 `init_code` 已被消费或距发送超过 72 小时（例如经理第 4 天才审批，或多次状态变更），`update_template_card` 会报错；适配器此时**不得静默放弃**，必须发送一张新模板卡片并在首行写明「`EXP-261210-0042` 状态已更新（旧提醒已失效）」，同时后端对旧卡的迟到点击执行幂等拦截并回传提示。

### 5.3 企业微信无 Pin API 的 L3 接力策略

企业微信应用消息目前无官方置顶（Pin）接口。当员工关闭系统推送触发 `MENTAL-004` L3 降级时，企业微信适配器统一采用「**单条去敏未读汇总卡 `待你确认（N）` + 应用消息未读角标**」，并在语音/跨端话术中如实告知地点（「已发到企业微信的助理对话顶部，点开就能看到」），绝不谎称「已置顶」。

---

## 6. 微信消费生态（微信小程序 + 一次性订阅 + 微信客服）适配规范

按 `01-scope-matrix.md` §4 / §6A，个人微信生态**仅面向外部业主（空间设计「看见装好的家」）与外部客户（W2）**，内部员工报销**永不**进入个人微信小程序或公众号。

### 6.1 一次性订阅消息铺路协议（落地 `JOURNEY-008`）

微信小程序普通业务类目仅支持**一次性订阅消息**（`wx.requestSubscribeMessage`）[17]：
- **核心约束**：用户每主动勾选同意一次，服务端仅获得 **1 条**下发配额（单次调用最多拉起 3 个不同模板 ID）；接口**必须在用户的直接点击事件（`tap`）回调内同步触发**，禁止在页面 `onLoad` / `onShow` 静默或强制弹出。
- **铺路触点设计**：在业主心理期待最高、且天然有点击动作的时刻顺带请求授权：
  1. 业主首次打开方案卡片点击 `[查看方案]` / `[看 3D]` 时，页面轻提示「方案更新或竣工通知你？」→ 点击授权；
  2. 业主点击 `[提意见]` 提交反馈时，顺带拉起订阅授权（「新方案出图后第一时间通知你」）；
  3. 业主点击 `[确认方案]` 时，顺带拉起 1 次竣工对照通知授权。
- **零沉默兜底**：若用户点击「拒绝」或配额已耗尽，后端在推送失败时**不得静默丢弃**，必须立即通知设计师（飞书/企微卡片提示「业主未开启微信通知，请将方案 v4 小程序卡片直接转发给业主」），确保业主决策链不断裂。

### 6.2 顶栏胶囊避让与「回到对话」实现（回应 R10 待议问题 1）

针对 R10 提出的「原生导航栏 vs 自定义导航栏」取舍，从微信生态工程稳定性与体验平衡给出明确规范：

| 页面类型 | 推荐方案 | 胶囊避让与「回到对话」实现 |
| --- | --- | --- |
| **常规任务页 / 方案确认页 / 列表页**（默认） | **原生导航栏 + 顶部 40px 轻量回话条** | 标题栏由微信原生渲染，100% 免疫各机型胶囊高度差异与刘海兼容 bug；页面内容区顶部固定一行轻量次级条 `← 回到对话`（`VIS-008`），下方接单行面包屑 |
| **沉浸式 3D / 全屏效果图页**（例外） | `navigationStyle: "custom"` 自定义顶栏 | 必须调用 `wx.getMenuButtonBoundingClientRect()` [18] 动态读取右上角胶囊的 `top`、`height`、`left`；左区放置 `← 返回` 与 `回到对话`，右侧硬预留 `windowWidth - menuRect.left + 8px` 避让区，确保零重叠（`LAYOUT-003`） |

- **一键「回到对话」原生路径（`IA-004`）**：
  - 若企业已接入微信客服（连接 Personal Agent / 设计师服务台），点击 `← 回到对话` 调用 `wx.openCustomerServiceChat`（需由用户点击事件触发）[19]；
  - 若走小程序原生客服会话，使用 `<button open-type="contact" show-message-card="true">`，自动携带当前方案编号与版本号卡片回到聊天；
  - 从微信单聊卡片进入的业主，也可直接通过微信左上角原生返回回到原聊天。

### 6.3 10 层页面栈保护（落实 `IA-004`）

微信小程序页面栈硬上限为 **10 层**，超出后 `wx.navigateTo` 会直接静默失败：
- **同层切换**（方案 `v2 ⇄ v3`、客厅 `⇄` 卧室、查看旧版替代页 → 最新版 `[查看 v4]`）：**必须使用 `wx.redirectTo`** 原地替换当前页，不增加栈深度；
- **跨层下钻**（任务页 → 3D 视图 → 点位标注）：使用 `wx.navigateTo`，严格遵守 `IA-004` **卡片以下 ≤ 3 层**，远低于 10 层红线；
- 顶部面包屑点击上级节点时，优先 `wx.navigateBack({ delta })` 回退，冷启动单页栈无历史时改用 `wx.redirectTo` 直达目标层级，绝不出现点击无响应的死路。

---

## 7. 跨渠道降级链、`回到对话` 与接力实现总表

| 横切能力 | 飞书 | WhatsApp | 企业微信 | 微信小程序 |
| --- | --- | --- | --- | --- |
| **原生交互失败降级链（`SCOPE-009`）** | JSON 2.0 表单/卡片 → 简化按钮卡 → 纯文本 + AppLink/Web 深链 | Flows → Reply Buttons / List → 纯文本 + 签名 Web 深链 | `button_interaction` → `text_notice` + 跳转链接 → 纯文本 + 深链 | 3D WebGL 页 → 多角度高清静图 → 2D 平面 + 点位清单（`SCOPE-014`） |
| **一键「回到对话」（`IA-004`）** | `applink.feishu.cn/client/bot/open?appId=...` | Flow 关闭回原会话；Web 页 `https://wa.me/<phone>` | 应用内返回/会话深链 | `wx.openCustomerServiceChat` 或 `button[open-type=contact]` |
| **L1 完整推送（`MENTAL-004`）** | 机器人卡片推送（含对象+金额） | 24h 内交互消息 / 窗外 Utility 模板 | 应用模板卡片推送 | 一次性订阅服务通知（去敏或摘要，点开进小程序） |
| **L2 去敏推送** | 租户开关去敏：仅「1 笔报销待确认」 | Utility 去敏模板（无金额） | `text_notice` 去敏摘要 | 订阅通知仅含方案名与状态，无报价 |
| **L3 置顶兜底** | 1:1 会话 `POST /im/v1/pins` 单汇总卡 | ❌ 外部无 L3（改人工跟进） | 单条未读汇总卡 + 应用角标 | 小程序「我的方案」置顶待确认条目 + 设计师转发 |
| **旧卡替代防幽灵（`MENTAL-003`）** | 原地 `PATCH` 变灰去按钮 + `[查看 vN]` | 后端幂等锁 + 新消息收口 + 重击旧钮温和提示 | 消费 `response_code` 原地替换；失效则发新卡 + 后端锁 | 页面打开即拉最新状态；旧版显示「已由 vN 替代」横幅 |

---

## 8. 规范规则（CHANNEL-001 ~ CHANNEL-010）

### `CHANNEL-001` · 统一抽象卡片模型（Abstract Card IR）与单源编译 — **MUST**
- **规则**：所有业务流程（报销、空间设计及后续场景）必须只产出渠道无关的抽象卡片 IR（含 `task_id`、`version`、`moment`、`tone`、`location_line`、`title`、`kpi`、`facts[]`、`media`、`actions[≤3]`、`confirm`、`deep_link`），由各渠道适配器编译为宿主原生载荷；禁止业务逻辑直接拼接平台专属 JSON 或在单一渠道私有新增动作语义。严禁用拼接 PNG 图片伪造原生卡片，或在支持 Reply Buttons 时退化为「回复 1/2」纯文本菜单（原 `CHANNEL-010`）。
- **理由**：在工程架构上锁死 `PRIN-005`（跨端同语义）与 `SCOPE-003`（按最受限渠道设计），新增渠道只需写一套适配器而不改业务规则。
- **反例**：报销服务里直接 `if (channel === 'feishu')` 拼出 5 个按钮和多级折叠面板，扩展到 WhatsApp 时被迫重写审批流。
- **适用**：全渠道（飞书 / WhatsApp / 企业微信 / 微信小程序）；全终端。

### `CHANNEL-002` · 飞书 Card JSON 2.0 映射与容量硬边界 — **MUST**
- **规则**：飞书卡片必须显式声明 `"schema": "2.0"` 与 `config.update_multi: true`，整体序列化大小 **≤ 30 KB**、组件与元素总数 **≤ 200**、视觉容器嵌套 **≤ 2 层**（平台上限 5 层）；5 种语气严格映射 `header.template`（`indigo` / `wathet`·`default` / `green` / `orange`·`red`·`grey` / `grey`）；定位行置于顶部 `notation`（12px，禁用 `x-small` 10px）；多字段修改使用原生 `form` 容器，政策警示/高危操作挂载原生 `confirm`。
- **理由**：遵守飞书官方硬限避免发卡报错（错误码 `200860` / 超组件上限），同时精准落实 `VIS-003`、`COLOR-004` 与 `TYPO-003`。
- **反例**：卡片内嵌超长 JSON 列表导致超过 30 KB 拒发，或使用 10px `x-small` 导致中文糊成一团。
- **适用**：飞书（手机 / PC / 平板）。

### `CHANNEL-003` · 飞书 3 秒回调纪律与延迟更新 — **MUST**
- **规则**：处理飞书 `card.action.trigger` 回调必须在 **3 秒内** 返回 HTTP 200（不可自定义超时）：先执行 `(task_id, version, action)` 幂等锁，能在 2 秒内完成的同步返回 `toast` + 锁定态新卡片；超过 2 秒的异步任务必须先在 3 秒内返回回执并锁定按钮，再通过回调 `token`（30 分钟有效、最多 2 次）延迟更新或调用 `PATCH /open-apis/im/v1/messages/:message_id` / CardKit 接口原地刷新。
- **理由**：飞书回调超 3 秒必抛客户端错误，诱发用户反复点击造成重复审批或困惑（`EVENT-002`、`EVENT-002`）。
- **反例**：在回调线程里同步等待 ERP 财务系统 8 秒响应，导致飞书报错「请求超时」，经理以为没批又连点 3 次。
- **适用**：飞书（手机 / PC / 平板）。

### `CHANNEL-004` · WhatsApp 交互消息边界与 24 小时窗口 — **MUST**
- **规则**：WhatsApp 24 小时客服窗口内优先使用 Reply Buttons（**≤ 3 按钮**、标签 **≤ 20 字符**且唯一、Body **≤ 1,024 字符**、Header 可放空间效果图）、List Message（≤ 10 项，规范模糊选择限 ≤ 3 项 + 查看全部）或 CTA URL（单外链，**不可与 Reply Buttons 混用**）；收到用户消息后 **≤ 1 秒**发已读回执 + `typing_indicator`；**窗口外主动触达必须使用预审 Utility 模板**（固定句式 + 变量，`SCOPE-010`）。移动端多字段编辑/反馈优先 WhatsApp Flows，桌面/Web 端自动降级为 `Flows → Reply Buttons/List → 纯文本 + 签名 Web 深链`（原 `CHANNEL-006`）；窗外 Utility 模板须纯事务客观语气、禁首尾或相邻变量并中英成对预审（原 `CONTENT-007`）。
- **理由**：Meta Cloud API 严格执行窗口与消息格式校验，违规直接拒发或触发账号封禁风险；秒级已读+输入态消除外部客户对「是否已读」的焦虑。
- **反例**：超过 24 小时后仍尝试发送普通 Reply Buttons 审批卡导致全部投递失败；或在一条消息里试图同时塞入 Reply Buttons 和 URL 按钮。
- **适用**：WhatsApp（手机 / PC）。

### `CHANNEL-005` · WhatsApp 不可原地更新的防幽灵按钮协议 — **MUST**
- **规则**：由于 WhatsApp 不支持原地编辑已发送的业务交互消息，按钮 `id` 必须携带 `task_id:version:action` 并在后端强制幂等锁；用户操作或任务升版后，立即发送精简收口/新版本消息；若用户再次点击旧消息按钮，必须温和回复「已完成 / 已由 vN 替代」并附最新状态或 `cta_url` 链接，严禁重复执行或静默无响应。
- **理由**：弥补平台无法禁用历史按钮的先天限制，守住 `MENTAL-003`（零幽灵按钮）与 `IA-014`（唯一活态视角）。
- **反例**：业主在 WhatsApp 上滑误点昨天的 v2 方案「确认方案」按钮，后端静默报错或覆盖了今天刚发的 v3 方案。
- **适用**：WhatsApp（手机 / PC）。

### `CHANNEL-006` · WhatsApp Flows 与桌面端三级降级链 — **Deprecated**（R23 终审）
- **替代规则**：[`CHANNEL-004`](09-channel-adapters.md) + [`SCOPE-009`](01-scope-matrix.md)。
- **废弃理由（R23 Steve Jobs）**：细粒度子规则合并：WhatsApp Flows 桌面端三级降级链已并入 `CHANNEL-004`（与 `SCOPE-009` 呼应）。

### `CHANNEL-007` · 企业微信模板卡片映射与 `response_code` 生命周期 — **MUST**
- **规则**：按时刻映射企业微信 `template_card`（回执/进行/完成 → `text_notice`，空间效果图 → `news_notice`，决定 → `button_interaction` 且硬限 **≤ 3 按钮** + `replace_text`）；严格管理 `response_code`（**72 小时有效、仅可消费 1 次**）：用户点击回调时消费新下发的 `callback_code` 立即锁卡，发送接口返回的初始 `init_code` 留给外部撤回/替代使用；一旦 `response_code` 耗尽或超 72 小时，必须发送新卡片并在首行声明「旧提醒已失效 / 已由 vN 替代」，同时后端拦截旧卡迟到点击。
- **理由**：顺应企业微信 `response_code` 一次性消耗机制，避免在中间态白白浪费更新机会，并在超期后仍保持明确状态闭环。
- **反例**：在「识别中 → 识别完成 → 待审批」阶段把唯一 `response_code` 提前消耗掉，导致经理审批或员工撤回时卡片永远停留在可点击状态。
- **适用**：企业微信（手机 / PC / 平板）。

### `CHANNEL-008` · 微信小程序订阅铺路、胶囊避让与页面栈保护 — **MUST**
- **规则**：个人微信小程序仅用于外部业主/客户，严禁承载内部员工报销；`wx.requestSubscribeMessage` 必须在用户主动点击事件中触发（首次看方案、提意见、确认方案时顺带请求），拒授或配额耗尽时自动提醒设计师在微信聊天转发小程序卡片（`PRIVACY-001`）；常规任务页采用「原生导航栏 + 顶部轻量回话条」，沉浸式 3D/渲染页使用自定义顶栏时必须调用 `wx.getMenuButtonBoundingClientRect()` 避让右上角胶囊（`LAYOUT-003`）；同层切换（版本/房间）必须使用 `wx.redirectTo` 守住 10 层页面栈上限（`IA-004`）。
- **理由**：一次性订阅 1 次授权仅发 1 条且禁非点击调用；原生导航栏规避机型适配风险；`redirectTo` 防止业主多切几个房间后页面栈溢出卡死。
- **反例**：小程序 `onLoad` 强弹订阅被微信静默拦截；业主在客厅/卧室/厨房来回点 11 次后 `navigateTo` 彻底失效；顶栏按钮被右上角胶囊挡住一半。
- **适用**：微信小程序（手机 / 平板）。

### `CHANNEL-009` · 跨渠道「回到对话」与 L1/L2/L3 接力原生实现 — **MUST**
- **规则**：每个渠道的自有页必须按平台原生协议实现一步「回到对话」（飞书：`applink.feishu.cn/client/bot/open?appId=...`；WhatsApp：Flow 退出回原会话 / Web 用 `wa.me`；企微：应用会话回跳；小程序：`wx.openCustomerServiceChat` 或 `<button open-type="contact">`）；L3 置顶在飞书调用 1:1 `im/v1/pins`（单汇总卡），企微无置顶接口则降级为单条未读汇总卡 + 应用角标，WhatsApp 外部客户无 L3 置顶。
- **理由**：保证 `IA-004`（不把用户丢在孤岛页面）与 `MENTAL-004`（降级不消失、话术不撒谎）在每个平台上都有可执行的官方接口支撑。
- **反例**：微信小程序里「回到对话」做成 `navigateBack`，业主从分享卡片冷启动点进去后直接退出了小程序；或在企微里语音播报「已为你置顶」但实际根本没有置顶。
- **适用**：全渠道自有页面与跨端接力通知。

### `CHANNEL-010` · 渠道能力越界与伪原生反模式红线 — **Deprecated**（R23 终审）
- **替代规则**：[`PRIN-004`](00-vision.md) + [`CHANNEL-001`](09-channel-adapters.md)。
- **废弃理由（R23 Steve Jobs）**：跨章重复：禁拼图伪卡片、禁「回复 1/2」菜单及原生优先约束已并入 `CHANNEL-001` 与 `PRIN-004`。

---

## 9. 参考资料

1. Feishu Open Platform — *Card JSON 2.0 Structure*（Schema 2.0、200 元素上限）: https://open.feishu.cn/document/uAjLw4CM/ukzMukzMukzM/feishu-cards/card-json-v2-structure
2. Feishu Open Platform — *Component JSON v2.0 Overview & Button*: https://open.feishu.cn/document/feishu-cards/card-json-v2-components/interactive-components/button
3. Feishu Open Platform — *Card JSON v2.0 Breaking Changes & Release Notes*（客户端 ≥ v7.20）: https://open.feishu.cn/document/feishu-cards/card-json-v2-breaking-changes-release-notes
4. Feishu Open Platform — *Feishu Card FAQs*（30 KB 限制、5 层嵌套上限、3 秒回调超时不可自定义）: https://open.feishu.cn/document/ugTN1YjL4UTN24CO1UjN/uczN1YjL3cTN24yN3UjN
5. Feishu Open Platform — *Delay Update Message Card*（3 秒 HTTP 200、`token` 30 分钟有效期、最多调用 2 次）: https://open.feishu.cn/document/ukTMukTMukTM/uMDO1YjLzgTN24yM4UjN
6. Feishu Open Platform — *CardKit Create Card Entity*（30 KB / 200 元素错误码、`update_multi`）: https://open.feishu.cn/document/cardkit-v1/card/create
7. Feishu Open Platform — *AppLink Protocol Structure & Bot Open*（`applink.feishu.cn/client/bot/open`）: https://open.feishu.cn/document/common-capabilities/applink-protocol/applink-introduction/applink-structure
8. Meta for Developers — *WhatsApp Cloud API: Interactive Reply Buttons Messages*（3 按钮、20 字符、1024 正文）: https://developers.facebook.com/documentation/business-messaging/whatsapp/messages/interactive-reply-buttons-messages
9. Meta for Developers — *WhatsApp Cloud API: Service Messages & 24-Hour Customer Service Window*: https://developers.facebook.com/documentation/business-messaging/whatsapp/messages/send-messages
10. Meta for Developers — *WhatsApp Cloud API: Interactive List Messages*（10 行、24/72 字符）: https://developers.facebook.com/documentation/business-messaging/whatsapp/messages/interactive-list-messages
11. Meta for Developers — *WhatsApp Cloud API: Supported Features and Limits*（CTA URL 与 Reply Buttons 互斥）: https://developers.facebook.com/documentation/business-messaging/whatsapp/direct-send/supported-features-and-limits
12. Meta for Developers — *WhatsApp Flows Getting Started*: https://developers.facebook.com/documentation/business-messaging/whatsapp/flows/gettingstarted
13. Meta for Developers — *WhatsApp Template Fundamentals*（窗口外模板推送）: https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/overview
14. 企业微信开发者中心 — *发送应用消息（模板卡片类型）*: https://developer.work.weixin.qq.com/document/path/90236
15. 企业微信开发者中心 — *更新模版卡片消息*（`response_code` 72 小时有效、仅可调用一次）: https://developer.work.weixin.qq.com/document/path/94888
16. 企业微信开发者中心 — *接收事件（`button_interaction` 回调）*: https://developer.work.weixin.qq.com/document/path/101027
17. 微信开放文档 — *`wx.requestSubscribeMessage`*（一次性订阅消息、点击触发、最多 3 模板）: https://developers.weixin.qq.com/miniprogram/dev/api/open-api/subscribe-message/wx.requestSubscribeMessage.html
18. 微信开放文档 — *`wx.getMenuButtonBoundingClientRect`*（右上角胶囊布局坐标）: https://developers.weixin.qq.com/miniprogram/dev/api/ui/menu/wx.getMenuButtonBoundingClientRect.html
19. 微信开放文档 — *`wx.openCustomerServiceChat`*（拉起微信客服，需点击事件触发）: https://developers.weixin.qq.com/miniprogram/dev/api/open-api/service-chat/wx.openCustomerServiceChat.html

---

## 10. 变更记录

| 轮次 | 日期 | 人格 | 变更摘要 |
| --- | --- | --- | --- |
| R11 | 2026-12-10 | 渠道平台专家 | 初版发布：定义抽象卡片 IR（`CHANNEL-001`），完整映射飞书 Card JSON 2.0 与 3 秒回调/延迟更新（`CHANNEL-002`~`003`）、WhatsApp Interactive/Flows/24h 窗口与不可原地更新防幽灵协议（`CHANNEL-004`~`006`）、企业微信模板卡片与 `response_code` 72h 一次性生命周期（`CHANNEL-007`）、微信小程序一次性订阅/胶囊避让/10 层页面栈保护（`CHANNEL-008`）、跨渠道「回到对话」与 L1–L3 接力实现（`CHANNEL-009`）及伪原生反模式红线（`CHANNEL-010`）。 |
| R23 | 2026-12-10 | Steve Jobs | Steve Jobs R23 终审（砍掉 ≥20% 冗余规则）：标记 `CHANNEL-006`/`CHANNEL-010` 为 `Deprecated`（跨章去重与精简，零静默删除）；吸收合并关键细节至 `CHANNEL-001`/`CHANNEL-004`。 |
