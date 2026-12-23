![NewYorkCoin sell or trade guide](assets/newyorkcoin-safety-guide-article-banner.png)

# How to Sell or Trade NewYorkCoin: Checks Before You Send

The exit checklist: venue status, test amount, transfer and confirmation.

## Downloads - v2.1.2

<p align="center"><a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`NewYorkCoin-core-wallet-v2.1.2-win-setup.exe`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`NewYorkCoin-core-wallet-v2.1.2-macos.dmg`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`NewYorkCoin-core-wallet-v2.1.2-linux.zip`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip) |


Send from your own wallet with the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">current NewYorkCoin release</a> so the transaction carries the current fee rules.

Selling NewYorkCoin means sending coins from your own wallet to a venue's deposit address and then trading or withdrawing the proceeds. Before you send, confirm that the venue still accepts NYC deposits, test the deposit address with a small amount, and keep the transaction ID until the trade settles. This guide is not a recommendation of any venue and gives no price advice.

<!-- ARTICLE-BODY-BEGIN -->

## Pick the route and check the venue

A venue sale uses an exchange account; a direct sale hands coins to a buyer you found yourself. Both routes need the same discipline: confirm who controls the receiving address and what you get back before the coins leave your wallet.

Run the venue checks first. Open the deposit page for NYC and confirm that deposits are active, note the address, any memo or tag, the minimum, and the confirmation count the venue requires. Check withdrawal fees and whether your jurisdiction is served. Our guide to <a href="https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-where-to-buy.md">where NYC trades and the checks to run</a> lists the full five-point venue check.

For a direct sale, agree the amount and the rate in writing, and decide who sends first. A common order is that the buyer sends the payment and it confirms before your coins move. Never send coins to an address posted in a chat without checking that the buyer controls it.

## Send a test amount to the venue

The test below runs from your own synced wallet, installed from the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">NewYorkCoin v2.1.2 release</a>. Confirm the version in Help > Debug window > Information before you start.

1. Open your wallet and confirm the sync is at 100 percent with active connections.
2. Create the test transaction on the Send tab to the venue's NYC deposit address.
3. Copy the transaction ID from the Transactions tab as soon as the send broadcasts.
4. Check the transaction on a block explorer and wait for the confirmation count the venue requires.
5. Confirm the credit on the venue account before you send the rest.

A test amount proves that the deposit address and the venue wallet work together today. If the test does not get credited, you have lost only a small amount and you still hold the rest.

## Send the rest and confirm the trade

Send the remaining amount in one transaction, keep the transaction ID and take a screenshot of the venue credit. Place the trade, then look at the withdrawal side before you plan to move the proceeds.

Keep a record for your own accounts: the date, the amount in NYC, the transaction IDs in and out, the fees and the venue statements. Tax rules for crypto differ by country; ask a qualified adviser about your situation.

The guide to <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-confirmation-time.md">NewYorkCoin confirmation time</a> explains how long the venue's required confirmations take. If the venue credits slowly, check the transaction ID on chain before you open a ticket.

## When a transfer fails or the venue stalls

If the wallet will not broadcast the transaction, read the error and the guide to <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-cannot-send.md">fix a NewYorkCoin send error</a>. A sync problem, a low fee or an unconfirmed balance is the usual cause, and each has a fix.

If the coins left your wallet and the venue has not credited them, check the transaction ID on chain. A confirmed send to the exact deposit address is on the venue's ledger; open a ticket with the transaction ID, the address, the amount and the date. Do not send again.

Never share a recovery phrase, a private key or `wallet.dat` with a buyer, a venue or a "support" account in chat. No legitimate party needs them to complete a sale.

## FAQ

### How do I sell or trade NewYorkCoin?

Confirm the venue or buyer accepts NYC today, send a small test deposit from your own wallet, confirm the credit, then send the rest and place the trade.

### Should I send a small test amount first?

Yes. A small deposit and credit confirms the address, the venue wallet and the confirmation rules before a large amount moves.

### Can I cancel a sent NewYorkCoin transaction?

No. Once a transaction is confirmed it cannot be reversed. An unconfirmed one still can be included in a block, so do not rely on a cancel.

### Why is my deposit not credited after the explorer shows it?

The venue may wait for more confirmations or process deposits in batches. Check the required confirmation count on its deposit page, then open a ticket with the transaction ID if the credit still misses.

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
[Where to buy NewYorkCoin and venue checks](https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-where-to-buy.md)
[Fix a NewYorkCoin send error](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-cannot-send.md)
[Use a NewYorkCoin block explorer](https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-block-explorer.md)
[Download the latest NewYorkCoin release](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest)
