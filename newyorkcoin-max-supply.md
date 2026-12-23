![NewYorkCoin supply explainer guide](assets/newyorkcoin-safety-guide-article-banner.png)

# NewYorkCoin Max Supply and Total Supply Explained

The 100 billion figure, today's listings and how to check the live count.

## Downloads - v2.1.2

<p align="center"><a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`NewYorkCoin-core-wallet-v2.1.2-win-setup.exe`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`NewYorkCoin-core-wallet-v2.1.2-macos.dmg`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`NewYorkCoin-core-wallet-v2.1.2-linux.zip`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip) |


Install the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">official NewYorkCoin release</a> if you want to hold NYC yourself; supply figures come from the chain and the listings, not from the wallet.

Early NewYorkCoin repositories listed a maximum supply of 100 billion coins. Issuance has passed that figure. Market-data listings now report about 143.76 billion NYC in circulation out of a maximum of 145 billion. The current repository README publishes no supply cap, so check the source and the date behind any figure.

<!-- ARTICLE-BODY-BEGIN -->

## What the early 100 billion figure was

The first NewYorkCoin repositories and early promotional pages described a maximum of 100 billion NYC. Wallets and block explorers do not enforce that number; the chain kept producing blocks and new coins with each block.

That old line still appears in copies of early documentation and in posts that repeat it. When you see "100 billion max", check the date of the text. It describes the early project plan, not the current chain.

## Circulating supply and maximum supply today

Market-data listings report roughly 143.76 billion NYC in circulation, out of a maximum of 145 billion NYC. These are listing figures: a market-data site publishes the number it receives, and it does not count the coins on the chain itself.

The main repository README documents the chain rules that matter for issuance: scrypt proof of work, 30-second block targets and Kimoto Gravity Well retargeting. New coins enter circulation as miners find blocks and receive the block reward plus fees.

## Why the numbers differ

Three sources give three numbers: early repo text (100 billion), market listings (145 billion maximum), and current listings (about 143.76 billion in circulation). They were written at different times and measure different things.

Circulating supply counts coins that have been mined and are held outside the issuer; a maximum supply is a ceiling someone publishes. When the ceiling comes from a listing rather than the code, it carries the listing's date and method. Our explainer on <a href="https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-what-is.md">what NewYorkCoin is</a> covers the chain parameters that drive issuance.

## Check the live count yourself

Open a NewYorkCoin block explorer and read the current block height and the latest block time. New blocks arrive about every 30 seconds, so a height that climbs over an hour shows the chain is issuing coins. A listing page then shows the market's supply figure next to its last-updated date.

The guide to <a href="https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-block-explorer.md">use a NewYorkCoin block explorer</a> explains the height, block reward and transaction fields you see there.

To see how minting works from the mining side, read <a href="https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-mining-guide.md">the NewYorkCoin mining guide</a>: every valid block pays the miner and adds new coins to circulation.

Use the current release from the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">NewYorkCoin v2.1.2 release</a> if you want to hold coins: the desktop wallet validates the chain locally and shows your balance after the sync finishes.

## FAQ

### How many NewYorkCoin are there?

Market-data listings report about 143.76 billion NYC in circulation out of a 145 billion maximum. Check the listing date, and check the block height on a block explorer for the live chain.

### Why is the total supply higher than the 100 billion on GitHub?

The 100 billion line comes from early repository text written when the project launched. The chain kept issuing coins with every block, and current listings report a higher figure.

### Does NewYorkCoin have a hard cap?

The current README publishes no supply cap. Listings report a 145 billion maximum, while early docs said 100 billion. Quote the source and date with any cap figure.

### Can I see new coins being created?

Yes. Open a block explorer and watch the block height climb, or read the block reward on a recent block. A new block appears about every 30 seconds.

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
[What is NewYorkCoin?](https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-what-is.md)
[NewYorkCoin mining guide](https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-mining-guide.md)
[Use a NewYorkCoin block explorer](https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-block-explorer.md)
[Download the latest NewYorkCoin release](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest)
