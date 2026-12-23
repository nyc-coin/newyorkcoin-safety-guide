![NewYorkCoin official GitHub guide](assets/newyorkcoin-safety-guide-article-banner.png)

# NewYorkCoin Official GitHub: Repositories, Releases and Source Code

The nyc-coin account, its repositories, the v2.1.2 release and the source tree.

## Downloads - v2.1.2

<p align="center"><a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`NewYorkCoin-core-wallet-v2.1.2-win-setup.exe`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`NewYorkCoin-core-wallet-v2.1.2-macos.dmg`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`NewYorkCoin-core-wallet-v2.1.2-linux.zip`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip) |


Read the source and release files at the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">NewYorkCoin v2.1.2 release</a> in the nyc-coin account before you trust any other copy.

The official NewYorkCoin organisation on GitHub is the user account `nyc-coin`. It publishes the main wallet repository `newyorkcoin-wallet`, a node repository and a Ledger hardware wallet app repository. The main repository holds the MIT-licensed source code of the NewYorkCoin Core Wallet and the release files for Windows, macOS and Linux.

<!-- ARTICLE-BODY-BEGIN -->

## What the nyc-coin GitHub account holds

| Repository | What it contains |
| --- | --- |
| newyorkcoin-wallet | Main NewYorkCoin Core Wallet source, README, license, releases |
| node-newyorkcoin | Node software repository listed by the project |
| ledger-app-nyc | Ledger hardware wallet app repository listed by the project |

The main repository `newyorkcoin-wallet` is the place to start. Its README describes NewYorkCoin (NYC) as a peer-to-peer currency launched in March 2014, with scrypt proof of work, 30-second blocks, Kimoto Gravity Well retargeting and AuxPoW merged mining with chain ID 1985.

The account also lists the other repositories that belong to the project. Our guide to <a href="https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-official-website.md">which NewYorkCoin website and repository are official</a> explains how the account fits the project's official web address.

## Read the source code and build it yourself

The source tree follows the Litecoin Core v0.21.4 layout, because the v2 wallet is forked from that codebase. The main binaries are `nycd` (daemon), `nyc-cli` (command line), `nyc-qt` (desktop GUI), `nyc-tx` (transaction utility) and `nyc-wallet` (wallet utility).

The repository lists the network parameters as code: peer-to-peer port 17020 on mainnet and 27020 on testnet, RPC port 17021 on mainnet and 27021 on testnet, protocol version 70012, legacy address prefix `R`, bech32 prefix `nyc`, and the `newyorkcoin:` payment URI scheme.

Anyone can clone the repository, read the code and build the binaries from source. The COPYING file states the MIT License.

## Release files and published hashes

The current release is v2.1.2, published on 20 December 2026. It ships `NewYorkCoin-core-wallet-v2.1.2-win-setup.exe`, `NewYorkCoin-core-wallet-v2.1.2-macos.dmg` and `NewYorkCoin-core-wallet-v2.1.2-linux.zip`.

Get the files from the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">NewYorkCoin v2.1.2 release</a> page. Each asset has its SHA-256 value on that page.

Our guide to <a href="https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-verify-download.md">verify a NewYorkCoin download</a> shows how to compare the hash on each system before you run the installer.

## What recent commits and releases show

The Releases page lists the release tags and the notes for each tag. The Commits view shows the code changes with dates and authors. Together they show whether the project is maintained and which changes went into the build you run.

Our guide to <a href="https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-still-active.md">check whether NewYorkCoin is still active</a> lists the release, commit and chain checks in the order that answers the question fastest. The latest release date and the latest block time are the two dates to compare.

## FAQ

### Where can I find the NewYorkCoin source code?

In the `nyc-coin/newyorkcoin-wallet` repository on GitHub. The source is in the repository root, under the MIT License in COPYING.

### Which repositories belong to NewYorkCoin?

The official account `nyc-coin` lists `newyorkcoin-wallet` as the main wallet repository, plus `node-newyorkcoin` and `ledger-app-nyc`.

### Is the NewYorkCoin wallet open source?

Yes. The source code is published under the MIT License, so you can read it and build the wallet yourself.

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
[Which NewYorkCoin website is official](https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-official-website.md)
[Verify a NewYorkCoin download](https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-verify-download.md)
[Check whether NewYorkCoin is still active](https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-still-active.md)
[Download the latest NewYorkCoin release](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest)
