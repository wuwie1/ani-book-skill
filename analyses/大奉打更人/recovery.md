# 《大奉打更人》工作区恢复与状态说明

- **当前状态**：`complete`（全本五卷 377/377 段、38/38 批、8/8 阶段、22/22 同步角色卡、8 篇专题小节、全部账本、BookGraph、SQLite 检索索引与全项校验均已就绪）。
- **来源指纹**：`sha256:a3d8c34a6513e0da6790e0f9de0a4e901a9ba2764efacab4c7ed687a5ac12981`（与原件一致，只读快照未改动）。
- **派生缓存重建**：如后续增改任何笔记、角色卡或图谱，可执行：
  ```sh
  python scripts/analysis_retrieval.py build analyses/大奉打更人
  python scripts/analysis_retrieval.py status analyses/大奉打更人
  ```
- **后续可扩展动作**：若后续补充含「后记」或番外的新版底本，按增量续拆规则追加新段并将下游总览与专项标 `stale` 后重算；若用于原创构思，可按 `references/analysis-to-novel.md` 导出 `pattern-cards.yaml`。
