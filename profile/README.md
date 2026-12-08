# Reamer Labs

Reamer Research, the AI-driven research, backtesting, and live trading
workstation built on a high-performance C++ core, and Reamer Server, the
institutional order-management core, both running on your own machines.

**[Website](https://reamerlabs.com)** ·
**[Tour](https://reamerlabs.com/tour)** ·
**[Docs](https://reamerlabs.com/docs)** ·
**[Pricing](https://reamerlabs.com/pricing)**

## Reamer Research

Reamer Research is an AI-driven research, backtesting, and live trading
workstation built on a high-performance C++ core. Describe a strategy in
plain English, and your AI agent writes it, backtests it and shows you
every trade.

```bash
uv tool install reamer-research
reamer-research
```

![One request: the agent writes a moving-average strategy, backtests it and opens its trades](https://media.reamerlabs.com/research-5/hero.gif)

You chat with the agent you already use (Claude Code, Codex, Gemini CLI,
Cursor or OpenCode), and six tabs fill as it works: Data, Strategy,
Backtest, Trade diagnostics, Analysis and Live. Fetch your own data in one
ask from Alpaca, Databento, MetaTrader 5 or any REST API. The Live tab
trades one strategy on any number of symbols at Alpaca, ccxt exchanges or
MetaTrader 5 brokers, under limits you set, with loss stops and a kill
switch. Linux, macOS on Apple silicon and Windows; free to install in
Evaluation Mode, $20 per seat per month for the full workstation. For quants
who code, the same core is `pip install reamer-py` and a one-header C++
wrapper.

| Repository | What it holds |
|---|---|
| [reamer-research](https://github.com/reamerlabs/reamer-research) | The app: install, first run, and support through issues |
| [reamer-research-examples](https://github.com/reamerlabs/reamer-research-examples) | MIT example strategies, templates and data scripts, for quants who code |
| [reamer-research-mcp](https://github.com/reamerlabs/reamer-research-mcp) | MCP server and Claude Code plugin: the C++ core from Claude, Cursor and other MCP clients |
| [research-engine-benchmark](https://github.com/reamerlabs/research-engine-benchmark) | Backtrader, NautilusTrader, QuantConnect LEAN and Reamer Research on the same strategies and data, with runners and raw results |

## Reamer Server

The institutional order-management core trading firms build their own live
system around, for Linux. See [reamerlabs.com/products/reamer-server](https://reamerlabs.com/products/reamer-server).

## Contact

Reamer Research questions: [GitHub issues](https://github.com/reamerlabs/reamer-research/issues).
Licensing and support: support@reamerlabs.com. Purchases: hello@reamerlabs.com.
