# 拆书分析成果总览（五书全量协同版）

本目录收录五部已完成本地冻结底本全文覆盖（`coverage: full`）、并按统一高标准完成**双向融合升级**的拆书工作区。每部作品均具备：全书总评、临时拆解透镜、8 篇带结构化结论与三阶段语言量化实证的专题小节、全本核心单人角色卡（`characters/`）、14 项标准字段创作机制卡（`pattern-cards.md` + 机器可校验 `pattern-cards.yaml`）、纯坐标文笔样例注册表（`style-exemplars.yaml`）、重要伏笔终审与未决边界账本、BookGraph 图谱及 SQLite 全文检索库。

| 作品总评 | 正式覆盖规模 | 核心机制与分析重点 | 角色·机制·样例·校验 |
| --- | --- | --- | --- |
| [《神秘复苏》](神秘复苏/book-analysis-review.md) | 全文 · 53 批、525 段 · 1,684 目录单元 · 5,352,126 非空字符 | 不可杀铁律下的三层规则剥洋葱、倒计时借害制害平衡博弈，以及“越能守护世界越被剥离人味与故人时间”的双核异化宿命 | [22张角色卡](神秘复苏/sections/character-system.md) · [9张机制卡](神秘复苏/pattern-cards.md) · [12则样例](神秘复苏/style-exemplars.yaml) · [分批目录](神秘复苏/batch-plan.md) · [校验记录](神秘复苏/final-validation.json) |
| [《斗破苍穹》](斗破苍穹/book-analysis-review.md) | 全文（含番外《五帝破空》） · 64 批、634 段 · 1,927 目录单元 · 6,050,191 非空字符 | 「期限耻辱翻盘 × 炼药/异火双轨越阶 × 护亲救师债务换图」三轴飞轮，附全本词频祛魅与中后期密室速成/卡点救场漂移批判 | [22张角色卡](斗破苍穹/sections/character-system.md) · [9张机制卡](斗破苍穹/pattern-cards.md) · [12则样例](斗破苍穹/style-exemplars.yaml) · [分批目录](斗破苍穹/batch-plan.md) · [校验记录](斗破苍穹/final-validation.json) |
| [《遮天》](遮天/book-analysis-review.md) | 全文 · 63 批、623 段 · 1,835 目录单元 · 6,391,330 非空字符 | 叶凡怎样从受人护道走到为众人开路，古史证物如何逐次回答一个眼前问题，以及空间抵达与亲友寿命的“双钟差额” | [12张角色卡](遮天/sections/character-system.md) · [8张机制卡](遮天/pattern-cards.md) · [12则样例](遮天/style-exemplars.yaml) · [分批目录](遮天/batch-plan.md) · [校验记录](遮天/final-validation.json) |
| [《我在精神病院学斩神》](我在精神病院学斩神/book-analysis-review.md) | 六卷全量 · 419 份笔记（12深拆+407连续索引） · 2,030 目录单元 · 4,240,232 非空字符 | 对白、物件与视角差怎样让人感到被具体照顾，跨卷托付如何交还给当事者完成，以及后段高维规则的解释负荷漂移 | [12张角色卡](我在精神病院学斩神/sections/character-system.md) · [10张机制卡](我在精神病院学斩神/pattern-cards.md) · [12则样例](我在精神病院学斩神/style-exemplars.yaml) · [六卷目录](我在精神病院学斩神/六卷笔记目录.md) · [校验记录](我在精神病院学斩神/final-validation.json) |
| [《张三丰异界游》](张三丰异界游/book-analysis-review.md) | 全文 · 40 批、390 段 · 901 目录单元 · 3,682,989 非空字符 | 跨体系知识怎样经由材料、工匠、商路和合法权限变成可量产的军力与版图，以及对手学习适应下的重组与弃家代价 | [12张角色卡](张三丰异界游/sections/character-system.md) · [8张机制卡](张三丰异界游/pattern-cards.md) · [12则样例](张三丰异界游/style-exemplars.yaml) · [分批目录](张三丰异界游/batch-plan.md) · [校验记录](张三丰异界游/final-validation.json) |

### 版本与底本校勘提要

- **《神秘复苏》**：静态快照已隔离 43 处章号重用、81 处抓取水印、第 524 章（单元 535）串入《修罗武神》及第 1560 章（单元 1676）164 字句中截断，并核校终局「杨戬/杨戳」OCR 异文。[底本校勘说明](神秘复苏/source-quality-review.md)
- **《斗破苍穹》**：静态快照已检出并扣减 11 处正文实质重复抓取单元、306 处标称重号及多处双轨倒序重录块，严禁把重录误计为战法连用，亦严禁以《大主宰》设定倒灌本书正文留白。[底本校勘说明](斗破苍穹/source-quality-review.md)
- **《遮天》**：底本含重号、合章与局部重录，统一按物理原序与快照行号锚定；严格区分石经遗物、紫山旧影、无始钟魂与奇异世界真身，以及小囡囡道果与女帝荒古本体。[底本校勘说明](遮天/source-quality-review.md)
- **《我在精神病院学斩神》**：保留首轮 4 批 12 窗深拆记录（[历史抽样登记](我在精神病院学斩神/sampling-register.yaml)），并如实单列第 538 章合标、第 1257 章外来串文、第 1510 章缺开场及第 1517/1657 章重录边界。[底本校勘说明](我在精神病院学斩神/source/底本校勘.md)
- **《张三丰异界游》**：已校正 58 份笔记检索节号并完成全套专题去缩写润色；严守分人铁律（主角异界本名龙青天 ≠ 生母伊丽雅，仙雅 ≠ 雅典娜 ≠ 忘忧，耶哈德 ≠ 耶和华/耶稣，克丽丝提娜 ≠ 生命之树小绿）。[底本校勘说明](张三丰异界游/source-quality-review.md)

---

## 按创作问题跨书选读

1. **开篇十章怎样定锚动机，20% 节点结清初约后靠什么续跑五百万字？**
   对读《斗破苍穹》的「跌落神坛 + 短中双期限誓约」与「随身导师/至亲被夺转守护债」换挡机制，同时对照其中后期“密室速成 + 半息卡点救场”的反面磨损教训。[斗破剧情结构](斗破苍穹/sections/plot-structure.md) · [斗破机制卡 PATTERN-001/005/006](斗破苍穹/pattern-cards.md) · [药老角色卡](斗破苍穹/characters/CHAR-002.md)
2. **不靠数值对轰，如何写出高智商规则破局与有痛感的代价账本？**
   看《神秘复苏》如何用“默认态—触发开关—杀人顺位”三层剥洋葱拆解未知威胁，用“借害制害”锁死升级成本，并用王小明与杨间的工具理性 vs 底线求生撑起千章思想张力。[神秘复苏世界规则](神秘复苏/sections/worldbuilding.md) · [神秘复苏机制卡 PATTERN-001/002/003/006](神秘复苏/pattern-cards.md) · [王小明角色卡](神秘复苏/characters/CHAR-007.md)
3. **同一项个人优势，怎样一步步转译成工匠产线、制度权限与组织军力？**
   《张三丰异界游》把获得情报、取得样品、接入异族工匠工艺和拿到合法调兵/贸易接口拆成四步写，并展示对手学会克制后如何倒逼下一轮组织重组。[张三丰剧情结构](张三丰异界游/sections/plot-structure.md) · [张三丰世界设定](张三丰异界游/sections/worldbuilding.md) · [张三丰机制卡 PATTERN-001/002/007](张三丰异界游/pattern-cards.md)
4. **读者比场内人物多知道一点，或者一件日常小物件隔了千章重现，能产生什么文学回响？**
   对读《斩神》第 703 章卫冬误认、绿色彼岸花两次跨卷双向认人，《遮天》炼丹炉内外双解释与海上升明月边缘喋血的距离尺度，以及《神秘复苏》三块钱火腿肠到停电网吧四小时游戏的温度标尺。[斩神文风技法](我在精神病院学斩神/sections/style-technique.md) · [遮天文风技法](遮天/sections/style-technique.md) · [神秘复苏文风技法](神秘复苏/sections/style-technique.md)
5. **超长篇终局如何结清跨千章伏笔，避免“全员无损飞升”或廉价全灭虐主？**
   对照《遮天》“空间抵达与亲友寿命双钟差额 + 五档生死留存边界”、《神秘复苏》“六十年时间断层分流结算 + 小庙七分钟身份留白”与《斩神》“先承受真实失忆/折寿代价，再由早段独立备份有限补偿”。[遮天伏笔终审](遮天/promise-final-audit.md) · [神秘复苏伏笔终审](神秘复苏/promise-final-audit.md) · [斩神伏笔终审](我在精神病院学斩神/promise-final-audit.md)

---

## 五书创作资产与确定性工具接口

五部作品共沉淀 **80 张全周期角色卡**（22+22+12+12+12）、**44 张标准化可迁移机制卡**（9+9+8+10+8，均同步提供 `pattern-cards.yaml`）与 **60 则纯坐标文笔样例**（5×12 则 `style-exemplars.yaml`）。

在仓库根目录可直接运行确定性脚本完成检索库重建、机制可用性核查与文笔样例校验：

```sh
# 1. 重建五书本地 SQLite 全文与图谱检索库（自动排除 source/ 原文快照）
python3 scripts/analysis_retrieval.py build analyses/神秘复苏
python3 scripts/analysis_retrieval.py build analyses/斗破苍穹
python3 scripts/analysis_retrieval.py build analyses/遮天
python3 scripts/analysis_retrieval.py build analyses/我在精神病院学斩神
python3 scripts/analysis_retrieval.py build analyses/张三丰异界游

# 2. 核验机器可读机制注册表（pattern-cards.yaml）可用性与 registry_sha256
python3 scripts/analysis_reference.py inspect analyses/神秘复苏
python3 scripts/analysis_reference.py inspect analyses/斗破苍穹
python3 scripts/analysis_reference.py inspect analyses/遮天
python3 scripts/analysis_reference.py inspect analyses/我在精神病院学斩神
python3 scripts/analysis_reference.py inspect analyses/张三丰异界游

# 3. 核验纯坐标文笔样例（style-exemplars.yaml）指纹、自然段边界与句段节奏统计
python3 scripts/style_exemplars.py validate analyses/神秘复苏
python3 scripts/style_exemplars.py validate analyses/斗破苍穹
python3 scripts/style_exemplars.py validate analyses/遮天
python3 scripts/style_exemplars.py validate analyses/我在精神病院学斩神
python3 scripts/style_exemplars.py validate analyses/张三丰异界游
```

---

## 在新会话中接续原创设计

以下提示词延续既有的现代架空都市项目设定，并已接入升级后的五书机制库、角色卡与文笔样例（路径均相对于仓库根目录）：

```text
使用 $produce-long-form-novel，为已确认的现代架空都市项目做原创小说的设计预览。请用当前会话选定的模型完成设计，不使用子 Agent。

从 ani-book-skill 仓库根目录读取 analyses/README.md，按材料分工查阅对应工作区的 analysis-state.yaml、book-analysis-review.md、pattern-cards.md（及 pattern-cards.yaml）和 uncertainty-ledger.md：
- 架构与经营积累：读取 analyses/张三丰异界游/sections/plot-structure.md、sections/worldbuilding.md 与 promise-final-audit.md，学习跨体系知识如何经工艺、人力和制度接口转为组织能力。
- 场景微距写法与群像关照：读取 analyses/我在精神病院学斩神/sections/style-technique.md、sections/character-system.md 与 promise-final-audit.md，学习具体照顾、知情位置切换与动作让渡。
- 规则博弈与代价锁死：按需对照 analyses/神秘复苏/pattern-cards.md（PATTERN-001..006）与 analyses/斗破苍穹/pattern-cards.md（PATTERN-001/002/006），补强都市隐藏世界的规则边界、稀缺副职杠杆与阶段动机换挡。
- 跨阶段承诺与时间差代价：按需对照 analyses/遮天/promise-final-audit.md 与 analyses/遮天/pattern-cards.md（PATTERN-001/002/007/008）。
- 采用原创机制迁移：说明保留什么阅读回报、重建什么人物与因果、适用前提和代价。重建本书的人物、世界、事件及表达，不以改名换皮代替原创，也不直接模仿原作者独特文风。

已确认需求，沿用即可：
- 男频；现代架空都市＋超凡力量，日常与隐藏世界并存。
- 主角较早拥有优势，核心满足感是强者反差与主动破局。
- 暂不限定发布平台，以完整成书和后续试写效果为目标。
- ani-book-skill 负责拆书、设计与规划；章节正文在 Web 系统生成。
- 不默认继承参考书的总字数、人物数量、具体桥段或终局规模。

本轮只交付：需求复述、可采用与需舍弃的机制、两份有实质差异的原创方向预览，以及你的推荐理由。每份预览包含暂定书名、一句话卖点、主角处境与主动目标、优势及边界、核心冲突、长期推进方式、开篇回报和结局方向，并解释这些机制为何适合都市生活与制度。

新设定标注为候选；已有分析完成不代表我接受所有机制。需要我决定时，只集中提出 2–3 个影响最大的未定问题，并给出推荐，不重复询问已确认定位。

本轮不要写章节正文，不创建 Web 小说，不调用生产接口或修改数据库，不覆盖现有拆书成果。
```
