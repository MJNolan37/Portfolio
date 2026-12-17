# Quantitative research portfolio

[Matthew Nolan](https://github.com/MJNolan37) · [Current project](https://github.com/MJNolan37/augur-monetary-dynamics) · [Open Atlas](https://mjnolan37.github.io/vd-cloud/) · [Research workflow](https://github.com/MJNolan37/ai-research-playbook)

**What changes when a convincing chart meets a simpler test?** That question runs through my work on market regimes, equity returns and inflation. The projects below show where I kept a useful measure, narrowed a sample or decided to stop.

| Project | Decision | Evidence |
| --- | --- | --- |
| [Augur](https://github.com/MJNolan37/augur-monetary-dynamics) | Compare inflation forecasts on the same dates | [Run the demo](https://github.com/MJNolan37/augur-monetary-dynamics#run-the-demo) · [Test results](https://github.com/MJNolan37/augur-monetary-dynamics/blob/main/docs/preview.md) |
| [V&D Cloud and Atlas](https://github.com/MJNolan37/vd-cloud) | Keep the descriptive measures after a negative result | [Baseline comparisons](https://github.com/MJNolan37/vd-cloud#verified-revised-results) |
| [Project Parallax](https://github.com/MJNolan37/Project-Parallax) | Set a coverage threshold before testing a hypothesis | [Research log](https://github.com/MJNolan37/Project-Parallax/blob/main/RESEARCH_LOG.md) |
| [Options Positioning Research](https://github.com/MJNolan37/options-positioning-research) | Check the contract data before interpreting a chart | [Pipeline](https://github.com/MJNolan37/options-positioning-research#5-engineering-pipeline) · [Example checks](https://github.com/MJNolan37/options-positioning-research/blob/main/results/published_check_summary.json) |

## Current work · Comparing forecasts in Augur

Suppose one inflation model misses a few difficult months because an input arrived late. Its average error could look better even if it made worse forecasts on every month the models shared.

In [Augur](https://github.com/MJNolan37/augur-monetary-dynamics), I require every model in a ranking to forecast the same months at the same horizon. A separate view shows how each model did over its longest available history. The dashboard also distinguishes verified publication dates from estimates.

**Try it.** In the [local synthetic demo](https://github.com/MJNolan37/augur-monetary-dynamics#try-the-first-comparison), nine models share 394 forecast dates at a 12-month horizon. Change the horizon to 24 months and the common sample falls to 370. The demo deliberately links money growth to inflation, so you can inspect the comparison before working with economic data.

**Open question.** Can a model using M2 growth beat the forecast that inflation will persist? I published the source for review and left that question open. Authenticated FRED and ALFRED integration still needs verification.

[Development history](https://github.com/MJNolan37/augur-monetary-dynamics/blob/main/CHANGELOG.md) · [Validation design](https://github.com/MJNolan37/augur-monetary-dynamics/blob/main/docs/validation/README.md) · [Results and limits](https://github.com/MJNolan37/augur-monetary-dynamics/blob/main/docs/preview.md)

## What I kept after a negative result

I wanted to know whether the logic of an Ichimoku cloud could identify useful market regimes from volatility and the dispersion of returns across securities. In [V&D Cloud](https://github.com/MJNolan37/vd-cloud), I tested the idea on QQQ and then on a panel of developed-market ETFs.

The revised analysis found no consistent advantage over simpler baselines. I treated the later period as a retrospective check because the record doesn’t establish that I fixed every choice before that period began. The exploratory tests also lacked a correction for the number of comparisons.

I kept the descriptive measures. [Atlas](https://mjnolan37.github.io/vd-cloud/) puts them in a browser dashboard for TQQQ, with QQQ as a reference. The page shows a saved snapshot that I update manually.

[Revised results](https://github.com/MJNolan37/vd-cloud#verified-revised-results) · [Dashboard calculations](https://github.com/MJNolan37/vd-cloud/tree/main/atlas)

## When I narrowed the sample and paused testing

In [Project Parallax](https://github.com/MJNolan37/Project-Parallax), I rebuilt a published method for separating equity return variation into market, industry and firm components. I excluded 2005–2009 when coverage fell short of the 85% threshold. The remaining 2010–2024 sample projects current S&P 500 members backward, so survivorship bias limits what it can tell us about the historical market.

I completed the measurement stage with 24 known-answer cases. At the [October 25, 2026 review](https://github.com/MJNolan37/Project-Parallax/blob/38411cc050696efde85d7702c9a11b9ad985c693/docs/A1_STATUS.md), the critical value for the first hypothesis was unresolved. I held both empirical tests while that decision remained open.

[Replication notebook](https://github.com/MJNolan37/Project-Parallax/blob/main/notebooks/02_historical_replication.ipynb) · [Comparison paper](https://www.nber.org/system/files/working_papers/w29916/w29916.pdf) · [Case study](https://github.com/MJNolan37/ai-research-playbook/blob/main/case-studies/parallax-validation-gate.md)

## How much data did the checks cover?

For [Options Positioning Research](https://github.com/MJNolan37/options-positioning-research), I converted wide option-chain tables into one row per contract, engineered eight positioning and liquidity features, and charted changes in open interest across 65 dates. The option chains are synthetic. The underlying price path uses daily market data.

The [saved check report](https://github.com/MJNolan37/options-positioning-research/blob/main/results/published_check_summary.json) covers 2,090 contracts on **one date**, July 20, 2026. Ten checks passed and two were informational. I use the longer series to illustrate how to represent gaps and changes in positioning. Predictive performance remains untested.

## How I work

My [AI Research Playbook](https://github.com/MJNolan37/ai-research-playbook) explains how I frame a question, use tools to implement and challenge a method, and decide what the evidence supports. It includes [templates](https://github.com/MJNolan37/ai-research-playbook/tree/main/templates) for research plans, handoffs and decisions.

**Tools** · Python · pandas · NumPy · statsmodels · Plotly · Dash · Matplotlib · Jupyter · Git

## License

Copyright © 2026 Matthew Nolan (MJNolan37). Except where otherwise noted, the original text and diagrams in this repository are licensed under [CC BY 4.0](LICENSE). Linked repositories, external material and third-party assets retain their own licenses and terms.
