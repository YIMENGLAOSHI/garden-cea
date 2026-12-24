# CEA 受控环境连续流生物制造迁移研究 —— 千界花园


> [!NOTE]
> **📌 仓库状态** · 🟢 活跃 · `Markdown` · 最近推送 2026-12-25 · 提交历史见 [commits](https://github.com/YIMENGLAOSHI/garden-cea/commits/main) · **千界花园 · 研究线**
> 🏠 [账户主页](https://github.com/YIMENGLAOSHI) ｜ 🗂 [全目录 garden-index](https://github.com/YIMENGLAOSHI/garden-index) ｜ 📜 [运营登记 garden-registry](https://github.com/YIMENGLAOSHI/garden-registry)

七论体系：**平台总论**（A–F 轮野生草本底盘 → 模块化可编程生物制造园区）+ **六个领域迁移**（PMF 植物分子农业 / 高值中药材植物工厂 / 算力余热发酵园区 / 工厂化 RAS / 高值微藻 / 极端环境生命保障）。全部为**概念设计与工程迁移路线**文档——无实验室、无中试；测量与实施写成外协执行。

**定位**：可复现学术成果 → 向国家重大工程（合成生物、未来食品、航天生保）靠拢的**决策模型与协议层**。文档为公开模板，任何人可参考、复用、修改及据此申请自己的专利；本账号不申请专利、不持权益。

## 仓库档案

| 项 | 值 |
|---|---|
| 一句话定位 | CEA \| 受控环境连续流生物制造迁移研究（平台总论+6领域迁移） |
| 所属体系 | 千界花园 · 研究线 |
| 主语言 | Markdown（GitHub 语言统计未检出，仓内为 .md 与 .docx） |
| 提交 / 最近推送 | 43 次提交 / 2026-12-15 |
| 当前状态 | 🟢 活跃 |
| 根目录内容 | `LICENSE` `NOTICE.md` `SECURITY.md` `corpus/` `docs/` `ledger/` `patents/` `s2_prereg/` `templates/` |

> 本仓公开的是**方法、模板与可核对记录**，不是既成结论。判定与数字以带锚点的 `docs/` / `ledger/` 记录为准；未经外部复核的主张一律默认 **Suspended**，编译或自检通过不等于语义正确。

## 状态与许可

- **状态**：🟢 活跃 —— GitHub `archived=false`，默认分支 `main`。上表「提交 / 最近推送」是 2026-12-15 的快照，之后每次提交都会改变它。
- **许可**：**CC BY 4.0**，以 [LICENSE](LICENSE) 为准 —— 本仓只有文档与语料（`.md` / `.docx`），没有代码段，因此 `LICENSE` 未附 MIT 部分。GitHub 许可证识别结果为 Other，不是单一 SPDX 许可证。
- **归属与安全**：体系归属与署名见 [NOTICE.md](NOTICE.md)；漏洞请按 [SECURITY.md](SECURITY.md) 私下报告，不要开公开 issue。

## 目录说明

| 目录 | 用途 |
|---|---|
| `corpus/` | 7 份受控环境生物制造迁移总论语料（.docx） |
| `docs/` | 立项说明书、批次结果（CEA-B1/B2）、主张清单、数据纪律、复用矩阵 |
| `s2_prereg/` | 批次 1/2 预注册（批次开始后冻结） |
| `templates/` | 预注册模板、阶段门评审表 |
| `ledger/` | 追加式台账：每条判定的五态结论与原始文件哈希，只追加不改写（当前 7 行：CEA-B1 1 行 + CEA-B2 6 行） |
| `patents/` | 专利判定说明（不立/模板/草案） |

## 复现命令

```bash
# 语法与结构自检（与 CI 一致）
python3 -m compileall -q .

# 台账校验（与 CI 的 ledger validation 步骤一致）
python3 - <<'PY'
import csv
rows = list(csv.reader(open("ledger/ledger.csv", encoding="utf-8")))
need = ["record_id","date","project","batch","research_phase","operator",
        "prereg_commit","raw_file","raw_sha256","verdict","notes"]
miss = [c for c in need if c not in rows[0]]
assert not miss, "missing %s" % miss
i = rows[0].index("verdict"); ip = rows[0].index("research_phase")
for r in rows[1:]:
    assert len(r) == len(rows[0]), "row length mismatch"
    assert r[i] in ("通过","未通过","部分","证据不足","未判定"), r
    assert r[ip] in ("Exploratory","Confirmatory"), r
print("ledger OK (%d rows)" % (len(rows)-1))
PY
```

已在本机（Linux，Python 3.13）跑通：台账校验输出 `ledger OK (7 rows)`。本仓 verdict 枚举为「通过 / 未通过 / 部分 / 证据不足 / 未判定」，与其他花园仓的「通过 / 未通过 / 跳过 / 受阻 / 未运行」不同，以本仓 CI 与 `ledger/ledger.csv` 为准。CI 另有 structure 一步，见 `.github/workflows/ci.yml`。

## 🔗 关联项目（千界花园）

| 项目 | 关系 |
|---|---|
| [garden-feasibility](https://github.com/YIMENGLAOSHI/garden-feasibility) | 可行性评分方法可复用于本线各迁移方案 |
| [garden-forecast-null](https://github.com/YIMENGLAOSHI/garden-forecast-null) | 产能/成本预测主张须过零模型 |
| [garden-claimcheck](https://github.com/YIMENGLAOSHI/garden-claimcheck) | 引文-主张核对 |
| [garden-index](https://github.com/YIMENGLAOSHI/garden-index) | 总目录 |

## 语料
`corpus/00-06`（7 份 docx 总论，作者：合成生物学与受控环境研究组，2026-12）。

## 诚实边界
- 所有产率/成本/周期数字为**文献外推与工程估算**，未实测；引用前须按 garden-forecast-null 协议过零模型。
- 专利判定：**不立**（公开模板策略，同花园全线）。
