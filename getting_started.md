<!-- markdownlint-disable MD007 -- Unordered list indentation -->
<!-- markdownlint-disable MD010 -- No hard tabs -->
<!-- markdownlint-disable MD041 -- First line in a file should be a top-level heading -->

# Getting started

This walks you from a fresh install to a running bot, one step at a time. By the end you will have set up your first trading pair, tested it on past data, run it on live prices with fake money, and seen what a real run and a tax report would look like.

New to a word used here? Check [`glossary.md`](glossary.md). Every term below is defined there in a sentence or two.

The example uses the BTC/USDC pair on Kraken. The steps are the same for any pair or venue.

## Before you start

Install a release, as "Packages and installers" in [`README.md`](README.md) says, and start TradeClanker:

~~~sh
tradeclanker-wui
~~~

It starts the service and the workbench, and opens the workbench's page in your browser. Everything below is done on that page. The Dashboard lists your bots, the Bots page has New bot, and each bot has a page of its own, which opens from its name.

Your bots are kept in the data folder, which [Running it all at once](#running-it-all-at-once) names. These 2 folders in it matter as you follow along:

- **`configs/`**: One config file for each bot.

- **`scripts/`**: Strategy scripts. A config names its script with a path like `scripts/threshold.lua`, which is read from the data folder.

## Global settings

A bot is described by one config file. Pick New bot on the Bots page to start your own. Or open an example bot and pick Fork from the menu at the top of its page. Fork copies it as a new bot on Paper.

Configs are written in [SHCL](https://github.com/yottacore/shcl). A setting is a name, a colon, and a value. Indent a setting to nest it under another. Quotes are optional and only needed when a value has a comma or a colon followed by a space, or a `#`.

The bot's Config tab shows the file as a form, or as Raw file to edit its text. The file has 3 sections of bot-wide settings. They apply no matter what your strategy does, so set them first.

The identity section names the bot and the user it belongs to:

~~~shcl
bot:
	user: alice
	name: btc-dca-grid
~~~

The risk section is your safety net. The bot can never place an order that breaks these limits, whatever the strategy asks for:

~~~shcl
risk:
	max_position_quote: 5000    # never hold more than this much, valued in quote
	max_order_quote: 250.50     # never send a single order larger than this
	cooldown: 30s               # wait at least this long between orders
~~~

The same section can also sell for you. Each exit is a fraction of the price, and leaving one out turns it off. The Config tab shows each fraction as a percent, such as 5 for 0.05, with a checkbox beside it to turn it on:

~~~shcl
risk:
	stop_loss: 0.05       # sell it all 5% under the cost basis of what the bot holds
	take_profit: 0.12     # or 12% over it
	trailing_stop: 0.03   # or 3% back from the highest price since the last buy
~~~

The cost basis is `avg_basis()`, the average of the lots the bot still holds, buy fees included. To measure from recent buys instead, as `rolling_basis` does, name how far back:

~~~shcl
risk:
	exit_basis_last: 5        # the last 5 buys
	# exit_basis_unit: 1d     # or the buys in the last 5 days
	# exit_basis_unit: quote  # or the buys that spent the last 5 of the quote
~~~

An exit is a market order for everything the bot holds. It skips the cooldown and the size limits, since it only sells. With nothing held there's nothing to sell, and a paused bot keeps what it holds.

A script can set its own exits as well, with `set_exits`, which is in the script calls below. The exits in `risk` still apply beside a script's, so a script can tighten an exit but never loosen one.

There are 2 more settings that stop the bot when the account has lost too much. Each is a fraction of the bot's equity, which is `bot.capital` plus what the bot has made or lost:

~~~shcl
risk:
	max_drawdown: 0.2      # halt 20% under the highest equity so far
	max_daily_loss: 0.05   # or 5% under where the local day started
~~~

A halt stops the bot's orders, as Stop on its page does. The bot keeps running and keeps what it holds, but places no more orders, exits included, until a Start from its page lifts it. The Dashboard lists each halt from the last 24 hours, including cleared ones. Paper and live trading need `bot.capital`, or quote given to the bot on its Funds tab, for these, and a bot with neither won't start. A backtest measures from its starting cash.

A signals bot can leave out `score.buy.qty` and let the risk section size each buy. Pick one way:

~~~shcl
risk:
	size_quote: 250        # spend 250 of the quote currency
	# size_equity: 0.1     # or spend 10% of the bot's equity
	# size_risk: 0.01      # or lose 1% of equity if the price moves 2 ATRs
	# size_atr: 2          # how many ATRs, with size_risk
	# size_atr_period: 14  # bars in the ATR, with size_risk
~~~

The ATR is over the bot's own candles, or its ticks with no candle set, and no sized buy goes out until it has enough of them. The size limits above still hold, so `max_order_quote` caps a sized order too. Paper and live trading need `bot.capital`, or quote given to the bot, for `size_equity` and `size_risk`, and a bot with neither won't start.

A `balance` section sets a soft split between the coin and cash, as a share of the bot's equity. It's never a hard limit. When the bot holds more coin than the target, its buys get weaker and its sells get stronger, and the other way around when it holds less. An order that the risk section sizes grows or shrinks the same way, and by how far the score went past its trigger. A quantity you give stays as you gave it. Evolve sets the section. It can add one, tune its 3 numbers, or remove it, and a variant keeps one only when it scores better. The Config tab doesn't show it, and a save from the form leaves the section in the file as it was.

~~~shcl
balance:
	coin: 0.6     # 60% of equity in the coin, 40% in cash
	lean: 0.5     # how far the score leans at the ends, 0 to 1
	size: 0.5     # how far a sized order grows or shrinks, 0 to 1
~~~

The tax section sets how gains are counted:

~~~shcl
tax:
	jurisdiction: us
	lot_method: hifo      # fifo, lifo, or hifo
	prefer_ltcg: true     # favor selling long-held lots for the better rate
~~~

Money values keep every digit you write. `250.50` and `"250.50"` are the same thing, and both stay exact, because the program reads the value as text and never turns it into a binary fraction.

## Indicators and signals

An indicator is a number computed from the market. A signal is an indicator read on a scale from -1 to +1, where -1 is a strong buy and +1 is a strong sell. Your strategy uses signals to decide when to act.

Name the indicators your bot relies on in the indicators section:

~~~shcl
indicators:
	sma20: "sma(close, 20)"
	rsi14: "rsi(close, 14)"
~~~

Inside your strategy script you read these same indicators by calling the matching function. The built-in ones are `sma`, `ema`, `rsi`, `atr`, `mvwap`, and `vwap`. Each moving-average style call takes a period, like `sma(20)` for a 20-bar average. `atr(14)` is the average true range, a measure of how far price moves per bar. `mvwap(23)` is the volume-weighted average price over the last 23 bars. It moves with the bars and never starts over, and a window with no volume in it reads the plain average of the same bars. `vwap()` is the volume-weighted average price since midnight UTC, and it starts over each day. Pass an interval to start it over more often, like `vwap("4h")`.

Or read one by the name you gave it. `indicator("sma20")` is the same number as `sma(20)`, so the period is set in the config rather than the script. Each entry is one of those calls: `sma(close, 20)` or `sma(20)`, the same for `ema`, `rsi` and `mvwap`, `atr(14)`, and `vwap()`, `vwap(session)` or `vwap(4h)`. The bot won't load with an entry it can't read, and asking for a name that isn't there is an error.

A script can also compare price with an indicator directly. Here are 2 comparisons:

~~~lua
local avg = sma(20)
local dipped     = price() < avg * 0.998   -- price fell below the average
local recovered  = price() > avg * 1.002   -- price rose back above it
~~~

`dipped` and `recovered` are true or false at each moment. The strategy in the next step acts on them.

A bot can also declare signals in its config and trade with no script at all. The score is the weighted average of its signals, and a trigger is the yes-or-no part. It fires when the score reaches a set level. `configs/example-signals-bot.shcl` is a working example.

A signal can read longer bars than the bot does. Give it `candle: 1h` on a 5m bot, and it reads hourly bars built from the same trades, while the rest of the bot reads 5-minute ones. The interval has to be the bot's own or a whole multiple of it. A candle bot's signal starts from the stored bars of its candle, as an indicator does, so a daily RSI reads at the first bar when enough days are stored, rather than after weeks of the bot's own bars.

An indicator can too. `sma(199, "1d")` in a script, or `sma(199, 1d)` under indicators, is a 199-day average on a 5m bot, and the same goes for `ema`, `rsi`, `mvwap`, and `atr`. It starts from the stored daily bars, so it has a value at the first bar rather than 199 days in. A bot fetches the bars it's missing up to now when it starts, and the Test tab fetches the ones a back-test needs. A tick bot starts from the latest trades in the tick cache, with today's fetched first.

An indicator needs some history before it means anything. Early on a call like `sma(20)` returns `nil` while it warms up. Always check for that and wait.

## Defining a bot

A bot needs a strategy, which is the set of rules that turn signals into buy and sell orders. Point the config at a script and pick the engine:

~~~shcl
strategy:
	engine: lua
	script: scripts/my-strategy.lua
~~~

Now write that script, in the Script box on the Config tab. It completes every call a script can make as you type.

A strategy is one function that the platform calls on every new tick. It looks at indicators and emits orders. Here is a full, simple one:

~~~lua
-- Buy a little when price dips below the average, sell it back when it recovers.
function on_tick(t)
	local avg = sma(20)
	if avg == nil then return end    -- still warming up, do nothing yet

	if held() <= 0 and t.price < avg * 0.998 then
		emit_buy("0.01", "dip below average")
	elseif held() > 0 and t.price > avg * 1.002 then
		emit_sell("0.01", "recovered above average")
	end
end
~~~

These are the everyday calls a script makes:

- **`on_tick(t)`**: Your entry point. It runs once per tick. The tick `t` has `t.price`, `t.symbol`, `t.time`, and `t.side`.

- **`held()`**: How much of the base asset the bot holds, less what its working sells will take. `position()` is an older name for it and still works.

- **`cash()`**: How much of the quote asset the bot has, less what its working buys will spend. It starts at `bot.capital`, or a back-test's starting cash, and moves with each trade, less fees. Quote given to the bot on its Funds tab adds to it, and quote taken back takes from it. Coins of the base don't move it. It's `nil` when the bot doesn't have any capital set or any quote given.

- **`equity()`**: Everything the bot has, valued in the quote: its cash plus what it holds at the latest price. Coins and quote held by working orders still count, since they're still the bot's. It's `nil` with no capital, or while the bot holds coins and hasn't seen a price yet.

- **`price()`**: The latest price. It's the same value as `t.price` inside `on_tick`. `price("BTC/USD")` reads another pair on the bot's venue, and `change("BTC/USD", "15m")` gives how far it moved over that interval, as a fraction. Both are `nil` until that pair has ticked. Write the pair out as text, since the bot subscribes to it at start. A back-test on the Test tab fetches that pair's prices for the run too.

- **`sma`, `ema`, `rsi`, `atr`, `mvwap`, `vwap`**: The indicator functions.

- **`session(zone, from, to, back)`**: A past session's `open`, `high`, `low`, `close`, and `volume`, plus `time`, its start in Unix seconds. `session("America/New_York", "09:30", "16:00", 1)` is the latest New York hours to have ended, and a `back` of 2 gives the day before. Every calendar day has a session, weekends too, and daylight saving follows the zone. A `to` before `from` ends the next day, and the same time for both is a whole day. A bar counts toward the session its start falls in. A candle bot starts from the stored bars, so it reads at the first tick, and days before its own stored bars come from the stored `30m`, `1h`, and `1d` bars. On a 30m candle or shorter, a session that starts or ends on the half hour, such as 09:30, goes back as far as the `30m` bars, about 208 days. Past that it's `nil`, and so is a session the bot hasn't seen all of, such as on a tick bot started mid-session.

- **`indicator(name)`**: An indicator the config names, read by that name.

- **`signal(name)`**: A signal the config declares, read by name, from -1 to +1. `signal("rsi", 14)` builds one on the spot from the bars seen so far.

- **`score()`**: The weighted average of the bot's signals. It stays blank until enough of them are warm. A script bot has no triggers, so the script decides what to do with it. With a `balance` section, it leans toward the bot's balance target, as described in [Global settings](#global-settings).

- **`balance()`**: It returns how far the bot is from its balance target. That's -1 with no coin, +1 with nothing but coin, and 0 right on target. It's blank without a `balance` section, or before the bot has any equity.

- **`emit_buy(qty, reason)`** and **`emit_sell(qty, reason)`**: Ask to trade. The quantity is a quoted string so it stays exact. The reason is a short note for the logs. Leave the quantity out, or pass `nil` in Lua and `None` in Python, and the risk section sizes the order, as it does a signals bot's buy. Without a sizing setting that call is an error.

- **`set_exits{stop_loss = 0.05, take_profit = 0.12, trailing_stop = 0.03}`**: Exits for what the bot holds, measured the same way as the ones in `risk`. In Python it's `set_exits(stop_loss=0.05, ...)`. Each call replaces the last, and one you leave out is off. They stay set until `clear_exits()` or the next call, and with nothing held they sell nothing. The platform watches them on every tick and does the selling, so the script doesn't have to.

- **`clear_exits()`**: Turns the script's exits off. The ones in `risk` stay on.

- **`log(...)`**: Print a message while testing. A plain `print` goes to the same log.

These calls work from any callback. From `init` or `on_fill` they go out with the next tick or candle, so a script can ladder its next order or set a stop as soon as it's filled. Exits set by a script are kept over a restart.

There are 2 points that keep you out of trouble. Quantities passed to `emit_buy` and `emit_sell` are strings, like `"0.01"`, rather than numbers. And your strategy only asks to trade. It never places an order itself. The platform checks every request against your risk limits before anything happens. A sell for more than the bot holds is refused, so a bot never sells short, and never sells coins it didn't buy. On Kraken a quantity is cut down to the places the pair takes, and an order under the pair's smallest size or cost is refused. A paper run and a back-test do the same.

If you'd rather act once per finished bar than on every tick, set a bar interval and write an `on_candle` function instead. See `configs/example-candle-bot.shcl` and `scripts/candle-sma.lua` for that kind of bot. In a bar bot the indicators count finished bars rather than ticks, so `sma(20)` is the average of the last 20 bar closes. A bar finishes when the next bar's first tick comes in, and its orders fill at that tick's price rather than the bar's close.

A script can also read the bot's own trades, and how far prices have fallen. These calls are the same in Lua and in Python (`engine: python`). Each returns `nil` (`None` in Python) when there is nothing to measure yet. Like `held()` and `cash()`, the basis calls start from the bot's earlier fills in the ledger, so a restarted bot picks up where it left off. `on_fill` isn't run again for those.

- **`avg_basis()`**: The average cost basis of what you hold, per unit of base, in the quote asset, buy fees included. It follows the bot's tax lot method, so it agrees with the tax report. It's `nil` when you don't hold anything.

- **`rolling_basis(n)`**: The average price paid over your last `n` buys, weighted by size, fees included. Buys you have since sold still count. `rolling_basis(n, "1d")` takes the buys in the last `n` intervals instead, here days. The intervals are the candle ones, `1m` up to `1d`. `rolling_basis(500, "quote")` takes the buys that spent the last 500 of the quote, and only part of the oldest one if it went past.

- **`drawdown(asset)`**: How far one asset of the pair is below its highest value since the bot started, as a fraction from 0 to 1. The base is valued in the quote, so its drawdown is the price's drop from its peak. The quote is valued in the base, so its drawdown grows as the price climbs off its low. Pass `"base"`, `"quote"`, or the asset's code, like `"BTC"`. No argument means the base.

- **`max_drawdown(asset)`**: The deepest `drawdown(asset)` has been since the bot started.

- **`costs()`**: What the bot's trades cost on average, fee plus slippage, as a fraction of what they traded: `{buy = 0.003, sell = 0.0028}`, a dict in Python. It includes all the bot's fills, those from before a restart too. A side is missing until the bot has a fill on it.

`on_fill(f)` gets the fill as a table, a dict in Python: `side`, `quantity`, `price`, `fee` (in the quote), `time` (Unix seconds), `asked_price` and `slippage`. The money fields are strings, like the quantities you pass. `asked_price` is the market price when the order was asked for, and `slippage` is the fill price against it as a fraction, with worse as positive, so `0.001` is a buy that paid 0.1% over. A paper fill reports the fee and slippage the paper venue used. Both are `nil` for a fill whose order is from before the ledger kept the asked price.

A script can keep a few values of its own, such as a threshold it tunes, some running stats or when it last traded. They're kept with the bot in the ledger, so a restarted bot gets them back, and paper and live runs each keep their own. A workbench run and a back-test start with none, and keep theirs only for the run. It works the same in Lua and Python.

- **`save(key, value)`**: Keeps a number, string or boolean under `key`, or a flat table of them, either a list or one keyed by strings. A table can't contain another table. Saving `nil` (`None` in Python) removes the key. All of a bot's saved values together fit in 16 KiB, and a save past that is an error.

- **`load(key)`**: What `save` last kept under `key`, or `nil` for a key never saved. A table comes back as a copy, so change it and save it again to keep the change. In Python a whole number comes back as an `int`.

Both work from `init` and the callbacks rather than from the top of the script, which runs before the bot's values are read. A save is written after the tick that made it, and only when it changed something.

## The trading pair

Now choose what the bot trades. This is the rest of the identity section:

~~~shcl
bot:
	user: alice
	name: btc-dca-grid
	venue: kraken
	base: BTC
	quote: USDC
	capital: 10000
~~~

The pair is the two assets you move value between. Here `base` is BTC and `quote` is USDC, so the bot trades BTC priced in USDC. The `venue` is the exchange it will use.

`capital` is optional. It's the bot's starting equity, in the quote currency, and the bot's page measures its Sharpe, Sortino and max drawdown against it. Leave it out and those 3 read n/a. The stats that only need the fills still show.

That completes your first pair. Pick Save on the Config tab. Save writes the file even when something in it is wrong, and lists what to fix before the bot can start.

## Trading hours

A bot trades around the clock unless you tell it otherwise. To limit it to set hours, add a `schedule` section, or set the week in the Schedule box on a bot page's Config tab, where you check the days that trade and give each one its hours:

~~~shcl
schedule:
	zone: America/New_York
	mon: 09:30-16:00
	tue: 09:30-16:00
	wed: 09:30-16:00
	thu: 09:30-16:00
	fri: [09:30-12:00, 13:00-16:00]
	blackout: [2026-11-26, "2026-12-24 13:00 to 2026-12-26 09:00"]
~~~

Once you name a day, a day you leave out is off, so this bot rests on weekends. Write `off` to say so outright. With no days named, every day is open, and blackouts alone close only the times they name.

A day takes hours such as `09:30-16:00`, or a list of them for a split day. An end before the start runs past midnight, so `22:00-02:00` is a night shift, and the same time for both is the whole day. Times are in `zone`, your computer's local zone when you leave it out, and daylight saving follows the zone. `zone: UTC` or a name such as `America/New_York` pins it, so a back-test on a computer elsewhere reads the same hours. The Config tab fills in your browser's zone when you save a schedule without one.

A blackout is a day, such as `2026-11-26`, a range of days, such as `2026-12-24 to 2026-12-26`, which takes in both ends, or a range of times. Quote a range inside a list, since a bare list item can't have a space.

Outside the schedule the bot still reads prices and keeps its indicators and signals warm. It doesn't place any new orders. Its exits, from `risk` or a script's `set_exits`, and its halts still run, so it can still sell to protect what it holds. A back-test follows the same schedule, in the same zone.

## Backtesting

A backtest replays past prices through your exact strategy, so you can see how it would have done before risking anything. A bot page's Test tab runs one as it opens.

Every run on the tab replays the price history between its From and To dates. From starts a year back from today until you pick it, and the 1 month, 3 months, and 1 year buttons pick it for you. The tab opens with the last range and run settings you picked, even ones picked on another bot. Any past day can be picked, as far back as the pair's first trade on Kraken or Coinbase, and All picks that first day. Before a run, the workbench fetches the prices it's missing for those days. They come from Kraken, or from Coinbase when Kraken's prices don't start early enough, and the page shows the progress with a Cancel button. A run covers only the days with prices, and the back-test says so when that's fewer. A script that reads another pair with `price("BTC/USD")` gets that pair's prices for the same days too.

The same run always gives the same result. That's on purpose, so you can run it again to check a result. Open full report, under the tab's results, opens the whole report in a new tab: an equity curve, a summary scorecard, a table of every trade the strategy made, and the tax lots.

The report names where its prices came from. A bot trades on Kraken, so judge it on Kraken's prices when there are some. A run on stored bars makes each bar into up to 4 trades: its open, its low and high, and its close, with the high first when the bar closed down. What really happened inside a bar isn't known, so a stop or a tick bot sees a rougher path than it would on real trades. A candle bot needs bars its candle is a whole multiple of, so a `5m` bot can run on `1m` or `5m` bars but not `1h` ones.

A candle bot's back-test starts warm from the stored bars before its From date, as a bot started then would. With no bars stored before it, it starts cold, and its indicators fill from the run. A tick bot's back-test starts warm from up to 10,000 trades before the run in the tick cache. The report says which, and how much it read.

Each back-test on the tab fills a results table under it. Its groups are the back-test from its From to its To date, then random walks going up, going down, sideways, and sideways with big swings. Each group has the bot's row and 3 plain ways to hold the coin beside it: buying it all at the start, buying on the same weekday every week, and buying on the same date every month. A walk row is the average over the walks, as many as Random walks says. Each walk is as long as the back-test, up to a limit that a note under the table names when a long run reaches it, so the more walks you ask for, the shorter that limit. Overfit is on the bot's back-test row only. Above 0, the bot did worse on the last part of the run than its pace before it.

Columns, over the table, picks which columns show. Win rate, Sharpe, Sortino, profit factor and expectancy start off. Click a column's heading to sort the rows of each group by it, and click it again to sort the other way. Clicking another column sorts by that one first, and the ones clicked before break ties. The page remembers the columns and the order.

A good result on one price history may only mean the bot got a friendly market. The walks are fit to the real prices, and a walk preset makes them act like a kind of market: `calm`, `trending-up`, `trending-down`, `bubble-crash`, `choppy`, or `wild-choppy`, which is choppy with moves 3 times the size. Walk settings changes any one setting of a preset, such as Momentum or Panic drop. Sizes are in vols. A vol is the history's usual move per tick, so a setting means the same on a quiet market and a wild one. The same seed and settings give the same walks here and from an agent through the MCP `backtest` tool.

By market splits the run by market. It finds the stretches where the price history went up, down, or sideways, and gives the bot's return, buy and hold's, the drawdown, trades, and win rate for each, with a total per kind. A bot that made all its money in the up stretches may only have been holding coins while they rose. A price history that only went up says nothing about how the bot does in a fall, and the walks that go down test that.

Out of sample holds out the end of the run. The last 30% of the run's time is set beside the first 70%, each with the bot's edge over buy and hold. The gap line says how much worse the held-out part did than the first part's pace. A bot you tuned by watching the whole price history has seen both parts, so the check is most useful when you tune on a shorter range and then run a longer one. A big gap is a sign the bot fits the price history it was tuned on and not much else.

Sensitivity tries each number in your config a little lower and higher, by the percent beside it, and runs the back-test again for each. If a small change to one number moves the return by about as much as the bot made, the bot fits this price history rather than the market. Breadth runs the bot over random walks of each market checked under Markets to test, and gives the spread of the results. A bot that makes money on one price history and loses on the rest was lucky with that price history.

The tab's Validate correctness button runs the back-test, the walks, Sensitivity, and Breadth at once, with the settings beside each, and judges each number by a fixed rule. A short list comes first, and each line is a pass, fair, or fail, with the return after fees and the edge over buy and hold beside it. Click a line to open the tables it was judged from. It runs only the markets checked, so check at least one. An agent gets the same checks from the MCP `evaluate_bot` tool.

The Evolve tab breeds better settings for a bot. It tries many small changes to its numbers, its script's constants and the signals it reads, keeps the ones that score best against the price history and its walks, and judges the finalists once on the last 30% of the price history, which no generation saw. What Evolve may tweak picks which of those it changes. Keep both saves a finalist as a new bot and leaves the bot it came from as it is. Evolve never starts a bot or trades anything. An agent can start a run with the MCP `evolve_bot` tool, as [`mcp.md`](mcp.md) says.

Evolve can ask a model for a few of each generation's children too, once one is set on the Settings page, under Models, as [More than one model](#more-than-one-model) says. A model can be a local server, with or without a key, or a command such as a CLI agent in print mode, which bills the agent's plan rather than an API key. The command gets the prompt on stdin, and its answer is what it prints, as text or as JSON. Only the JSON says how many tokens a call spent, and the panel's run log and the report show that count. A call waits up to 30 minutes for its answer, unless the model's timeout says otherwise. A run asks every 4 generations, from generation 4, or as Ask every on the Settings page sets.

## Paper trading

Paper trading runs your bot against real, live prices, but every fill is simulated. No real money moves, and no order goes to the exchange. It shows how the strategy behaves in the current market, at no risk.

A new bot is on Paper, in the switch at the top of its page. Pick Start, beside it, and the service runs the bot until you pick Stop. The Overview tab shows its trades and numbers as they come in, and the Dashboard lists it with the rest. It keeps running when the page is closed, and comes back after a restart while Resume running bots is on, under Updates on the Settings page. It's on by default.

Paper is the default. You have to go out of your way to trade for real, which is the next-to-last step.

## Tweaking

This is the loop where a strategy gets good. Change one thing, then measure it:

- Adjust a number in the strategy, like the average period or the dip margin.

- Adjust a limit in the config, like `max_order_quote` or the cooldown.

- Re-run the backtest and compare the new report to the old one.

- When a change looks good on history, watch it a while on paper.

Change one thing at a time. If you change 3 things and the result moves, you won't know which one did it. Keep the reports from runs you liked so you have something to compare against.

## Live trading

Live trading places real orders with real money. Treat this step with care. Nothing here happens by accident. A bot is on Paper until you switch it, and a live start asks first.

Give the bot its own Kraken key first. On the Settings page, under Keys and secrets, each bot in `configs/` has a file of its own. Type the key and its secret there. The page shows only whether each is set, never the key. Make every Kraken key without the permission to withdraw, since TradeClanker never needs it. [Running it all at once](#running-it-all-at-once) says which key goes in which file.

Then set the switch at the top of the bot's page to Live, and pick Start. A dialog asks first. It names the bot, its pair and its funds, and says it will trade real money on Kraken. Start live in the dialog runs it. Stop is in the same place, and it ends the bot's orders at once and then the bot. A live bot stays live through a restart of the service, the workbench, or the computer, and never drops to paper by itself. Only its page sets it back to Paper. To try a live bot on paper, fork it, since a fork starts on Paper.

A live bot keeps its fills in the ledger database, which the service starts. A ledger kept only in memory would forget a stop, a halt, what the bot holds and its orders still working at Kraken the next time the bot starts.

When a newer release has migrated a ledger, an older program opens it read-only, and logs which schema each is at. Its reads work, and anything that writes fails and names the release to run. The workbench says so in a line at the top of every page, and its forms that record cash, coins or a stop are off. A workbench already running when that happens turns read-only within half a minute, and an open page shows the line when it next loads. The service won't start a bot on it. A newer release can also mark a ledger as one an older program can't read right, and then the older program won't open it at all. Read-only opening started with beta.3. beta.2 and older have no schema check, so they open a newer ledger as their own, and beta.2 reads a give or take of a bot's quote as coins the bot holds. Go back to them only from the service's copy, as below.

A newer release migrates an older ledger when it opens it, and logs what it applied. That goes for a live ledger too, without any prompt to answer. When 2 of its programs start together on one ledger, one migrates it and the other waits.

Before the service starts a newer release on a ledger that has data, it saves a copy with `pg_dump` and says where it went. The copy goes in a folder beside the database's data folder, such as `pgdata-backups` beside `pgdata`. Each file is named for the database, the schema it was at and the time, such as `tradeclanker-schema18-20261119-174658.dump`. The service keeps the newest 3 for each database. If the copy fails, it stops before anything migrates the ledger, and names the folder. pg_dump's own message, right above that line, says why, such as a full or read-only disk. Fix that, and start it again. The stop line also says how to skip the copy for one run, after a warning, and there's no setting for it, so it can't stay on.

To go back to an older release and trade with it, stop the new release and restore the service's copy from before the upgrade, then start the older one. Whatever was recorded since the upgrade is lost. Each release's notes name its ledger schema.

Give each live bot its own Kraken key. Kraken wants each request on a key to count higher than the last one, and 2 programs signing with the same key race each other, so Kraken can refuse an order, including an exit. A bot won't start on a key another one on the same computer is already using. A bot can't see one on another computer, so don't share a key there either.

The workbench doesn't run any bots, so it never gets a trading key. Its only Kraken key is the one in `balance-check.env`, for the Account page's venue check. Make that key with only Kraken's "Query Funds" permission. Without it the check is off and the page says so. A trading key that's still in `workbench.env` from an older release isn't used, and the start says so.

In live mode a bot first reads your open orders on Kraken, so it picks up where it left off after a restart. An order of the bot's that Kraken ended while the bot was down is looked up in your closed orders and closed in the ledger too. Any of its fills that the ledger is missing, such as ones the trade stream no longer replays, are read from your trade history. The key needs Kraken's "Query Open Orders & Trades" and "Query Closed Orders & Trades" permissions as well as the trading ones. If a read fails, the bot stops rather than trade without it. It then gets a token for Kraken's WebSocket, which is where the trade stream comes from, so the key needs the "WebSocket interface" permission too, called "Access WebSockets API" on older keys. When Kraken refuses the key, the bot says which permission to add and stops, and the service doesn't start it again until the key is fixed.

Each order tells Kraken to refuse it if it can't be booked within 30 seconds. When Kraken's answer to an order is lost, as in a timeout, the bot looks the order up once that time has passed, and drops it if Kraken never booked it. This needs your computer's clock set right, which it is when it syncs to network time. A clock more than about half a minute off has every order refused. So a bot checks your clock against Kraken's when it starts, and stops with a message if they're more than 10 seconds apart. If Kraken can't be reached for the check, it logs a warning and goes on.

Each order asks Kraken to take its fee in the quote currency, such as USD for BTC/USD, since that's what the ledger records. Unless told, Kraken takes a sell's fee in the coin. If Kraken still reports a fee in another currency, the fill is recorded without it, and the log names it as an error.

When Kraken refuses an order, as for too little cash or its rate limit, the bot waits before it sends the next one on that side. It waits 5 seconds after the first refusal, then twice as long after each one in a row, up to 10 minutes. A buy refused this way doesn't hold back a sell. A fill on that side, or a restart, starts the wait over. The cooldown and `max_orders_per_min` still apply as well.

Start small. Keep `max_order_quote` and `max_position_quote` low for the first real runs, and watch the bot.

## Notifications

A bot can tell you what it does while you're away. Fill in the webhook field on its Config tab, or give the config a webhook:

~~~shcl
notify:
	webhook:
		url: https://hooks.example.com/my-bot
~~~

Each event is POSTed there as JSON: every fill, an order the exchange rejected, an error the bot logs, a risk halt, and the bot stopping. It looks like this:

~~~json
{"kind": "fill", "user": "you", "bot": "my-bot", "at": "2026-10-28T19:04:11Z", "text": "bought 0.01 BTC/USDC at 67012.5 (paper)", "fields": {"price": "67012.5", "quantity": "0.01"}}
~~~

The kinds are `fill`, `order_rejected`, `error`, `risk_halt`, and `bot_stopped`. The service also posts `bot_left_down` and `workbench_down`, as below. Prices and amounts are strings, so no digit gets lost.

To prove a post came from your bot, set `TRADECLANKER_WEBHOOK_SECRET` to something long and random, in the bot's file under Keys and secrets on the Settings page, never in the config.

Each post then has `X-Tradeclanker-Signature: sha256=<hex>`, the HMAC-SHA256 of the body with that secret. Check it on your end before you trust the body.

A post that fails on the network, or gets a 5xx or a 429 back, is tried twice more. Then it's dropped with a warning in the log. A slow or broken webhook never holds the bot up or stops it. The same error over and over is sent once a minute rather than once per tick.

The same events can go to a Telegram chat, as one line of text each, such as `my-bot: bought 0.01 BTC/USDC at 67012.5 (paper)`. Make a bot with Telegram's @BotFather, add it to the chat, and name the chat in the config or in the Config tab's Telegram field. A group's id is a negative number, and a public channel can go by its `@name`:

~~~shcl
notify:
	telegram:
		chat: -1001234567890
~~~

The Telegram bot's token goes in `TRADECLANKER_TELEGRAM_TOKEN`, in the bot's file under Keys and secrets, never in the config.

Without the token the bot logs a warning at start and sends nothing to Telegram.

Discord works the same way, through a channel's webhook, which is under Edit Channel, Integrations, Webhooks. Anyone with that URL can post to the channel, so the URL goes in `TRADECLANKER_DISCORD_WEBHOOK`, in the bot's file under Keys and secrets. The config only turns Discord on, or you can check the Config tab's Discord box:

~~~shcl
notify:
	discord:
		enabled: true
~~~

The messages can't ping anyone, so an error that happens to say `@everyone` stays quiet. A failed send is logged without the URL.

Mail works too, with the event's line as the subject and its fields in the body. Name your mail server, the sender, and one or more recipients in the config, or in the Config tab's mail fields:

~~~shcl
notify:
	email:
		server: smtp.example.com:587
		from: My bot <bot@example.com>
		to: [you@example.com, ops@example.com]
~~~

The password goes in `TRADECLANKER_SMTP_PASSWORD`, in the bot's file under Keys and secrets. The login is the sender's address, unless `TRADECLANKER_SMTP_USER` is set there too, which some services need, such as Amazon SES.

Port 465 uses TLS from the start, and any other port uses STARTTLS. The port is 587 when you leave it out. Mail never goes unencrypted, except to a relay on the same machine, such as `localhost:25`, which also needs no password.

Any of these can be set together. Each gets its own tries, so one that's down doesn't cost the others an event.

The service hands these secrets to each bot from its own key file, and to the workbench from `workbench.env`, as in [Running it all at once](#running-it-all-at-once). A paper bot gets them too.

When a bot quits by itself, TradeClanker starts it again after a wait, and gives up at the fifth quit in an hour. Then it posts `bot_left_down` to that bot's webhook, Telegram chat, Discord, and mail, with the secrets from the bot's key file.

When the workbench stays down after an update, TradeClanker posts `workbench_down` the same way, through its bots' notifications, since nobody may be on the page to see it. Each place gets it once, even when several bots name it.

## Keeping a ledger

The service keeps every bot's fills in the ledger database, which it starts with itself. Nothing is lost when a bot or the service stops.

A bot sells only what it bought itself. To let it sell coins already in your account, tell it about them, with what each cost and when you bought them, so its basis and tax lots come out right. Open the bot's page and pick its Funds tab. It records in the bot's mode, paper or live, set by the switch at the top of the page. Its table has a row for each side of the pair, with Add and Take back. On live it also shows what's on the venue, what the other live bots have, and what's free, and an add can't go past what's free. That needs the venue's query key, and without it Free shows unknown and an add isn't capped. Coins added there cost today's price, unless "I paid something else" is ticked and a cost and a day are given. A running bot picks them up within a few seconds, and always before its next order.

The coins count in the bot's own numbers and scores, and the tab downloads them as CSV. They stay out of the account total, since no cash moved. The tab also shows the quote the bot starts with, its config's `bot.capital`, set on the Config tab.

The quote's row gives the bot more of its quote, such as dollars on BTC/USD. It counts in the bot's cash the way `bot.capital` does, so `cash()`, `equity()`, sizing and the halts all see it. A give isn't a gain and a take isn't a loss, so the halts don't read them as one. Take back takes some back, up to the bot's cash less what its working buys will spend. A dollar quote, or a stablecoin, needs no cost. Another quote, such as BTC on ETH/BTC, takes a cost in dollars and a day, as coins of the base do. The bot's equity line in its Overview's More numbers moves with each, with no gain or loss in its scores.

## Running it all at once

It all runs from 2 commands. `tradeclanker-service` starts the database and your own bots, each with its own Kraken key. `tradeclanker-wui` starts the workbench and opens its page. Each runs until it's stopped, and closing the page doesn't stop either. The `.deb`, `.rpm`, `.pkg`, and Windows installer put both on PATH. They need [PowerShell 7](https://github.com/PowerShell/PowerShell).

~~~sh
tradeclanker-wui
~~~

With no service running, `tradeclanker-wui` starts `tradeclanker-service` too, and stopping it stops both. With the service already running, it starts only the workbench, and stopping it leaves the service and its bots running. Each start says which it found and what a stop will stop. To start the bots without the workbench, run `tradeclanker-service` on its own. `tradeclanker-service --and-wui` runs the workbench and opens its page too, in the same command, so one Ctrl+C stops the bots, the service, and the workbench together. The summary at the top names each bot and its mode, and says whether the venue check is on.

A closed tab never stops a bot. To stop both, pick Stop the service from the menu at the top right of any page, or press Ctrl+C where `tradeclanker-service` runs in a terminal, or where `tradeclanker-wui` runs when it started the service. The menu asks first, and names each bot it stops and whether it runs live. Stopping `tradeclanker-service` stops `tradeclanker-wui` too. Stopping a `tradeclanker-wui` that found the service running leaves the service and its bots running. Each stop says what it stops, with each bot's name and whether it runs live, and what it leaves running and why. The bots stop first, then the database if the service started it. If a bot quits on its own, the service starts it again after a wait that grows each time.

A bot starts from Start in its page's header, in the mode that the switch beside it picks, Paper or Live. While Resume running bots is on, under Updates on the Settings page, the service brings back the bots that were up when it last went down, each in the mode it was started in. Stop on a bot's page takes it off that list. A bot whose config file is gone, or that has no key for its mode, gets a WARNING and stays down, and the rest still start. While it's up, the service watches for changes, so Start and Stop on a bot's page take effect at once. A change that can't start gets a WARNING and leaves the bot as it was.

Every setting the service needs is on the Settings page, which saves them to `settings.shcl` in `~/.config/tradeclanker_v1` on Linux, `~/Library/Application Support/tradeclanker_v1` on macOS, and `%AppData%\tradeclanker_v1` on Windows. Its Service section sets the data folder, the port, the database, and Paper only, and says which ones wait for the next start. A save leaves the rest of the file as it was, and doesn't write anything when a value is wrong. A launch settings file from an older release, `clankerweb-launch.env`, is moved into it at the first start, and each bot it named comes back as it said.

Paper only, on the Settings page under Service, starts the service without any way to trade real money. It takes effect at the next start, so a live bot that's running stays live until then. A bot set to run live stays down with a WARNING that names it, and comes back as it was at the first start with it off, and the workbench's pages say paper only and refuse a live start. Open the page at start, in the same section, is on by default. With it off, `tradeclanker-wui` starts the workbench and prints its address without opening the page.

The data folder holds your bots: `~/.local/share/tradeclanker_v1` on Linux, `~/Library/Application Support/tradeclanker_v1` on macOS, and `%LocalAppData%\tradeclanker_v1` on Windows. It has `configs/` and `scripts/`, laid out as the repo is, so `script: scripts/my-bot.lua` works in both.

The Settings page sets the keys too, under Keys and secrets. It lists the workbench's file, the venue check's, the update check's, and one for each bot in `configs/`, and shows only whether each key is set, never the key. Type a new one to replace it. A save writes the file readable only by you, and the service reads it at its next start. Each file is in the keys folder, which is `~/.config/tradeclanker/keys/` on Linux, `~/Library/Application Support/tradeclanker/keys/` on macOS, and `%APPDATA%\tradeclanker\keys\` on Windows.

| File                 | Who gets it                  | Names it may set
| :---                 | :---                         | :---
| `workbench.env`      | The workbench                | The notify names below
| `balance-check.env`  | The Account's venue check    | `KRAKEN_QUERY_API_KEY`, `KRAKEN_QUERY_API_SECRET`
| `update.env`         | The workbench's update check | `TRADECLANKER_UPDATE_TOKEN`, from [Updates](#updates)
| `<bot>.env`          | That bot only                | `KRAKEN_API_KEY`, `KRAKEN_API_SECRET`, and the notify names below

The notify names are `TRADECLANKER_WEBHOOK_SECRET`, `TRADECLANKER_TELEGRAM_TOKEN`, `TRADECLANKER_DISCORD_WEBHOOK`, `TRADECLANKER_SMTP_USER`, and `TRADECLANKER_SMTP_PASSWORD`, from [Notifications](#notifications). A paper bot gets only these from its file, and needs no Kraken key. `<bot>` is the bot's config file name without `.shcl`, so `configs/my-bot.shcl` reads `my-bot.env`.

The service refuses a key file that anyone else can read, a key name that doesn't belong in that file, and the same key in 2 files. The name check catches typos. A value still starting `REPLACE_` counts as not set. Keys in the shell it starts from are left out. Each program gets only the keys from its own file, so a bot never sees another bot's key or the workbench's.

A model set for Evolve that's a command, rather than a URL, runs on the computer itself, so the workbench runs there instead of in its container. The bots stay in containers.

An installed service, from a release, gets the live ledger, `tradeclanker_v1`. Its Account page shows what your live bots did. A build from source gets `tradeclanker_dev_v1` instead, and the service makes it the first time, so it never migrates the live ledger. A live bot runs from a release, so the service refuses to start one from a build from source. The `Ledger` line in the summary says which ledger it picked, and why.

Reading price history needs no key. Kraken's and Coinbase's trade history is public.

## Updates

The Settings page's Updates section keeps TradeClanker up to date from its GitHub releases. Auto-update is off until you turn it on.

The releases are in a private repo, so the check needs a download-only GitHub token. A fine-grained token with read-only access to that repo's contents is enough. Set it under Keys and secrets, in `update.env`, and the page shows only that it's set. The token is read at each check, so a new one counts at once. Updating with a beta key instead is coming soon.

While Auto-update is on, the workbench checks at its start and every hour. Check now, under Newer releases, checks at once and shows what it found, but never downloads. A pre-release, such as a beta, counts only with Pre-release versions on, and a new major version only with Next major versions on.

A newer release is downloaded beside the installed programs and checked against the release's checksums before anything is changed. With Update the running program on, it's installed right away, all or none, so a step that fails puts every old program back. With it off, the release waits, and goes in at the next start of `tradeclanker-service`, before the workbench or any bot runs. If Pre-release versions or Next major versions was turned off while it waited, and no longer takes it, it isn't installed, and its download is removed.

With Restart after the update on, the workbench starts again on the new release, and with Resume running bots on, so does each bot that was running, in its mode. A live bot stays live. If the new workbench doesn't come up, the old programs are put back and the bots keep running on them. If they can't be put back, the workbench starts once more on what's installed, and if it still doesn't come up, it stays down until the next start, and `workbench_down` goes once to each notification its bots name. That release isn't installed again by itself, but a newer one is. With Restart after the update off, the page says a restart is due, and the new release runs from the next start.

Resume running bots counts at every restart, with or without an update. Off, the bots keep running on the version they started with until the service restarts, and then stay down until each is started on its page.

Each failure leaves the install as it was and says why under Newer releases: a token GitHub refused or that has expired, a repo or release it can't find with the token, a download that doesn't match its checksum or was cut short, a full disk, and a downloaded program that won't run. A build from source is never updated. Nor is a copy installed from a `.deb`, `.rpm`, or `.pkg`, or with the Windows installer, since its package manager or installer owns the programs. Check now still says when a newer release is out, and to install it the same way.

## Tax reporting

Every fill your bot makes is recorded permanently. From that record the platform works out your cost basis, your open lots, and your realized and unrealized gains, using the tax method you set earlier.

A back-test's full report, from Open full report on the Test tab, has a "Tax lots" section. It shows your realized gains split into short-term and long-term, your open lots and what they cost, and the unrealized gain on what you still hold.

Because the report is built from the permanent record of fills, it's the same every time and always follows the tax method in your config. Change `lot_method` or `prefer_ltcg`, run it again, and you can compare the tax outcomes side by side.

On a live account it's different. The tax lots follow the method set on the account, whichever bot traded, and it's FIFO until another is set. It applies to sales from then on, never earlier ones. From 2027 a method other than FIFO counts only when the venue has the same standing order on file for your account. A bot's own `lot_method` still sets its own numbers, and a live bot whose method isn't its account's logs a warning when it starts.

The Account page's Downloads has the tax report for your live accounts. Tax lots has the open lots, with a row per lot and the method each account's next sale takes them by. Realized gains has the sales, with a row for each sale and each lot the sale took from. A row gives the proceeds, basis, and gain in the quote and in dollars, and whether the gain is short-term or long-term, so the rows can be totaled for a tax return. Trades your bots didn't make, such as ones by hand, are left out of the tax lots until the account's whole history is imported. The figures are for planning until a tax professional has looked at how they're worked out.

## Asking a local model

Many apps that run a model on your own machine can start a tool server for it, and TradeClanker has one. The Settings page, under Agents, shows the block to paste into the app, with your install's path and a Copy button. In an app that takes the common JSON form, it looks like this:

~~~json
{
	"mcpServers": {
		"tradeclanker": {
			"command": "/path/to/tradeclanker/bin/clankerctl",
			"args": ["mcp"]
		}
	}
}
~~~

The model can then check a config for you and say which line is wrong, and look up any signal kind with its settings and defaults. It can check a strategy script too, and explain what stops it from loading, checked against the calls a script can make. Give it a config and a tick CSV, and it back-tests the bot and says how it did next to random walks of the same market, as a bot page's Test tab does. Ask it for a walk preset, such as trending-down, to see how the bot does in a market the history doesn't have. A bot that beats only about half its walks may be lucky. With the workbench running, it can list your bots, read one's config and script, and see how a run is doing, while it runs and after it stops. Out of the box it can only read. Nothing it calls places or changes an order.

A file path the model passes is read from the folder the app starts the server in. Give it full paths, or set the app's working folder to your tradeclanker folder.

It finds the ledger from the settings file, as the service does, so it can tell you what your bots did, such as since last night. It lists the fills, each bot's realized P&L, any stop or halt, including one lifted since, and whether each bot is running. Ask it why a bot made a trade, and it reads back what the bot saw then: the bar, each signal, the gates, the score, and the trigger that fired. It can also show each bot's open lots and gains by year, and work out what selling some of a bot's coins would realize under each lot method, without selling anything. For a live bot it gives the account's tax figures beside the bot's own.

What it may do beyond reading is one pick on the Settings page, under Agents, the same section that shows the block above. Paper lets it test bots on paper, and nothing live: saving a bot that has never made a live trade, stopping and starting a paper bot, giving or taking a paper bot's coins, starting an Evolve run and keeping a variant it bred as a new bot, and fetching a real price history from Kraken. Live lets it do everything you can, to live bots and your real accounts too, so picking it asks first, and every page's top bar shows "Agent: live" while it's on. A call the pick doesn't allow is refused, and says where to change it. [`mcp.md`](mcp.md) has what each pick allows, and what has to be running for each tool. A good client asks you before each call that changes something. Check that yours does.

Evolve can ask a model for some of each generation's children too. The model can be a local server such as ollama, or a CLI agent in print mode, billed to the agent's plan, and it's set on the Settings page, under Models. [Backtesting](#backtesting) has more.

## News check

A script can ask how bad the day's news is before it buys. Add `news: true` under `strategy` in the bot's config, or tick "Check the news" on the Config tab, and call `news()` in the script. It gives the latest reading for the bot's coin as `severity`, from 0 for calm to 1 for catastrophic, `why`, and `age` in seconds, or nil when there isn't any reading under an hour old. It also gives `hype`, from 0 to 1, for how much the headlines hype an upcoming event for the coin, such as an ETF decision, an upgrade, or a listing, `event`, which names it, and `passed`, which is true once the headlines say it has happened.

The workbench reads the headlines for each such bot's coin every 15 minutes, about the coin, crypto, and the economy, and asks a model how bad they are. Headlines that ask a question or say what could happen read as opinion, and opinion alone reads as calm. A reading is serious or worse only when 2 or more different outlets report the same event, and wire services and the big crypto news sites count for more than sites that repeat others. Set the model on the Settings page, under Models, in the news check's list. A local server such as ollama works, and a 12B model on 8 cores takes 1 to 2 minutes a coin. A news model can name its docker container, which the workbench starts when the server doesn't answer. When no model on the list answers, there's no reading, and `news()` gives nil.

A back-test replays the stored readings by time.

When the news can't be read, because no feed answers, no model gives a verdict, or the last reading is over an hour old, `news()` gives nil and the script decides what to do. To decide for every news bot instead, set Buys with no news on the Settings page, under Service:

- `dont_buy` refuses each buy while there's no reading, and `cut` and a percent makes each buy that much smaller.

- A cut buy that falls under the pair's smallest order is dropped. The fees are a share of each trade, so a cut doesn't change whether a buy clears them, but it can take a buy under that floor.

- Sells and exits aren't touched, and back-tests use it too.

- Without it, the script decides alone, so a script that already cuts its own buys when `news()` gives nil is cut twice with it set.

## More than one model

A model you count on may not answer: a local server that isn't running or ran out of memory, another box that's off, or a CLI agent whose login lapsed. A settings file can list as many models as you like, for Evolve and for the news check. The news check asks each in turn until one answers. Evolve shares its calls between its models, and a model that doesn't answer passes its call to the next.

The Settings page sets both lists, under Models. Add a model, give it a name and its URL and model, or its command, and move it up the list with Up. Save writes the settings file, and the workbench uses it from its next start. The file is `settings.shcl` in `~/.config/tradeclanker_v1/` on Linux, `~/Library/Application Support/tradeclanker_v1/` on macOS, and `%APPDATA%\tradeclanker_v1\` on Windows, unless the start's `--config` names another. A save keeps the rest of the file as it was, comments included. While the launch settings set a use's models, such as with `TRADECLANKER_MODEL_URL`, the page shows that use's list and can't change it.

The file reads like this:

~~~shcl
models:
	evolve:
		local:
			url: http://127.0.0.1:11434/v1/chat/completions
			model: qwen2.5-7b-16k
			timeout: 45m
		"other box":
			url: http://192.168.1.20:11434/v1/chat/completions
			model: qwen2.5-7b-16k
		agent:
			cmd: "/usr/local/bin/agent -p --output-format json"
			model: Agent on its plan
	news:
		local:
			url: http://127.0.0.1:11434/v1/chat/completions
			model: gemma3-8k
			container: tradeclanker-ollama
		agent:
			cmd: "/usr/local/bin/agent -p --output-format json"
evolve:
	ask_every: 4
~~~

- Each model has a `url` and a `model`, or a `cmd`, as the model settings above take them. A `model` beside a `cmd` is only the name shown.

- `key_env` names the environment variable that holds a URL's key, so no key is written in the file. `timeout` is a time such as `45m`, and the news check's `container` is a docker container started when its server doesn't answer.

- Put a `cmd` in double quotes, since its words may have quotes of their own, such as `cmd: "'C:\Program Files\agent\agent.exe' -p"`.

- A list takes the place of that use's model settings. With `models.evolve` listed, setting `TRADECLANKER_MODEL_URL` or another Evolve model setting stops the start, and so does a news model setting beside `models.news`, so one can't be silently ignored. With `models.news` listed, `TRADECLANKER_MODEL_CMD` isn't the news fallback, so list it there too if you want it.

- An Evolve model's `share` is the part of the calls it gets, such as `50%`. A local model with no share, one on this computer or the local network, gets none while the list has a cloud model, so it's asked only when the cloud model doesn't answer. A command counts as a cloud model. Other models with no share split what's left evenly, so 2 cloud models take turns. In the example the agent gets every call, and the 2 local models are asked only when it fails. A model at `0%` is asked only when the one picked doesn't answer, and shares can't add up to more than `100%`. The Settings page has a Share box on each Evolve model.

- `ask_every` under `evolve:` is how many generations Evolve runs between model calls, from 1 to 1000. Not set is 4. The Settings page has it as Ask every.

- Evolve's panel and report name each model with its share, such as "Agent on its plan (100%) and qwen2.5-7b-16k (0%)", and the run log names the model each call went to. A news reading names the model that gave it.

- When no model on the news list answers, `news()` gives nil once the last reading is an hour old, and `no_reading` under `news:` says what a news bot does with its buys then. [News check](#news-check) has it.

## Where to go next

- Read [`project/design.md`](project/design.md) for how the pieces fit together.

- Keep [`glossary.md`](glossary.md) open while you work.

- Copy `configs/example-candle-bot.shcl` if you want a bar-based bot instead of a tick-based one.
