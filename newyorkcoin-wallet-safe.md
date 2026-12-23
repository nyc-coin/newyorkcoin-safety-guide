![NewYorkCoin wallet safety guide](assets/newyorkcoin-safety-guide-article-banner.png)

# Is the NewYorkCoin Wallet Safe? Security Checks Before You Use It

Download checks, key storage and the requests you must refuse.

## Downloads - v2.1.2

<p align="center"><a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`NewYorkCoin-core-wallet-v2.1.2-win-setup.exe`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`NewYorkCoin-core-wallet-v2.1.2-macos.dmg`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`NewYorkCoin-core-wallet-v2.1.2-linux.zip`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip) |


Use the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">current official NewYorkCoin release</a> as the only source of the wallet program, and keep the keys in a file you control.

The NewYorkCoin Core Wallet v2.1.2 is safe to run when you install the verified file from the official repository and keep your keys offline. The risks come from fake downloads, weak storage and social engineering, not from the wallet design. Check the file, encrypt and back up the wallet, and refuse any request for keys or passwords.

<!-- ARTICLE-BODY-BEGIN -->

## Start with a verified release

Open the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">official NewYorkCoin release page</a> inside the `nyc-coin` account on GitHub and pick the file for your system. That page is the only source this guide trusts for the wallet program.

Compare the SHA-256 value of the downloaded file with the value on the release page. The guide to <a href="https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-verify-download.md">verify a NewYorkCoin download</a> gives the exact command for Windows, macOS and Linux. When the hash matches, keep real-time antivirus on and install with a fresh data folder.

An antivirus flag on the verified file is a false positive to document, not a reason to turn the scanner off. Read the antivirus guide before you allow a flagged file.

## Keep the keys in a file you control

The keys live in `wallet.dat` in the wallet data folder. Set a wallet password in Settings so that the file is encrypted, then copy `wallet.dat` to an external drive while the wallet is closed. Make a second copy in another safe place.

Our guide to the <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-backup-location.md">NewYorkCoin wallet backup location</a> shows the default data folder on each system and how to test that the copy opens. Refresh the backup after each major change, and never email the file or upload it to a cloud folder.

Store any recovery phrase on paper, offline, separate from the backup. Never type a recovery phrase or private key into a website, a chat or a form.

## Requests that are always a scam

No project member, exchange, support agent or buyer needs your recovery phrase, a private key, your `wallet.dat` file or your wallet password. No one needs remote access to your computer to "fix" a wallet.

A message that says your wallet is stuck and offers a repair page is a scam. Close the page and check your wallet locally with the sync guide. A buyer who overpays and asks for a refund to another address is running a fake-payment scam; confirm the payment on chain first.

## Third-party wallets and hardware

The official account publishes the desktop wallet, a node repository and a Ledger hardware wallet app repository. The main repository README also lists an Android companion wallet and an ElectrumX endpoint for light wallets.

Trust Wallet, Electrum, Hive and other third-party products are not maintained by this project. Check coin support in the app itself, and never enter a seed phrase into a site that claims to support NYC. Our explainer on <a href="https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-paper-wallet.md">NewYorkCoin paper wallet risks</a> explains why an offline generator from an unknown source puts the key in the wrong hands.

## FAQ

### Is the NewYorkCoin wallet safe?

Yes, when you install the verified file from the official release page, set a wallet password, keep `wallet.dat` backed up offline and refuse every request for a phrase or key.

### Will anyone from NewYorkCoin ask for my recovery phrase or key?

No. No project member, support agent or exchange needs a recovery phrase, private key, wallet password or `wallet.dat` file.

### Can you recover my coins?

No one can recover coins from a lost key or a wrong address. A `wallet.dat` backup restores a wallet that you still have; without the file or the key, the coins stay at their address.

### Does NewYorkCoin work with Trust Wallet, Electrum or Hive?

Those are third-party products and are not maintained by this project. Use the official desktop wallet, and check any other app's coin support in the app itself.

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
[Verify a NewYorkCoin download](https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-verify-download.md)
[Find the NewYorkCoin wallet backup](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-backup-location.md)
[NewYorkCoin paper wallet risks](https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-paper-wallet.md)
[Download the latest NewYorkCoin release](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest)
