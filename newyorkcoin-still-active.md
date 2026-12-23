![NewYorkCoin still active checks guide](assets/newyorkcoin-safety-guide-article-banner.png)

# Is NewYorkCoin Still Active? Release, Code and Chain Checks

Five checks that show a live project in 2026, with the source for each.

## Downloads - v2.1.2

<p align="center"><a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`NewYorkCoin-core-wallet-v2.1.2-win-setup.exe`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`NewYorkCoin-core-wallet-v2.1.2-macos.dmg`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`NewYorkCoin-core-wallet-v2.1.2-linux.zip`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip) |


Start the check at the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">latest NewYorkCoin release</a> and confirm the date on the release page.

Yes, NewYorkCoin is active. The project published NewYorkCoin Core Wallet v2.1.2 on 20 December 2026, the chain keeps producing blocks about every 30 seconds with a height above 13.2 million, and the repository holds the source code and releases under the MIT License. Check the four facts yourself at the sources below.

<!-- ARTICLE-BODY-BEGIN -->

## The five activity checks

A project is alive when four things hold: there is a current release, there is code activity, the chain is producing blocks, and coins change hands. Each check has a public source, and each one is quick to read.

Older posts on "Is NewYorkCoin dead?" date from gaps between releases. The dates on the release page and the block explorer answer the question for today.

## Check 1: the latest release

Open the GitHub Releases page of the `nyc-coin/newyorkcoin-wallet` repository. The latest tag is v2.1.2, published on 20 December 2026, with Windows, macOS and Linux files.

Take the current build from the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">NewYorkCoin v2.1.2 release</a> and confirm the version in Help > Debug window > Information after install. An old 1.x copy on your disk is not the project's latest release.

## Check 2: code commits and repository history

Open the repository on GitHub and read the Commits view and the Releases view. Each entry shows an author and a date, and each release lists the changes in that tag.

Our guide to the <a href="https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-official-github.md">NewYorkCoin official GitHub repositories</a> lists the three repositories in the account: the main wallet, the node repository and the Ledger app repository.

## Check 3: block height and block times

Open a NewYorkCoin block explorer. The latest block shows a height above 13.2 million and a timestamp within the last minutes. NewYorkCoin targets 30-second blocks, so a recent block time means miners are still finding blocks.

The guide to <a href="https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-block-explorer.md">use a NewYorkCoin block explorer</a> explains how to read the height, the block time and the transactions in a block. A live chain changes these numbers every time you reload.

## Check 4: supply and trading

Market-data listings report about 143.76 billion NYC in circulation out of a 145 billion maximum. A listing can keep showing a price after a chain stops, so treat trading data as a supply figure, not as proof of activity.

Two blocks mined a minute apart and a release from this month are stronger proof than trading volume. Our explainer on <a href="https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-max-supply.md">NewYorkCoin supply figures</a> covers where the numbers come from.

## What a live project looks like today

Today's record: release v2.1.2 dated 20 December 2026, MIT-licensed source code, a chain above 13.2 million blocks, scrypt proof of work with AuxPoW support and a desktop wallet for three systems. The project publishes no whitepaper or named team page, and its <a href="https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-whitepaper-team.md">technical documentation lives in the repository</a>.

To take part, install the verified v2.1.2 wallet, back up `wallet.dat` offline, and check the block height when you want to confirm the chain is moving.

## FAQ

### Is NewYorkCoin still active?

Yes. The v2.1.2 release is dated 20 December 2026, the repository shows code and releases, and the explorer shows blocks about every 30 seconds.

### Is NewYorkCoin dead?

No. A dead chain stops producing blocks and the repository stops releasing. NewYorkCoin shows recent blocks and a December 2026 release.

### What is the latest NewYorkCoin release?

NewYorkCoin Core Wallet v2.1.2, published on 20 December 2026, with builds for Windows, macOS and Linux.

### What is the last NewYorkCoin code commit?

Open the Commits view of the main repository on GitHub; the newest entry shows its author and date. This guide does not copy a commit date that changes with every push.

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
[Use a NewYorkCoin block explorer](https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-block-explorer.md)
[NewYorkCoin whitepaper, team and roadmap](https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-whitepaper-team.md)
[Download the latest NewYorkCoin release](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest)
