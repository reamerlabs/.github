# Reamer Labs

Reamer Labs makes Reamer Research, an AI-driven research, backtesting, and
live trading workstation, built for chart traders who have a setup of their
own.

Your data. Your broker. Your AI. Your computer.

**[Website](https://reamerlabs.com)** ·
**[Tour](https://reamerlabs.com/tour)** ·
**[Watch it work, 4:35](https://youtu.be/yrgpmiiHmA8)** ·
**[How to backtest your setup](https://reamerlabs.com/faq/how-to-backtest-a-trading-strategy)** ·
**[Docs](https://reamerlabs.com/docs)** ·
**[Pricing](https://reamerlabs.com/pricing)**

## Reamer Research

Describe your setup in plain English. AI tests it on years of prices with your
real costs, then trades it live at your broker, under limits you set. Every
trade opens on its own chart, so you can see why it won or lost.

[Install free](https://reamerlabs.com/download): 14 days with every backtest at
full size, started with one click, no card and no email. Then $20 a month,
which opens live trading.

![One request: the agent writes a moving-average strategy, backtests it and opens its trades](https://media.reamerlabs.com/research-5/hero.gif)

Sign in with ChatGPT and start asking: a free plan works, within OpenAI's
limits, and the agent it uses comes with the app. Or connect Claude Code,
Cursor, Gemini CLI or OpenCode. Six tabs fill as it works: Strategy, Data,
Analysis, Backtest, Trade diagnostics and Live. Ask for RSI, MACD, ATR or any
of more than 150 indicators by name, or describe the formula of your own.

Fetch your own data in one ask from Alpaca, Databento, a crypto exchange,
MetaTrader 5 on Windows or any vendor with a REST API. The Live tab
trades one strategy on any number of symbols at Alpaca, ccxt exchanges or
MetaTrader 5 brokers, under limits you set, with loss stops and a kill
switch. It runs on Linux, macOS on Apple silicon and Windows.

One bar takes up to 262,144 orders, and the number of tickers has no limit. On a 2017 laptop,
Reamer Research 5.14.0 (engine 4.26.0) backtested 50,000 stocks over 20
years of daily bars, mean-variance rebalanced every month, in 4.7 minutes,
and ran one bar of 262,144 orders in 4.84 s. Pushed to the limit, the same
laptop ran 262,144 stocks over 20 years, about 262,000 orders every month,
in 30.6 minutes on Reamer Research 5.14.0 (engine 4.26.1): 93 GB of bars,
63 million orders, every one filled. These were speed tests, so the prices
were generated to fill markets that size
([scripts and results](https://github.com/reamerlabs/reamer-research-examples/tree/main/research/capacity-curve)).

| Repository | What it holds |
|---|---|
| [reamer-research](https://github.com/reamerlabs/reamer-research) | The app: install, first run, and support through issues |
| [reamer-research-examples](https://github.com/reamerlabs/reamer-research-examples) | MIT example strategies, templates and data scripts, for traders who write their own code |
| [reamer-research-mcp](https://github.com/reamerlabs/reamer-research-mcp) | MCP server and Claude Code plugin: the C++ core from Claude, Cursor and other MCP clients |
| [research-engine-benchmark](https://github.com/reamerlabs/research-engine-benchmark) | Backtrader, NautilusTrader, QuantConnect LEAN and Reamer Research on the same strategies and data, with runners and raw results |

## Contact

Reamer Research questions: [GitHub issues](https://github.com/reamerlabs/reamer-research/issues).
Licensing and support: support@reamerlabs.com. Purchases: hello@reamerlabs.com.
