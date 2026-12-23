![NewYorkCoin whitepaper and team guide](assets/newyorkcoin-safety-guide-article-banner.png)

# NewYorkCoin Whitepaper, Team and Roadmap: What Is Published

What the official repository documents, and why old posts say otherwise.

## Downloads - v2.1.2

<p align="center"><a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`NewYorkCoin-core-wallet-v2.1.2-win-setup.exe`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`NewYorkCoin-core-wallet-v2.1.2-macos.dmg`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`NewYorkCoin-core-wallet-v2.1.2-linux.zip`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip) |


Read the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">NewYorkCoin v2.1.2 release notes</a> and the repository README; they are the project's current public documentation.

No formal NewYorkCoin whitepaper or named team page is published. The official project documents itself through the code, the README, the release notes and the commit history in the `nyc-coin` GitHub account. The README records the chain parameters, the soft-fork activation heights and the work items on the project list.

<!-- ARTICLE-BODY-BEGIN -->

## Is there a NewYorkCoin whitepaper

No formal whitepaper is on record in the sources reviewed. The project started in 2014 as a Litecoin-derived coin, and its public documentation has always been the code and the README rather than a separate PDF paper.

That is common for coins of its generation, and it is not evidence that the project is fake. It does mean that technical claims should be checked against the source code and the chain, not against a paper.

## What the official repository publishes instead

The `nyc-coin/newyorkcoin-wallet` repository on GitHub holds the full source under the MIT License, the README and the release notes. The <a href="https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-official-github.md">NewYorkCoin official GitHub account</a> also lists a node repository and a Ledger hardware wallet app repository.

The README documents scrypt proof of work, 30-second block targets, Kimoto Gravity Well retargeting, AuxPoW merged mining with chain ID 1985, the `R` address prefix, the bech32 `nyc` prefix, the `newyorkcoin:` payment URI, peer-to-peer ports 17020 and 17021, protocol 70012 and the historic backend nodes.

It also records the soft-fork activation schedule: CSV at block 13,000,000, SegWit at block 13,500,000, Taproot in the 14,000,000 to 16,000,000 window and MWEB in the 15,000,000 to 17,000,000 window. Work items listed there include DNS seed infrastructure, mainnet checkpoints, a third-party security audit, atomic swaps, NYC Ordinals and custom opcodes.

## Who runs NewYorkCoin today

NewYorkCoin publishes through the `nyc-coin` GitHub account. The account owns the main wallet repository and the release files, and the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">current NewYorkCoin v2.1.2 release</a> is published from it.

There is no separate public team page with names, and no company behind the chain.

The commit history names the accounts that made each code change. Anyone can read the commits, the authors and the dates. That record is the public answer to "who runs NewYorkCoin": the maintainers who publish the code and releases.

## Why people say there is no roadmap

Old forum posts repeat three claims: no whitepaper, no team, no roadmap. Those posts date from the years after the project split, when two groups used the NewYorkCoin name and public threads were deleted. The <a href="https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-two-teams.md">history of the two teams and websites</a> explains that period.

Today the project ships releases and keeps its documentation in the repository. The easiest way to check momentum is the release and commit record: <a href="https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-still-active.md">NewYorkCoin release, code and chain checks</a> walks through the dates and shows what a healthy result looks like.

## FAQ

### Is there a whitepaper?

No formal whitepaper is published. The README, the source code and the release notes are the project's technical documentation.

### Who runs NewYorkCoin?

The project publishes through the `nyc-coin` GitHub account. The commit history names the maintainers who change the code and publish the releases.

### Why do people say NewYorkCoin has no team or roadmap?

Those claims come from the years after the project split, when two groups used the name. Today the repository README lists the chain parameters and the active work items, and the releases show the ongoing development.

### Where is the current roadmap?

The README of the main repository lists the work items, and the release notes show what each release adds. Read them for the current state and dates.

<!-- ARTICLE-BODY-END -->

## How to install NewYorkCoin

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe">NewYorkCoin-core-wallet-v2.1.2-win-setup.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `e0acd97ae2baeb5f9eca95f6b85b17709fc169c339503dd9e1ff52103ef4e6aa`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg">NewYorkCoin-core-wallet-v2.1.2-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `656f8525b925f762f585f25af4011f231e4fd3c3a10601850d0d7adb9ce973b9`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.zip https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip && unzip -o app.zip && chmod +x newyorkcoin-qt && ./newyorkcoin-qt
```

Manual install:
1. Download <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip">NewYorkCoin-core-wallet-v2.1.2-linux.zip</a>.
2. Extract the archive.
3. Run `newyorkcoin-qt`.

Check the download: run the command below and compare the result with `5dd3691e4c29e8d5fb4d51aeeb7dacd4cb9831f75a405bc336f67d70a19280e1`.

```bash
sha256sum app.zip
```


## Related guides
[NewYorkCoin official GitHub repositories](https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-official-github.md)
[Check whether NewYorkCoin is still active](https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-still-active.md)
[NewYorkCoin's two teams and websites](https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-two-teams.md)
[Download the latest NewYorkCoin release](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest)
