# 15 · 动效原则、时长曲线、加载与过渡（Motion, Timing & Transitions）

> **主导人格**：动效设计师（Productive Motion & Spatial Continuity 视角）
> **宣言**：「好的企业动效从不抢戏，也从不拖慢你半拍。它像精密机械表里的游丝——用 100 毫秒告诉你手指已经落稳，用平滑的过渡把目光引向新状态，用克制的呼吸安抚 10 秒以内的等待；一旦动效拿掉后信息就会丢失，或动效挡住了下一秒的点击，它就根本不该存在。」

---

## 1. 设计目标与定位：生产型动效（Productive Motion）

企业工作台每天承载高频、重复、带资金或工程责任的任务——员工 20 秒拍票提交、经理 2 分钟连批 10 单、设计师反复开关布线图层、业主 3 秒对比客厅效果图。这决定了本规范采用 **生产型动效（Productive Motion）**[2][3]，而非消费娱乐产品的「表演型动效」：

1. **有因果，不表演**：每一次动效必须完成至少一项认知任务——① 确认输入已被接收（`EVENT-003` ≤ 100ms）；② 建立空间因果与连续性（元素从哪来、旧卡退到哪去）；③ 平滑管理 200ms–10s 内的等待预期。纯装饰性弹跳、入场瀑布流、报销成功撒彩带一律禁止（`VIS-001`）。
2. **高频要快，全程可中断**：常规 UI 过渡控制在 `100ms–320ms`（硬上限 `400ms`），退场快于入场；用户随时连点、滑动、按 `Esc` 或 `Ctrl+C` 时，动画必须立即反转或让位，绝不锁死输入。
3. **无动效亦可 100% 理解**：动效是状态的增强层，不是唯一载体。在宿主 IM 卡片（飞书 / 企业微信 / WhatsApp 零自定义动效）、系统开启「减弱动态效果」（`prefers-reduced-motion`）、施工现场模式（`mode.onsite`）与非 TTY 终端管道下，界面在静态帧上依然完整自解释。

> **令牌单一数据源**：本章所有时长、缓动曲线、行为时间预算、位移上限、物理/无障碍模式覆写与性能底线均沉淀在 [`tokens/motion.json`](../../tokens/motion.json)，其 `mode.*` 键名（`mode.onsite`、`mode.tv`、`mode.watch`、`mode.reducedMotion`、`mode.hostIm`、`mode.cli`）与 `color.json`、`typography.json`、`spacing.json` 严格对齐。

---

## 2. 时长阶梯、缓动曲线与行为时间预算

### 2.1 五阶语义时长（`tokens/motion.json` → `duration.*`）

借鉴 Material Design 3 Standard Motion [1] 与 IBM Carbon Productive Motion [2]：移动距离越小、触发越频繁的控件越快；离场（Exit）永远比入场（Enter）快约 30%，让用户的注意力立刻回到剩余内容。

| 令牌 | 数值 | 典型用途 | 对应上游规则 |
| --- | --- | --- | --- |
| `duration.instant` | `0ms` | 直接操纵跟手（拖拽、滑杆对比）、宿主 IM 卡片状态刷新、减弱动态下的空间瞬切、非 TTY CLI 输出 | `CHANNEL-002`/`005`/`007`、`LAYOUT-009` |
| `duration.micro` | `100ms` | 按钮按压反馈与锁定（`A01`）、焦点环显隐、勾选/单选切换、状态点切换、表单改对后即时消错 | `EVENT-003`、`INPUT-008` |
| `duration.short` | `150ms` | `S2` 浮层/弹窗关闭（退场）、错误提示展开/收起、状态徽标更新、Tab 指示条、减弱动态纯透明度淡入淡出 | `INPUT-009`、`MOTION-008` |
| `duration.medium` | `240ms` | `M10 ConfirmDialog` / 底部抽屉入场、撤销条（Undo）入场、表单条件字段渐进披露、旧卡 `superseded` 退让、CAD 图层显隐 | `EVENT-006`、`VIS-007`、`INPUT-005` |
| `duration.long` | `320ms` | 移动端原票灯箱展开/收起、空间效果图版本切换/安装前后交叉淡化、TV 共看换图、提交报错平滑滚至首错、3D 相机复位 | `INPUT-004`/`009`、`SCOPE-013` |
| `duration.ceiling` | `400ms` | **单次常规 UI 过渡硬上限**（循环型加载指示器除外）；任何超过 `400ms` 的常规界面动画均视为迟滞 | — |

### 2.2 四条标准贝塞尔曲线（`tokens/motion.json` → `easing.*`）

工作台严格执行**零过冲（Zero Overshoot / Zero Bounce）**：所有控制点 $y \in [0, 1]$，拒绝橡皮筋回弹带来的轻浮感与定位误差。

| 令牌 | Cubic-Bezier 数值 | 物理直觉 | 适用场景 |
| --- | --- | --- | --- |
| `easing.standard` | `[0.2, 0, 0, 1]` | 轻快起步、长尾稳停 | 屏幕内状态变化、展开/收起、图层切换、灯箱缩放、相机复位 |
| `easing.enter` | `[0, 0, 0.2, 1]`（Decelerate） | 瞬时出现、平稳落位 | `S2` 弹窗/抽屉入场、撤销条入场、错误提示出现、`M05` 横幅滑入 |
| `easing.exit` | `[0.3, 0, 1, 1]`（Accelerate） | 干脆加速撤离 | 关闭弹窗/灯箱、消错、旧动作栏退场、收起折叠区 |
| `easing.linear` | `[0, 0, 1, 1]` | 匀速推进 | **仅限**确定性进度条推进、1–10s 旋转加载器（`900ms`）、骨架屏微光（`1600ms`） |

### 2.3 行为时间预算收口（`tokens/motion.json` → `timing.*`）

将前序章节分散的感知与交互时间阈值统一收口为可引用令牌，确保设计与前端代码共用同一套时钟：

| 令牌 | 数值 | 来源规则 | 行为含义 |
| --- | --- | --- | --- |
| `timing.localFeedbackMax` | `100ms` | `EVENT-003` | 点击/输入后本地视觉回执上限 |
| `timing.skeletonDelay` | `200ms` | `LAYOUT-007`、`EVENT-003` | 显示 `A08 SkeletonBlock` 前的防闪宽限期（`< 200ms` 载完直接出内容） |
| `timing.asyncValidationDebounce` | `400ms` | `INPUT-008` | 远程字段校验（如验真/查重）防抖下限 |
| `timing.systemReceiptMax` | `1000ms` | `EVENT-003`、`MENTAL-005` | 系统首帧回执目标上限（飞书回调硬限 `3s`） |
| `timing.autoDraftDebounce` | `2000ms` | `INPUT-010` | 表单自动草稿保存最大防抖间隔 |
| `timing.inlineProgressMax` | `10000ms` | `EVENT-003`/`004`、`LAYOUT-007` | 骨架屏与原地转圈上限，超时必须停转并转入异步释放 |
| `timing.undoWindowMin` | `10000ms` | `PRIN-003`、`EVENT-006` | 非模态撤销条最小停留时间（悬停/聚焦即暂停倒计时） |

---

## 3. 加载与进度动效编排（0.1s / 1s / 10s 状态机）

承接 `EVENT-003`/`004` 与 `LAYOUT-007`，加载动效不是无限旋转的遮罩，而是随等待时长平滑降级的四段状态流：

```mermaid
flowchart LR
    T0["0 – 200ms<br/>零加载态"] -->|"数据已达"| DONE["直接呈现<br/>0ms 瞬切 / 100ms 稳态"]
    T0 -->|"超过 200ms<br/>(timing.skeletonDelay)"| T1["200ms – 10s<br/>原地非模态加载"]
    T1 -->|"页面级"| SK["A08 等比骨架屏<br/>1600ms 微光 · aspect-ratio 锁定"]
    T1 -->|"控件级 / 阶段已知"| SP["A01 loading 锁态 (900ms)<br/>或确定性线性进度条"]
    SK & SP -->|"数据到达"| IN["150ms 淡入真实内容<br/>CLS <= 0.1"]
    SK & SP -->|"超过 10s<br/>(timing.inlineProgressMax)"| T2["240ms 平滑转异步<br/>停止转圈/骨架 · 显示 ETA + 后台通知"]
```

- **禁止快载闪烁**：请求在 `200ms` 内返回时绝不闪现骨架屏或转圈，直接渲染最终视图。
- **优先确定性进度**：凡后端可回报阶段（如「解析图纸 1/3 → 布线 2/3 → 渲染 3/3」）或百分比（文件上传、批量导入）的任务，**MUST** 使用线性进度条（`easing.linear` 平滑插值，禁止假造 99% 卡死），而非不定旋转转圈。
- **骨架屏克制呼吸**：`A08 SkeletonBlock` 微光扫过周期设为 `1600ms`（`loop.skeletonShimmerCycle`），明度差控制在低对比（≤ 6% 亮度差），避免大面积高对比闪烁引起视觉疲劳；数据就绪后以 `150ms` 纯透明度交叉淡入，容器高度与媒体 `aspect-ratio` 严格锁死（`CLS ≤ 0.1`）。
- **10 秒必停转**：超过 `10s` 后必须停止所有旋转与微光动画（同时满足 WCAG 2.2 SC 2.2.2 避免无控长时动态干扰 [5]），以 `240ms` 切换至诚实的「后台处理中 · 预计 X 秒 · 好了通知你」静态卡片并释放用户。

---

## 4. 核心场景过渡规范

### 4.1 卡片状态跃迁与旧卡退让（`M04` / `M05` / `VIS-007`）

| 跃迁场景 | 自有页面（Web / 小程序 / 飞书网页应用） | 宿主 IM 卡片（飞书 / 企微 / WhatsApp） |
| --- | --- | --- |
| **按钮点击 `default → loading → locked`** | `≤ 100ms`（`micro`）按钮切 `loading` 并锁宽防抖动；动作完成后 `150ms`（`short`）切为静态 `locked` 态与已办标签，零布局跳动 | 依赖宿主回调锁卡（飞书 `≤ 3s` 更新 + `toast`、企微 `replace_text`、WhatsApp 新消息收口），零自定义动画 |
| **旧卡退让 `active → superseded`** | `M05 SupersededBanner` 以 `240ms` `enter` + `8px` 微滑入顶部；头色与旧效果图平滑过渡至中性灰与 `opacity.receded (0.60)`（`240ms`）；旧决策按钮 `150ms` `exit` 退场，仅保留 `[查看 vN]` 保持 100% 清晰 | 宿主原地替换卡片（飞书/企微）或新卡注明替代关系（WhatsApp），静态帧直接呈现退让态（`COMP-005`） |
| **状态语气变化（如 `working → positive`）** | `M02 StatusBadge` 图标与底色 `150ms` 交叉淡化，绝不放大跳动抢夺焦点 | 宿主刷新卡片头部模板色与状态文案 |

### 4.2 `S2` 浮层、原票灯箱与撤销条（`VIS-002` / `EVENT-006` / `INPUT-004`）

- **确认弹窗 `M10 ConfirmDialog` 与操作表**：遮罩层 `150ms` 淡入；弹窗主体 `240ms` `enter`（`opacity: 0 → 1` + 微缩放 `0.96 → 1`，移动端底部抽屉则 `translateY(16px → 0)`）；关闭时统一 `150ms` `exit`，绝不拖延用户返回主流程。
- **原票灯箱（移动端 `INPUT-004`）**：点击缩略图以 `320ms` `standard` 平滑展开全屏可缩放视图；支持下滑手势 1:1 跟手中断关闭（`0ms` 延迟），松手后 `150ms` 收口；关闭后原表单滚动位置与输入焦点 100% 保持。
- **非模态撤销条（`EVENT-006`）**：`240ms` `enter` + `8px` 上移入场，底部附 2px 线性倒计时条（`≥ 10s`，`easing.linear`）；鼠标悬停或键盘聚焦时倒计时**立即暂停**，点击 `[撤销]` `100ms` 响应并 `150ms` `exit`。

### 4.3 表单校验、渐进披露与滚动聚焦（`INPUT-005`/`008`/`009`）

- **字段级报错与消错**：`onBlur` 触发错误时，错误提示与 `tone.caution.danger` 描边以 `150ms` `enter` 在字段正下方展开；**严禁使用左右抖动（Shake）动画**——抖动会干扰视力与前庭敏感用户，且与企业工作台冷静气质冲突。用户把值改对的瞬间，`100ms`（`micro`）立即消错并切入正向验真图标。
- **多错提交滚动聚焦**：按 `INPUT-009` 在顶部显示 1 行错误摘要后，以 `320ms` 平滑滚动将第 1 个错误字段带入视口中上部并立即激活焦点环（`prefers-reduced-motion` 下改为 `scroll-behavior: auto` 瞬切）。
- **条件/高级字段披露**：勾选或切换类别触发新字段时，`240ms` `standard` 淡入展开、收起用 `150ms` `exit`，严禁把用户当前注视的视口顶部推飞。

### 4.4 空间视图、图层切换与渲染对比（衔接 R17a/R17b）

- **直接操纵零滞后（`0ms`）**：CAD/3D 画布的鼠标/触控缩放、平移、旋转，以及「安装前后」对比滑杆拖动，必须保持 `0ms` 延迟 1:1 跟手，松手后不附加夸张惯性滑行（避免施工/设计精准对位跑偏）。
- **布线图层与墙体透视**：开启/关闭强弱电图层、切换墙体透视或高亮工地当前一面墙的点位时，采用 `240ms` `standard` 纯透明度渐变，底层户型轮廓与坐标系纹丝不动。
- **版本对比与家庭电视共看（`mode.tv`）**：业主在手机或 3 米外客厅电视（`mode.tv`）切换房间效果图或 `v2 ⇄ v3` 方案时，采用 `320ms` 交叉淡化（cross-fade），**严禁大面积全屏横滑视差**（大屏广视角横滑极易诱发前庭眩晕 [4]）。
- **3D 相机复位与 4G 降级**：点击「复位视角」或切换预设房间锚点时使用 `320ms` `standard` 相机过渡（`prefers-reduced-motion` 下瞬切）；4G 下 3D 加载超时（`> 5s`，`SCOPE-014`）自动降级为静态渲染图时，以 `240ms` 淡入静态图并立刻移除 3D 转圈。

---

## 5. 无障碍减弱动态、物理模式与性能守门

### 5.1 尊重 `prefers-reduced-motion`（WCAG 2.2 SC 2.3.3 & SC 2.2.2）

系统开启「减弱动态效果」（iOS/macOS Reduce Motion、Android Remove Animations、Windows 关闭动画）并非意味着「砍掉所有反馈」，而是**移除引发前庭不适的空间运动，保留清晰的状态切换**[4][5]：

| 常规动效 | `prefers-reduced-motion: reduce` 降级策略（`mode.reducedMotion`） |
| --- | --- |
| 弹窗/抽屉位移 + 缩放（`240ms`） | 取消 `translate`/`scale`，改为 `150ms` 纯透明度淡入淡出（或 `0ms` 瞬切） |
| 空间版本切换 / 3D 相机飞行（`320ms`） | 取消相机飞行与横滑，改为 `150ms` 交叉淡化或 `0ms` 瞬切视角 |
| 多错提交平滑滚动（`320ms`） | `scroll-behavior: auto` 瞬切至首个错误字段并聚焦 |
| 骨架屏微光扫过（`1600ms`） | 关闭扫光动画（`skeletonAnimation: "none"`），改为静态低对比占位块 |
| 旋转加载器（`900ms`） | 改为静态进度文本 + 确定性进度条（或低频步进更新） |
| 视差 / 自动轮播 / 闪烁 | 彻底禁止；常规模式亦严守 WCAG 2.2 SC 2.3.1（`≤ 3 次/秒` 闪烁上限）[5] |

### 5.2 多终端与物理模式降级矩阵

| 模式 / 表面 | 令牌键 | 动效策略 |
| --- | --- | --- |
| **宿主 IM 卡片** | `mode.hostIm` | `0ms` 自定义动效；100% 服从飞书/企微/WhatsApp 原生卡片刷新与锁态 |
| **施工现场模式** | `mode.onsite` | 位移 `0ms`、状态切换 `≤ 100ms`、关闭骨架微光，保强光下高反差立辨与省电 |
| **电视共看模式** | `mode.tv` | 仅 `320ms` 效果图交叉淡化，禁横滑/缩放视差，保持零控件纯粹画布 |
| **手表端** | `mode.watch` | `≤ 150ms` 确认反馈 + 触觉震动，**严禁无限转圈**（`EVENT-003`） |
| **开发者 CLI / TUI** | `mode.cli` | 仅 TTY 下 `100ms` 节流原地重绘进度（不刷屏）；非 TTY、管道、CI 或 `NO_COLOR` 下强制 `0ms` 零动画纯文本 |

### 5.3 渲染性能与零布局偏移守门

遵循浏览器合成线程最佳实践 [6]：所有连续过渡动画**仅允许动画化 GPU 合成属性（`transform`、`opacity`）**，严禁对 `width`、`height`、`top`、`left`、`margin`、`padding` 执行逐帧补间，守住 60fps 帧预算（`16.7ms/帧`）与 `CLS ≤ 0.1`（`LAYOUT-007`）。

---

## 6. 规则清单（`MOTION-001` ~ `MOTION-009`）

### `MOTION-001` · 生产型动效、零装饰零过冲与全程可中断 — **MUST**
- **规则**：工作台动效必须遵循生产型原则：每处动效必须服务于「输入确认、空间因果或等待管理」三者之一，严禁纯装饰动画（撒花彩带、列表入场瀑布流、呼吸光晕、`VIS-001`）与卡通弹性过冲（bounce/overshoot，贝塞尔控制点 $y \in [0, 1]$）。所有过渡动画必须**全程可中断**——用户再次点击、滑动或取消时动画立即反转或让位，绝不阻断输入；关闭全部动效后界面状态仍须 100% 可理解。
- **理由**：企业用户每天高频重复审批、报销与审图，表演型动画与不可中断锁屏会直接拉高认知负荷与操作耗时 [2][4]。
- **反例**：报销提交成功后全屏播放 1.5 秒礼花动画且无法点击关闭；或底部抽屉弹出 300ms 期间拦截用户的首次点击。
- **适用**：自有页面（Web / 小程序 / 飞书网页应用）；手表/平板/PC/电视。

### `MOTION-002` · 五阶时长、四条曲线与统一行为时间令牌 — **MUST**
- **规则**：所有动效时长、缓动曲线与交互等待阈值必须引用 [`tokens/motion.json`](../../tokens/motion.json) 语义令牌（`duration.instant 0ms` / `micro 100ms` / `short 150ms` / `medium 240ms` / `long 320ms`；`easing.standard` / `enter` / `exit` / `linear`；`timing.*`），严禁在组件中硬编码任意毫秒数或随意曲线。单次常规 UI 过渡 **MUST NOT 超过 `400ms`**，且退场时长必须短于对应入场时长（如入场 `240ms`、退场 `150ms`）。
- **理由**：统一的时长与曲线模数是跨端「同一灵魂」（`PRIN-005`）的时间维度体现，并与 `EVENT-003`、`LAYOUT-007`、`INPUT-008`/`010` 保持单一数据源 [1][7]。
- **反例**：报销弹窗退场用 `600ms ease-in-out` 慢吞吞关闭，而同页另一个折叠面板用 `50ms linear` 突变。
- **适用**：自有页面与共享组件库；全端。

### `MOTION-003` · 加载与进度动效节奏（`< 200ms` / `200ms–10s` / `> 10s`） — **MUST**
- **规则**：严格按 `timing.*` 三段控制加载动效：① `< 200ms`（`timing.skeletonDelay`）内完成的加载不显示骨架屏或转圈，直接呈现内容；② `200ms–10s` 期间，页面级加载使用等比 `A08 SkeletonBlock`（低对比微光 `1600ms`，就绪后 `150ms` 淡入且 `CLS ≤ 0.1`），已知阶段/比例任务优先用 `linear` 确定性进度条，局部按钮原地切 `loading` 锁态（`900ms` 轻旋或静态提示）；③ 超过 `10s`（`timing.inlineProgressMax`）必须停止所有骨架微光与旋转动画，以 `240ms` 切换为后台异步状态 + ETA 并释放用户（`EVENT-003`/`004`、`LAYOUT-007`）。
- **理由**：防止快载闪烁、降低等待焦虑、避免超长无控动画违反 WCAG 2.2 SC 2.2.2 [5]。
- **反例**：接口 80ms 就返回，页面却闪了一下骨架屏；或空间渲染耗时 45 秒，页面一直播放骨架扫光和转圈不放人走。
- **适用**：自有页面（Web / 小程序 / 飞书网页应用）；手机 / 平板 / PC / 手表（手表额外禁无限转圈）。

### `MOTION-004` · 卡片状态跃迁与旧卡退让过渡 — **MUST**
- **规则**：`A01`/`M04` 按钮点击后必须在 `≤ 100ms`（`duration.micro`）内进入 `loading` 锁态并保持宽度稳定，动作落定后 `150ms` 切入 `locked` 态。在自有页面中，任务卡片变为 `superseded` 时，`M05 SupersededBanner` 以 `240ms` `enter` + `≤ 8px` 微滑入顶部，旧头色与旧版效果图平滑退让至中性灰与 `opacity.receded (0.60)`（文字仍用不透明 AA `textReceded`），旧决策按钮 `150ms` `exit` 退场、仅留 `[查看 vN]`；在宿主 IM 卡片中则走零自定义动效降级（`mode.hostIm`），由原生卡片更新直接呈现等价静态态。
- **理由**：让用户一眼看清「点中了、已锁稳、旧版本已退位」，同时避免飞书/企微/WhatsApp 与自有页出现行为割裂（`VIS-007`、`COMP-005`、`CHANNEL-001`）。
- **反例**：点击 `[批准]` 后按钮文字变「审批中…」导致整排按钮宽度撑开折行跳动；或旧版方案卡突然整张消失让用户不知去向。
- **适用**：自有页面与宿主 IM 卡片（零动效降级）；手机 / 平板 / PC。

### `MOTION-005` · `S2` 浮层、原票灯箱与撤销条过渡 — **MUST**
- **规则**：`M10 ConfirmDialog` 与底部操作表入场采用 `240ms` `enter`（遮罩 `150ms` 淡入，主体微缩放 `0.96 → 1` 或 `≤ 16px` 纵移），退场采用 `150ms` `exit`。移动端原票灯箱（`INPUT-004`）以 `320ms` `standard` 展开，支持跟手下滑中断关闭且关闭后 100% 保持原表单焦点与滚动位。非模态撤销条（`EVENT-006`）以 `240ms` `enter` + `≤ 8px` 入场，带 `≥ 10s` 线性倒计时指示条并在悬停/键盘聚焦时暂停倒计时。
- **理由**：微位移与快退场既交代了 `S2` 浮层的空间层级，又绝不拖慢审批与核票节奏。
- **反例**：确认弹窗从屏幕底部飞越整个视口并弹性回弹 500ms；或用户把鼠标移到撤销条上准备点 `[撤销]` 时倒计时仍走完消失。
- **适用**：自有页面（Web / 小程序 / 飞书网页应用）；手机 / 平板 / PC。

### `MOTION-006` · 表单校验、渐进披露与滚动聚焦动效 — **MUST**
- **规则**：字段级校验报错（`INPUT-008`/`009`）必须以 `150ms` `enter` 在输入框正下方平稳展开，用户修正合法后 `100ms`（`micro`）立即消错并切换正向验真态，**严禁使用左右抖动（Shake）动画**。多错提交时，以 `320ms` 平滑滚动将首个错误字段移入可视区并立即可见焦点环（减弱动态下改为瞬切）。条件/高级字段披露采用 `240ms` `standard` 展开、`150ms` `exit` 收起，不顶飞视口顶部锚点。
- **理由**：抖动动画对前庭敏感与低视力用户不友好且徒增压迫感；平滑展开与快速消错落实「早奖励、晚惩罚」（`INPUT-008`）。
- **反例**：金额格式有误时整行输入框剧烈左右摇晃 600ms；或展开「差旅城市」条件字段时页面突然跳回顶部。
- **适用**：自有页面与支持原生表单的渠道（宿主原生表单按宿主默认）；手机 / 平板 / PC。

### `MOTION-007` · 空间效果图、图层与 3D 视口过渡 — **SHOULD**
- **规则**：CAD/3D 画布的缩放、平移、旋转与安装前后对比滑杆等直接操纵必须保持 `0ms` 输入滞后（1:1 跟手，无夸张惯性滑行）；布线图层显隐、墙体透视与工地单墙高亮采用 `240ms` `standard` 纯透明度渐变且底层坐标零跳动；效果图版本切换（`v2 ⇄ v3`）、3D 相机复位与客厅电视共看（`mode.tv`）切换画面采用 `320ms` 交叉淡化（cross-fade），**严禁大屏横滑视差**；4G 下 3D 超时（`> 5s`）降级静态图时以 `240ms` 平滑淡入并移除转圈。
- **理由**：保证设计师精准对位不飘移、业主与家庭成员在手机和 3 米外电视上舒适对比效果图不眩晕（`SCOPE-012`~`014`、`VIS-009`）。
- **反例**：电视端切换客厅与厨房效果图时整屏 1920px 剧烈左右飞滑带视差缩放；或拖动安装前后对比杆松手后滑杆继续回弹偏移。
- **适用**：自有空间工作区（PC / 平板）、业主端渲染页（手机 / 小程序）、家庭电视（`mode.tv`）与工地端（`mode.onsite`）。

### `MOTION-008` · 无障碍减弱动态（`prefers-reduced-motion`）与特殊物理模式 — **MUST**
- **规则**：自有页面必须响应系统 `prefers-reduced-motion: reduce`（`mode.reducedMotion`，WCAG 2.2 SC 2.3.3 [5]）：消除所有位移、缩放、旋转、相机飞行与视差，以 `≤ 150ms` 纯透明度淡入淡出或 `0ms` 瞬切替代，关闭骨架微光，并将平滑滚动切为 `auto`。全系统严守 WCAG 2.2 SC 2.3.1（严禁超过 `3 次/秒` 闪烁）与 SC 2.2.2（无控循环动画不得超 `5s`/`10s`）。同时严格执行物理模式覆写：`mode.onsite` 位移 `0ms` / 状态 `≤ 100ms` 零微光；`mode.watch` `≤ 150ms` 禁无限转圈；`mode.hostIm` `0ms` 自定义动效；`mode.cli` 仅 TTY `100ms` 节流原地重绘、非 TTY/管道/CI/`NO_COLOR` 强制 `0ms` 零动画。
- **理由**：动效敏感与前庭障碍用户占比显著 [4]，工地强光/手表/终端管道亦各有硬约束，必须从令牌层自动兜底而非靠手工特判。
- **反例**：用户开启系统「减弱动态效果」后，3D 视图仍自动飞行旋转、骨架屏仍持续扫光；或 CLI 在 CI 管道日志中输出上千行动画 spinner 帧。
- **适用**：全渠道、全终端、全物理模式。

### `MOTION-009` · 合成层性能守门与零布局偏移 — **MUST**
- **规则**：所有连续过渡与加载动画**仅允许动画化 GPU 合成属性（`transform`、`opacity`）**，严禁对 `width`、`height`、`top`、`left`、`margin` 等触发布局重排（Layout Reflow）的属性做逐帧补间；维持 60fps 帧预算（`16.7ms/帧`）且整个交互周期累计布局偏移 **CLS ≤ 0.1**（`LAYOUT-007`）。动态展开区域必须借助 `transform` / `clip-path` / CSS Grid 过渡或预留容器高度，绝不把下方主操作按钮推离用户手指。
- **理由**：低端工地平板、微信内置 WebView 与老旧办公 PC 内存/主线程受限，重排动画会导致掉帧卡顿和误触风险 [6]。
- **反例**：展开报销错误提示时逐帧修改 `height` 和 `margin-top` 导致整个卡片卡顿掉帧，甚至把用户正要点的 `[提交]` 按钮顶走造成误点。
- **适用**：自有页面（Web / 小程序 / 飞书网页应用）；全有屏终端。

---

## 7. 参考资料

1. Google Material Design 3, *Motion — Easing and Duration Tokens & Specs* (Standard / Emphasized Curves & Duration Bands): https://m3.material.io/styles/motion/easing-and-duration/tokens-specs
2. IBM Carbon Design System, *Motion — Productive vs. Expressive Motion Guidelines*: https://carbondesignsystem.com/elements/motion/overview/
3. Apple Human Interface Guidelines, *Motion* & *Accessibility — Motion (Reduce Motion & Cross-Fade Transitions)*: https://developer.apple.com/design/human-interface-guidelines/motion · https://developer.apple.com/design/human-interface-guidelines/accessibility
4. Val Head, *Designing Safer Web Animation for Motion Sensitivity* (A List Apart) & WebKit *Responsive Design for Motion*: https://alistapart.com/article/designing-safer-web-animation-for-motion-sensitivity/
5. W3C, *Web Content Accessibility Guidelines (WCAG) 2.2* — SC 2.2.2 Pause, Stop, Hide (Level A), SC 2.3.1 Three Flashes or Below Threshold (Level A), SC 2.3.3 Animation from Interactions (Level AAA): https://www.w3.org/TR/WCAG22/
6. web.dev / Google Chrome Developers, *Stick to Compositor-Only Properties and Manage Layer Count* & *Optimize Cumulative Layout Shift (CLS)*: https://web.dev/articles/stick-to-compositor-only-properties-and-manage-layer-count · https://web.dev/articles/optimize-cls
7. W3C Design Tokens Community Group (DTCG), *Design Tokens Format Module 2025.10* (`duration`, `cubicBezier`): https://www.designtokens.org/tr/2025.10/format/
8. 本规范上游基线：`docs/ux-spec/05-visual-language.md`（`VIS-001`/`002`/`007`/`009`）、`08-layout-frames.md`（`LAYOUT-007`/`009`）与 `tokens/spacing.json`、`09-channel-adapters.md`（`CHANNEL-001`~`007`）、`10-components.md`（`A01`/`A08`/`M02`/`M04`/`M05`/`M10`、`COMP-005`）、`11-events-states.md`（`EVENT-001`~`008`）、`13-multimodal-input.md`（`INPUT-004`/`005`/`008`/`009`/`010`）。

---

## 8. 变更记录

| 轮次 | 日期 | 人格 | 变更内容 |
| --- | --- | --- | --- |
| R17 | 2026-12-10 | 动效设计师 | 初稿：建立生产型动效规范（`MOTION-001`~`009`）与 [`tokens/motion.json`](../../tokens/motion.json)，系统定义五阶时长、四条无过冲贝塞尔曲线、统一行为时间预算（收口 `EVENT-003`/`006`、`LAYOUT-007`、`INPUT-008`/`010`）、三段加载与进度动效、卡片状态/旧卡退让/`S2` 浮层/灯箱/撤销条/表单校验/空间视图与图层过渡、`prefers-reduced-motion` 无障碍减弱动态与 6 种物理/渠道模式降级，以及合成层 60fps/CLS 性能守门。 |
