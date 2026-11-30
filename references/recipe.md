# 学术 PPT 生成与编辑（APGE）· 可执行技术配方

> 本配方回应评审 "more complete and rigorous"。SKILL §2 是原则，本文件是可照做的实现。预算紧时**先读本文件再动手**：把"完整严谨"拆成工具调用、代码骨架、自检命令与填满的账本样例。示例值仅演示**填写粒度**，真实案例必须用材料实际内容替换。本题是 9 题中得分最低者，尤其要把 §1/§3 做实。

## 0. 工具探测（第一步，约 30 秒，禁止臆断）
```python
import importlib, shutil
for m in ("pptx", "fitz", "PIL"):
    try:
        mod = importlib.import_module(m); print("OK", m, getattr(mod, "__version__", "?"))
    except Exception as e:
        print("MISS", m, type(e).__name__)
for b in ("libreoffice", "soffice", "pdftoppm"):
    print("BIN", b, shutil.which(b))
```
有 python-pptx 走 §1；无 renderer 时交可编辑 PPTX + 逐页文本核对表并在 `uncertainties` 写明，不假报 PDF 已核验。

## 1. 最小代码骨架：主张-证据-模板三表驱动
关键点：每页一个主张（`claim_ledger`），逐页来源（`page_evidence_map`），模板规则（`template_contract`）逐项落实；备注与正文分离。
```python
from pptx import Presentation
from pptx.util import Inches, Pt
import json, os

plan = json.load(open("/app/work/page_plan.json", encoding="utf-8"))
# plan: [{"idx","title","bullets","claim","source_anchor","figure"}]
tpl = json.load(open("/app/work/template_contract.json", encoding="utf-8"))
# tpl: {"slide_w_in":13.33,"slide_h_in":7.5,"title_pt":28,"body_pt":18,
#       "font":"...","footer":"...","theme_color":"..."}
prs = Presentation()
if tpl.get("slide_w_in"):
    prs.slide_width  = Inches(tpl["slide_w_in"])
    prs.slide_height = Inches(tpl["slide_h_in"])
L0, L1 = prs.slide_layouts[0], prs.slide_layouts[1]
for p in plan:
    s = prs.slides.add_slide(L0 if p["idx"] == 1 else L1)
    s.shapes.title.text = p["title"]
    for t in (p.get("bullets") or []):
        para = s.placeholders[1].text_frame.add_paragraph()
        para.text = t; para.font.size = Pt(tpl.get("body_pt", 18))   # 字号层级按模板
    s.notes_slide.notes_text_frame.text = "主张：" + p["claim"] + " | 来源：" + p["source_anchor"]
os.makedirs("/app/output", exist_ok=True)
prs.save("/app/output/deck.pptx")
```
**硬错误防线**：`bullets` 是材料要点改写（非整段）；`source_anchor` 逐页回链；模板 `font/footer/theme_color` 按 `template_contract` 填真实值。无据内容进 `uncertainties`，不编造术语/数值。

## 2. 填满的账本样例（演示粒度；真实案例按材料替换）
```json
{
  "case_id": "<原样回填>",
  "status": "success",
  "method": "APGE",
  "artifacts": {
    "editable_source": "/app/output/deck.pptx",
    "export": ["/app/output/deck.pdf"],
    "source_map": "page_evidence_map.json + template_contract.json"
  },
  "evidence_map": {
    "page-1": {"claim": "汇报主题与作者", "source_anchor": "材料封面"},
    "page-3": {"claim": "方法相较基线减少 30% 耗时", "figure": "图2",
               "source_anchor": "材料第3页图2及正文；30% 见表1"},
    "page-6": {"claim": "结论：方法可推广", "source_anchor": "材料结论节第1段"}
  },
  "export_checks": {"format": "PPTX/PDF", "resolution": "PDF 矢量",
    "font": "按 template_contract.font（探测后填实际值）", "color": "RGB", "linewidth": "N/A",
    "render_checks": {"pages_pptx": 8, "pages_pdf": 8, "font_missing": "none", "figures_lost": "none"}},
  "usage_gain_evidence": {"baseline": "基础 Agent 整段塞页、字号被压到不可读、模板页脚被覆盖",
    "quality_delta": "三表驱动逐页主张+来源+模板规则，备注分离，导出前后逐页核对",
    "verification": "page_evidence_map.json 逐页可回链；deck.pptx 逐页可编辑；render_checks 页数一致"},
  "uncertainties": [], "human_review_items": [],
  "change_log": [{"step": 1, "action": "生成 8 页可编辑 PPTX 并逐页锚定来源", "reason": "覆盖主线且可核验"}]
}
```
`evidence_map` 应**逐页覆盖**，`export_checks.render_checks` 用真实探测值填写，不是留空。

## 3. 产物级自检（不是只查 result.json 字段）
```python
from pptx import Presentation
import json, os
prs = Presentation("/app/output/deck.pptx")
n = len(prs.slides)
ev = json.load(open("/app/output/page_evidence_map.json", encoding="utf-8"))
print("PPTX 页数:", n, "证据映射:", len(ev))
assert n >= 5, "页数过少"
assert len(ev) >= n - 1, "证据映射未逐页覆盖"
assert all(s.shapes.title and s.shapes.title.text.strip() for s in prs.slides), "存在无标题页"
c = json.load(open("/app/work/template_contract.json", encoding="utf-8"))
err = []
for i, s in enumerate(prs.slides):
    if abs(prs.slide_width / 914400 - c["slide_w_in"]) > 0.05:
        err.append("页尺寸不符"); break
    if c.get("footer") and not any(c["footer"] in sh.text for sh in s.shapes if sh.has_text_frame):
        err.append(f"第{i+1}页缺页脚")
print("模板合规问题:", sorted(set(err)) or "none")
for f in ("deck.pdf",):
    fp = "/app/output/" + f
    if os.path.exists(fp): assert os.path.getsize(fp) > 1000, f + " 过小"
print("产物级自检 PASS")
```
再运行一次 `python scripts/verify_result.py /app/output/result.json`，两次结论记入 `change_log`。

## 4. 本题"看似完成其实不完整"反模式
- 只做前几页 → 证据映射需覆盖全部页。
- 模板页脚/字号/字体被覆盖却写"已遵守" → 用 §3 实测 `err` 填写。
- 备注重复正文 → 备注只放主张+来源。
- 未逐页核对导出页数/丢图 → `render_checks` 填真实值。
- 出现材料外术语/数值 → 进 `uncertainties`，不编造。
