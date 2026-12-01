# 《斗破苍穹》工作区恢复与状态说明

- **当前状态**：`complete`（全本 634/634 段、64/64 批、13/13 阶段、22/22 同步角色卡、8 篇专题小节、全部账本、BookGraph、SQLite 检索索引与全项校验均已就绪）。
- **来源指纹**：`sha256:5f69566811242af854f7179aa727e23089bf3599d8f687226be27e77918d5d97`（与原件一致，只读快照未改动）。
- **派生缓存重建**：如后续增改任何笔记、角色卡或图谱，可执行：
  ```sh
  python scripts/analysis_retrieval.py build analyses/斗破苍穹
  python scripts/analysis_retrieval.py status analyses/斗破苍穹
  ```
- **后续可扩展动作**：如作者需将该书机制用于原创构思，可按 `references/analysis-to-novel.md` 从 [pattern-cards.md](pattern-cards.md) 整理 `pattern-cards.yaml` 并接入原创规划。
