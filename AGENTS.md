# AGENTS.md

给 AI 编程智能体（以及人类贡献者）的项目说明：在本仓库动手之前先读这一页。格式遵循 [AGENTS.md](https://agents.md/) 约定；与 [CONTRIBUTING.md](CONTRIBUTING.md) 冲突时以 CONTRIBUTING.md 为准。

> 本仓库只用于学习和培训，所有内容不构成投资建议。写任何内容都不要给出买卖某只证券的建议。

## 项目是什么

投资研究、量化、基金实务、AI 投研和企业投资的中文自学与团队培训仓库：学习路径、精选资源、可运行脚本、离线练习 Notebook 和单元测试。

## 目录结构

| 路径 | 内容 |
| --- | --- |
| `README.md` / `README.en.md` | 中文 / 英文首页，两者的导航和起点图要同步 |
| `FULL_LEARNING_PATH.md`、`TOP_RESOURCES_2026.md`、`EVIDENCE_2026.md` | 学习路径（10 章）、精选资源、投资证据与研究纪律 |
| `corporate-investment/` | 企业投资五章 + 模板 |
| `docs/` | 基金实务模板和 AI 投研手册 |
| `scripts/` | 可运行脚本，结果输出到 `reports/`（已忽略，不提交） |
| `notebooks/` | 练习 Notebook，CI 会离线执行 |
| `tests/` | pytest 单元测试 |

## 本地检查（提交前必须通过）

```bash
pip install -r requirements-test.txt
python -m pytest -q
```

- 新脚本放在 `scripts/`，同时在 `tests/` 补单元测试；没有网络或缺少可选依赖时要回退到内置示例数据（设 `INVEST_OFFLINE=1` 可模拟）。
- Notebook 必须离线可运行，不需要任何 API Key。
- 不提交数据文件、运行产物和任何凭据。

## 写作约定

- 正文用简体中文；专有名词首次出现可附英文原名。句子短、说人话，不写空泛的形容词。
- **一手来源优先**：官方文档、标准和法规原文、权威报告；二手解读只作补充，并注明来源性质。
- 数字、日期、版本都要能核实：写明出处和发布日期；会变化的状态写“截至 YYYY-MM-DD”或“YYYY-MM-DD 核对”。
- 只链接、不搬运：不复制第三方的课程正文、书籍内容或 README 大段文字，用自己的话写“适合谁、解决什么问题、怎么用”。
- 新增条目模仿同一张表里现有条目的写法和长度；同类已有更好的，就不再加。
- 法规一律以证监会、交易所等官方原文为准；研究和报告数字只用原文，并标注发布日期。
- 不收录荐股、带单、加密代币推广、付费社群引流或刷星的项目；README 里有付费推广的，条目里要写明。
- 引用回测或业绩数字时写清样本区间和来源；对“漂亮回测”先按 `EVIDENCE_2026.md` 第五节的八个问题检查。

## 自动化

- **链接检查**：push、PR 和每周一定时运行 lychee。暂时打不开的站点加入 `.lycheeignore`，上一行注释写明日期、原因，并以“恢复后删除本行”结尾；对方站点故障的，同时在 [ROADMAP.md](ROADMAP.md) 的“持续跟踪”表记一行。只拦截爬虫、浏览器能正常打开的站点只需注释。`github.com/…/blob/…` 链接在检查时会被换成 raw.githubusercontent.com 地址（GitHub 对 Actions 的匿名页面请求会间歇性返回 503）。
- **内容雷达**：每天由 [content-radar](https://github.com/luckliu2007/content-radar) 生成带 `content-radar` 标签的 Issue，列出已收录项目的健康问题和新候选。候选必须人工核实后才收录；决定不收录的，加入 `.github/radar-ignore.txt`，上一行写 `# YYYY-MM-DD：理由`。

## 提交与 Pull Request

- 一个 PR 只做一件事；标题和描述用中文，写清改了哪些文件、依据是什么，并附来源链接。
- 提交前跑完上面的本地检查；CI 失败先看日志，是对方站点问题就按“自动化”一节处理，不要为了通过检查删掉有效链接。

## 不要做

- 不要修改仓库设置（Pages、About 简介、主题标签、主页地址等由维护者处理）。
- 不要强推（force push）或改写已合并的历史。
- 不要提交任何凭据、API Key 或个人信息。
