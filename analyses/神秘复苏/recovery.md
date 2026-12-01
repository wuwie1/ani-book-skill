# 《神秘复苏》工作区恢复与状态说明

- **当前状态**：`complete`（全本 525/525 段、53/53 批、11/11 阶段、22/22 同步角色卡、8 篇专题小节、全部账本、BookGraph、SQLite 检索索引与全项校验均已就绪）。
- **来源指纹**：`sha256:b592fb8fa9dce954a047eda696df8a54aa50ba69da52bdf758d6affcb401e9d9`（与原件一致，只读快照未改动）。
- **派生缓存重建**：如后续增改任何笔记、角色卡或图谱，可执行：
  ```sh
  python scripts/analysis_retrieval.py build analyses/神秘复苏
  python scripts/analysis_retrieval.py status analyses/神秘复苏
  ```
- **后续可扩展动作**：如作者需将该书机制用于原创构思，可按 `references/analysis-to-novel.md` 从 [pattern-cards.md](pattern-cards.md) 整理 `pattern-cards.yaml`；如获得含番外的新版底本，按增量续拆规则追加新段并将下游总览/专项标 `stale` 后重算。
