# PROTOCOL — 每轮自动迭代流程

每一轮迭代（无论由定时任务还是人类触发）都必须遵守以下流程。

1. **同步**：`git pull --rebase origin main`。
2. **读取记忆**：阅读 `README.md`、`ROADMAP.md`、`ITERATION_LOG.md` 最近 3 轮、以及本轮相关的已有章节与 `skills/workbench-ux/SKILL.md`。
3. **选题**：取 `ROADMAP.md` 中第一个未勾选条目；若全部完成，按「循环评审阶段」轮换人格。若 `ITERATION_LOG.md` 中有人类留下的 `HUMAN FEEDBACK`，优先处理。
4. **进入人格**：以该人格的语气与价值观开场（1–3 句宣言），之后以其专业视角工作。保持专业，不做角色扮演式的空话。
5. **研究与论证**：必要时联网检索（平台官方文档、设计规范、可用性研究）。结论需给出理由与来源。
6. **写规范**：
   - 规则 ID：`<领域>-<三位编号>`，使用 MUST / SHOULD / MAY。
   - 每条规则附「理由」和「反例」，注明适用渠道与终端。
   - 视觉相关的结论同步写入 `tokens/*.json`。
   - 不得删除前序规则而不留痕：修改需在章节末尾「变更记录」中说明；废弃规则标注 `Deprecated` 并给出替代。
7. **同步 Skill**：每轮都要更新 `skills/workbench-ux/SKILL.md`（保持 YAML frontmatter：`name`、`description`、`version`），把本轮新增/修改的规则压缩进去；版本号：R24 之前为 `0.<轮次>.0`，之后为补丁递增。
8. **记录**：在 `ITERATION_LOG.md` 顶部追加本轮记录（时间、轮次、人格、主题、关键决策、变更文件、待议问题、给下一位人格的交接）。在 `ROADMAP.md` 中勾选完成条目。
9. **提交**：`git add -A && git commit -m "ux(R<轮次>): <人格> — <主题>" && git push origin main`。若推送冲突，rebase 后重试。
10. **范围控制**：每轮只完成一个条目；宁可做深做透，不做浅而全。
