# ROADMAP — 人格轮换与主题队列

每轮自动迭代选取 **第一个未勾选** 的条目执行，完成后勾选 `[x]` 并在 `ITERATION_LOG.md` 记录。
全部勾选后进入「循环评审」阶段（见文末）。人类可随时插入、重排条目。

## Phase 1 — 愿景与骨架

- [x] R01 · **Steve Jobs** — 产品愿景、"一句话说清 Workbench 是什么"、5 条以内的核心设计原则、说"不"的清单 → `00-vision.md`
- [x] R02 · **Steve Jobs** — 终端 × 渠道 × 模态矩阵；界定首发场景，砍掉非核心 → `01-scope-matrix.md`
- [x] R03 · **Don Norman** — 心智模型、可供性、反馈与映射；用户画像（员工/管理者/客户/家庭成员） → `02-personas-mental-models.md`
- [ ] R04 · **服务设计师（Marc Stickdorn 视角）** — 端到端用户旅程地图：发现 → 发起 → 委托 Agent → 等待 → 确认 → 交付 → 追溯 → `03-user-journeys.md`
- [ ] R05 · **信息架构师（Peter Morville 视角）** — 信息架构、导航、对象模型（任务/文件/会话/审批） → `04-information-architecture.md`

## Phase 2 — 视觉语言

- [ ] R06 · **Jony Ive** — 视觉哲学、材质感、留白与层级 → `05-visual-language.md`
- [ ] R07 · **色彩专家（Josef Albers 视角）** — 配色系统：品牌色、中性色、语义色、亮/暗模式、与飞书/微信/WhatsApp 原生色共存 → `06-color.md` + `tokens/color.json`
- [ ] R08 · **字体与图标设计师** — 中英混排字体栈、字号阶梯、图标风格 → `07-typography-iconography.md` + `tokens/typography.json`
- [ ] R09 · **Dieter Rams** — 用"好设计十原则"审查 R01–R08，删减冗余 → 修订既有章节

## Phase 3 — 框体与组件

- [ ] R10 · **布局系统工程师** — 网格、间距、断点；各终端框体（手表/手机/平板/PC/大屏/车机/音箱无屏） → `08-layout-frames.md` + `tokens/spacing.json`
- [ ] R11 · **渠道平台专家** — 飞书消息卡片、WhatsApp Interactive/Flows、企业微信/小程序的能力边界与映射规则 → `09-channel-adapters.md`
- [ ] R12 · **Brad Frost（Atomic Design）** — 组件清单与层级：原子/分子/组织/模板 → `10-components.md`

## Phase 4 — 交互与事件

- [ ] R13 · **交互设计师（Alan Cooper 视角）** — 事件响应模型：状态机、即时反馈、长任务、异步通知、撤销 → `11-events-states.md`
- [ ] R14 · **对话式设计师（Cathy Pearl 视角）** — 语音与自然语言交互、话轮、澄清、打断 → `12-conversational-voice.md`
- [ ] R15 · **Luke Wroblewski** — 多模态输入：拍照/图片、文件上传（结构化/半结构化）、表单与解析结果确认 → `13-multimodal-input.md`
- [ ] R16 · **AI 交互设计师** — Personal Agent ↔ Workbench 联动：委托、上下文接力、置信度呈现、人在回路确认、可解释性 → `14-agent-collaboration.md`
- [ ] R17 · **动效设计师** — 动效原则、时长曲线、加载与过渡 → `15-motion.md` + `tokens/motion.json`

## Phase 5 — 质量维度

- [ ] R18 · **Jakob Nielsen** — 十大可用性启发式全面评审，输出问题清单并修订
- [ ] R19 · **无障碍专家** — WCAG 2.2 AA、读屏、色盲、适老化 → `16-accessibility.md`
- [ ] R20 · **内容设计师** — 语气与文案、错误/空/加载状态文案、中英双语与本地化 → `17-content-i18n.md`
- [ ] R21 · **隐私与信任设计师** — 权限申请、敏感数据、审计可见性 → `18-privacy-trust.md`

## Phase 6 — 交付与 Skill

- [ ] R22 · **设计系统工程师** — Tokens 规范化、开发交付清单、代码示例约定 → `19-dev-handoff.md`
- [ ] R23 · **Steve Jobs** — 终审："这够简单吗？"，砍掉 20% 规则 → 修订全部章节
- [ ] R24 · **Skill 编译** — 生成/重写 `skills/workbench-ux/SKILL.md` v1.0.0（规则索引 + 开发自检清单）

## 循环评审阶段（R24 之后）

全部条目完成后，每轮按以下顺序循环选取一位人格，挑选规范中最薄弱的一章做深度评审与改进，并同步更新 SKILL.md（补丁版本号 +1）：

Steve Jobs → Jony Ive → Don Norman → Dieter Rams → Jakob Nielsen → 无障碍专家 → 对话式设计师 → AI 交互设计师 → 渠道平台专家 → 原研哉（东方美学与"空"）→ 回到 Steve Jobs
