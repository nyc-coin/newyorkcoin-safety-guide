![NewYorkCoin paper wallet guide](assets/newyorkcoin-safety-guide-article-banner.png)

# NewYorkCoin Paper Wallet Risks and Safer Storage Options

Why an online paper-wallet generator is risky and what the wallet already gives you.

## Downloads - v2.1.2

<p align="center"><a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`NewYorkCoin-core-wallet-v2.1.2-win-setup.exe`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`NewYorkCoin-core-wallet-v2.1.2-macos.dmg`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`NewYorkCoin-core-wallet-v2.1.2-linux.zip`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip) |


Use the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">official NewYorkCoin release</a> for storage; the core wallet's offline backup needs no third-party web page.

A paper wallet prints an address and its private key. A web page that generates one can keep a copy of every key it creates. The official project does not publish or endorse a paper-wallet generator, so treat any "NewYorkCoin paper wallet generator" site as an unofficial tool. An encrypted `wallet.dat` backup, stored offline, does the same job with less risk.

<!-- ARTICLE-BODY-BEGIN -->

## What a paper wallet is

A paper wallet is a printed record of a NewYorkCoin address and the private key that spends from it. Coins sent to the address sit on the chain; whoever holds the printed key can spend them.

That makes paper a bearer instrument. If the paper is photographed, lost, torn or seen by someone else, the coins at that address are at risk. It also needs care when you spend: importing the key into a wallet exposes it to whatever machine you use.

## The risk with online generators

A generator web page runs code in your browser and creates a key for you. You cannot see what that page does with the key it just made: it can send it to a server, store it in a script or log it. The old NewYorkCoin ecosystem had links to paper-wallet generators that were not from the official project.

Use the same test for any coin tool: a tool that is not published in the official `nyc-coin` GitHub account is not a project tool. The guide to <a href="https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-official-website.md">which NewYorkCoin website is official</a> explains why a matching name is not enough.

## Safer storage with the core wallet

The desktop wallet stores keys in `wallet.dat`. Set a wallet password, close the wallet, and copy `wallet.dat` to an external drive you keep offline. Make a second copy in another safe place. That backup works offline, needs no website and restores into a fresh install.

Our guide to <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-backup-location.md">find and copy the NewYorkCoin wallet.dat file</a> shows the data folder on each system. Write the wallet password on paper and keep it apart from the file.

If you also want a paper record, the wallet console can print a key without any website: run `dumpprivkey <R address>` for an address you own and write the result on paper. That happens on your own machine, offline if you disconnect it. Never type the key into a website, chat or form.

## If you already hold a paper wallet

Keep the paper in a sealed, dry place, and do not photograph it with a connected phone. To move the coins, import the key into the console of a synced NewYorkCoin Core Wallet on a machine you control: Help > Debug window > Console, then `importprivkey "<key>" "paper" true` and let the rescan finish.

After the coins appear, create a fresh address on the Receive tab and send the full balance to it. The fresh address is held by an encrypted `wallet.dat` and the old paper key is no longer needed. Destroy its paper copy after the transfer confirms.

## Backup habits that hold up

Two offline copies in two places protect against a failed drive and a lost bag. Refresh the copies after you move funds and test one copy in an empty data folder every few months. Never upload `wallet.dat` to a cloud folder, and never enter a recovery phrase or private key on a website.

The guide to <a href="https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-wallet-safe.md">the NewYorkCoin wallet security checks</a> lists the storage habits and the requests to refuse.

For long-term holding, the desktop wallet is the official tool. Install it from the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">NewYorkCoin v2.1.2 release</a> and keep the backup copies offline.

## FAQ

### Does NewYorkCoin have a paper wallet generator?

The official project does not publish or endorse a paper wallet generator. Any third-party generator site is an unofficial tool, and a web page can keep the key it makes.

### Is a paper wallet safe?

Paper carries risk: it can be lost, damaged, photographed or copied. An encrypted `wallet.dat` backup kept offline in two places protects keys with fewer ways to leak them.

### How do I store NewYorkCoin for the long term?

Use the desktop wallet with a wallet password, keep a tested `wallet.dat` backup offline in two places, and keep any recovery phrase on paper in a separate safe place.

### Can I move coins from an old paper wallet?

Yes. Import the key in the wallet console on a synced machine you control, then send the coins to a fresh address in a new encrypted wallet.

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
[Find the NewYorkCoin wallet backup](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-backup-location.md)
[NewYorkCoin wallet security checks](https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-wallet-safe.md)
[Which NewYorkCoin website is official](https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-official-website.md)
[Download the latest NewYorkCoin release](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest)
