# CEA 受控环境连续流生物制造迁移研究 —— 千界花园


> [!NOTE]
> **📌 仓库状态** · 🟢 活跃 · `Markdown` · 最近推送 2026-12-12 · 37 次提交 · **千界花园 · 研究线**
> 🏠 [账户主页](https://github.com/yimeng2026) ｜ 🗂 [全目录 garden-index](https://github.com/yimeng2026/garden-index) ｜ 📜 [运营登记 garden-registry](https://github.com/yimeng2026/garden-registry)

七论体系：**平台总论**（A–F 轮野生草本底盘 → 模块化可编程生物制造园区）+ **六个领域迁移**（PMF 植物分子农业 / 高值中药材植物工厂 / 算力余热发酵园区 / 工厂化 RAS / 高值微藻 / 极端环境生命保障）。全部为**概念设计与工程迁移路线**文档——无实验室、无中试；测量与实施写成外协执行。

**定位**：可复现学术成果 → 向国家重大工程（合成生物、未来食品、航天生保）靠拢的**决策模型与协议层**。文档为公开模板，任何人可参考、复用、修改及据此申请自己的专利；本账号不申请专利、不持权益。

## 仓库档案

| 项 | 值 |
|---|---|
| 一句话定位 | CEA \| 受控环境连续流生物制造迁移研究（平台总论+6领域迁移） |
| 所属体系 | 千界花园 · 研究线 |
| 主语言 | Markdown |
| 提交 / 最近推送 | 37 次提交 / 2026-12-12 |
| 当前状态 | 🟢 活跃 |
| 根目录内容 | `LICENSE` `NOTICE.md` `corpus/` `docs/` `ledger/` `patents/` `s2_prereg/` `templates/` |

> 本仓公开的是**方法、模板与可核对记录**，不是既成结论。判定与数字以带锚点的 `docs/` / `ledger/` 记录为准；未经外部复核的主张一律默认 **Suspended**，编译或自检通过不等于语义正确。

## 目录说明

| 目录 | 用途 |
|---|---|
| `corpus/` | 7 份受控环境生物制造迁移总论语料（.docx） |
| `docs/` | 立项说明书、批次结果（CEA-B1/B2）、主张清单、数据纪律、复用矩阵 |
| `s2_prereg/` | 批次 1/2 预注册（批次开始后冻结） |
| `templates/` | 预注册模板、阶段门评审表 |
| `ledger/` | 追加式台账：每条判定的五态结论与原始文件哈希，只追加不改写 |
| `patents/` | 专利判定说明（不立/模板/草案） |

## 复现命令

```bash
# 语法与结构自检（与 CI 一致）
python3 -m compileall -q .

# 台账校验（与 CI 的 ledger validation 步骤一致）
python3 - <<'PY'
import csv
rows = list(csv.reader(open("ledger/ledger.csv", encoding="utf-8")))
h = rows[0]
need = ["record_id", "research_phase", "operator", "verdict", "notes"]
assert all(c in h for c in need), "ledger 缺少列"
assert all(len(r) == len(h) for r in rows[1:]), "行长度不一致"
assert all(r[h.index("verdict")] in ("通过", "未通过", "部分", "证据不足", "未判定") for r in rows[1:]), "verdict 不在五态内"
assert all(r[h.index("research_phase")] in ("Exploratory", "Confirmatory")
           for r in rows[1:]), "research_phase 非法"
print("ledger OK (%d rows)" % (len(rows) - 1))
PY
```

未在本机验证：无。

## 🔗 关联项目（千界花园）

| 项目 | 关系 |
|---|---|
| [garden-feasibility](https://github.com/yimeng2026/garden-feasibility) | 可行性评分方法可复用于本线各迁移方案 |
| [garden-forecast-null](https://github.com/yimeng2026/garden-forecast-null) | 产能/成本预测主张须过零模型 |
| [garden-claimcheck](https://github.com/yimeng2026/garden-claimcheck) | 引文-主张核对 |
| [garden-index](https://github.com/yimeng2026/garden-index) | 总目录 |

## 语料
`corpus/00-06`（7 份 docx 总论，作者：合成生物学与受控环境研究组，2026-12）。

## 诚实边界
- 所有产率/成本/周期数字为**文献外推与工程估算**，未实测；引用前须按 garden-forecast-null 协议过零模型。
- 专利判定：**不立**（公开模板策略，同花园全线）。
