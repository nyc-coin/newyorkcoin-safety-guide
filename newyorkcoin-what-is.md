![NewYorkCoin explainer guide](assets/newyorkcoin-safety-guide-article-banner.png)

# What Is NewYorkCoin (NYC)? A Plain-English Explainer

The chain, the coin and the wallet, with the facts to check yourself.

## Downloads - v2.1.2

<p align="center"><a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`NewYorkCoin-core-wallet-v2.1.2-win-setup.exe`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`NewYorkCoin-core-wallet-v2.1.2-macos.dmg`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`NewYorkCoin-core-wallet-v2.1.2-linux.zip`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip) |


Download the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">official NewYorkCoin v2.1.2 wallet</a> if you want to hold, send and receive NYC on your own computer.

NewYorkCoin (NYC) is a peer-to-peer digital currency launched in March 2014. It uses scrypt proof of work with 30-second block targets, supports merged mining through AuxPoW, and ships a desktop full-node wallet called NewYorkCoin Core Wallet for Windows, macOS and Linux. The current release is v2.1.2.

<!-- ARTICLE-BODY-BEGIN -->

## What NewYorkCoin is

NewYorkCoin is an open-source blockchain network with its own coin, NYC. Coins move from one address to another in signed transactions, and miners secure the chain by finding blocks with scrypt proof of work. There is no company account in the middle: whoever holds the keys of an address controls the coins at that address.

The project code is published under the MIT License in the official nyc-coin GitHub account. The desktop wallet is a full node: it stores the chain, validates blocks and lets you send, receive and back up your own keys.

## How the NewYorkCoin chain works

The network targets a block every 30 seconds and retunes difficulty at every block with Kimoto Gravity Well. Miners can merge-mine NYC alongside another scrypt coin through AuxPoW, with chain ID 1985 and the `getauxblock` RPC. The network listens on peer-to-peer port 17020, and the local RPC port is 17021.

Addresses use the legacy P2PKH prefix `R`, and the wallet also supports bech32 addresses with the `nyc` prefix. Payment requests use the `newyorkcoin:` URI scheme. The main repository README documents soft-fork activation heights for CSV, SegWit, Taproot and MWEB on the same chain.

Our comparison of <a href="https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-vs-litecoin.md">NewYorkCoin and Litecoin technical differences</a> sets those choices against the chain the wallet code is forked from. The client is forked from Litecoin Core v0.21.4; the NewYorkCoin chain has run its own genesis block since 2014.

## The launch and the NewYorkCoin 2.0 wallet line

The NewYorkCoin chain started in March 2014 with its own genesis block. For years the project shipped a 1.x desktop wallet. The v2 line is the modernized client, forked from Litecoin Core v0.21.4 with the NewYorkCoin chain parameters, protocol version 70012 and the current release files. People asking about "NewYorkCoin 2.0" are asking about that v2 wallet and the features it brings.

The v2.1.2 release ships the desktop wallet and the node tools `nycd`, `nyc-cli`, `nyc-tx` and `nyc-wallet`. The GitHub account also lists a node repository and a Ledger hardware wallet app repository.

How many coins exist and how new ones are issued is a chain rule, not a wallet setting. Our explainer on <a href="https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-max-supply.md">NewYorkCoin max supply and total supply</a> covers the supply figures and how to read the current count on a block explorer.

## Name confusion with the NYC token

The ticker NYC and the phrase "NYC coin" are used by other projects, including a separate token with the same letters. Those projects are not NewYorkCoin. The NewYorkCoin chain is the one that started in March 2014 and the wallet is the one in the nyc-coin GitHub account.

Do not send coins to an address from a project that uses the same name without checking which chain it runs on. Our guide to <a href="https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-official-website.md">which NewYorkCoin website and repository are official</a> shows the sources to trust and how to confirm a release.

## Where to get the wallet and confirm facts

Open the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">NewYorkCoin v2.1.2 release</a> page and pick the file for your system, then compare its SHA-256 value before you run it. Keep `wallet.dat` backed up offline, because the wallet file holds the keys to your coins.

Download the desktop wallet only from the official release page or the official repository. The source code, the release notes and the commit history are public, so any claim about the project can be checked against them.

The chain is public, so anyone can check it. A block explorer shows the current block height and recent blocks, and the repository shows the source code, the release notes and the commit history.

## FAQ

### Is NewYorkCoin a fork of Litecoin?

The v2 wallet code is forked from Litecoin Core v0.21.4. The NewYorkCoin chain is its own network with a genesis block from March 2014 and its own coin, NYC.

### What does NYC stand for?

NYC is the ticker of NewYorkCoin. Do not confuse it with a separate token that uses the same three letters.

### Is NewYorkCoin a real coin?

NewYorkCoin has a public chain with blocks since 2014, an official GitHub account and a current desktop wallet release. Confirm the release file and check the chain on a block explorer yourself.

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
[NewYorkCoin vs Litecoin technical differences](https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-vs-litecoin.md)
[NewYorkCoin max supply and total supply](https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-max-supply.md)
[Which NewYorkCoin website is official](https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-official-website.md)
[Download the latest NewYorkCoin release](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest)
