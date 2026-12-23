![NewYorkCoin antivirus flag guide](assets/newyorkcoin-safety-guide-article-banner.png)

# Why Antivirus Flags the NewYorkCoin Wallet and What to Check

A flag is a reason to check the file, not a verdict on it.

## Downloads - v2.1.2

<p align="center"><a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`NewYorkCoin-core-wallet-v2.1.2-win-setup.exe`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`NewYorkCoin-core-wallet-v2.1.2-macos.dmg`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`NewYorkCoin-core-wallet-v2.1.2-linux.zip`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip) |


Install from the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">official NewYorkCoin v2.1.2 release</a> and check the SHA-256 value; that check tells you more than a scan result.

Antivirus tools flag wallet installers because of heuristics: an installer that opens network connections, handles keys and contains proof-of-work code looks like several kinds of software at once. A flag means the tool wants a closer look. It does not prove the file is harmful, and a clean scan does not prove the file is safe. Verify the source and the hash first.

<!-- ARTICLE-BODY-BEGIN -->

## Why a wallet installer gets flagged

A desktop wallet is a long-running network program that stores private keys and validates blocks. It includes mining-related code for merged mining and opens a listening port. Heuristic scanners treat that pattern as suspicious, especially for new or rarely downloaded files.

Older NewYorkCoin downloads drew repeated flags, including the Win32/Bitrep.A detection in Windows Defender and PUA or coin-miner labels from other vendors. Antivirus tools also deleted the installer before the user could run it. None of that tells you which file you have; only the published hash does.

## My antivirus deleted the file: what now

Open your antivirus protection history and read the detection name and the file path. Do not add a folder-wide exclusion and do not switch real-time protection off.

Download the file again from the release page, then check its SHA-256 value before you do anything else. Our guide to <a href="https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-verify-download.md">verify a NewYorkCoin download</a> shows the command for each system. When the hash matches the release page, you are looking at a false positive on the official file.

If the antivirus deletes the file again on download, restore it from the protection history only after the hash matches. Keep the detection name and date in a note so you can report it.

## Check the file instead of trusting the scan

Match the file name to the release table first. The official files are `NewYorkCoin-core-wallet-v2.1.2-win-setup.exe`, `NewYorkCoin-core-wallet-v2.1.2-macos.dmg` and `NewYorkCoin-core-wallet-v2.1.2-linux.zip`. A file with a different name or version is not the release.

Our download page lists the three files and the supported systems: <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-download.md">NewYorkCoin wallet download for each system</a>. Open the release page from there and check the hash of the file you saved.

Install the wallet from the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">NewYorkCoin v2.1.2 release</a> after the hash matches. Keep real-time antivirus running during the install and during normal use.

## The 2018 malware history behind the flags

The caution around NYC wallet files has a real basis. In 2018, malware was found in NewYorkCoin wallet files distributed outside the official repository, and antivirus vendors flagged many NYC downloads. The official project now publishes SHA-256 values for every release file, and the current v2.1.2 files are the ones to check.

Our explainer on <a href="https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-2018-security-incident.md">the 2018 NewYorkCoin malware incident and 51% attack</a> covers what happened. For your download, the practical rule is the same: official release page first, hash check second, install third.

## Report a false positive correctly

Send the antivirus vendor the detection name, the file name, the SHA-256 value, the source page and the date. Do not send your `wallet.dat`, your password or a recovery phrase; a virus report never needs them.

You can also tell the project on the official repository with the same details. A report with the hash and detection name lets a maintainer reproduce the flag without asking you for any key.

## FAQ

### Why did my antivirus flag the wallet file?

Wallet installers behave like software that scanners watch closely: network access, key storage and mining code. The flag asks for a check, so verify the file hash and source.

### My antivirus deleted the file. What now?

Read the detection name in protection history, download the file again from the release page, verify its SHA-256 value and restore it only after the hash matches.

### Should I turn off antivirus to install NewYorkCoin?

No. Keep the antivirus on. Verify the download from the official release page and use the protection history, not a disabled scanner.

### Is the NewYorkCoin wallet a virus?

The official wallet is a desktop full-node wallet published under the MIT License. A flagged file from another source is a different question, so check where the file came from and its hash.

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
[NewYorkCoin wallet download page](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-download.md)
[The 2018 NewYorkCoin malware and 51% attack](https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-2018-security-incident.md)
[Download the latest NewYorkCoin release](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest)
