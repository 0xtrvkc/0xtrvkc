# Sirapob Dangpad

### I find problems in messy data, work out what's really going on, and build tools that answer the question, using AI to build them.

Bangkok, Thailand · [cryptotrvkc@gmail.com](mailto:cryptotrvkc@gmail.com) · [Portfolio](https://0xtrvkc.github.io/Portfolio/) · [All projects](https://github.com/0xtrvkc?tab=repositories)

Most of my projects start the same way: a number looks convincing, and I don't trust it yet.
A grid bot shows profit while its inventory is underwater. A famous indicator "calls every top" only in hindsight. A loan looks cheap until the price drops 30%.
I dig into the data, find where the usual answer breaks, and ship a tool that shows the full picture, including the parts that make the result look worse.

**How I work**

1. **Notice the problem.** Usually it's a question I had myself that the existing tools answered badly or not at all.
2. **Analyze it.** Get the data, define the rules exactly (what counts as a "top"? which data was known on that day?), and test whether the idea holds up.
3. **Build the answer.** I write the spec, logic and checks; AI writes most of the code. I review the calculations, edge cases and UX, and decide what ships.
4. **Keep it honest and alive.** Backtests, in-sample warnings, daily data refreshes through GitHub Actions, and iteration after launch.

![Question → data → analysis → visual → decision](assets/data-to-decision.svg)

## Problems I've worked on

| Problem | What I found / built | Try it |
| --- | --- | --- |
| **Where is Bitcoin in its cycle, and which indicators can I actually trust?** Dozens of cycle indicators, each shown on its own and rarely tested. | A cycle monitor with 17 on-chain, miner and trend indicators, one composite, and a backtest of every indicator against past tops and bottoms. It includes walk-forward (no future data) modes and flags in-sample results. Data refreshes daily. It replaced my earlier [MVRV dashboard](https://github.com/0xtrvkc/dynamic-btc-analytics-dashboard): I moved its valuation-zone view over and retired the rest. | [BTC Cycle Monitor](https://0xtrvkc.github.io/btc-monitoring-dashboard/) |
| **Grid bots look profitable while the inventory they hold is losing money.** | A backtester that separates realized cash flow from open inventory, so the hidden loss is visible. | [BTC Grid Sandbox](https://0xtrvkc.github.io/btc-grid-sandbox/) |
| **How often does BTC break a Friday 0DTE range?** Historical spot data doesn't answer this directly. | A research tool with configurable breach tests, historical cases and reporting modes. | [BTC Options Sandbox](https://0xtrvkc.github.io/btc-options-sandbox/) |
| **What does a BTC-backed loan really cost** once price, LTV, repayment and opportunity cost interact? | A scenario modeller that shows the trade-offs side by side. | [BTC Loan Analyzer](https://0xtrvkc.github.io/btcLoanAnalyzer/) |
| **Does my forex strategy have an edge, and how big a position can I take without ruin?** | A calculator for expectancy, risk of ruin and safe position size. | [Jarn-Neow](https://jarn-neow.vercel.app) |
| **Temporary notes and screenshots pile up and never go away.** | A clipboard whose items erase themselves on a schedule. | [Fade](https://0xtrvkc.github.io/Fade-self-erasing-clipboard/) |

## What I'm good at

- **Asking the right question.** Turning "this feels off" into a precise, testable definition.
- **Working with data.** Collecting, cleaning, defining metrics, backtesting, and checking for look-ahead bias.
- **Making it readable.** Charts and dashboards that someone can act on, with the assumptions written down.
- **Shipping and maintaining.** Static sites, automated data pipelines (GitHub Actions), and continuous iteration.
- **Building with AI.** I direct AI to write the code, then verify the output myself. I can read and adjust HTML, CSS, JavaScript and Python, and I'm open about how the work gets done.

**Tools:** Python · JavaScript · Chart.js · GitHub Actions · REST APIs · Google Sheets · Firebase
**Languages:** Thai (native) · English (working proficiency)

## Activity

Generated automatically from public repository data.

<!-- DELIVERY-SNAPSHOT:START -->
![Maintained projects](https://img.shields.io/badge/Maintained_projects-28-2563eb?style=for-the-badge)
![Recently active](https://img.shields.io/badge/Active_30d-13-dc2626?style=for-the-badge)
![Automated projects](https://img.shields.io/badge/Automated_projects-4-eab308?style=for-the-badge)
![Automation health](https://img.shields.io/badge/Automation_health-4/4-2563eb?style=for-the-badge)

### Work in practice

| Work area | Example | What the product helps someone do |
| --- | --- | --- |
| Analytics & reporting | [btc-monitoring-dashboard](https://github.com/0xtrvkc/btc-monitoring-dashboard) | Check where BTC is in its cycle with 17 backtested indicators |
| Scenario & risk tools | [btc-grid-sandbox](https://github.com/0xtrvkc/btc-grid-sandbox) | Compare grid cash flow, open inventory and range risk |
| Productivity & workflows | [Fade-self-erasing-clipboard](https://github.com/0xtrvkc/Fade-self-erasing-clipboard) | Organize temporary content and control when it expires |

<sub>Updated 2026-12-16 21:04 UTC · Automation health means healthy or ready scheduled workflows among tracked production projects.</sub>
<!-- DELIVERY-SNAPSHOT:END -->

![Project activity](assets/delivery-brief.svg)

### Automated data pipelines

<!-- WORKFLOW-TRACKER:START -->
| Project | Scheduled workflows | Latest run | Status |
| --- | --- | --- | --- |
| [Profile](https://github.com/0xtrvkc/0xtrvkc/actions) | 2 scheduled workflows | 2026-12-16 | Healthy |
| [BTC Options Sandbox](https://github.com/0xtrvkc/btc-options-sandbox/actions) | 1 scheduled workflow | 2026-12-16 | Healthy |
| [BTC Loan Analyzer](https://github.com/0xtrvkc/btcLoanAnalyzer/actions) | 1 scheduled workflow | 2026-12-16 | Healthy |
| [BTC Cycle Monitor](https://github.com/0xtrvkc/btc-monitoring-dashboard/actions) | 1 scheduled workflow | 2026-12-16 | Healthy |
<!-- WORKFLOW-TRACKER:END -->

### Recently updated

<!-- RECENT-REPOS:START -->
| Project | What it helps with | Last code push |
| --- | --- | ---
| [dynamic-btc-analytics-dashboard](https://github.com/0xtrvkc/dynamic-btc-analytics-dashboard) | Interpret MVRV, cycles, and drawdowns | 2026-12-16 |
| [btc-options-sandbox](https://github.com/0xtrvkc/btc-options-sandbox) | Study Friday 0DTE range and breach risk | 2026-12-16 |
| [btc-monitoring-dashboard](https://github.com/0xtrvkc/btc-monitoring-dashboard) | Track BTC halving-cycle position with 17 backtested indicators | 2026-12-16 |
| [dynamic-btc-dxy-analytics-dashboard](https://github.com/0xtrvkc/dynamic-btc-dxy-analytics-dashboard) | Explore BTC and DXY analytics | 2026-12-16 |
| [BTC-Daily-Short-Call-Premium-Income-Checklist](https://github.com/0xtrvkc/BTC-Daily-Short-Call-Premium-Income-Checklist) | Review a daily BTC short-call checklist | 2026-12-16 |
| [Portfolio](https://github.com/0xtrvkc/Portfolio) | Browse selected projects | 2026-12-15 |
| [Jarn-Neow](https://jarn-neow.vercel.app) | Check forex strategy edge, risk of ruin, and safe position size | 2026-12-14 |
| [jote-pap](https://github.com/0xtrvkc/jote-pap) | Jote pap | 2026-12-09 |
| [btcLoanAnalyzer](https://github.com/0xtrvkc/btcLoanAnalyzer) | Compare BTC-loan LTV and repayment paths | 2026-12-05 |
| [btc-grid-sandbox](https://github.com/0xtrvkc/btc-grid-sandbox) | Compare grid returns, inventory, and range risk | 2026-12-02 |
| [btcEmaCrossBacktest](https://github.com/0xtrvkc/btcEmaCrossBacktest) | Test dual-EMA crossover strategies | 2026-12-02 |
| [funding-rate-watch](https://github.com/0xtrvkc/funding-rate-watch) | Funding rate watch | 2026-12-02 |
<!-- RECENT-REPOS:END -->

---

I build in public. Financial projects are research and education tools, not investment advice.
