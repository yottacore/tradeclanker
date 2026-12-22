<!-- markdownlint-disable MD007 -- Unordered list indentation -->
<!-- markdownlint-disable MD010 -- No hard tabs -->
<!-- markdownlint-disable MD041 -- First line in a file should be a top-level heading -->
<!-- markdownlint-disable MD033 -- Inline HTML -->

<!-- TOC ignore:true -->
# Privacy and security audit

Since the source code isn't public, nobody outside the project is able to audit it. But the steps below are recommended for anybody who would like to inspect what the code actually does - and/or decompile the binary into human-readable pseudocode - before trusting it.

(You can and should also ask your own trusted LLM what can be done to validate the program - and to actually do it; and/or if these recommendations below are safe, reasonable, and comprehensive.)

A trading program is given a key to your exchange account. So there's one more thing to check here than for most programs, which is whether it could send your coins to an address hidden inside it. [Checking that it can't move your coins](#checking-that-it-cant-move-your-coins) is about that.

<!-- TOC ignore:true -->
## Table of contents

<!-- TOC -->

- [General ideas](#general-ideas)
- [Checking that it can't move your coins](#checking-that-it-cant-move-your-coins)
- [Specific recommendations](#specific-recommendations)

<!-- /TOC -->

## General ideas

- Check the file against its checksum to verify the download itself hasn't been tampered with:
	- Each release has a `checksums.txt` file with a hash for every download. The download page is coming soon, and it will show the same hashes. Compare the hash of a file to its line there.
		- Linux: `sha256sum --ignore-missing -c checksums.txt`
		- macOS: `shasum -a 256 <file>`
		- Windows, in PowerShell: `Get-FileHash .\<file> -Algorithm SHA256`
	- A match shows the download is intact. Someone who took over the download service could publish matching checksums, so it doesn't show who made the file.
	- `checksums.txt.sig` is an Ed25519 signature of that list. Auto-update checks it against a key built into the program, and it won't install an update whose signature doesn't match.

- Scan the executable for known malware signatures.
	- Upload the file to [VirusTotal](https://www.virustotal.com/), or look up its hash there.
	- A clean result means the scanners don't know the file as malware. It says nothing about code they haven't seen.

- Read what an install does.
	- `dpkg -c <file>` lists the files a .deb installs, and `dpkg-deb -e <file> <folder>` extracts its install scripts.
	- `rpm -qlp <file>` lists the files an .rpm installs, and `rpm -qp --scripts <file>` shows its install scripts.
	- `pkg info -l -F <file>` lists the files a FreeBSD .pkg installs.
	- [7-Zip](https://www.7-zip.org/) opens the Windows setup .exe and lists the files in it.
	- The scripts that start the service and the workbench are plain PowerShell, so read them before running one.

- Watch it run.
	- A virtual machine keeps a first run away from the rest of the system. There is zero "phone home" analytics, no system scanning, etc.
	- The [privacy policy](privacy.md#when-tradeclanker-goes-online) lists every place the program connects to, and what turns each one on. Any other connection should be regarded with alarm.
	- With no live bot, model, news check, or notification set up, and with Auto-update off, it connects only for prices and the S&P 500 line. With Docker, the first start also downloads the Postgres and Python images from Docker Hub.
	- Linux: `strace -f -e trace=network,execve <program>` lists the connections it makes and the programs it starts. With Docker, the bots and the database run in containers, which that misses. `sudo tcpdump -n -i any port 443` lists every HTTPS connection that leaves the computer, containers included.
	- macOS: `lsof -i -P` while it's running, or [Little Snitch](https://www.obdev.at/products/littlesnitch/), shows its connections.
	- Windows: [Process Monitor](https://learn.microsoft.com/en-us/sysinternals/downloads/procmon) and [TCPView](https://learn.microsoft.com/en-us/sysinternals/downloads/tcpview), free from Microsoft [Sysinternals](https://learn.microsoft.com/en-us/sysinternals/), show the files, programs, and network connections of a process.

- Analyze the program file.
	- These tools read the program without running it, and they take some knowledge of reverse engineering.
	- `strings` lists the readable text in the file, such as web addresses and file paths. Sysinternals has a [version for Windows](https://learn.microsoft.com/en-us/sysinternals/downloads/strings).
	- `go version -m <file>` lists the Go version and every library that was built into the program. It needs the [Go toolchain](https://go.dev/dl/).
	- `readelf -d` on Linux, `otool -L` on macOS, and `dumpbin /imports` on Windows list the libraries the program loads. These are static Go programs, so Linux should list none, and macOS and Windows only the system's own.

- Decompile the program. The [license](license.md) explicitly allows this, for the purpose of analyzing privacy and security issues.
	- Decompilers such as [Ghidra](https://ghidra-sre.org/), [IDA](https://hex-rays.com/ida-pro), and [Binary Ninja](https://binary.ninja/) disassemble the program and turn it into C-like code.
	- A Go program keeps its function names even in a release build, because Go needs them while it runs. [GoReSym](https://github.com/mandiant/GoReSym) reads them out, and a decompiler can apply them. The program's own functions have names that start with `github.com/jim-collier/tradeclanker`, and the rest are libraries.
	- Machine-learning renamers guess names and types for variables from how the code uses them. [Gepetto](https://github.com/JusticeRage/Gepetto) for IDA and [GhidraMCP](https://github.com/LaurieWired/GhidraMCP) for Ghidra connect a decompiler to an LLM. They can guess wrong with full confidence, so treat the names as hints.
	- Formatters, such as [clang-format](https://clang.llvm.org/docs/ClangFormat.html), fix the layout of the exported code, but they can't restore names or types.
	- Even with these helpers, going through all of the output takes a specialist a long time. An LLM can help a great deal by pointing out code that looks suspicious.

- Understand what such tools and scans can't prove:
	- These tools can find problem areas, and with an LLM's help they can say with reasonable confidence that a program looks fine. But as a theorem, no program can conclusively *prove*, in a generalized way, that another program is completely free of potentially harmful code.
		- This is [Rice's theorem](https://en.wikipedia.org/wiki/Rice%27s_theorem), and the [halting problem](https://en.wikipedia.org/wiki/Halting_problem), which asks whether a program ever stops, is its best-known case. And the limit applies to any tool, however good, including an LLM.
	- A tool can still prove a narrow fact about one program, such as that it never calls a certain function.
	- "Harmful" also has no formal definition to prove against. An LLM's confidence isn't calibrated either, so it can be wrong with no sign of it.

## Checking that it can't move your coins

- Limit the key. This is the strongest check, because it doesn't depend on the program at all.
	- Make each Kraken key without the Funds permission to withdraw. Kraken refuses a [withdrawal](https://docs.kraken.com/api/docs/rest-api/withdraw-funds) from a key that doesn't have it, whatever the program asks for.
	- A live bot's key needs only the permissions to query funds, to query, create, and cancel orders, and to use the WebSocket interface.
	- The balance-check key needs only "Query Funds".
	- Kraken can also limit a key to your own IP address.

- Know what the program is built to do at the exchange.
	- TradeClanker doesn't have a wallet, and it never connects to a blockchain. Your coins stay in your Kraken account.
	- Its signed Kraken calls are `Balance`, `AddOrder`, `CancelOrder`, `OpenOrders`, `ClosedOrders`, `QueryTrades`, and `GetWebSocketsToken`, plus the `executions` stream. It doesn't call `Withdraw`, `WalletTransfer`, or anything that makes a deposit address.
	- `strings <file> | grep -E 'Withdraw|WalletTransfer|DepositAddresses'` doesn't find anything in `clankerd` or `clankerctl`. In `clankerweb` it finds the one word "Withdrawal", which is the ledger's name for a withdrawal that you record yourself.
	- `strings <file> | grep -o -E 'venue/kraken\.\(\*Client\)\.[A-Za-z]+' | sort -u` lists the exchange client's functions by name. They should be `AddOrder`, `Balance`, `CancelOrder`, `ClosedOrders`, `OpenOrders`, `PairRules`, `QueryTrades`, `ServerTime`, `WebSocketsToken`, and `post`, or fewer. `post` signs and sends each request.
	- In a decompiler, list everything that calls `post`. Each caller should be one of the functions above.

- Look for addresses.
	- `strings <file> | grep -o -w -E 'bc1[ac-hj-np-z02-9]{39}|bc1[ac-hj-np-z02-9]{59}|0x[0-9a-fA-F]{40}'` lists text that looks like a Bitcoin or Ethereum address. It shouldn't find any.
	- A hidden address could be stored in pieces or encoded, so finding none isn't proof. The key's permissions are what make an address useless.

- Watch for a trade that gives coins away.
	- A withdrawal isn't the only way to lose coins. An order that buys far above the market, or sells far below it, hands the difference to whoever is on the other side.
	- Every order a bot sends is on its Trades tab, with its pair, size, and price. Compare that with Kraken's own trade history, which Kraken can export.
	- Every trade at Kraken should be one the bot shows, on the pair in its config, at about the market price of that moment. Kraken's history also lists every withdrawal, whatever the program says.

- Start small.
	- Run a bot on paper first, and then live with a small amount.
	- A bot's capital limit is the program's own rule. The key can reach the whole account, so the key's permissions are the real limit.

## Specific recommendations

Each step below names one arguably "best-in-class" free tool (from the zoo of options above), to make it simpler. Find your own substitution as desired.

<table>
	<tr><th align="left">Step</th><th align="left">Windows</th><th align="left">macOS</th><th align="left">Linux</th></tr>
	<tr><td>Check the download</td><td><code>Get-FileHash .\&lt;file&gt; -Algorithm SHA256</code></td><td><code>shasum -a 256 &lt;file&gt;</code></td><td><code>sha256sum --ignore-missing -c checksums.txt</code></td></tr>
	<tr><td>Scan for malware</td><td colspan="3" align="center"><a href="https://www.virustotal.com/">VirusTotal</a></td></tr>
	<tr><td>Limit the Kraken key</td><td colspan="3" align="center">Make it without the permission to withdraw</td></tr>
	<tr><td>Run it away from the system</td><td><a href="https://learn.microsoft.com/en-us/windows/security/application-security/application-isolation/windows-sandbox/windows-sandbox-overview">Windows Sandbox</a>, in Pro and Enterprise editions</td><td><a href="https://mac.getutm.app/">UTM</a></td><td><a href="https://virt-manager.org/">virt-manager</a></td></tr>
	<tr><td>Watch network connections</td><td><a href="https://learn.microsoft.com/en-us/sysinternals/downloads/tcpview">TCPView</a></td><td><a href="https://objective-see.org/products/lulu.html">LuLu</a></td><td><code>sudo tcpdump -n -i any port 443</code></td></tr>
	<tr><td>Watch files and programs</td><td><a href="https://learn.microsoft.com/en-us/sysinternals/downloads/procmon">Process Monitor</a></td><td><code>sudo fs_usage -w -f filesys &lt;program&gt;</code></td><td><a href="https://strace.io/">strace</a> <code>-f -e trace=file,process &lt;program&gt;</code></td></tr>
	<tr><td>List readable text</td><td>Sysinternals <a href="https://learn.microsoft.com/en-us/sysinternals/downloads/strings">Strings</a> <code>strings64 &lt;file&gt;</code></td><td><code>strings &lt;file&gt;</code></td><td><code>strings &lt;file&gt;</code></td></tr>
	<tr><td>List the libraries built in</td><td colspan="3" align="center"><code>go version -m &lt;file&gt;</code></td></tr>
	<tr><td>List the libraries it loads</td><td><a href="https://learn.microsoft.com/en-us/cpp/build/reference/dumpbin-reference">dumpbin</a> <code>/imports &lt;file&gt;</code></td><td><code>otool -L &lt;file&gt;</code></td><td><code>readelf -d &lt;file&gt;</code></td></tr>
	<tr><td>Decompile</td><td colspan="3" align="center"><a href="https://ghidra-sre.org/">Ghidra</a></td></tr>
	<tr><td>Recover function names</td><td colspan="3" align="center"><a href="https://github.com/mandiant/GoReSym">GoReSym</a></td></tr>
	<tr><td>Rename with an LLM</td><td colspan="3" align="center"><a href="https://github.com/LaurieWired/GhidraMCP">GhidraMCP</a></td></tr>
	<tr><td>Format the exported code</td><td colspan="3" align="center"><a href="https://clang.llvm.org/docs/ClangFormat.html">clang-format</a> <code>-i &lt;file&gt;</code></td></tr>
	<tr><td>Check the formatted output with an LLM</td><td colspan="3">"This is C-like code from Ghidra, decompiled from a crypto trading program written in Go. Review it for privacy and security concerns. List every network connection, file read or write, program it starts, and use of system information such as the user name, host name, or hardware IDs. For each one, name the function, say what it does, and say whether a trading program needs it. List every call to the exchange, and point out any that withdraws, transfers, or deposits funds. Point out any coin address, and any order whose pair, size, or price doesn't come from the bot's config or script. Also point out code that looks obfuscated, encrypted, or out of place."</td></tr>
	<tr><td>Compare trades with the exchange</td><td colspan="3" align="center">Kraken's exported trade history, beside each bot's Trades tab</td></tr>
</table>

The Ghidra steps are the same on every system, and they go in that order. After the last one, export the code from Ghidra and format it. Then give the formatted code to an LLM with the prompt in the table. A large file may need to go in parts.
