# invest-study 📈

[![CI](https://github.com/luckliu2007/invest-study/actions/workflows/backtest.yml/badge.svg)](https://github.com/luckliu2007/invest-study/actions/workflows/backtest.yml)
[![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-blue.svg)](https://www.python.org/)
[![Tests](https://img.shields.io/badge/tests-pytest-green.svg)](./tests)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

**简体中文** · [English](README.en.md)

> 投资研究 / 量化 / 基金实务 / **企业投资**的**系统性自学与团队培训仓库**。
> 由交易分析团队基于公开资料持续维护，融合基本面、技术面、量化与 AI 投研新风。

> **English**: A Chinese-language self-study and training repo for investment research, quant, AI-assisted research and corporate investment — learning paths, curated resources (regulations from official sources), an evidence page with dated primary sources, offline notebooks and tested Python scripts. Educational only; not investment advice.

## 🧭 快速导航
- 🔬 **投资证据与研究纪律（2026）**：[`EVIDENCE_2026.md`](./EVIDENCE_2026.md)（主动与被动基金的长期对比、投资者的买卖时点损失、因子复现、回测过拟合、AI 投研评测；附十条研究纪律和八个检查问题）
- 🏢 **企业投资模块**：[`corporate-investment/`](./corporate-investment)（资本配置与项目评估、投决会与治理、CVC 与产业基金、并购与整合、跨境合规，附投决会报告、尽调清单、100 天整合计划等模板）
- 📍 **完整学习路径**：[`FULL_LEARNING_PATH.md`](./FULL_LEARNING_PATH.md)（10 章，理论→实战→代码→项目）
- 🌟 **全网精选资源(2026)**：[`TOP_RESOURCES_2026.md`](./TOP_RESOURCES_2026.md)（课程/书/数据/大师/AI）
- 🤖 **AI 投研手册**：[`docs/ai_finance_playbook.md`](./docs/ai_finance_playbook.md)
- 📋 **基金实务模板**：[`docs/`](./docs)（设立清单 / PPM / 合伙协议）
- 🛠️ **可运行脚本**：[`scripts/`](./scripts)（筛选 / 组合优化 / 募集跟踪 / 退出模拟 / 资本预算 / 回测可信度）
- ✅ **单元测试**：[`tests/`](./tests)（`pytest`，覆盖脚本核心逻辑与降级路径）
- 🔧 **自动化 CI**：[`.github/workflows/backtest.yml`](./.github/workflows/backtest.yml)（test + smoke 两段式）

## 🗺️ 按目标选起点

```mermaid
flowchart LR
    G{"你的目标"} --> P["个人投资"]
    G --> Q["量化研究"]
    G --> F["基金实务"]
    G --> C["企业投资"]
    G --> A["AI 投研"]
    P --> P1["投资证据 第一节<br/>五个有证据的事实"] --> P2["学习路径 第 1、4 章<br/>基础理论 · 组合与风险"] --> P3["Notebook 01、03"]
    Q --> Q1["学习路径 第 3、4 章<br/>筛选 · 组合与风险"] --> Q2["Notebook 02、03、06<br/>前视偏差 · 过拟合"] --> Q3["投资证据 第二、四节<br/>因子复现 · 十条研究纪律"]
    F --> F1["学习路径 第 2、5 章<br/>基金设立 · 投后与退出"] --> F2["docs/ 模板<br/>设立清单 · PPM · 合伙协议"] --> F3["募集跟踪 · 退出模拟脚本"]
    C --> C1["corporate-investment/<br/>五章 + 模板"] --> C2["资本预算脚本 · Notebook 05"]
    A --> A1["AI 投研手册"] --> A2["投资证据 第三节"] --> A3["学习路径 第 9 章<br/>AI 投研实战"]
```

## 🗂️ 资源总览（GitHub 开源项目）
| # | 项目 | 简介 | 链接 |
|---|------|------|------|
| 1 | awesome-quant | 量化总索引（库/数据/书单） | https://github.com/wilsonfreitas/awesome-quant |
| 2 | OpenBB | 开源金融数据平台（Python / Excel / MCP / REST API） | https://github.com/OpenBB-finance/OpenBB |
| 3 | Machine Learning for Trading | 算法交易 ML 代码 | https://github.com/stefan-jansen/machine-learning-for-trading |
| 4 | financial-machine-learning | 金融 ML 案例集 | https://github.com/firmai/financial-machine-learning |
| 5 | pybroker | ML 算法交易框架 | https://github.com/edtechre/pybroker |
| 6 | QuantConnect/Lean | 机构级回测引擎 | https://github.com/QuantConnect/Lean |
| 7 | bt | 组合回测框架 | https://github.com/pmorissette/bt |
| 8 | yfinance | 行情/财报抓取 | https://github.com/ranaroussi/yfinance |
| 9 | quantstats | 绩效/风险分析 | https://github.com/ranaroussi/quantstats |
| 10 | FinanceToolkit | 财务+估值工具 | https://github.com/JerBouma/FinanceToolkit |
| 11 | mplfinance | K线图表 | https://github.com/matplotlib/mplfinance |
| 12 | Qlib | 微软 AI 量化平台（因子/模型/回测，支持 A 股） | https://github.com/microsoft/qlib |
| 13 | skfolio | scikit-learn 风格的组合优化，内置交叉验证防过拟合 | https://github.com/skfolio/skfolio |
| 14 | vectorbt | 向量化回测，批量比较参数组合 | https://github.com/polakowo/vectorbt |

> 更多课程/书单/数据/大师资源见 [`TOP_RESOURCES_2026.md`](./TOP_RESOURCES_2026.md)。

## 📂 仓库结构
```
invest-study/
├─ README.md                     # 本文件：导航 + 资源总览
├─ FULL_LEARNING_PATH.md        # 完整学习路径（10 章）
├─ TOP_RESOURCES_2026.md        # 全网精选资源（2026）
├─ EVIDENCE_2026.md             # 投资证据与研究纪律（2026）
├─ corporate-investment/        # 企业投资模块（五章 + 模板）
├─ requirements.txt             # 完整学习环境依赖
├─ requirements-ci.txt          # CI 冒烟测试最小依赖
├─ scripts/                     # 可运行脚本（结果输出到 reports/）
│  ├─ sector_screening.py       # 赛道/因子筛选
│  ├─ optimize_portfolio.py     # 组合优化（最小波动/最大夏普）
│  ├─ fund_raise_tracker.py     # 募集进度跟踪(xlsx)
│  ├─ exit_simulation.py        # 退出/并购溢价 IRR 模拟
│  ├─ capital_budgeting.py      # 项目投资评估（NPV/IRR/情景/敏感性）
│  └─ backtest_stats.py         # 回测可信度（PSR / 折减夏普比率 DSR）
├─ tests/                       # pytest 单元测试（覆盖降级路径）
├─ docs/                        # 模板与手册
│  ├─ fund_setup_checklist.md
│  ├─ PPM_template.md
│  ├─ partnership_agreement_template.md
│  └─ ai_finance_playbook.md
├─ .github/workflows/backtest.yml    # CI：push/PR + 每周一巡检（产物存 artifact）
├─ notebooks/                       # 练习 Notebook（离线可运行，CI 自动执行）
│  ├─ 01_data_and_visualization.ipynb      # 收益、波动、回撤、相关性
│  ├─ 02_factor_backtest_lookahead.ipynb   # 动量因子回测与前视偏差
│  ├─ 03_portfolio_risk.ipynb              # 组合优化、风险贡献、VaR/CVaR
│  ├─ 04_options_pricing.ipynb             # Black-Scholes、希腊字母、蒙特卡洛定价
│  ├─ 05_ma_valuation.ipynb                # 并购估值：DCF、协同效应定价、商誉减值
│  └─ 06_backtest_overfitting.ipynb        # 回测过拟合：选择偏差与折减夏普比率
├─ data/  reports/                   # 数据与输出目录
```

## 🚀 快速开始
```bash
pip install -r requirements.txt         # 完整环境（或只装 requirements-ci.txt 快速体验）
python scripts/sector_screening.py 汽车整车   # 按东方财富行业板块筛选 → reports/sector_screening.csv
python scripts/optimize_portfolio.py    # 跑组合优化 → reports/portfolio_weights.csv
python scripts/fund_raise_tracker.py    # 生成募集跟踪表 → reports/fund_raise_tracker.xlsx
python scripts/exit_simulation.py       # 退出溢价 IRR 模拟 → reports/exit_simulation.csv
python scripts/capital_budgeting.py     # 项目投资评估（NPV/IRR/回收期/情景/敏感性）→ reports/capital_budgeting.csv
python scripts/backtest_stats.py        # 回测可信度：复现折减夏普比率论文的数值例子 → reports/backtest_stats.csv
```

**练习 Notebook**（离线可运行）：`jupyter lab notebooks/`，按 01 → 06 的顺序做（05 为企业并购估值）。第 2 个用纯随机数据演示**前视偏差**：信号没有滞后时，毫无规律的数据也能回测出年化 60% 以上、夏普 6 的“策略”。第 6 个演示**选择偏差**：200 个毫无预测能力的策略里，样本内最好的那个年化夏普 1.4，如实计入 200 次试验后，折减夏普比率只有 0.39。

> 所有脚本在无网络 / 缺少可选依赖时会自动降级为内置示例数据，保证流程可跑通。
> 行业筛选的实盘数据来自东方财富行业板块接口，通常只在国内网络可访问；设置 `INVEST_OFFLINE=1` 可直接用示例数据。

## ✅ 运行测试

```bash
pip install -r requirements-test.txt    # 轻量测试依赖
pytest                                   # 运行全部单元测试
```

## 路线图

下一步的补强方向和维护机制见 [ROADMAP.md](ROADMAP.md)。

## 🤝 贡献

欢迎补充资源、修正链接、提交练习 Notebook。用 Issue 表单最快：[推荐资源](https://github.com/luckliu2007/invest-study/issues/new?template=resource-suggestion.yml)、[报告失效链接](https://github.com/luckliu2007/invest-study/issues/new?template=broken-link.yml)、[内容勘误](https://github.com/luckliu2007/invest-study/issues/new?template=content-error.yml)、[脚本或 Notebook 报错](https://github.com/luckliu2007/invest-study/issues/new?template=script-bug.yml)；也可以直接发 PR。收录标准和代码要求见 [贡献指南](CONTRIBUTING.md)，参与前请读 [行为准则](CODE_OF_CONDUCT.md)。

---
⚠️ 本仓库为学习/培训用途，所有内容不构成投资建议。
