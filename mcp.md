<!-- markdownlint-disable MD007 -- Unordered list indentation -->
<!-- markdownlint-disable MD010 -- No hard tabs -->
<!-- markdownlint-disable MD055 -- Table pipe style [Expected: leading_and_trailing; Actual: leading_only; Missing trailing pipe] -->
<!-- markdownlint-disable MD041 -- First line in a file should be a top-level heading -->

# Adding the MCP server to a client

`clankerctl mcp` is a tool server for a model client, over the Model Context Protocol. The client starts it as a child process and talks to it on stdin and stdout. Through it, an agent can check configs and scripts, back-test a bot against random walks, read the ledger, and, if you let it, build bots and run them on paper. Bots don't go through it to trade.

Every tool is listed. Out of the box an agent may only read, and the Settings page's Agents section sets what else it may do.

## What has to be running first

Some tools need nothing else, some need the ledger, and some need the workbench.

| Needs                                           | Tools
| :---------------------------------------------- | :---
| Nothing                                         | `validate_config`, `list_signals`, `review_script`, `backtest`, `evaluate_bot`
| The ledger                                      | `daily_summary`, `portfolio`, `lots`, `what_if_sale`, `explain_fill`, `stop_bot`, `start_bot`, `record_cash`, `set_lot_method`, and `backtest` and `evaluate_bot` given `bars` or warming a candle bot from the stored bars before the price history
| The workbench                                   | `list_bots`, `get_bot`, `save_bot`, `archive_bot`, `unarchive_bot`, and `delete_bot`. The last 3 also need the ledger to find a bot's user when it isn't given
| The workbench and its price histories          | `evolve_bot`, `evolve_status`, `stop_run`, `keep_variant`
| The workbench with its ledger                   | `give_coins`, `take_coins`
| Kraken's public API, or Coinbase's, with no key | `fetch_ticks`, and `fetch_status` for its progress

The server opens the ledger on the first tool that needs it, so the the other tools work with no database. A tool that can't connect to what it needs says so, and says how to fix it.

Start TradeClanker as usual, and the service brings up the ledger and the workbench with its price histories:

~~~sh
tradeclanker-wui
~~~

The server finds the ledger and the workbench from the settings file, as the service does, so it takes no options.

## The block to paste

The Settings page's Agents section shows this block, with your install's path filled in, and a Copy button. The path goes through the install's `current` link, so it stays the same when you install again. Under the block, the section names the ledger that the server reads. Most clients take it in their own config file:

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

The same as a command line, to try by hand:

~~~sh
/path/to/tradeclanker/bin/clankerctl mcp
~~~

It needs no options. It finds the ledger and the workbench from the settings file, the same way the service does, and when the service was started with `--config`, the server reads the file that `--config` names. A file path that an agent passes, such as a config for `validate_config`, is relative to the folder that the client starts the server in. Give it full paths, or set the client's working folder to your tradeclanker folder. A tool reads only the kind of file it needs, which is a `.shcl` config, a `.lua` or `.py` script, or a `.csv` price history. It has to be a plain file of up to 4 MiB, or 2 GiB for a price history. A link counts only when the file it points to has the right name too. So a key file, a device, or a pipe is refused.

Claude Code adds it with its own command, which writes the same block:

~~~sh
claude mcp add tradeclanker -- /path/to/tradeclanker/bin/clankerctl mcp
~~~

Its scope option saves it to the folder's `.mcp.json`, or adds it for every folder.

## What the ledger tools send

Everything a tool sends back goes on to the agent's model provider. So the tools that read the ledger, `daily_summary`, `portfolio`, `lots`, `what_if_sale` and `explain_fill`, send counts and totals unless asked for more:

- `daily_summary` sends how many fills and coin transfers there were in its window, each bot's realized P&L, the stops and halts, and each bot's status. It takes `since`, `until`, `user` and `bot` to narrow the window.

- `portfolio` sends how many bot and account rows there are, and each mode and quote's trades, open lots and realized gains. `bot` narrows it to one bot.

- `lots` sends what a bot holds, its basis, how many open lots it has, and its realized gains per year, and the same for its account when it's live.

- `what_if_sale` sends each lot method's gains, and how many lots each would take.

- `explain_fill` sends one fill and why its order was placed.

Each of the first 4 takes `rows`, the most rows to list, such as fills or lots, up to 100. Without it, none are listed. No answer has a key, a venue's trade or account id, an address, or the note typed with a coin transfer. A fill's id is a hash made by the server, which `explain_fill` takes back.

## What an agent may do

It's one pick on the Settings page, under Agents: Read only, Paper, or Live. The server reads it at each call, so a change takes effect at the agent's next call, with no restart of the client. Every tool is listed whatever the pick, and a call it doesn't allow is refused with where to change it, such as "Agents are set to Read only. Change it on the Settings page, under Agents." While Paper only is set on the Settings page, Live works as Paper.

A client set up before beta.3 still starts with the options it was given. Its agent gets Paper until Agents is changed. The old permission options do nothing now, and the server's instructions and `list_bots` say so. An old option that names a ledger still sets the ledger the server reads. When that isn't the ledger TradeClanker runs on, the instructions and `list_bots` say so, with both ledgers' names. Paste the block again to read the one TradeClanker runs on.

### Read only

The agent can check configs and scripts, back-test, list your bots, see how a run is doing, and read the ledger. Nothing it calls changes anything. The one thing that runs is a Python script's top-level code. `review_script` runs it to compile the script, in the same sandbox a bot gets. On Linux and macOS that code can't read files or use the network, but on FreeBSD and Windows it can.

### Paper

This is the pick at first. Paper lets the agent build bots and test them on paper, and nothing live. It allows `stop_run`, `save_bot`, `give_coins`, `take_coins`, `fetch_ticks`, `evolve_bot`, `keep_variant`, `stop_bot` and `start_bot`, each in paper mode only. `stop_bot` and `start_bot` act on a paper bot only, which runs through the service as it does from its page's Start, since the workbench runs no bot itself. `stop_run` stops only the Evolve runs it started. `save_bot` saves a new bot file, or over a bot that has never made a live trade, since that's all pretend money, and a bot up on paper is stopped first, as its page's Save does. It refuses a bot with a live trade, or one up live, and it needs the workbench to have its ledger, which is what shows a bot has no live trades. Paper can't stop or start a live bot, archive, unarchive or delete a bot, record cash, or set a lot method, since those act on your live bots or your real accounts.

`evolve_bot` starts an Evolve run on the workbench, as a bot page's Evolve panel does, and gives back its id. It doesn't save the bot, start it, or trade anything. Its settings are the Evolve panel's, with underscores, such as `holdout_pct`, and the price histories are named from the workbench's price histories, the CSVs beside them, and the price history folder. Without any, it takes the price history the bot's back-test on the workbench replays. Cash and fees come from the workbench, and the tool never turns on the workbench's model. With neither `generations` nor `minutes` it breeds 10 generations. `from` starts every price history at a day, as `2025-11-03` in the server's local zone, or at an RFC 3339 time, and `to` ends it after a day or before a time, in the same forms. Without them a run takes each whole price history. `buy_freq` and `sell_freq` set how often the bot should buy and sell, each as `{"count": 2, "per": "week"}`, where `per` is `day`, `week`, `month`, or `year`. They match the panel's Trade frequency group. One run goes at a time. `evolve_status` gives a run's progress, with a line for each generation, what it's doing now, its run log, and the model's tokens. At the end it also gives the finalists and the held-out line. It only reads, so Read only allows it. `stop_run` stops a run once the current generation is done. `keep_variant` saves a finalist as a new bot, in a bot file of its own, as the panel's Keep both does, and leaves the bot it came from as it is, by the run's id and the finalist's `id` from `evolve_status`. The hall of fame's ids work too, and 0 is the original. The bot is named `<bot>-evo<N>`, with the first free number, and it never saves over another bot's file.

`fetch_ticks` reads Kraken's and Coinbase's public trade history. It's the one read-only or paper tool that connects outside the computer it runs on. It writes only under `tradeclanker` in your user cache folder, which every version of tradeclanker on the computer shares. The tick cache goes in `ticks`, and each price history goes in `price-histories`. `backtest` and `evaluate_bot` warm a tick bot from the trades in that cache before its price history, whatever the Agents pick is.

An agent never builds a program or touches the source tree to get price data, and doesn't run any other program for it. It calls `fetch_ticks`, which goes through the running service's cache, so what it fetches is there for the bots too. When the Agents pick doesn't allow `fetch_ticks`, the agent says so and asks the user to change the pick on the Settings page.

A first fetch of a busy pair can take several minutes for each day. When a fetch isn't done in about 10 seconds, `fetch_ticks` returns the fetch's id at once and the fetch goes on in the background, so the agent isn't left waiting. `fetch_status` gives the days fetched so far, and then the price history's path, or why the fetch failed. It's a read tool, so every Agents pick allows it. Only one fetch runs at a time, and the same `fetch_ticks` call again gives back the one that's running. A fetch stops when the agent's MCP server stops, and the next `fetch_ticks` picks up from the days already cached.

### Live

**Warning: this lets an agent act on real money.** A live bot whose orders it starts again trades again, coins it gives a live bot are real coins the bot can sell, and a cash entry or lot method changes your tax figures. Use it only with a client that asks you before each call, and check that yours does.

Live allows every tool, live work included: `start_bot` and `stop_bot` on a live bot, saving to your bot files, archiving and deleting a bot, live coins, cash entries, and the lot method. Picking it asks first, and while it's on every page's top bar shows an "Agent: live" chip, which leads back to the pick. It stays Live until it's changed there, a restart included. The workbench runs no bot itself, so a bot runs, on paper or live, only through the service.
