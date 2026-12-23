![NewYorkCoin 2018 security history guide](assets/newyorkcoin-safety-guide-article-banner.png)

# The NewYorkCoin 51% Attack and 2018 Malware Incident Explained

What happened in 2018, and the checks that protect a wallet today.

## Downloads - v2.1.2

<p align="center"><a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`NewYorkCoin-core-wallet-v2.1.2-win-setup.exe`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`NewYorkCoin-core-wallet-v2.1.2-macos.dmg`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`NewYorkCoin-core-wallet-v2.1.2-linux.zip`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip) |


Start from the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">current official NewYorkCoin release</a> and a verified hash when you check today's software.

In 2018, two separate events hit NewYorkCoin: malware appeared in wallet files distributed outside the official repository, and in October 2018 an entity with majority hashrate carried out a 51% attack on the network. Both are documented history. They explain why download checks and confirmation policies matter today.

<!-- ARTICLE-BODY-BEGIN -->

## What happened with the 2018 wallet malware

In 2018, users reported that NewYorkCoin wallet downloads carried malware, and a 2019 ZDNet report described malicious copies of NYC wallet software. The harmful files circulated outside the official repository, often through links in posts and chats. Antivirus tools flagged and deleted many NYC wallet files that year.

The pattern is common in crypto: a real project, a lookalike file and a convincing download page. The wallet in your hands depends on where the file came from. A wallet that was downloaded from a post, a file host or a site with the same name is not the same as a file from the official release page.

## The October 2018 51% attack

A 51% attack happens when one entity controls more than half of the network's hashrate for long enough to find several blocks faster than the rest of the miners. The attacker can then reorganize recent blocks and reverse their own transactions while they spend the same coins on an exchange or with a merchant.

The NewYorkCoin network suffered that attack in October 2018. For a coin with a small total hashrate, renting hash power on a merged-mining market can be enough. The attack does not steal coins from wallets directly; it creates double-spend risk for anyone who accepts unconfirmed or lightly confirmed payments. The <a href="https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-two-teams.md">history of NewYorkCoin's two teams and websites</a> explains the project split that overlapped with this period.

## How the project changed after 2018

The current NewYorkCoin Core Wallet is v2.1.2, published on 20 December 2026. It is a modernized client forked from Litecoin Core v0.21.4, and it ships desktop builds for Windows, macOS and Linux with published SHA-256 values.

Install only files that come from the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">NewYorkCoin v2.1.2 release</a> page on GitHub, and ignore copies from other sites.

Compare the hash with the release page using the guide to <a href="https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-verify-download.md">verify a NewYorkCoin download</a>, and keep real-time antivirus on while you check and install.

## What this history means for you

Treat every download as a trust step. Use the official repository, check the hash and never install a "wallet fix" or a synced "bootstrap" from a third party. If you still hold a wallet file from 2018, create a fresh wallet in v2.1.2 and send the coins to a new address that the fresh wallet controls.

Accept payments with confirmations in mind. One confirmation reduces the risk of a reversed transaction; six confirmations for larger amounts make a reorganization costly for an attacker. Our guide to <a href="https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-wallet-safe.md">NewYorkCoin wallet security checks</a> lists the habits that keep keys and payments safe today.

## FAQ

### What was the 2018 NewYorkCoin wallet malware incident?

Malicious copies of NewYorkCoin wallet files circulated outside the official repository in 2018, and antivirus vendors flagged NYC wallet downloads. A ZDNet report in 2019 described the malware.

### What was the October 2018 NewYorkCoin 51% attack?

An attacker with majority hashrate reorganized recent blocks for a short time. That creates double-spend risk for unconfirmed payments; it does not take coins out of a wallet.

### Was my NewYorkCoin wallet affected by the 2018 malware?

Check where your file came from and its SHA-256 value. A file from the official release page with a matching hash is not a 2018 copy; if you still use an old wallet file, move the coins to a fresh v2.1.2 wallet.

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
[Keep the NewYorkCoin wallet safe](https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-wallet-safe.md)
[Verify a NewYorkCoin download](https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-verify-download.md)
[NewYorkCoin's two teams and websites](https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-two-teams.md)
[Download the latest NewYorkCoin release](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest)
