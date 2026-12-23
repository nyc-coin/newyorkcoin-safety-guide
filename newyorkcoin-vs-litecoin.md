![NewYorkCoin vs Litecoin comparison guide](assets/newyorkcoin-safety-guide-article-banner.png)

# NewYorkCoin vs Litecoin: Technical Differences Explained

Same scrypt family, different chain: block times, supply, features and support.

## Downloads - v2.1.2

<p align="center"><a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`NewYorkCoin-core-wallet-v2.1.2-win-setup.exe`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`NewYorkCoin-core-wallet-v2.1.2-macos.dmg`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`NewYorkCoin-core-wallet-v2.1.2-linux.zip`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip) |


Both wallets come from the same codebase, but the current NewYorkCoin build is its own release: <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">download NewYorkCoin v2.1.2</a> and compare the chain rules here.

NewYorkCoin and Litecoin share the scrypt proof-of-work algorithm and a common code lineage: NewYorkCoin's v2 wallet is forked from Litecoin Core v0.21.4. The chains differ in origin, block time, supply, merged mining and address format. The table below compares the technical points; this article makes no price comparison.

<!-- ARTICLE-BODY-BEGIN -->

## How the two chains are related

Litecoin is the older chain, and NewYorkCoin started in March 2014 from Litecoin's code. NewYorkCoin Core Wallet v2.1.2 continues that lineage on the wallet side, with its own genesis block and network parameters.

The shared codebase explains the family resemblance: scrypt hashing, a similar address model and similar config files. The chain rules are where they part.

## Technical comparison

| Point | NewYorkCoin (NYC) | Litecoin (LTC) |
| --- | --- | --- |
| Launch | March 2014 | 2011 |
| Proof of work | scrypt | scrypt |
| Block target | 30 seconds | 2.5 minutes |
| Difficulty adjustment | Kimoto Gravity Well, every block | Litecoin's own schedule |
| Merged mining | AuxPoW, chain ID 1985 | Not used |
| Supply | Listings report about 143.76 billion in circulation, 145 billion maximum | Published maximum of 84 million |
| Legacy address prefix | R | L |
| Bech32 prefix | nyc | ltc |
| Payment URI | newyorkcoin: | litecoin: |
| Peer-to-peer port | 17020 | Litecoin's default port |
| Current desktop wallet | NewYorkCoin Core Wallet v2.1.2, forked from Litecoin Core v0.21.4 | Litecoin Core |

## Block time and difficulty adjustment

NewYorkCoin targets a 30-second block and retunes difficulty at every block with Kimoto Gravity Well. That keeps the block pace steady when hashrate moves up or down, which suits merged mining, where miners point hash power at the chain in bursts.

Litecoin targets 2.5-minute blocks and adjusts difficulty on its own schedule. A faster target means a NewYorkCoin payment usually gets its first confirmation sooner. Our primer on <a href="https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-what-is.md">the basics of the NewYorkCoin chain</a> covers the parameters in one place.

## Supply and issuance

NewYorkCoin's supply differs from Litecoin's published 84 million cap. Early NYC repositories listed 100 billion coins, and market listings now report about 143.76 billion in circulation out of a 145 billion maximum.

New coins enter circulation through mining rewards. The chain rules in the README cover proof of work, block targets and retargeting. If you want to see issuance in action, the <a href="https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-mining-guide.md">NewYorkCoin mining guide</a> shows how blocks are found and rewarded.

## Merged mining and the node

NewYorkCoin supports AuxPoW merged mining with chain ID 1985 and the `getauxblock` RPC. A scrypt miner can mine another scrypt coin and submit the work for NewYorkCoin at the same time. A pool can request work through `getauxblock` on a NewYorkCoin node.

Litecoin does not use merged mining. If you run mining hardware, check the hardware guide in this hub before you buy; the algorithm is the same scrypt family, but pool and payout rules differ by coin.

## Addresses, wallets and support

NewYorkCoin legacy addresses start with `R` and bech32 addresses use the `nyc` prefix. Litecoin uses `L` and `ltc`. The two address formats do not cross: a Litecoin address is not valid on the NewYorkCoin network, and the other way round.

Wallet and exchange support differs too. Litecoin is listed more widely. For NewYorkCoin, run the desktop full-node wallet and check any venue before you send coins. Fee rules use the same relay model: the guide to <a href="https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-fee.md">NewYorkCoin fees</a> shows how to read the fee on a real transaction.

## Security history

NewYorkCoin has a documented 2018 history: malware in third-party wallet copies and a 51% attack in October 2018. Litecoin has a longer trading history and a much larger hashrate. Both networks use proof of work, so the confirmation policy matters on each: wait for confirmations on larger payments.

## Where the comparison stops

This comparison covers technical facts only. It says nothing about price, market outlook or which coin to hold. To run NewYorkCoin, get the verified build from the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">NewYorkCoin v2.1.2 release</a> and follow the setup guide.

## FAQ

### How is NewYorkCoin different from Litecoin?

NewYorkCoin targets 30-second blocks with per-block KGW retargeting, supports AuxPoW merged mining, uses `R` addresses and a different supply. Litecoin targets 2.5-minute blocks with an 84 million cap.

### What do NewYorkCoin, Litecoin and Dogecoin share?

All three use scrypt proof of work. Their block times, supply rules and merged-mining setups differ. Check each coin's chain parameters before you mine or accept it.

### Is NewYorkCoin a copy of Litecoin?

The v2 wallet is forked from Litecoin Core v0.21.4, so it shares the code lineage. The NewYorkCoin chain has its own genesis block from March 2014 and its own network rules.

### Can I send LTC to a NewYorkCoin address?

No. Litecoin and NewYorkCoin are separate chains with different address prefixes. A send across chains loses the coins.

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
[NewYorkCoin fees and the zero-fee claim](https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-fee.md)
[Download the latest NewYorkCoin release](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest)
