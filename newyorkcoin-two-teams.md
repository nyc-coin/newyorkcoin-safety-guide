![NewYorkCoin two teams history guide](assets/newyorkcoin-safety-guide-article-banner.png)

# NewYorkCoin's Two Teams and Two Websites: A History of the Split

The public split, the rival sources and which account is official now.

## Downloads - v2.1.2

<p align="center"><a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`NewYorkCoin-core-wallet-v2.1.2-win-setup.exe`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`NewYorkCoin-core-wallet-v2.1.2-macos.dmg`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`NewYorkCoin-core-wallet-v2.1.2-linux.zip`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip) |


Use the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">NewYorkCoin v2.1.2 release</a> in the `nyc-coin` GitHub account as the current official source.

During its history NewYorkCoin had two groups that each presented themselves as the project, with separate websites, posts and wallet downloads. The split confused users for years, overlapped with the 2018 malware and 51% attack events, and still shows up in search results. This guide explains the split in plain terms and does not name or link the rival sites.

<!-- ARTICLE-BODY-BEGIN -->

## What the split was

NewYorkCoin launched in March 2014 as a Litecoin-derived coin with a large early coin supply and a community-run structure. Over time the community divided into two camps. Each camp claimed to represent NewYorkCoin and published its own announcements, websites and software.

The split was personal and public: forum threads were deleted, announcements contradicted each other, and users could not tell which download page belonged to the project. This guide does not repeat the accusations from either side.

## Why two websites existed

Each group ran its own site with a similar name and look. Both offered a wallet download and both used the NewYorkCoin name and ticker. Search results mixed the two, and links spread through posts and chat with no reliable way to check which one was behind them.

For a user in that period the practical result was simple: two downloads with almost the same name, and no shared source of truth. That is the situation a lookalike file exploits, and it is the direct cause of the download confusion that lasted for years.

## How the split shaped the 2018 events

The 2018 wallet malware spread through files that were not from the official repository. In the same year, October saw a 51% attack on the network. The split did not cause either event by itself, but it made it harder for users to know which download was genuine.

Our explainer on <a href="https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-2018-security-incident.md">the 2018 malware incident and 51% attack</a> covers what happened in those months. The lesson carried into today's guides: download from one verified source and check the hash.

## How to pick the right source today

The project's current source is the `nyc-coin` GitHub account and its main repository, `newyorkcoin-wallet`. The current release is v2.1.2, published on 20 December 2026, and it ships for Windows, macOS and Linux with published SHA-256 values.

The guide to <a href="https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-official-github.md">the official NewYorkCoin GitHub account</a> lists the repositories. If a site that uses the NewYorkCoin name does not point to that account for its software, do not download from it.

Take the wallet only from the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">NewYorkCoin v2.1.2 release</a> published inside that account.

Our guide to <a href="https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-scam-or-legit.md">judge the NewYorkCoin record</a> sets out the checks that separate the real chain from an offer that uses its name.

## FAQ

### Why do two NewYorkCoin teams and websites exist?

The community split into two camps, and each camp published its own site and software under the NewYorkCoin name. The disagreement is public history and this guide does not repeat its accusations.

### Which website is official after the split?

The `nyc-coin` GitHub account is the current official source, with `newyorkcoin-wallet` as the main repository. This guide does not name the rival sites.

### Did the split cause the 2018 attacks?

No evidence links the split to the attacks themselves. The split made it harder for users to identify the genuine download while the malware and the 51% attack happened.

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
[Is NewYorkCoin a scam or legit?](https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-scam-or-legit.md)
[The 2018 NewYorkCoin malware and 51% attack](https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-2018-security-incident.md)
[NewYorkCoin official GitHub repositories](https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-official-github.md)
[Download the latest NewYorkCoin release](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest)
