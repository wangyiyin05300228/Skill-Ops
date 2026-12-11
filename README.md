# Skill-Ops

> 把「设计规范」和「工程经验」沉淀成 **可被 AI Agent 直接调用的 Skill**，并用持续迭代（Ops）的方式维护它们。

Skill-Ops 是一个 **Skill 的研发与运维仓库**。这里的每一条规范、每一个 Token、每一份决策记录，最终都会被编译成 Agent 可读取的 `SKILL.md`，让人和 Agent 在开发时遵循同一套标准。

---

## 1. 首个项目：Enterprise Workbench UX 规范

为企业打造一套基于 **飞书（Feishu/Lark）、WhatsApp、微信（WeChat / 企业微信）** 的各类 Workbench，并与 **Personal Agent** 联动：

| 维度 | 范围 |
| --- | --- |
| 承载渠道 | 飞书（消息卡片、工作台、小程序、多维表格）、WhatsApp（Business API、交互消息、Flows）、微信（企业微信、公众号、小程序、服务通知） |
| 智能终端 | 消费者终端（手机、手表、耳机、车机）、工作终端（PC、平板、会议室屏）、家庭终端（智能音箱、电视、带屏设备） |
| 开发者交互面 | 终端 CLI / TUI：开发者与运维用命令行驱动 Personal Agent 与 Workbench（遵循 CLIG：stdout/stderr、退出码、管道、`--json`、静默模式） |
| 输入模态 | 语音、图片、自然语言文字、结构化/半结构化文件（Excel、CSV、PDF、Word、JSON 等）上传、CAD 图纸（DWG / DXF） |
| 联动对象 | Personal Agent ↔ Workbench：任务委托、上下文接力、确认与授权、结果回传 |
| 英雄旅程 | ① 报销「拍票即报，一键审批」 ② 空间设计与渲染：CAD 关联后的图形交互，房屋布线与电器安装后的外观渲染 |

**目标**：形成一套 *简洁且美观* 的 UX 体验规范，覆盖配色、用户旅程、框体（容器/布局）设计、事件响应等全部维度，并作为未来所有 Workbench 开发的唯一规范来源，最终产出可复用的 Skill：[`skills/workbench-ux/SKILL.md`](skills/workbench-ux/SKILL.md)。

> **当前版本**：[`skills/workbench-ux/SKILL.md`](skills/workbench-ux/SKILL.md) 已正式发布 **v1.0.0**（全部 24+ 轮 Roadmap 已收官，包含 24 章规范、**177 条生效规则** + 70 条废弃 ID 映射与 6 份 W3C DTCG `tokens/*.json` 文件，附「一句话评审清单」G1–G7 发布前门禁）。

### 迭代方式：设计人格轮换

规范由自动化任务 **每小时迭代一轮**。每一轮由一位「设计人格」主导，从他/她的专业视角提出、评审或重写规范。首位人格是 **Steve Jobs**（产品愿景与极简主义），之后依次引入视觉、认知心理、交互、无障碍、对话式设计、设计系统工程等专业维度。详见 [`docs/ux-spec/ROADMAP.md`](docs/ux-spec/ROADMAP.md)。

```mermaid
flowchart LR
    A[读取 ROADMAP 与迭代日志] --> B[选定本轮人格与主题]
    B --> C[研究与论证]
    C --> D[更新规范章节 / Tokens]
    D --> E[同步编译 SKILL.md]
    E --> F[写入迭代日志并 push 到 main]
    F --> A
```

---

## 2. 仓库结构

```
Skill-Ops/
├── README.md                     # 本文件
├── docs/
│   └── ux-spec/
│       ├── PROTOCOL.md           # 每轮自动迭代必须遵守的流程
│       ├── ROADMAP.md            # 人格轮换与主题队列（含进度勾选）
│       ├── ITERATION_LOG.md      # 每一轮的决策、理由、待议问题
│       ├── 00-vision.md          # 愿景与设计原则
│       ├── 01-...md              # 按主题递增的规范章节
│       └── decisions/            # ADR（Architecture/Design Decision Records）
├── tokens/                       # 设计 Tokens（颜色、字体、间距、动效），JSON 格式
└── skills/
    └── workbench-ux/
        └── SKILL.md              # 面向 Agent 的可执行规范（由 docs 编译而来）
```

## 3. Skill 的生命周期（Skill Ops）

| 阶段 | 说明 | 产物 |
| --- | --- | --- |
| **Research** | 多人格研究、对标、论证 | `ITERATION_LOG.md` |
| **Specify** | 把结论写成可验证的规则（MUST / SHOULD / MAY） | `docs/ux-spec/*.md`、`tokens/*.json` |
| **Compile** | 把规范压缩成 Agent 可执行的指令与检查清单 | `skills/<name>/SKILL.md` |
| **Validate** | 用规范去评审真实页面/卡片，发现矛盾与缺口 | 迭代日志中的「待议问题」 |
| **Release** | 规范版本号递增（SemVer），记录变更 | `SKILL.md` 头部的 `version` |
| **Retire** | 过时规则标记为 Deprecated 并给出替代 | 规范章节内的 Deprecated 标注 |

## 4. 如何使用

- **开发者**：开始任何 Workbench 开发前先阅读 `skills/workbench-ux/SKILL.md`，它是规范的精简可执行版本。
- **AI Agent**：将 `skills/workbench-ux/` 作为 Skill 安装/加载，生成 UI、消息卡片、语音交互时按其中规则执行与自检。
- **设计评审**：引用规范章节编号与规则 ID（例如 `COLOR-003`），保证讨论可追溯。
- **UX 评审基准**：[`docs/ux-spec/inputs/2026-12-10-ux-review-framework.md`](docs/ux-spec/inputs/2026-12-10-ux-review-framework.md)（可用性七维度 + Web + 终端 + 现代维度），由各轮逐步吸收，R18 产出完整评审表。

## 5. 规则书写约定

- 每条规则有唯一 ID：`<领域>-<三位编号>`，如 `JOURNEY-001`、`FRAME-012`、`EVENT-007`。
- 使用 RFC 2119 关键词：**MUST** / **SHOULD** / **MAY**。
- 每条规则附「理由」与「反例」，必要时注明适用渠道（飞书 / WhatsApp / 微信）与终端类别。

## 6. 未来的 Skill

本仓库将持续承载更多 Skill，例如：多渠道消息卡片组件库、Personal Agent 交互协议、语音交互规范、企业数据上传与解析规范等。每个 Skill 都遵循相同的 Research → Specify → Compile → Validate → Release 流程。

---

*本仓库的 UX 规范由定时自动化任务持续迭代，人类负责最终审阅与方向把控。*
