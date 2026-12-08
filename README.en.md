# invest-study 📈

[简体中文](README.md) · **English**

[![CI](https://github.com/luckliu2007/invest-study/actions/workflows/backtest.yml/badge.svg)](https://github.com/luckliu2007/invest-study/actions/workflows/backtest.yml)
[![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-blue.svg)](https://www.python.org/)
[![Tests](https://img.shields.io/badge/tests-pytest-green.svg)](./tests)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

A Chinese-language **self-study and team-training repo** for investment research, quant, fund operations, AI-assisted research and **corporate investment**: learning paths, curated resources, runnable scripts, offline practice notebooks and tests, maintained from public sources.

> ⚠️ For learning and training only. **Nothing in this repo is investment advice.**

## Quick navigation

- 🔬 **Evidence and research discipline (2026)**: [`EVIDENCE_2026.md`](./EVIDENCE_2026.md): long-run active vs. passive results, the investor timing gap, factor replication, backtest overfitting, evaluations of AI research tools; with ten research rules and eight questions to ask
- 🏢 **Corporate investment**: [`corporate-investment/`](./corporate-investment): capital allocation and project appraisal, investment committees and governance, CVC and industry funds, M&A and integration, cross-border compliance; with templates for IC memos, due-diligence checklists and a 100-day integration plan
- 📍 **Full learning path**: [`FULL_LEARNING_PATH.md`](./FULL_LEARNING_PATH.md): 10 chapters, from theory to practice, code and projects
- 🌟 **Curated resources (2026)**: [`TOP_RESOURCES_2026.md`](./TOP_RESOURCES_2026.md): courses, books, data, investor archives, AI
- 🤖 **AI research playbook**: [`docs/ai_finance_playbook.md`](./docs/ai_finance_playbook.md)
- 📋 **Fund operations templates**: [`docs/`](./docs): setup checklist, PPM, partnership agreement
- 🛠️ **Runnable scripts**: [`scripts/`](./scripts): screening, portfolio optimization, fundraising tracker, exit simulation, capital budgeting, backtest credibility
- ✅ **Tests and CI**: [`tests/`](./tests) (pytest) run on every push and PR, plus a weekly scheduled run

## Where to start

```mermaid
flowchart LR
    G{"Your goal"} --> P["Personal investing"]
    G --> Q["Quant research"]
    G --> F["Fund operations"]
    G --> C["Corporate investment"]
    G --> A["AI-assisted research"]
    P --> P1["Evidence, section 1<br/>five evidence-based facts"] --> P2["Learning path, ch. 1 and 4<br/>theory · portfolio and risk"] --> P3["Notebooks 01, 03"]
    Q --> Q1["Learning path, ch. 3 and 4<br/>screening · portfolio and risk"] --> Q2["Notebooks 02, 03, 06<br/>look-ahead bias · overfitting"] --> Q3["Evidence, sections 2 and 4<br/>factor replication · ten research rules"]
    F --> F1["Learning path, ch. 2 and 5<br/>fund setup · post-investment and exit"] --> F2["docs/ templates<br/>setup checklist · PPM · partnership agreement"] --> F3["Fundraising tracker · exit simulation scripts"]
    C --> C1["corporate-investment/<br/>five chapters + templates"] --> C2["Capital budgeting script · Notebook 05"]
    A --> A1["AI research playbook"] --> A2["Evidence, section 3"] --> A3["Learning path, ch. 9<br/>AI research in practice"]
```

## Quick start

```bash
pip install -r requirements.txt         # full environment (or requirements-ci.txt for a quick try)
python scripts/sector_screening.py 汽车整车   # screen an Eastmoney industry board → reports/sector_screening.csv
python scripts/optimize_portfolio.py    # portfolio optimization → reports/portfolio_weights.csv
python scripts/fund_raise_tracker.py    # fundraising tracker → reports/fund_raise_tracker.xlsx
python scripts/exit_simulation.py       # exit-premium IRR simulation → reports/exit_simulation.csv
python scripts/capital_budgeting.py     # project appraisal (NPV / IRR / payback / scenarios / sensitivity) → reports/capital_budgeting.csv
python scripts/backtest_stats.py        # backtest credibility: reproduces the Deflated Sharpe Ratio paper's worked example → reports/backtest_stats.csv
```

Every script falls back to built-in sample data when there is no network or an optional dependency is missing, so the workflow always runs. Live industry-board data comes from an Eastmoney endpoint that is usually reachable only from mainland China; set `INVEST_OFFLINE=1` to use the sample data directly.

### Practice notebooks

Run `jupyter lab notebooks/` and work through them in order. They run offline and are executed in CI.

| Notebook | Topic |
| --- | --- |
| `01_data_and_visualization` | Returns, volatility, drawdowns, correlation |
| `02_factor_backtest_lookahead` | A momentum-factor backtest and look-ahead bias (shown with pure random data) |
| `03_portfolio_risk` | Portfolio optimization, risk contribution, VaR / CVaR |
| `04_options_pricing` | Black-Scholes, the Greeks, Monte Carlo pricing |
| `05_ma_valuation` | M&A valuation: DCF, pricing synergies, goodwill impairment |
| `06_backtest_overfitting` | Backtest overfitting: selection bias and the Deflated Sharpe Ratio |

## Run the tests

```bash
pip install -r requirements-test.txt
pytest
```

## Contributing

Resource suggestions, link fixes and new notebooks are welcome, in English too. The issue forms are in Chinese, but answers in English are fine: [suggest a resource](https://github.com/luckliu2007/invest-study/issues/new?template=resource-suggestion.yml), [report a broken link](https://github.com/luckliu2007/invest-study/issues/new?template=broken-link.yml), [report a factual error](https://github.com/luckliu2007/invest-study/issues/new?template=content-error.yml), [report a script bug](https://github.com/luckliu2007/invest-study/issues/new?template=script-bug.yml). Inclusion rules are in [CONTRIBUTING.md](CONTRIBUTING.md); AI coding agents should read [AGENTS.md](AGENTS.md) first. Next steps are in [ROADMAP.md](ROADMAP.md).

## License

[MIT](LICENSE). Linked third-party content keeps its own license.
