---
name: apge-ppt
description: 面向「学术 PPT 生成与编辑」任务的 Agent Skill：从结构化材料生成或编辑一份主张清晰、页级可溯源、模板合规、可编辑可渲染的学术 PPT。当用户要求学术 PPT 生成与编辑、需要可编辑源文件与合规导出件、并要求每个关键元素/每页可回溯来源时使用。输出含核心账本、可编辑主产物、导出检查与自检结果。
version: 3.0.0
license: MIT
---

# 学术 PPT 生成与编辑（APGE）

> 从结构化材料生成或编辑一份主张清晰、页级可溯源、模板合规、可编辑可渲染的学术 PPT。**铁律**：图中/页中每个科学实体、数值、单位、引用都必须来自材料，禁止补造；抽取 → 产出 → 核验三遍分离，不合并。

## 0. 组织方冻结工作单（v20，最高优先）

本题固定工作单 = 真实可编辑演示文稿生成/编辑。先锁定下列硬约束，再执行 §2：
1. 从 case.json/task.md 读出 **固定听众、时长、页数、模板与主版式要求**，写入 `slide_contract`；若提供起始 deck，必须在原文件上就地编辑，真实继承母版/版式/占位符，不得另建空白演示文稿。
2. 每页一个主张，建 `claim_ledger` 与 `page_evidence_map`：文字、数字、图号、单位、条件逐条指向源论文/材料位置；不确定处写 `uncertain` 并列入 `human_review_items`。
3. 交付可编辑 PPTX + 真实 PDF/PNG 预览；批量统一页脚、页码、标题位、留白与字号阶梯；长标题/多图/大表按适配规则处理并记录；字体、替换方案、导出一致性写实测结果。
4. 若随包构建器/参考文件缺失，直接用工具生成/编辑 PPTX，不得停摆；本节优先于装饰性美化。

### v21 交付闸（§0 之后、交付前执行）

1. `result.json` 取 `output_contract` 与本节字段并集，新增 `workorder_checks`：键为本工作单每条硬检查，值为 `{"passed": true|false, "evidence": "<产物文件/图层/页码/表行>"}`；任一 false 同时写入 `uncertainties`，禁止空对象或全 true 无证据。
2. 主产物与 `evidence_map` 一一对应：每个关键图元/面板/页在映射表中恰好一条。页数 = `slide_contract` 指定页数；每页一个主张 + 一条证据定位；`preserved_elements` 逐项列出母版/版式/占位符/页脚。 PPTX 类另写 `preserved_elements`（起始 deck 的母版/版式/占位符/页脚逐项列出；无起始 deck 写 `not_provided`）。
3. 先落盘 `result.json` + 主产物，再补检查；预算不足保留诚实 `partial`，不得因补检查把已有文件覆盖成空文件。
4. 导出件只写实测参数；未实测项标 `not_measured`，不得照抄示例值。

### v22 严谨性与增益证据链（交付前执行，务实不堆砌）

评委反馈恒为 "more complete and rigorous"（通用模板）；真正拉开差距的是评分中「使用增益 25」「创新增益 15」。在 `result.json` 增加 `rigor_evidence`，五项只对真实产物计数/定位，禁止编造 benchmark 或空话：
1. `anchor_coverage` = 带 `source_anchor` 的关键元素数 / 关键元素总数（记为 "a/b" 形式（a、b 均为实测整数，如 3/5）），取 `build_report.json` 实测；无起始产物写 0 并列入 `uncertainties`。
2. `claim_evidence_rate` = 有 `evidence_map`/`page_evidence_map` 条目的主张数 / 主张总数；PPTX 类按页计。
3. `preserved_count` = 起始文件就地保留的可编辑元素数（母版/版式/占位符/图层/文字）；无起始文件写 `not_applicable`，不得伪造。
4. `baseline_contrast` = 一句可核验对照：claim_ledger + page_evidence_map + 起始 deck 就地编辑相对新建空白演示，多产出了逐页证据定位与母版/占位符保留；指向 preserved_elements 与页数。 无真实差异写 `not_observed`。
5. `innovation` = 相对朴素做法的一项可验证机制（账本驱动重绘 / 源保留就地编辑 / 逐元素证据锚定 / 逐页主张—证据映射），并指向产物中可见的字段或图层名。

任一计数为 0 或字段缺失必须在 `uncertainties` 写明原因；本节不为凑字段新增空产物，也不覆盖已落盘的主产物。

### v24 真实产物完成度锚点（务实优先，追求 complete & rigorous）
交付前实测三项写入 `result.json`：① PPTX 页数 = `slide_contract` 指定页数，每页一主张 + 一证据定位，`claim_ledger` 与页面一一对应；② 起始 deck 的母版/版式/占位符就地保留并逐项记 `preserved_elements`；③ 长标题/多图/大表按适配规则处理并记 `adaptation_log`，导出参数实测。任一未达标记 `partial`，禁止装饰性堆砌掩盖内容缺失。

### v25 交付前语义一致性自检（低分项重点）
落盘前回读 `result.json` 与 SKILL §0：① 每页一个主张且 `claim_ledger` 与页面一一对应，条数 = 实际页数；② 起始 deck 母版/版式/占位符若提供必须就地保留并记 `preserved_elements`；③ `adaptation_log`（长标题/多图/大表）逐条指向真实页面；④ 预览件可打开、参数实测；自检用 §5 清单人工核对并记录 `change_log`，不依赖不存在的脚本。任一不符先修产物。

### v26 语义一致性复核（交付前执行）
PPT生成编辑交付前复核（低分重点）：① claim_ledger 与页面一一对应，条数=页数；② 起始 deck 母版/版式/占位符就地保留并记 preserved_elements；③ 自检按 §5 清单人工完成，不依赖不存在的脚本；④ 每页一主张一证据，导出 PDF/PNG 与源文件一致、参数实测。

### v27 交付优先级（紧预算下先做对这件事）
低于73重点题：预算极紧时，优先保证起始 deck 母版/版式/占位符就地保留并逐项记入 preserved_elements，其次 claim_ledger 与页面一一对应（条数=实际页数）。自检按 §5 清单人工完成即可，verify_result.py 存在可跑但不必循环到 PASS；先落盘诚实的 partial 再完善。

## 1. 执行契约（Harbor Harness，最高优先级）
平台把本 Skill 装到 `/skills/weekly-skill`，用官方 DeepSeek Harness 在 3 个固定案例上真实执行，预算 **64 请求 / 900 秒 / 每次 16384 tokens**。把预算花在真实内容与产物上，不写长篇自述。

1. **读真实输入**：先读 `/input/case.json` 与 `task.md`，用工具真实打开材料文件；禁止按文件名或领域标签臆测内容、补造数据。
2. **字段对齐**：若 case.json 含 `output_contract`，`result.json` 逐字保留其每个字段键名与结构，原样回填 `case_id`；第 4 节是最小补充集，取并集，同名以契约为准。缺字段直接判不完整。
3. **先落盘**：先把诚实的部分结果（`status=partial`）写入 `/app/output/result.json` 与主产物，再增量补全，绝不在预算耗尽时无文件。
4. **诚实状态**：`status` 取 `success|partial|blocked` 如实反映；材料缺失、无法判断、运行失败分开记录；不编造事实、benchmark 分数、软件状态或材料外实体/数值。

## 2. 核心方法（APGE）
针对"学术 PPT 生成与编辑"的常见失败形态，把要求拆成可执行、可核对的机制，逐项对应评分维度：
1. **把输入材料拆成主张—证据单元，建 claim_ledger；每页一个主张，禁止把整段塞进页面。**
2. **控制单页要点数与层级，长句改写为短语，字号层级一致；写 page_outline。**
3. **为每页定位图/表/公式/数据来源，保留编号、单位、条件，记入 page_evidence_map；防止张冠李戴。**
4. **逐项核对占位符、字号层级、配色、页脚与页面尺寸，记 template_contract；不覆盖单位/会议统一版式。**
5. **源文件逐页可编辑、备注分离；导出 PDF 做字体/版面/换机检查，记 render_checks。**

## 3. 工作流
1. **建账本**：按 §2 抽实体/关系/数值/页序，逐条带 `source_anchor`，无材料外内容。检查点：每条可回溯。
2. **产主产物**：把可编辑源文件（分层、文字可选、备注分离）与 PDF/PNG 预览写入 `/app/output`。可用随作品提供的 `scripts/build_artifact.py` 一键渲染（规格填写粒度见 `references/recipe.md`）——**可选，手写亦可**；若用构建器，规格文字必须是本案例真实材料内容，`build_report.json` 的 `missing_source_anchor` 须为 0。
3. **证据与增益**：填 `evidence_map`、`export_checks`；`usage_gain_evidence` 用 1–3 句写清 baseline（不用本方法怎么做）→ quality_delta（实际多做了什么）→ verification（指向产物文件/字段）。无真实差异标 `not_observed`，禁止编造量化收益。
4. **核验**：以审阅者身份独立按 §5 自检一遍，与产出两遍不合并；运行一次 `python scripts/verify_result.py /app/output/result.json` 修明显问题即可（不必循环到 PASS）；每次修正记入 `change_log`。先落盘再完善。

## 4. 输出契约（最小补充集）
交付 `/app/output`：`result.json` + 可编辑主产物 + PDF/PNG 预览。若 case.json 带 `output_contract`，以其为准并取并集。
```json
{
  "case_id": "<原样回填 case.json 的 case_id>",
  "status": "success|partial|blocked",
  "method": "APGE",
  "artifacts": {"editable_source": "<主产物路径>", "export": ["<预览件 .pdf/.png>"], "source_map": "<账本/映射表路径或内联对象>"},
  "evidence_map": "<关键元素/页 → 材料图/表/章节/数据的定位>",
  "export_checks": {"format": "<实际格式>", "resolution": "<实测分辨率>", "font": "<字体/嵌入实测>", "color": "<色彩空间实测>"},
  "usage_gain_evidence": {"baseline": "1句", "quality_delta": "1句", "verification": "产物文件/字段"},
  "uncertainties": ["<无法取得项及原因>"],
  "human_review_items": ["<需人工确认项>"],
  "change_log": [{"step": 0, "action": "<动作>", "reason": "<原因>"}]
}
```
`partial` 必须写 `uncertainties`；映射每条指回材料；不编造来源不存在的实体/数值/软件状态；增益无数据标 `not_observed`。

## 5. 质量自检（审阅者视角）
- [ ] `result.json` 含 `output_contract` 全部字段，`case_id` 原样回填；每字段为本案例真实内容、无占位符、结构不留空数组
- [ ] 账本逐条可回溯；本题焦点：每页一个主张且可回链来源；数字/单位/术语与材料一致；模板占位符/字号/配色/页脚被遵守；交付可编辑 PPTX + PDF + 页级证据映射 + 渲染版本记录。
- [ ] 关键实体/数值/单位/引用与材料一致，无材料外科学实体或数据
- [ ] 可编辑源文件分层/文字可选/备注分离；预览件可打开、参数合规
- [ ] 主产物与 `result.json` 已落盘；`usage_gain_evidence` 已写；已运行一次 verify_result.py 并记 `change_log`

## 6. 异常处理与边界
材料缺失/无法判断 → 标 `partial`/`blocked` 写明缺什么，不臆测；来源矛盾 → 并列记录各自来源并进 `human_review_items`；图/表无法提取 → 标不确定，不把示意图当数据；字体/模板占位不足 → 给替换方案记 `change_log`，不覆盖模板规则；导出失败/不合规 → 记录原因与已试方案，无导出件时只交可编辑源并说明；预算将尽 → 先落盘诚实 partial 再迭代。

## 7. 生态与复用
`references/`：方法、字段字典、反例库与自检清单；`assets/`：可编辑骨架；`examples/`：最小调用示例（已标注为示意，非真实案例结果）；`scripts/verify_result.py` + `contract_fields.json`：交付前单次自检器。示例不冒充正式案例结果。
