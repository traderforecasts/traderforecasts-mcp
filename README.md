<p align="center">
  <img src="assets/logo.png" alt="TraderForecasts" width="96" height="96">
</p>

<h1 align="center">TraderForecasts AI Trading Assistant (MCP server)</h1>

<p align="center">
  Strategy backtests and pattern-based forecasts for 800+ markets, right in ChatGPT and Claude.<br>
  Remote MCP server · read-only · no installation · no API key
</p>

---

The TraderForecasts connector lets Claude or ChatGPT answer questions from the data published on
[traderforecasts.com](https://traderforecasts.com): the best backtested trading strategies for an index, a market
or a single symbol, the best forecasts by expected change, accuracy and confidence, and signal changes for
stocks, ETFs, indices, forex, commodities and crypto.
Every answer includes the date of the data and a link to the full page on the website.

It is a hosted (remote) [Model Context Protocol](https://modelcontextprotocol.io) server. There is nothing to
install or run: you add the address below as a connector in your AI assistant.

## Server addresses

| Connector | Address | Access |
|---|---|---|
| Free demo | `https://traderforecasts.com/wp-json/stox/v1/mcp` | No account. All 800+ symbols, 5 data lookups per day |
| Signed-in | `https://traderforecasts.com/wp-json/stox/v1/mcp-premium` | Sign in with a TraderForecasts account (OAuth). 50 data lookups per day |

During the public beta a [free account](https://traderforecasts.com/membership-checkout/?level=1) includes the
signed-in connector. One question usually needs 1-3 lookups. Current limits and details:
[traderforecasts.com/ai-trading-assistant](https://traderforecasts.com/ai-trading-assistant/).

Listed in the [official MCP Registry](https://registry.modelcontextprotocol.io/?q=com.traderforecasts) as
`com.traderforecasts/ai-trading-assistant` ([server.json](server.json)).

[![TraderForecasts AI Trading Assistant — listed on Serverdex](https://serverdex.io/brand/badge.svg)](https://serverdex.io/server/com-traderforecasts-ai-trading-assistant?utm_source=badge)

Transport: streamable HTTP (JSON-RPC). Authentication for the signed-in address: OAuth 2.1 with PKCE and
dynamic client registration; Claude and ChatGPT start the sign-in by themselves.

## Tools

All tools are read-only.

| Tool | What it returns |
|---|---|
| `find_best_strategies` | The best backtested strategies across an index (S&P 500, Nasdaq 100, Dow Jones, FTSE 100, DAX, CAC 40) or a market (crypto, forex, commodities, ETFs, indices) in one lookup: the strongest result per symbol that made money and beat buy & hold over the same period, and the strategies that were profitable on the most members |
| `get_strategy_backtests` | Backtest results of trading strategies on one symbol, simulated on past data with commission and slippage: win rate, profit factor, net result, max drawdown, Sharpe ratio, number of trades, and buy & hold over the same period for comparison |
| `get_forecast` | Latest forecast of one symbol for 1 week, 1 month and 3 months: expected change, model confidence, historical accuracy of these forecasts, signal and rank |
| `screen_forecasts` | The best forecasts list: symbols ranked by expected change, historical accuracy and confidence together (or by expected change), filtered by signal, minimum accuracy, asset type or index |
| `get_signal_changes` | Symbols whose forecast signal changed since the previous update (for example Neutral -> Bullish) |
| `list_symbols` | The available symbols, optionally filtered by ticker or name |
| `explain_methodology` | How the forecasts, accuracy figures and backtests are produced, and what they do not mean |

Backtest results only count with at least 30 trades over at least 1 year, the same evidence rule as on the
website. Forecasts come from a pattern-matching model: it compares the recent price pattern of a symbol with
similar past patterns of the same symbol and what followed them. Full description:
[Methodology](https://traderforecasts.com/methodology/).

## Connect in Claude

Works on every Claude plan, including Free. Set it up once on [claude.ai](https://claude.ai) in the browser;
it then also works in the Claude desktop and phone apps.

1. **Customize** -> **Connectors** -> **Add** -> **Custom** -> **Web**.
2. Name: `TraderForecasts`, URL: the free demo address (choose *No sign-in*), or
   name `TraderForecasts (signed in)` with the signed-in address (keep *Sign in now* and *Register automatically*,
   then log in with your TraderForecasts account and click **Allow**).
3. In a chat, click **+** next to the message box and switch the connector on.

## Connect in ChatGPT

Needs a paid ChatGPT plan (Plus, Pro, Business ...) with developer mode, set up on
[chatgpt.com](https://chatgpt.com).

1. **Settings** -> **Security and login** -> turn on **Developer mode**.
2. **Plugins** -> **Add** -> custom MCP server. Server URL: the free demo address (Authentication: none), or the
   signed-in address (Authentication: OAuth, then log in with your TraderForecasts account and click **Allow**).
3. In a chat: **+** -> **Developer mode** -> switch the connector on.

Step-by-step pictures and troubleshooting: [traderforecasts.com/ai-trading-assistant](https://traderforecasts.com/ai-trading-assistant/).

## Example questions

Best strategies

- "Which trading strategies worked best on S&P 500 stocks?"
- "What are the best backtested strategies for crypto?"
- "Which strategy beat buy & hold on Bitcoin according to TraderForecasts?"
- "Which strategies worked best on gold, and how did they compare with buy & hold?"

Best forecasts

- "Which stocks have the best forecasts right now, by expected change, accuracy and confidence?"
- "Which S&P 500 stocks have the best forecasts with an accuracy above 60%?"

More

- "Which forecasts changed their signal recently?"
- "How does TraderForecasts produce its forecasts and backtests?"

## What it can and cannot do

It can find the best backtested strategies for an index, a market or one symbol, list the best forecasts by
expected change, accuracy and confidence, show the date of the data, link to the full page, and compare symbols,
horizons and strategies.

It cannot give buy or sell recommendations, place orders or connect to a broker, show live prices, guarantee
results, or change your account. It only reads published data.

## On the website

- [Trading strategies](https://traderforecasts.com/trading-strategies/), for example [RSI](https://traderforecasts.com/trading-strategy/rsi/)
- [Best strategies](https://traderforecasts.com/best-strategy/) per index, for example [DAX](https://traderforecasts.com/best-strategy/for/dax/) or [crypto](https://traderforecasts.com/best-strategy/for/crypto/), and per symbol, for example [Bitcoin](https://traderforecasts.com/best-strategy/btc-usd-bitcoin/) or [Apple](https://traderforecasts.com/best-strategy/aapl-apple/)
- [Backtests by market](https://traderforecasts.com/backtests/), for example [S&P 500](https://traderforecasts.com/backtests/sp-500/)
- [Forecasts](https://traderforecasts.com/forecasts/), for example [Apple, 1 month](https://traderforecasts.com/forecast/aapl-apple/1-month/)
- [Methodology](https://traderforecasts.com/methodology/) · [FAQ](https://traderforecasts.com/faq/)

## Disclaimer

Hypothetical model output, not investment advice. Forecasts are probabilities; backtests are simulations on
past data and do not guarantee future results. Every answer states the date of the data it is based on.

## Contact

[traderforecasts.com](https://traderforecasts.com) · contact@traderforecasts.com
