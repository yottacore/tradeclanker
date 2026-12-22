<!-- markdownlint-disable MD041 -- First line in a file should be a top-level heading -->
<!-- markdownlint-disable MD055 -- Table pipe style -->

<!-- TOC ignore:true -->
# Privacy policy

Last updated: December 22, 2026

TradeClanker runs on your own computer. It doesn't have accounts, ads, analytics, telemetry, or crash reports. It doesn't send your trades, balances, bots, or keys to us, and it doesn't share them with anyone.

It goes online only for the things listed under [When TradeClanker goes online](#when-tradeclanker-goes-online), and each one is something you set up or turned on.

## What stays on your computer

TradeClanker saves these things, and only on your own computer:

- The ledger, which is a database of your orders, fills, the deposits and withdrawals you recorded, stored prices, and news readings.

- Your bots, with their configs, scripts, and notes.

- Your settings.

- Your keys and secrets, such as each Kraken API key, a notification's secret, and the token for the update check. Each is in a file that only your own user account can read. A page shows only whether one is set, and never its value.

- Logs, downloaded prices, and the backups of the ledger that are made before an upgrade.

- While an update is in progress, the downloaded update.

"[Running it all at once](getting_started.md#running-it-all-at-once)" in the getting started guide lists the folders on each OS.

The workbench is a web page that your own computer serves. It listens only on the loopback address, so another computer can't open it. Its pages don't load anything from another site.

## When TradeClanker goes online

| What             | Where it connects                                                   | When                                                            | What it sends
| :---             | :---                                                                | :---                                                            | :---
| Prices           | Kraken and Coinbase, on their public market data addresses          | While a bot runs, and when a back-test or chart needs prices    | The pair and the dates. No key.
| Live trading     | Kraken                                                              | Only for a bot you set to Live                                  | That bot's orders, signed with the Kraken key you gave it.
| The venue check  | Kraken                                                              | Only if you set a balance-check key                             | A request for your balances, signed with that key.
| The S&P 500 line | The St. Louis Fed's FRED site                                       | For the S&P 500 line on an account or bot chart                 | Nothing about you.
| Updates          | GitHub, for the list of releases and their files                    | Only with Auto-update on, or at Check now. It's off by default. | The GitHub token you set for it.
| Container images | Docker Hub, for the official Postgres and Python images             | Only with Docker, when the service needs one that isn't there   | The image's name. Docker does the download.
| The news check   | Public news feeds, such as Google News, Yahoo Finance, and CoinDesk | Only for a bot with the news check on                           | The coin's symbol and name, as a search.
| A model          | The model you set, on your computer or at a provider you chose      | Only if you set one, for Evolve or the news check               | For Evolve, the bot's config, its script, and how its variants scored. For the news check, the headlines.
| Notifications    | Telegram, Discord, your webhook, or your mail server                | Only if you set one up                                          | The messages, such as a fill, a halt, or an error.

Each of those services sees what any website sees, such as your IP address and the time. Its own privacy policy says what it does with that.

An agent that you connect over MCP runs on your computer. What a tool returns goes on to that agent's provider. The ledger tools return counts and totals unless they're asked for rows, and a tool never returns a key.

## Downloads and beta keys

**Coming soon**: this service isn't open yet, and it doesn't record anything until it is. The rest of this section says how it will work.

A prerelease is downloaded from `downloads.yottacore.com` with a beta key, and the update check goes there too, with that key in place of a GitHub token. That service is ours, and it records these things:

- For each key, a hash of the key, the label that was typed when it was made, which may be your name, and the dates it was made and last used.

- For each download, the key, the time, and the file.

- For an update check, the time and the program's version.

- For each network a key is used from, the country, the network operator, and a 16-bit value computed from the network part of your IP address and your key.

Your IP address is never stored. That 16-bit value matches about 65,000 addresses, so it can't be turned back into yours. It's there to show when one key is being used by many people.

A download's record and a network's record are deleted after 12 months. Cloudflare runs the service for us, and it sees what any web host sees. [Cloudflare's privacy policy](https://www.cloudflare.com/privacypolicy/) says what Cloudflare does with that.

A request for a beta key goes through the contact form on yottacore.com. What's typed there is used only to answer the request and to label the key.

## Uninstalling

Uninstalling removes the programs. It leaves your ledger, bots, settings, and keys where they are. To remove them too, delete the folders that "[Running it all at once](getting_started.md#running-it-all-at-once)" lists.

## Changes

A change to this policy is posted here, with a new date at the top. Past versions are in this repo's history.

## Contact

Send questions to [privacy-tradeclanker@yottacore.com](mailto:privacy-tradeclanker@yottacore.com), or post them on the [issues page](https://github.com/yottacore/tradeclanker/issues).
