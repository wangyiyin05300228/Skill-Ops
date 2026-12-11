# ROADMAP — 人格轮换与主题队列

每轮自动迭代选取 **第一个未勾选** 的条目执行，完成后勾选 `[x]` 并在 `ITERATION_LOG.md` 记录。
全部勾选后进入「循环评审」阶段（见文末）。人类可随时插入、重排条目。

## Phase 1 — 愿景与骨架

- [x] R01 · **Steve Jobs** — 产品愿景、"一句话说清 Workbench 是什么"、5 条以内的核心设计原则、说"不"的清单 → `00-vision.md`
- [x] R02 · **Steve Jobs** — 终端 × 渠道 × 模态矩阵；界定首发场景，砍掉非核心 → `01-scope-matrix.md`
- [x] R03 · **Don Norman** — 心智模型、可供性、反馈与映射；用户画像（员工/管理者/客户/家庭成员） → `02-personas-mental-models.md`
- [x] H01 · **Steve Jobs**（处理人类反馈）— 将「空间设计与渲染（CAD 关联 + 布线 / 电器安装外观渲染）」作为第二条英雄旅程纳入 `01-scope-matrix.md`：重新评估电视 / 家庭带屏、视频、CAD 文件等格子，给出首发 / 后续 / 永不；界定「卡片 vs 页面」分工；在 `02-personas-mental-models.md` 补充业主、设计师 / 电气工程师、施工安装人员三类画像（附录形式）；处理完后把 ITERATION_LOG 中对应的 HUMAN FEEDBACK 状态改为「已处理」
- [x] H02 · **Steve Jobs**（处理人类反馈 #2）— 把终端（CLI / TUI）作为 Workbench 交互面纳入 `01-scope-matrix.md`：终端角色（开发者 / 运维的「深处理 + 自动化」）、渠道 × 终端与模态 × 终端格子及批次、CLI 与 IM / Web 共享四个时刻 / 任务编号 / 状态名；在 `02-personas-mental-models.md` 补充附录 B「开发者 / 运维」画像；处理完后把对应 HUMAN FEEDBACK 状态改为「范围已处理，其余由各轮吸收」
- [x] H03 · **Don Norman**（处理人类反馈 #3）— 依据人类对 R03 待议问题 1、3 的答复，修订 `MENTAL-004`（接力三级降级阶梯：完整推送 → 去敏推送 → 去敏提醒 + IM 置顶入口）与 `MENTAL-002`（推断字段一键提交；钱和人永不推断；后台改派告知与留痕），同步 `SCOPE-004` / `006` / `007`
- [x] R04 · **服务设计师（Marc Stickdorn 视角）** — 端到端用户旅程地图：发现 → 发起 → 委托 Agent → 等待 → 确认 → 交付 → 追溯（报销 + 空间设计两条英雄旅程） → `03-user-journeys.md`；服务蓝图须包含接力 L1 / L2 / L3 通知路径与后台改派分支（吸收 HUMAN FEEDBACK #3，见 ITERATION_LOG H03）
- [x] R05 · **信息架构师（Peter Morville 视角）** — 信息架构、导航、对象模型（任务/文件/会话/审批）；导航定位（面包屑、当前位置、可返回）、CLI 子命令与 IM 动作词同名（吸收 HUMAN FEEDBACK #2：见 `inputs/2026-12-10-ux-review-framework.md`） → `04-information-architecture.md`

## Phase 2 — 视觉语言

- [x] R06 · **Jony Ive** — 视觉哲学、材质感、留白与层级 → `05-visual-language.md`
- [x] R07 · **色彩专家（Josef Albers 视角）** — 配色系统：品牌色、中性色、语义色、亮/暗模式、与飞书/微信/WhatsApp 原生色共存；为电气布线行业色（相线 / 零线 / 地线、强电 / 弱电）预留专用色板，不与品牌色、语义色冲突 → `06-color.md` + `tokens/color.json`
- [x] R08 · **字体与图标设计师** — 中英混排字体栈、字号阶梯、图标风格 → `07-typography-iconography.md` + `tokens/typography.json`
- [x] R09 · **Dieter Rams** — 用"好设计十原则"审查 R01–R08，删减冗余 → 修订既有章节

## Phase 3 — 框体与组件

- [x] R10 · **布局系统工程师** — 网格、间距、断点；各终端框体（手表/手机/平板/PC/大屏/车机/音箱无屏）；Web 信息层级与骨架屏；TUI 焦点、滚动边界、不刷屏（吸收 HUMAN FEEDBACK #2：见 `inputs/2026-12-10-ux-review-framework.md`） → `08-layout-frames.md` + `tokens/spacing.json`
- [x] R11 · **渠道平台专家** — 飞书消息卡片、WhatsApp Interactive/Flows、企业微信/小程序的能力边界与映射规则 → `09-channel-adapters.md`
- [ ] R12 · **Brad Frost（Atomic Design）** — 组件清单与层级：原子/分子/组织/模板 → `10-components.md`

## Phase 4 — 交互与事件

- [ ] R13 · **交互设计师（Alan Cooper 视角）** — 事件响应模型：状态机、即时反馈、长任务、异步通知、撤销；感知反馈、可中断（Ctrl+C 干净退出）、回滚、dry-run / 预览、后台异步（吸收 HUMAN FEEDBACK #2：见 `inputs/2026-12-10-ux-review-framework.md`） → `11-events-states.md`
- [ ] R14 · **对话式设计师（Cathy Pearl 视角）** — 语音与自然语言交互、话轮、澄清、打断 → `12-conversational-voice.md`
- [ ] R15 · **Luke Wroblewski** — 多模态输入：拍照/图片、文件上传（结构化/半结构化）、表单与解析结果确认；表单 UX：即时校验、合理默认值、错误贴在字段旁（吸收 HUMAN FEEDBACK #2：见 `inputs/2026-12-10-ux-review-framework.md`） → `13-multimodal-input.md`
- [ ] R16 · **AI 交互设计师** — Personal Agent ↔ Workbench 联动：委托、上下文接力、置信度呈现、人在回路确认、可解释性；透明可控：将要做什么、访问哪些资源、日志、限权、取消；上下文感知（吸收 HUMAN FEEDBACK #2：见 `inputs/2026-12-10-ux-review-framework.md`） → `14-agent-collaboration.md`
- [ ] R17 · **动效设计师** — 动效原则、时长曲线、加载与过渡 → `15-motion.md` + `tokens/motion.json`

## Phase 4.5 — 空间设计与渲染（人类反馈 2026-12-10 新增）

- [ ] R17a · **空间交互设计师（CAD / 3D 交互视角）** — CAD 关联与图形交互：图纸导入与关联（DWG / DXF，后续 IFC / BIM）、图层与构件选中、视角导航（缩放 / 平移 / 旋转，触控 vs 鼠标）、点位放置与拖动吸附、测量与标注、撤销 / 重做、多人协同标注；按终端分工（PC 编辑、平板现场、手机查看与批注） → `20-spatial-cad-interaction.md`
- [ ] R17b · **可视化渲染专家（建筑可视化 / 实时渲染视角）** — 房屋布线与电器安装后的外观渲染：渲染质量分级（示意 / 写实）、渐进式预览与长任务进度、安装前后对比、布线可见性切换（显示 / 隐藏线路、透视墙体）、IM 卡片中的效果图呈现与跳转、电视 / 平板的家庭共看模式、性能与降级 → `21-rendering-visualization.md` + `tokens/wiring-color.json`
- [ ] R17c · **Steve Jobs** — 空间场景评审：业主能否 3 秒看懂效果图并拍板？砍掉专业噪音，只留「看见 → 比较 → 决定」 → 修订 `20-` / `21-`

## Phase 4.6 — 终端交互面（人类反馈 2026-12-10 #2 新增）

- [ ] R17d · **CLI 设计专家（CLIG / GitHub CLI / ripgrep 视角）** — 终端 CLI / TUI 专章：stdout / stderr 分离、退出码规范、管道与重定向、`--help` / `man` 带示例、`--json` 机器可读输出、`--quiet` / `NO_COLOR` 静默模式、别名与脚本化、进度与 Ctrl+C 干净退出、dry-run 与高危操作保护、TUI 焦点与快捷键；与 IM / Web 共享任务编号与状态名 → `22-cli-tui.md`（吸收 HUMAN FEEDBACK #2：见 `inputs/2026-12-10-ux-review-framework.md`）

## Phase 5 — 质量维度

- [ ] R18 · **Jakob Nielsen** — 十大可用性启发式全面评审，输出问题清单并修订；以评审框架（七维度 + Web + 终端 + 现代维度 + 一句话清单）为骨架，产出完整评审表（每项映射规则 ID、通过标准、评分方法） → `23-review-rubric.md`（吸收 HUMAN FEEDBACK #2：见 `inputs/2026-12-10-ux-review-framework.md`）
- [ ] R19 · **无障碍专家** — WCAG 2.2 AA、读屏、色盲、适老化；终端：读屏、结构化输出、不只靠颜色（吸收 HUMAN FEEDBACK #2：见 `inputs/2026-12-10-ux-review-framework.md`） → `16-accessibility.md`
- [ ] R20 · **内容设计师** — 语气与文案、错误/空/加载状态文案、中英双语与本地化；不发明术语、帮助与示例、报错 = 原因 + 修复建议（吸收 HUMAN FEEDBACK #2：见 `inputs/2026-12-10-ux-review-framework.md`） → `17-content-i18n.md`
- [ ] R21 · **隐私与信任设计师** — 权限申请、敏感数据、审计可见性；高危操作默认保护、敏感操作隔离（吸收 HUMAN FEEDBACK #2：见 `inputs/2026-12-10-ux-review-framework.md`） → `18-privacy-trust.md`

## Phase 6 — 交付与 Skill

- [ ] R22 · **设计系统工程师** — Tokens 规范化、开发交付清单、代码示例约定；可观测与可调试：日志、trace、诊断模式（吸收 HUMAN FEEDBACK #2：见 `inputs/2026-12-10-ux-review-framework.md`） → `19-dev-handoff.md`
- [ ] R23 · **Steve Jobs** — 终审："这够简单吗？"，砍掉 20% 规则 → 修订全部章节
- [ ] R24 · **Skill 编译** — 生成/重写 `skills/workbench-ux/SKILL.md` v1.0.0（规则索引 + 开发自检清单）；把「一句话评审清单」作为发布前门禁（吸收 HUMAN FEEDBACK #2：见 `inputs/2026-12-10-ux-review-framework.md`）

## 循环评审阶段（R24 之后）

全部条目完成后，每轮按以下顺序循环选取一位人格，挑选规范中最薄弱的一章做深度评审与改进，并同步更新 SKILL.md（补丁版本号 +1）：

Steve Jobs → Jony Ive → Don Norman → Dieter Rams → Jakob Nielsen → 无障碍专家 → 对话式设计师 → AI 交互设计师 → 渠道平台专家 → 原研哉（东方美学与"空"）→ 回到 Steve Jobs
