![NewYorkCoin YoBit withdrawal guide](assets/newyorkcoin-safety-guide-article-banner.png)

# NewYorkCoin on YoBit: Deposits, Withdrawals and Maintenance Checks

What to check when a YoBit NYC deposit is missing or a withdrawal sits in maintenance.

## Downloads - v2.1.2

<p align="center"><a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`NewYorkCoin-core-wallet-v2.1.2-win-setup.exe`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`NewYorkCoin-core-wallet-v2.1.2-macos.dmg`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`NewYorkCoin-core-wallet-v2.1.2-linux.zip`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip) |


Hold the receiving side in your own wallet from the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">NewYorkCoin v2.1.2 release</a>; a wallet cannot fix an exchange, but it keeps your next transfer clean.

YoBit is the exchange most often named as the place to buy and sell NewYorkCoin. Public reports describe NYC deposits that were never credited, withdrawals stuck in maintenance and support tickets that went unanswered. Those are venue problems: the NewYorkCoin chain can confirm your transfer while the exchange still does not credit it.

<!-- ARTICLE-BODY-BEGIN -->

## Why YoBit problems are venue problems

An exchange deposit means the exchange must notice your transaction and credit its own ledger. A withdrawal means the exchange must send a transaction from its own wallet. The NewYorkCoin network only does what the exchange tells it.

When YoBit puts NYC in maintenance, it has disabled the chain side on its own platform. No wallet setting, node restart or peer change affects that. Our guide to <a href="https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-where-to-buy.md">where NYC trades and the checks to run</a> explains how to judge a venue before you send coins to it.

Never send a second deposit because the first did not appear. Two deposits mean two transactions and twice the amount to argue about.

## Check your withdrawal status before you retry

Open the withdrawal history and read the status. If the status is completed and a transaction ID is shown, the exchange sent the coins. Copy the ID and check it on a block explorer.

If the status says maintenance, pending or processing with no transaction ID, the exchange has not broadcast the withdrawal. Wait for maintenance to end, keep the request open and write a ticket with the withdrawal details. Cancelling and repeating the request puts you back in the same queue.

## Check a missing deposit on chain

Ask for the transaction ID from the sending side. If you sent from your own wallet, copy it from the Transactions tab. Open a block explorer and read three things: the confirmation count, the output address and the amount.

The guide to <a href="https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-block-explorer.md">use a NewYorkCoin block explorer</a> explains each field. A confirmed transaction to the exact deposit address YoBit gave you means the coins reached the exchange's wallet; the missing credit is on their ledger. A transaction to a different address or a different coin is a sending error, and the venue cannot credit it.

Open a ticket with the transaction ID, the amount, the deposit address, the date and a screenshot of the explorer page. Never include a recovery phrase, a private key or a wallet file in a ticket, a chat or a direct message.

## Prepare your own wallet before you send

Take the installer from the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">NewYorkCoin v2.1.2 release</a>, verify the SHA-256 value and install it with a fresh data folder. Let the sync finish before you send or receive.

The setup guide covers <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-setup.md">set up the NewYorkCoin core wallet</a> and back up `wallet.dat` offline. Copy the receiving address from the Receive tab and check it starts with `R`.

For a withdrawal, send a small test amount to your own wallet first. Confirm it on chain, then withdraw the rest. If YoBit's page asks for a memo or tag, include it exactly as shown; NewYorkCoin addresses do not usually need one.

## FAQ

### Why is my YoBit NYC withdrawal stuck in maintenance?

The exchange has disabled NYC withdrawals on its own platform. Check its status page and keep the request open. No wallet change affects an exchange maintenance flag.

### Why was my YoBit NYC deposit not credited?

Check the transaction ID on a block explorer first. If it is confirmed to the exact deposit address, the exchange has the coins and the credit is on its ledger. Open a ticket with the details.

### Can the NewYorkCoin wallet recover coins stuck on YoBit?

No. The exchange holds its own keys, so only YoBit can move those coins. No project member can release them, and anyone who asks for a phrase or key to recover them is running a scam.

### How do I withdraw NYC from YoBit safely?

Send a small test amount to your own synced wallet first, confirm it on chain, then withdraw the rest. Check that your address starts with `R` before you confirm.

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
[Use a NewYorkCoin block explorer](https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-block-explorer.md)
[Set up the NewYorkCoin core wallet](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-setup.md)
[Download the latest NewYorkCoin release](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest)
