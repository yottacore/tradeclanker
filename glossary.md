<!-- markdownlint-disable MD007 -- Unordered list indentation -->
<!-- markdownlint-disable MD010 -- No hard tabs -->
<!-- markdownlint-disable MD041 -- First line in a file should be a top-level heading -->

# Glossary

## Finance basics

The ground-level basic terms, described the way TradeClanker uses them.

- **Asset**: A thing you can hold and value, like Bitcoin or US dollars. You hold some amount of one or more assets at any time.

- **Portfolio**: Everything you hold, taken together. TradeClanker judges your whole portfolio together rather than one trade at a time.

- **Cost basis**: What you paid for what you hold, per unit, with fees included. Gains are measured against it.

- **Average basis**: Your cost basis blended across every buy you still hold. It rises and falls as you buy more at different prices.

- **Lot**: One buy, tracked on its own. Keeping buys separate lets a later sell be matched to a specific buy, which can change your taxes.

- **Realized gain**: A gain you have locked in by selling. It is final once the sell happens.

- **Unrealized gain**: A paper gain on what you still hold, measured at the current price. It changes every time the price moves.

- **Fee**: What the venue charges to trade. A buy fee raises your cost basis. A sell fee lowers what you take home.

- **Slippage**: The gap between the price you expected and the price you got. It is a normal cost of trading, and TradeClanker can model it.

- **Drawdown**: How far your value has fallen from its highest point so far. A steady climb has little drawdown. A crash has a lot.

- **Tax lot method**: The rule for deciding which buy a sell draws from. Common ones are first-in-first-out, last-in-first-out, and highest-cost-first. The choice changes your reported gain.

- **Long-term gain**: A gain on something you held long enough to get a better tax rate. In the US that line is one year. TradeClanker can prefer selling long-term lots when it helps.

## Trading

Trading-specific terms.

- **Trading pair**: The two assets you trade between, such as BTC/USDC. You are always moving value from one side to the other.

- **Venue**: The exchange where trades happen, like Kraken. TradeClanker talks to each venue through its own adapter, so the rest of the system works the same whichever venue it is.

- **Tick**: A single trade that printed on the venue, with a price and a size at one moment.

- **Candle**: One bar summarizing a stretch of time, giving its open, high, low, close, and volume. Candles are built up from ticks over a fixed interval like one minute or one hour.

- **Order**: A request to buy or sell. It moves through set states, from submitted to filled or canceled, and never jumps backward.

- **Fill**: A trade that executed against an order. Fills are the ground truth. Everything else is worked out from them.

- **Indicator**: A number computed from market data, one value per tick or candle. A moving average and RSI are indicators. An indicator only measures, and a signal or a strategy uses it to decide.

- **Signal**: A number from -1 to +1, built from an indicator. -1 is a strong buy, 0 is hold, and +1 is a strong sell. RSI at 15 is a signal of about -0.7.

- **Score**: The weighted average of a bot's signals, on the same -1 to +1 scale.

- **Trigger**: The yes-or-no part. It fires when the score reaches a set level, like "buy at -0.5".

- **Strategy**: The rules that turn signals into buy and sell decisions. A strategy decides. It never places the order itself.

- **Paper trade**: A run against live prices with pretend fills and fees. No real money moves.

- **Backtest**: A run that replays a saved history of ticks through the same code a live bot uses. The same history always gives the same result.

- **Live**: A run that places real orders at a real venue. It is off by default and has to be turned on on purpose.

## TradeClanker concepts

Terms particular to how TradeClanker works.

- **Bot**: One configured trading unit: a venue, a pair, a strategy, its indicators, its risk limits, and its tax method. Each bot runs on its own and can be started or stopped without touching the others.

- **Ledger**: The running record of every order, fill, cash flow, and coin transfer. It's the single source of truth for the whole system.

- **Append-only**: The ledger is only ever added to. A fill is never changed or removed once written, so the history can always be trusted.

- **Projection**: Anything worked out from the ledger rather than stored directly. Cost basis, lots, gains, and profit-and-loss are all projections. They can always be rebuilt from the fills.

- **Gateway**: The single point every order passes through before it goes to a venue. The safety checks are in the gateway.

- **Risk limits**: The guardrails the gateway enforces before any order: a cap on how much a bot holds, a cap on order size, a cooldown between orders, a guard against a wildly off price, and a limit on orders per minute.

- **Stop**: A single control that stops a bot from placing any new orders, and then its process. It can be used at any time, and Start lets the bot run again. It was called Pause in beta.3's early builds, and the kill switch before that.

- **Reconciler**: The piece that watches the live venue for fills and writes them into the ledger. It is the only thing that records real fills, so nothing is double-counted or lost.

- **Deterministic replay**: The property that a backtest gives the exact same result every time. It works because the code never reads the real clock or real randomness directly. Both are supplied to it, so a backtest can feed in fixed ones.

- **One engine, two sources**: Live trading and backtesting run the same strategy and accounting code, and only the source of events differs. So a good backtest says something about how the bot will do live.
