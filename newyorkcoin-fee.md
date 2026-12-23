![NewYorkCoin fee guide](assets/newyorkcoin-safety-guide-article-banner.png)

# NewYorkCoin Fees: The Zero-Fee Claim and How to Check a Transaction

How the fee works and how to test the real cost yourself.

## Downloads - v2.1.2

<p align="center"><a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`NewYorkCoin-core-wallet-v2.1.2-win-setup.exe`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`NewYorkCoin-core-wallet-v2.1.2-macos.dmg`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`NewYorkCoin-core-wallet-v2.1.2-linux.zip`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip) |


Run a fee test on the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">current NewYorkCoin release</a> instead of relying on any fee claim.

NewYorkCoin promoted a "100% fee free" claim in its early years, and a 2018 community code review disputed it. The current wallet sets a network fee in the Send dialog, and miners receive that fee in the block reward. Check the fee the wallet shows and inspect a confirmed transaction on a block explorer to see what was actually paid.

<!-- ARTICLE-BODY-BEGIN -->

## The zero-fee claim in context

Early NewYorkCoin websites advertised zero fees as a selling point. In 2018 a community review of the code disputed the 100% fee-free claim, and users reported seeing fees around 0.1 NYC on real sends. The old slogan and the current fee field are not the same thing.

A wallet cannot promise a zero fee for every transaction, because peer-to-peer nodes relay and mine transactions by fee rules. Treat any "zero fee forever" statement as marketing until a transaction you sent shows it.

## How the transaction fee is set

The Send dialog has a fee field. The wallet fills it with a default based on the transaction size and the node's minimum relay fee. A larger transaction, with more inputs, needs a larger fee in absolute terms.

Miners include transactions with enough fee per kilobyte first. A fee below the relay minimum is rejected by peers, which is why a send can fail with a fee error. Our guide to <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-cannot-send.md">fix a NewYorkCoin send error</a> covers the messages to expect when the fee is too low.

The fee goes to the miner of the block. It is not destroyed and not paid to the project.

## Run a fee test on the current release

The test below uses the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">NewYorkCoin v2.1.2 release</a> and a synced wallet, so the fee field reflects the current default rules.

1. Install v2.1.2 from the official release page and let the wallet sync.
2. Create a second receiving address on the Receive tab, or use an address from a second wallet you control.
3. Send a small amount to that address and write down the fee the Send dialog shows.
4. Copy the transaction ID from the Transactions tab.
5. After one confirmation, open the transaction on a block explorer and subtract the output amount from the input amount.

That difference is the fee the network actually paid. Repeat the test on another day and write down the date and the network conditions. A reproducible test beats a slogan.

## Check what a transaction actually paid

Open the transaction on a block explorer. The page lists the inputs and outputs; the fee is the sum of inputs minus the sum of outputs. The same fee appears in your wallet's transaction details.

Our guide to <a href="https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-block-explorer.md">use a NewYorkCoin block explorer</a> explains the fields on the transaction page.

Use it together with the confirmation explainer when you want to know how long the payment takes: <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-confirmation-time.md">NewYorkCoin confirmation time</a> covers fees, blocks and delays in one place.

## Keep a record of what you paid

Keep a small table: date, wallet version, amount, fee field value, actual fee, transaction ID and confirmation time. After a few sends you have your own measured answer about NewYorkCoin fees in place of a claim from a forum post.

## FAQ

### Is NewYorkCoin fee-free?

No universal claim holds. The wallet sets a network fee in the Send dialog, and miners receive it. Check the fee field and the confirmed transaction for your own sends.

### Is NewYorkCoin really 100% fee free?

The 100% fee-free claim was disputed by a community code review in 2018, and users reported fees around 0.1 NYC. Use the fee test above on the current release.

### Why did I pay 0.1 NYC?

The fee is set in the Send dialog from the default relay fee and the transaction size. A larger transaction with several inputs costs more.

### Can I set the fee to zero?

A zero or below-minimum fee is rejected by peers under the relay rules. Set the fee the wallet suggests so that the transaction propagates and confirms.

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
[NewYorkCoin confirmation time explained](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-confirmation-time.md)
[Fix a NewYorkCoin send error](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-cannot-send.md)
[Use a NewYorkCoin block explorer](https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-block-explorer.md)
[Download the latest NewYorkCoin release](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest)
