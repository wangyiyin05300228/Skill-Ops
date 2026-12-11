# 10 · 组件清单与层级：原子、分子、组织与模板（Atomic Design Component System）

> 主导人格：**Brad Frost（Atomic Design）** · 轮次：R12 · 状态：Draft

> *"我们不是在设计零散的页面，而是在设计一套能把页面拼出来的系统。原子设计不是为了制造五层官僚目录，而是让每一个原子、分子、组织都能经得起真实数据、极端字符与最受限渠道的拷打——从 280px 的 WhatsApp 卡片到 27 寸的 CAD 工作区，同一套积木，零重复造轮子。"*
>
> 前十一轮已经确立了产品灵魂（`00-`–`04-`）、视觉令牌（`05-`–`07-` + `tokens/*.json`）、多端框体（`08-`）与四渠道原生映射（`09-`）。本章用 **Atomic Design** 方法论 [1][2] 将所有设计决策沉淀为一份**可复用、可组合、跨宿主映射清晰**的四级组件清单，作为前端、小程序、卡片适配器与 TUI 开发的统一组件蓝图。

---

## 1. 这一章回答什么

1. **为什么是五级而非平面组件表**：在「自有页面（Web / 微信小程序 / 飞书网页应用）× 宿主 IM 卡片（飞书 JSON 2.0 / WhatsApp / 企微）× 终端 CLI/TUI」三类载体并存的架构里，如何用 **Tokens → Atoms → Molecules → Organisms → Templates → Pages/Cards** 保证一处修改、全端一致，同时不造出无法映射到最受限渠道（WhatsApp）的孤岛组件？
2. **原子与分子清单**：如何把前序章节的核心契约——「定位行」「5 语气徽标」「三档预填字段（事实/推断/存疑）」「≤ 3 动作栏」「旧卡退让横幅」「静态效果图容器」——固化为高内聚、零硬编码的标准组件？
3. **组织与模板**：如何通过**声明式固定插槽（Slots）** [3] 拼出四时刻 IM 卡片、任务详情页、我的任务列表、空间交互页、施工单墙页与 CLI/TUI 块，杜绝「布尔 Props 爆炸」与「卡片套卡片」？
4. **真实数据验收与治理**：组件如何用真实极端数据（Pages/Cards 级）压测，以及何时该新建共享组件、何时应留在业务层？

---

## 2. Atomic Design 在 Enterprise Workbench 中的架构映射

Atomic Design 不是线性的瀑布流程，而是一个**同时看见整体与局部的心智模型** [1][4]。针对 Workbench「多宿主 + 共享语义」的特殊性，组件体系建立在 `tokens/*.json` 之上，按严格单向依赖分层：

```mermaid
flowchart LR
    T["Design Tokens<br/>surface / color / typography / spacing"] --> A["Atoms 原子<br/>A01–A10 不可再分元素"]
    A --> M["Molecules 分子<br/>M01–M10 单一职责组合"]
    M --> O["Organisms 组织<br/>O01–O08 独立业务区块 / 整卡"]
    O --> TP["Templates 模板<br/>T01–T06 固定插槽骨架"]
    TP --> P["Pages & Cards 实例<br/>报销 / 空间设计真实数据压测"]
```

**三类渲染宿主的组件复用原则**（落实 `PRIN-004`、`PRIN-005`、`CHANNEL-001`）：
- **自有页面（Web / 飞书网页应用 / 微信小程序）**：完整渲染全部五级组件，100% 消费 `tokens/*.json` 与深靛蓝 `brand.primary`。
- **宿主 IM 卡片（飞书 JSON 2.0 / WhatsApp / 企业微信）**：不直接复用 HTML/DOM 组件代码，而是共享**同一套分子/组织语义与 `Abstract Card IR`（`CHANNEL-001`）**，由渠道适配器编译为宿主原生组件；凡无法映射到最受限渠道（WhatsApp）的交互，一律禁止进入通用卡片组织（`SCOPE-003`）。
- **开发者终端（CLI / TUI）**：复用相同的对象语义、状态词与动作词，以纯文本/ANSI 16 色原子（`A09`）拼出 `O08 CliTaskBlock`，零图形外壳。

---

## 3. 原子层（Atoms · A01–A10）

原子是 UI 中不可再分的最小功能单元，**直接绑定 `tokens/*.json` 语义令牌**，自身不含业务流程逻辑。

| 编号 | 组件名 | 职责与核心约束 | 绑定令牌 | 状态与跨宿主说明 |
| --- | --- | --- | --- | --- |
| **A01** | `ActionButton` | 触发确定性动作；文案必须来自 `IA-006` 动作词表（动词开头，≤ 6 汉字 / ≤ 20 英文） | `brand.primary`、`surface.*`、`radius.sm (6px)`、`touchTarget.*`、`mode.onsite` | 4 档视觉：`primary` / `secondary` / `danger` / `ghost`；5 态：`default` / `hover` / `focus` / `loading` / `locked`(替换态) / `disabled`。自有页用深靛蓝，IM 卡片**服从宿主原生按钮色**（`COLOR-001`） |
| **A02** | `StatusGlyph` | 表达状态视觉语气的最小图元：平静语气用 `6px` 实心圆点，高显著语气（`positive`/`warning`/`danger`）用 `24px` 实心轮廓图标 | `tone.*`、`radius.full`、`icon.size` | 永不单独出现，必须与状态字典 v1 文字成对（`ICON-003`、`COLOR-006`）；CLI 映射为 `●`/`○`/`✓`/`!`/`×`/`·` |
| **A03** | `TabularMetric` | 呈现金额（`¥45.00`）、任务编号（`EXP-261210-0042`）、版本号（`v3`）、日期/ETA 与 CAD 尺寸 | `typeScale.kpi/body/caption`、`fontFeature.tabular` | 强制 `tabular-nums lining-nums` + `nowrap` 防断行，编号/CLI 开启斜杠零 `zero`（`TYPO-002`） |
| **A04** | `FieldInput` | 单字段输入原语（文本 / 金额数字 / 日期 / 下拉选择） | `surface.s1`、`border.hairline`、`radius.sm`、`touchTarget.mobileMin (44px)` | 支持 `default` / `focus` / `error` / `readonly`；`mode.onsite` 禁用自由文本输入框（`MENTAL-013`） |
| **A05** | `HairlineDivider` | 极克制的结构分割线（`1px`），仅在留白不足以区分操作区时使用 | `surface.*.border`、`border.hairline` | 单张标准卡 **≤ 2 条**（通常仅在底部动作栏上方 1 条，`VIS-003`）；CLI 映射为单个空行 |
| **A06** | `UiIcon` | 业务通用图标原语：`24×24px` 网格、`20px` 活区、`1.75px` 均等线宽、圆头圆角 | `icon.grid (24px)`、`icon.stroke (1.75px)` | 常态线框，激活/高显著语义实心；**严禁**混用 GB/T 4728 CAD 符号与彩色系统 Emoji（`ICON-001`~`004`） |
| **A07** | `MediaFrame` | 发票缩略图、静态预渲染效果图容器 | `radius.md (8px)`（同心内嵌于 `lg 12px`）、`opacity.receded (0.60)` | **必须预设 `aspect-ratio`** 防布局偏移（CLS ≤ 0.1，`LAYOUT-007`）；旧版图应用 `opacity.receded`；严禁中心文字/深色渐变遮罩（`VIS-009`） |
| **A08** | `SkeletonBlock` | 加载态等比占位块（文本行 / KPI / 媒体框 / 按钮） | `surface.*.skeleton`、`radius.sm/md`、`loading.skeletonDelayMs (200)` | 仅在 `1–10s` 加载窗口内显示（延迟 200ms 防快载闪烁，> 10s 退出转异步释放，`LAYOUT-007`）；尊重 `prefers-reduced-motion` |
| **A09** | `CliPrimitive` | 开发者终端专用无图形原子：非颜色焦点前缀 `❯ `、单色状态符号、对齐列（按 `wcwidth` 计算） | `tui.focusMarker`、`icon.cliSymbol`、`fontFamily.mono` | 100% 兼容 `NO_COLOR` 与非 TTY 管道；禁用繁复 ASCII 边框盒（`VIS-001`、`LAYOUT-008`） |
| **A10** | `OverlaySurface` | S2 浮层容器原语（弹窗 / 抽屉 / 下拉 / 灯箱） | `surface.s2_overlay`、`elevation.s2`、`radius.lg (12px)` | 亮色用柔和漫射投影，暗色靠 `S2 (#222832)` 明度阶梯 + `1px` 描边（`VIS-002`、`COLOR-003`） |

---

## 4. 分子层（Molecules · M01–M10）

分子由 2–4 个原子组成，承担**单一、不可拆分的业务表达职责**。其中 `M01`–`M06` 是构成 `Abstract Card IR` 的六块核心积木。

### 4.1 六大核心业务分子（承接 R11 交接）

| 编号 | 组件名 | 组成原子 | 核心行为与不变量 | 对应规则 |
| --- | --- | --- | --- | --- |
| **M01** | `LocationLine` | `A03`（编号/版本）+ 纯文本 | 固定位于卡片内容区顶部边缘：`场景 · 编号 · vN`（外部客户显示共享业务标识如 `XX 小区 3室2厅 · 方案 v3`）。**必须**为第三阶纯文本（`caption 12px`、常规字重、中性次级色），**严禁**加底色胶囊、边框或加粗抢标题风头 | `IA-003`、`VIS-005`、`TYPO-003` |
| **M02** | `StatusBadge` | `A02` + 状态字典 v1 标签 | 仅呈现 5 种视觉语气（`action` / `progress` / `positive` / `caution`[`warning`/`danger`/`terminated`] / `receded`）。浅底微标签或「圆点/图标 + 文字」，仅放头部/状态区；**严禁**使用实心深色填充、按钮轮廓或与按钮并排摆放 | `VIS-006`、`COLOR-004`、`ICON-003`、`MENTAL-003` |
| **M03** | `PrefillField` | 字段标签 + 值（`A03`/`A04`）+ 置信度/来源提示 | 三档可区分形态：<br>• **事实（`fact`）**：常规文本 + 极简来源提示（`来自电子发票`）<br>• **推断（`inferred`）**：常规文本 + 依据提示（`按上次习惯填为：市内交通`），**允许一键提交**<br>• **存疑/缺漏（`uncertain`）**：显式高亮（橙色边/浅底 + 图标 + `待核对` 文字），**阻塞静默一键提交**<br>**铁律**：金额、币种、收款人/账户、对外接收方永不进入 `inferred`；隐藏原始百分比与模型名 | `MENTAL-002`、`PRIN-001`、`PRIN-006`、`COLOR-006` |
| **M04** | `ActionBar` | 1–3 个 `A01 ActionButton` + 可选 `A05` | **硬上限 ≤ 3 个动作**（最多 1 `primary` + 2 `secondary`），始终置于阅读流最末（因果序：事实 → 影响 → 动作），跨渠道相对顺序恒定。点击后立即进入 `loading` → 替换/锁定态（零幽灵按钮）；移动端单手底部吸底区间距 ≥ 8px（`mode.onsite` ≥ 16px） | `VISION-002`、`VISION-003`、`MENTAL-003`、`MENTAL-006`、`LAYOUT-003` |
| **M05** | `SupersededBanner` | `A02`（灰点）+ 退让文案 + 唯一 `A01`（`[查看 vN]`） | 专用于 `superseded` 旧卡或旧版页面：顶部首行写明「已由 vN 替代」（或「旧提醒已失效」），旧卡撤掉彩色头部改 `tone.receded` 中性灰，正文切换为不透明 AA 级 `textReceded`（**绝不对文字用 CSS `opacity`**），移除所有决定按钮，保留 `[查看 vN]` 为唯一清晰可点焦点 | `VIS-007`、`IA-010`、`COLOR-006` |
| **M06** | `RenderMediaCard` | `A07 MediaFrame` + 静谧角落/外置 `房间 · vN` 标 | 展示服务端预渲染静态效果图（≤ 2s 可见）；保持原始宽高比，画面中央零文字/零渐变遮罩；点击直接跳入自有页的**同一视角、同一房间与同一版本**；旧版图附加 `opacity.receded (0.60)` 与 `M05` | `SCOPE-012`、`SCOPE-014`、`VIS-009` |

### 4.2 四大必备导航与容错分子

| 编号 | 组件名 | 组成原子 | 核心行为与不变量 | 对应规则 |
| --- | --- | --- | --- | --- |
| **M07** | `BreadcrumbTrail` | 层级项 + `›` 分隔符 | 严格表达信息层级而非历史栈：`场景 › 任务 › 版本 › 视图`，卡片以下 ≤ 3 层；单行显示、窄屏省略中段；当前项非链接态、次级中性色；同层切换用原地替换（小程序 `wx.redirectTo`） | `IA-004`、`VIS-008`、`CHANNEL-008` |
| **M08** | `BackToChatTrigger` | `A06`（返回箭头）+ `回到对话` 文本 | 固定于自有页面顶部栏（48px；小程序常规页为原生导航栏下 40px 轻量条），轻量文字+图标样式，权重略高于面包屑、低于主标题，**永不**用实心主按钮样式；内部封装四渠道原生回话协议（飞书 AppLink / WhatsApp Flow 或 `wa.me` / 企微回跳 / 小程序微信客服） | `IA-004`、`VIS-008`、`CHANNEL-008`、`CHANNEL-009` |
| **M09** | `ErrorCallout` | `A02`（警告/错误图标）+ 3 段人话文案 + 1 步恢复 `A01` | 严格三要素：**发生了什么 + 为什么 + 一步修复**；保留用户全部已传文件与已填内容，永不责怪用户；商业表面不露内部错误码与堆栈（仅开发者终端/诊断模式可见） | `MENTAL-008`、`MENTAL-015`、`PRIN-006` |
| **M10** | `ConfirmDialog` | `A10 OverlaySurface` + 影响摘要 + 可选原因 `A04` + 2 个 `A01` | 用于政策警示确认、高危决定（资金/外发/作废）与退回必填简短原因；明示「谁、做什么、多少、何时生效」；**飞书内优先编译为原生 `confirm` 对象**，自有页用 S2 浮层；永不默认确认或超时自动确认 | `PRIN-002`、`MENTAL-007`、`CHANNEL-002` |

---

## 5. 组织层（Organisms · O01–O08）

组织是由分子与原子拼装而成的**完整、可独立交付的功能单元**。

| 编号 | 组件名 | 内部插槽与分子组合 | 核心约束与场景 |
| --- | --- | --- | --- |
| **O01** | `MomentCard` | **4 个固定插槽**：<br>1. `location`：`M01 LocationLine`（旧卡先插 `M05 SupersededBanner`）<br>2. `header`：`M02 StatusBadge` + 焦点标题 / `A03` KPI（3 秒焦点）<br>3. `body`：`M03 PrefillField[]` 或 `M06 RenderMediaCard`（含办理人+ETA / 改派告知 / 差异首行）<br>4. `footer`：可选 `A05` + `M04 ActionBar`（≤ 3 按钮） | **Workbench 的心脏**。一张 `MomentCard` 严格对应唯一时刻（Ask / Working / Decide / Done）；直接由 `Abstract Card IR` 驱动；单卡分割线 ≤ 2、容器嵌套 ≤ 2、最小宽度 `280px` 零横滚；在 IM 内复用宿主 S1 容器，禁内套假卡片与投影（`VISION-001`、`VIS-002`、`VIS-003`、`LAYOUT-002`、`CHANNEL-001`） |
| **O02** | `SummaryPinCard` | `M01`（`待你确认（N）` 去敏标题）+ 1–3 行任务摘要（无金额/敏感人名）+ `[查看全部]` | 用于 `MENTAL-004` L3 置顶（飞书 1:1 Pin）与多待办合并（`IA-014`）；每人最多 1 张，任务办结即时减 1 或自动取消置顶；企微降级为单条未读汇总卡 + 角标 |
| **O03** | `TaskPageHeader` | `M08 BackToChatTrigger`（固定顶栏）+ `M07 BreadcrumbTrail` + `M02 StatusBadge`（含办理人/ETA）+ 焦点标题/KPI | 自有任务页的首屏锚点（`LAYOUT-006`、`IA-012`）；冷启动深链落地时，用户 3 秒内看清「我在哪、这是哪单、现在谁在办、要我做什么」 |
| **O04** | `FactSheet` | 分组标题 + `M03 PrefillField[]` + 可选「后台改派告知行」（旧值 → 新值 + 原因）+ 可选 `M09 ErrorCallout` | 承载报销明细（金额/发票/事由/类别/成本中心）或空间方案关键摘要；字段间靠 `12px`/`16px` 留白分组而非逐行加分割线（`VIS-003`）；编辑态平滑切入 `A04 FieldInput` |
| **O05** | `AuditTimeline` | 版本切换条（`v3 / v2 / v1`）+ 决定记录（谁、哪一版、结果、原因、时间、渠道）+ 业务角色命名文件列表 + 折叠事件日志 | 落实现实追溯契约（`IA-001`、`IA-008`、`IA-012`）；只增不改（append-only）；外部业主只看共享业务标识与面向业主的里程碑，隐藏内部节点名（`IA-011`） |
| **O06** | `WallBriefingPanel` | 房间/墙面标题（`客厅 · 东墙 · 5 个点位`）+ 高对比点位列表（中文名 + 安装高度 + 导线代号 `L1/N/PE`）+ 底部双大按钮（`[语音询问]` / `[上报现场不符]`） | 仅用于 `mode.onsite` 施工现场（`MENTAL-013`、`LAYOUT-003`）：21:1 黑白高对比、`56×56px` 热区、`16px` 间距、一次一面墙、零自由文本输入 |
| **O07** | `SpatialViewportShell` | 全视口画布（3D / 静图 / 2D 降级切换）+ 可折叠侧栏（`320–360px`：点位清单/属性）+ 角色默认图层开关（业主默认隐藏布线/符号；设计师默认全显）+ 底部决策/批注栏 | 承载空间设计全部图形交互（`SCOPE-012`~`015`）；电视 `mode.tv` 下自动剥离全部控件与报价，仅留全幅效果图 + 角落 `房间 · vN`（`VIS-009`、`LAYOUT-004`） |
| **O08** | `CliTaskBlock` | `A09` 首行（任务编号 + 状态词 + 办理人/ETA）+ 缩进键值事实 + 卡片/页面链接；TTY 下可选原地单行进度或 `❯ ` ≤ 3 选项补参 | 开发者终端统一输出块（`IA-003`、`LAYOUT-008`、`LAYOUT-009`）；`--json` 输出稳定 JSON schema；`< 80` 列自动竖排；非 TTY/管道自动剥离颜色与动画 |

---

## 6. 模板层（Templates · T01–T06）与真实实例压测（Pages & Cards）

### 6.1 六套标准页面/卡片模板

模板把组织放进 `08-layout-frames.md` 定义的网格与断框中，**只定义插槽位置、响应式规则与加载/空/错态，不含具体业务文案**：

| 编号 | 模板名 | 组成组织 | 框体与响应式约束（引用 `08-`） | 典型实例（Pages / Cards） |
| --- | --- | --- | --- | --- |
| **T01** | `IMMomentCardTemplate` | 单个 `O01 MomentCard`（或 `O02 SummaryPinCard`） | 最小宽 `280px`、最大宽 `420px`；单卡 ≤ 4 槽、≤ 2 分割线、≤ 2 嵌套；由 `Abstract Card IR` 编译到 4 渠道 | 报销确认卡、经理审批卡、到账完成卡、方案 v3 效果图确认卡、L3 待办汇总卡 |
| **T02** | `TaskDetailPageTemplate` | `O03 TaskPageHeader` + `O04 FactSheet` + `M04 ActionBar`（移动端吸底）+ `O05 AuditTimeline` | `compact`/`medium` 单栏居中 `≤ 720px`；`expanded`/`large` 可升主+辅双栏 `≤ 1120px`（右侧放发票原图/预览）；`1–10s` 用 `A08` 等比骨架屏（CLS ≤ 0.1） | 报销详情与修改页、审批穿透详情页、空间方案详情与版本对比页 |
| **T03** | `TaskListPageTemplate` | `M08 BackToChatTrigger` + 3 固定分组（`待我处理` / `我在等` / `已办完`）+ 精简 `O01` 列表项 | 单栏 `≤ 720px`；按紧迫度排序，**严禁**做成多指标仪表盘或按模块分 Tab（`IA-009`）；空态给出明确发起引导 | 「报销」场景根列表、「我的方案」小程序根列表 |
| **T04** | `SpatialWorkspaceTemplate` | `M08` + `M07`（沉浸页避让微信胶囊）+ `O07 SpatialViewportShell` + 可选 `M05 SupersededBanner` | PC 满视口编辑 + `320–360px` 侧栏；平板现场核对与批注；手机看 3D/点击提意见；电视 `mode.tv`（60/90px 过扫描安全区 + 纯画布） | 设计师 CAD 联动画布、业主 3D 方案查看与批注页、客厅电视全家共看页 |
| **T05** | `OnsiteWallTemplate` | `M08` + `O06 WallBriefingPanel` | 强制 `mode.onsite`（`20px` 边距、`24px` 区块距、`56px` 热区、`16px` 按钮距、21:1 高对比），一次只展示一面墙 | 施工安装人员「客厅 · 东墙」现场交底页 |
| **T06** | `CliTuiTemplate` | `O08 CliTaskBlock`（+ 可选底行 1 行快捷键提示） | `80–120` 列可读上限、`< 80` 列竖排、原地刷新不刷屏、长日志有界视口/备用屏退出留 1 行终态摘要 | `wb task view`、`wb task list`、`wb task watch`、`wb expense preview --dry-run` |

### 6.2 Pages & Cards 级压力测试（Brad Frost 的「真实内容检验」）

Brad Frost 强调：**模板只有在装入真实、甚至苛刻的业务内容（Pages）后，才能检验设计系统是否真正健壮** [1][2]。任何组件或模板在合并进组件库前，必须通过以下 6 组真实实例压测：

1. **最窄卡片极限（280px WhatsApp/企微）**：事由含 24 字中文 + 英文客户名 + 金额 `¥128,450.00` + 3 个 6 字按钮 → 金额不折行、按钮不截断、零横向滚动。
2. **三档预填混合态**：同卡同时含 2 个 `fact`、1 个 `inferred`（带依据）、2 个 `uncertain`（高亮）+ 1 条政策超标警告 → 用户 3 秒能分清哪两项必须核对，且静默 `[提交]` 被阻塞。
3. **版本替代态（v4 替代 v3）**：带空间效果图的旧 Decide 卡切到 `superseded` → 彩色头部撤灰、首行出现「已由 v4 替代」、旧图降权 `0.60`、决定按钮消失、`[查看 v4]` 成为唯一可点焦点、正文对比度仍 ≥ 4.5:1。
4. **多通道降级态**：4G 弱网下 3D 加载超时（> 5s）→ 自动回落为多角度静图 → 2D 平面 + 点位清单，底部 `[确认方案]` / `[提意见]` 仍完整可用。
5. **物理极端态**：`mode.onsite`（强光 + 手套，200% 字号放大不遮挡）与 `mode.tv`（3 米远 1080p，60/90px 过扫描安全区内无裁切、零报价露出）。
6. **开发者极端态**：`NO_COLOR=1` + 68 列窄终端 + 管道重定向（`wb task list --json | jq`）→ 零 ANSI 转义符、零交互挂起、中英混排对齐无错位。

---

## 7. 跨宿主组件能力映射总表

下表回答研发最常见的问题：**「同一个逻辑组件，在不同宿主上到底该怎么渲染？」**

| 逻辑组件 | 自有页面（Web / 飞书网页 / 小程序） | 飞书 Card JSON 2.0 | WhatsApp Cloud API | 企业微信模板卡片 | CLI / TUI |
| --- | --- | --- | --- | --- | --- |
| `M01 LocationLine` | `caption 12px` 顶部中性行 | `body.elements[0]` `notation` (12px) | Body 首行纯文本（如 `报销 · EXP-261210-0042`） | `source.desc` | 首行：`EXP-261210-0042` |
| `M02 StatusBadge` | 6px 圆点/24px 轮廓图标 + 浅底微标 | `header.template` 5 语气色 + 头部标签 | 首行单色符号（`●`/`✓`/`!`）+ 状态词 | 副标题/强调标签 + 文本 | ANSI 16 色（可关闭）+ 单色符号 + 状态词 |
| `M03 PrefillField` | 分层样式（事实/依据/橙色高亮+图标） | `column_set` / `markdown`（存疑用 `<font color='orange'>` +「待核对」） | 结构化键值行（存疑前缀 `! 待核对：`） | `horizontal_content_list`（存疑标明「待核对」） | 缩进键值行（存疑前缀 `! `） |
| `M04 ActionBar` | 底部按钮组（≤ 3，主深靛蓝） | 底部 `column_set` 按钮（≤ 3，宿主原生色） | Reply Buttons（≤ 3，≤ 20 字符；外链走二次 `cta_url`） | `button_interaction`（≤ 3 + `replace_text`） | **业务决定禁执行**（打印接力链接）；运维动作走 TTY 确认 |
| `M05 SupersededBanner` | 灰底顶条 + `[查看 vN]` 按钮 | 原地 `PATCH`：`header.template: "grey"` + 首行 + `[查看 vN]` | 新发一条收口/升版消息 + `cta_url`（重击旧钮温和回复） | 消费 `response_code` 原地替换（失效则发新卡） | 提示 `superseded -> vN` + 新版链接 |
| `M06 RenderMediaCard` | `aspect-ratio` 静图 + 角落版本标 | `img`（`preview: true`）+ 标题版本号 | Image Header + Body 版本号 | `news_notice` `card_image` | **不渲染图像**；输出路径/URL（`--web`） |
| `M07 BreadcrumbTrail` | 单行面包屑（≤ 3 层） | ❌（卡片无面包屑，用 `M01`） | ❌（用 `M01`） | ❌（用 `M01`） | 仅在 `--verbose` 或对象路径中展示 |
| `M08 BackToChatTrigger` | 固定顶栏（小程序默认原生栏下 40px 条） | ❌（已在对话内） | Flow 关闭回会话 / Web 用 `wa.me` | 应用内返回 | ❌（不适用） |
| `M10 ConfirmDialog` | S2 浮层模态框 | 原生 `confirm` 对象 | 二次 Reply Buttons 确认 | 二次 `button_interaction` | TTY 交互明示对象+数量+环境（非 TTY 需显式 flag） |

---

## 8. 规范规则（COMP-001 ~ COMP-009）

### `COMP-001` · 五级原子层级与严格单向依赖 — **MUST**
- **规则**：组件库必须按 `Tokens → Atoms (A) → Molecules (M) → Organisms (O) → Templates (T)` 五级分层组织，保持严格单向依赖：高层组件只能由低层组件与令牌组合而成；禁止原子反向引用分子/组织，禁止组织跨层硬编码未登记的视觉样式。
- **理由**：确保一处令牌或原子修正（如对比度、圆角、热区、现场模式）自动透传全站，避免「复制粘贴微调」导致设计债失控 [1][5]。
- **反例**：报销审批页里单独手写一个带硬编码 `#1E40AF` 和 `10px` 圆角的提交按钮，绕过 `A01 ActionButton`。
- **适用**：自有页面（Web / 微信小程序 / 飞书网页应用）；组件代码库与 Figma 库。

### `COMP-002` · 跨宿主组件映射门禁 — **MUST**
- **规则**：任何拟纳入 IM 卡片的分子或组织，必须与 `Abstract Card IR`（`CHANNEL-001`）对齐，并在文档中明确声明其在**飞书 JSON 2.0、WhatsApp Cloud API、企业微信模板卡片**中的原生映射或降级形态；无法在最受限渠道（WhatsApp）表达等价语义的交互，禁止进入通用卡片组件，必须下沉至自有页面模板（`T02`/`T04`）。
- **理由**：从组件层锁死 `SCOPE-003`（按最受限渠道设计）与 `PRIN-005`（跨端同语义），防止设计系统退化为「飞书专属组件库」。
- **反例**：设计一个带嵌入式拖拽滑块和 5 个折叠标签页的通用卡片组织，上线 WhatsApp 时完全无法表达。
- **适用**：全渠道（飞书 / WhatsApp / 企业微信 / 微信小程序）；全终端。

### `COMP-003` · 原子零硬编码与多模式自动响应 — **MUST**
- **规则**：所有原子（`A01`–`A10`）必须 100% 绑定 `tokens/surface.json`、`color.json`、`typography.json` 与 `spacing.json` 的语义令牌，禁止硬编码色值、字号、间距或圆角；且必须无须改写业务代码即可自动响应亮/暗模式、`mode.onsite`、`mode.tv`、`mode.watch` 与 `NO_COLOR`。
- **理由**：把多终端与多环境的视觉适配收口在令牌层，让业务研发只关注语义与数据 [5]。
- **反例**：为了给施工现场做大按钮，复制出一套 `OnsiteActionButton` 分支组件并把字号写死为 `18px`。
- **适用**：全终端（手机 / PC / 平板 / 电视 / 手表 / CLI）。

### `COMP-004` · 核心业务分子不可变语义 — **MUST**
- **规则**：四大核心业务分子必须守住以下不可变契约，调用方不可通过 props 覆写破坏：
  1. `M01 LocationLine` 始终为顶边第三阶纯文本（12px、中性色、无胶囊底色，`VIS-005`）；
  2. `M02 StatusBadge` 仅接受 5 种视觉语气，禁止提供「实心按钮化」变体，且禁止放入 `M04 ActionBar`（`VIS-006`）；
  3. `M03 PrefillField` 对金额、币种、收款人/账户、对外接收方强制禁用 `inferred` 档（仅允许 `fact` 或 `uncertain`），`uncertain` 态必须阻断静默提交（`MENTAL-002`）；
  4. `M05 SupersededBanner` 激活时强制移除/禁用决定按钮、正文使用不透明 AA `textReceded`、仅保留 `[查看 vN]`（`VIS-007`）。
- **理由**：将最容易被业务需求「顺手改坏」的信任与可理解性规则写进组件类型约束，把规范变成编译期/运行期护栏。
- **反例**：给 `M02 StatusBadge` 加上 `variant="solid-button"` 以便在卡片底部凑齐视觉对称；或允许金额字段传 `tier="inferred"`。
- **适用**：全渠道；全终端。

### `COMP-005` · 动作栏与按钮状态机不变量 — **MUST**
- **规则**：`M04 ActionBar` 必须在接口层限制最多接收 **3 个动作**（至多 1 `primary` + 2 `secondary`），按钮文案校验来自 `IA-006` 动作词表与长度上限（≤ 6 汉字 / ≤ 20 英文）；`A01 ActionButton` 必须内置 `default → loading → locked/disabled` 完整状态机，在点击后毫秒级进入锁定态防止重复提交与幽灵按钮（`MENTAL-003`、`MENTAL-007`）。
- **理由**：把 `VISION-002`、`VISION-003` 与幂等防抖收口在统一动作栏组件中，避免每个页面重复踩坑。
- **反例**：页面自己用 `div` 拼 4 个按钮，点击「批准」后既不置灰也不转 `loading`，经理连点两次触发报错。
- **适用**：全渠道；全终端（含手表 ≤ 2 动作子集）。

### `COMP-006` · 声明式有限插槽（Slots）组合与反膨胀 — **SHOULD**
- **规则**：`O01 MomentCard` 与 `T01`–`T05` 模板应采用**固定命名插槽**（如 `location`、`header`、`body`、`footer`）进行组合，而非在组件顶层堆砌几十个互斥的布尔开关（如 `showDivider2`、`hasSubtitleBadge`、`isCompactRender`）；严禁在 `body` 插槽内再嵌套另一张 `O01 MomentCard`（守住 `VIS-003` ≤ 2 层嵌套）。
- **理由**：Nathan Curtis 的设计系统实践表明，有限插槽既保证扩展性，又把视觉结构与层级锁在安全边界内 [3]。
- **反例**：`MomentCard` 膨胀出 42 个可选 props，不同开发者拼出 8 种互不兼容的卡片排版。
- **适用**：自有页面组件库与 Abstract Card IR Schema。

### `COMP-007` · 媒体与骨架原子布局稳定性 — **MUST**
- **规则**：`A07 MediaFrame`、`M06 RenderMediaCard` 与 `A08 SkeletonBlock` 必须强制要求调用方声明 `aspect-ratio`（或固定尺寸），确保图片加载与骨架切换期间 **CLS ≤ 0.1**（`LAYOUT-007`）；`M06` 禁止在效果图中央叠加文字、渐变或装饰框（`VIS-009`）。
- **理由**：防止图片或骨架撑开高度导致底部 `[确认方案]` / `[批准]` 按钮在用户指尖跳走引发误操作。
- **反例**：不设高度的 `<img>` 加载完把下方按钮顶飞 240px，用户本想点「提意见」却误点成「确认方案」。
- **适用**：自有页面（Web / 微信小程序 / 飞书网页应用）；空间设计与发票预览。

### `COMP-008` · 真实极端数据压测（Page / Card 级验收）— **SHOULD**
- **规则**：任何共享分子、组织或模板在发布前，应使用 §6.2 的 6 组真实极端数据实例（280px 窄卡、超大金额与超长中英混排、三档预填混合、旧版退让、4G 降级、`mode.onsite`/`mode.tv`/`NO_COLOR`）完成视觉与交互验收，禁止仅用「张三 · ¥100」类理想占位符通过评审。
- **理由**：Atomic Design 的第五级（Pages）正是用来反向校准原子与模板的真实压力场 [1][2]。
- **反例**：设计稿里所有标题都是 4 个汉字、金额都是 3 位数，上线遇到 `¥1,284,500.00` 与长项目名直接撑破卡片。
- **适用**：全部组件与模板的研发与设计验收流程。

### `COMP-009` · 组件准入（三次复用）与废弃治理 — **SHOULD**
- **规则**：新组件升格为全局共享分子/组织应满足「**跨场景或跨端复用 ≥ 2 次**」且不与现有清单职责重叠；单一场景的一次性业务块留在业务模块内部，不得污染共享库。若组件被替代，必须标注 `Deprecated` 并给出迁移目标与过渡期，禁止静默删除。
- **理由**：防止组件库演变成无人敢删的垃圾场，同时保持跨场景（报销、空间设计及后续场景）的高复用率。
- **反例**：把「客厅吊顶灯带参数专属计算条」直接加进全局原子库，导致组件列表迅速膨胀。
- **适用**：设计系统治理（Figma 与代码库）。

---

## 9. 参考资料

1. Brad Frost, *Atomic Design — Chapter 2: Atomic Design Methodology (Atoms, Molecules, Organisms, Templates, Pages)*: https://atomicdesign.bradfrost.com/chapter-2/
2. Brad Frost, *Atomic Design (Original Essay, 2013)* & *From Template to Atoms (2023)*: https://bradfrost.com/blog/post/atomic-web-design/ · https://bradfrost.com/links/post/from-template-to-atoms/
3. Nathan Curtis, *Slots in Design Systems (2025)*: https://nathanacurtis.substack.com/p/slots-in-design-systems
4. Brad Frost, *Atomic Design — Chapter 3: Tools of the Trade (Pattern Libraries & Style Guides)*: https://atomicdesign.bradfrost.com/chapter-3/
5. Martin Fowler, *Design Token-Based UI Architecture (2024)*: https://martinfowler.com/articles/design-token-based-ui-architecture.html
6. 本规范上游基线：`docs/ux-spec/04-information-architecture.md`（对象模型与动作词表）、`05-visual-language.md`（三层表面与 5 语气）、`06-color.md`、`07-typography-iconography.md`、`08-layout-frames.md`、`09-channel-adapters.md`（Abstract Card IR）与 `tokens/*.json`。

---

## 变更记录

| 轮次 | 日期 | 人格 | 变更摘要 |
| --- | --- | --- | --- |
| R12 | 2026-12-10 | Brad Frost（Atomic Design） | 初版：建立 Tokens → Atoms (`A01`–`A10`) → Molecules (`M01`–`M10`) → Organisms (`O01`–`O08`) → Templates (`T01`–`T06`) 五级组件清单与 Pages/Cards 6 组真实极端数据压测标准；给出自有页面 / 飞书 / WhatsApp / 企微 / CLI 跨宿主映射表；确立 `COMP-001`~`009`。 |
