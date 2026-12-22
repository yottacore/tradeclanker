<!-- markdownlint-disable MD007 -- Unordered list indentation -->
<!-- markdownlint-disable MD010 -- No hard tabs -->
<!-- markdownlint-disable MD033 -- No inline html -->
<!-- markdownlint-disable MD055 -- Table pipe style [Expected: leading_and_trailing; Actual: leading_only; Missing trailing pipe] -->
<!-- markdownlint-disable MD041 -- First line in a file should be a top-level heading -->
<div align="center">

![License: Proprietary](https://img.shields.io/badge/License-Proprietary-red.svg)

<!-- TOC ignore:true -->
# TradeClanker

![TradeClanker workbench](assets/demo.gif)

<table style="border: none; border-collapse: collapse;">
	<tr style="border: none; border-collapse: collapse;">
		<td style="border: none; border-collapse: collapse;"><img src="assets/logo.png" alt="Logo" width="320"/></td>
		<td style="border: none;">Most trading platforms revolve around opening and closing positions. This one revolves around your portfolio. Every trade goes into a permanent history, and holdings, cost basis, profit, and tax lots are all worked out from that history rather than kept as running totals that can drift.<br /><br />Bots are written as a config file of signals, or as a script in Lua or Python. They're tested on real market data and on random walks of it, tuned by Evolve, run on paper, and then run live on Kraken. A strategy can hold, add to, or sell part of a holding whenever it likes, and the books still come out right.</td>
	</tr style="border: none; border-collapse: collapse;">
</table>

</div>

<!-- TOC ignore:true -->
## Table of contents

<!-- TOC -->

- [Why](#why)
- [Features](#features)
- [Glossary](#glossary)
- [Getting started](#getting-started)
- [Using it from an agent](#using-it-from-an-agent)
- [Installation](#installation)
	- [Packages and installers](#packages-and-installers)
- [Privacy policy](#privacy-policy)
- [Code audit for privacy and security](#code-audit-for-privacy-and-security)
- [Copyright and license](#copyright-and-license)

<!-- /TOC -->

## Why

Most automated trading frameworks treat positions as the source of truth, and bolt tax accounting on afterward. Here the source of truth is an append-only ledger of orders, fills, and cash flows. Cost basis, lot selection, long-term gains, and P&L are all worked out from that ledger, so they can always be rebuilt and they always agree.

The back-tester replays market data through the same runtime that trades live. It also runs the bot over random walks fit to the same market, so a good result can be told apart from a lucky price history.

## Features

- **One engine for live and back-test runs.** Both use the same bot runtime and strategy code. Only the clock and the source of ticks differ.

- **An append-only ledger.** Orders, fills, and cash flows are never changed once they're written. Holdings, basis, lots, gains class, and P&L are projections over them. Postgres keeps the ledger, and an in-memory store does for development and back-tests.

- Bots come in 2 kinds:
	- A signals bot is only a config file. It picks from 28 signal kinds, weights them into one score, and adds gates and risk limits, with no code at all.
	- A script bot runs a strategy in Lua or Python, with the same calls in either language. Lua runs embedded and sandboxed, and Python runs in a sandboxed child process.

- **Web workbench**: A local app for building a bot. Edit the config as a form or as raw text, edit the script with completion for every call it can make, validate through the real engine, and back-test it on screen. Then save it and start it on paper or live, and the service runs it. It opens on a dashboard with an account total, an account chart, and a grid of the bots, one row each. Each bot has its own page, with tabs for Overview, Config, Test, Evolve, Trades, and Funds. The Overview has a candle chart of the bot's pair with its trades on it, and its score in a pane under it.

- Back-tests are deterministic, with fee and slippage models, and each one can be saved as a self-contained HTML report. The Test tab charts a run over the dates you pick, beside seeded random walks of each kind of market you check, and nudges each setting to see how much the result moves. Validate correctness does all of that at once and gives a pass or fail list with a score. A real price history for any range comes from Kraken's public trade history, cached by day, and stored candles go back years for long lookbacks.

- **Evolve**: It breeds variants of a bot, changing its settings, its script's constants, and which signals it reads. Each generation is scored by back-test over real price histories and random walks, and the best are kept. The original stays in the contest, so the winner never scores worse than the bot it started from, by the same measure. A model can be asked for ideas too, local or hosted, and that's off unless a model is set. Keep saves the winner as a new bot, and Evolve never starts a bot or trades anything.

- **Taxes**: Tax lots use FIFO, LIFO, or HIFO, with a preference for long-term gains, per venue account. The engine takes pluggable tax regimes, and US rules are the ones built so far. The MCP `what_if_sale` tool shows what a sale would realize under each method before it's made.

- A bot trades real money only once it's set to Live on its page and a dialog has asked first, with Kraken keys from their own files. Each bot has risk limits and halts, trading hours and blackout windows. Its Stop ends its orders at once, from its page or from an agent. Practice runs use a paper broker that has the same interface.

- **News check**: A script can ask how bad the day's news is for its coin and the economy before it buys, from 0 for calm to 1 for catastrophic. The workbench reads the headlines every 15 minutes and has a model judge them, a local one first. A back-test replays the readings it stored.

- **Notifications**: A bot can post its fills, rejected orders, halts, errors, and stops to a webhook, Telegram, Discord, or mail, and the service posts when a bot keeps quitting.

- **Static binaries**: Go programs with no runtime dependencies, apart from Python 3 for a Python bot. A newer build upgrades an older ledger on its own, and the service backs it up first. An older build opens a newer ledger read-only rather than guessing at what it doesn't know.

## Glossary

The "[Glossary](glossary.md)" has plain-language definitions of the terms used in finance, in trading, and in TradeClanker itself.

## Getting started

The "[Getting started](getting_started.md)" guide walks through everything from a fresh install to a running bot, one step at a time. By the end you'll have set up your first trading pair, tested it on past data, run it on live prices with fake money, and seen what a real run and a tax report look like.

## Using it from an agent

`clankerctl mcp` is an MCP server, so an agent can check configs, back-test and evaluate bots, read the ledger, and, if you let it, build bots, run them on paper, and evolve them. What it may do is one pick on the Settings page: Read only, Paper, which is where it starts, or Live, which asks first. "[Adding the MCP server to a client](mcp.md)" has the block to paste, what each pick allows, and what has to be running first.

## Installation

### Packages and installers

**Coming soon**: a download page on yottacore.com. It isn't open yet, so there's nothing to download today.

Each release has packages for Linux, Windows, macOS, and FreeBSD, on x86_64 and arm64:

- Linux: `.deb` and `.rpm` packages, or a `.tar.gz` archive.

- Windows: a self-contained `.exe` installer that adds itself to PATH and upgrades in place, or a `.zip` archive.

- FreeBSD: a `.pkg` package for `pkg add`, or a `.tar.gz` archive.

- macOS: archives with universal binaries.

A beta key will be needed to download a prerelease. To ask for one, use the [contact form](https://www.yottacore.com/contact?product=tradeclanker) and say which OS it's for. One key is for one person. The source code isn't public.

Every file on a release has its sha256 in `checksums.txt`, on the same release. `checksums.txt.sig` is an Ed25519 signature of that list, and Auto-update checks it against a key built into the program before it trusts any line of it.

The workbench binds to loopback and has no login, so treat it as a local tool.

The `.deb`, `.rpm`, `.pkg`, and Windows installer also put 2 commands on PATH. `tradeclanker-service` starts the ledger database and your bots, each with its own Kraken key from a keys folder, and starts a bot again when it quits. `tradeclanker-wui` starts the workbench and opens its page, and starts the service too when it isn't running. `tradeclanker-service --and-wui` runs both as one, and Ctrl+C stops both. Each runs until it's stopped, and closing the page doesn't stop either. See "Running it all at once" in `getting_started.md`. Both need [PowerShell 7](https://github.com/PowerShell/PowerShell). On Linux with Docker the service brings up the ledger database from `compose.yaml`, and runs the bots in containers beside it. The archives contain only the programs, and they're all macOS gets.

Auto-update on the Settings page updates a copy unpacked from an archive. A copy from a package or the installer is left to its package manager or installer, and the page says when a newer release is out. Updating with a beta key is coming soon, along with the download page.

Every release so far is a pre-release. The version number is meant as a plain statement of how stable it is.

## Privacy policy

TradeClanker doesn't collect, send, or share any information about you. The [privacy policy](privacy.md) says what it keeps on your computer, when and why it goes online, and what the download service will record once it opens.

## Code audit for privacy and security

The source code isn't public, but that doesn't mean you can't perform your own decompilation and audit for privacy and/or security risks. The closed-source [license](license.md) for this project explicitly allows decompilation for the purpose of such audits. [security-audit.md](security-audit.md) lists the steps and checks that anyone can run on the program before trusting it. It also has the checks that the program can't send your coins to an address of somebody else's.

## Copyright and license

> Copyright © 2026 Jim Collier [ID: 2უNაɘ«҂թȹɤξπ๙¿ձϖ]<br />
> Proprietary. All rights reserved. This is not open-source software; no license to use, copy, modify, or distribute is granted. See [license.md](license.md).
