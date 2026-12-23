![NewYorkCoin verify download guide](assets/newyorkcoin-safety-guide-article-banner.png)

# How to Verify a NewYorkCoin Wallet Download with SHA-256

The exact checksum commands for Windows, macOS and Linux, and how to read a mismatch.

## Downloads - v2.1.2

<p align="center"><a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`NewYorkCoin-core-wallet-v2.1.2-win-setup.exe`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`NewYorkCoin-core-wallet-v2.1.2-macos.dmg`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`NewYorkCoin-core-wallet-v2.1.2-linux.zip`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip) |


Download the files from the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">NewYorkCoin v2.1.2 release</a> page and compare each file with the SHA-256 value printed there.

A checksum is a fingerprint of a file: if one byte changes, the SHA-256 value changes with it. Compare the value of the file you downloaded with the value on the official release page. When the two match, your copy is the published file. When they differ, delete the file and download it again from the release page.

<!-- ARTICLE-BODY-BEGIN -->

## Get the file and the published hash

Open the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">NewYorkCoin v2.1.2 release</a> page. Pick the file for your system and note its SHA-256 value from the same page.

| File | SHA-256 value |
| --- | --- |
| NewYorkCoin-core-wallet-v2.1.2-win-setup.exe | e0acd97ae2baeb5f9eca95f6b85b17709fc169c339503dd9e1ff52103ef4e6aa |
| NewYorkCoin-core-wallet-v2.1.2-macos.dmg | 656f8525b925f762f585f25af4011f231e4fd3c3a10601850d0d7adb9ce973b9 |
| NewYorkCoin-core-wallet-v2.1.2-linux.zip | 5dd3691e4c29e8d5fb4d51aeeb7dacd4cb9831f75a405bc336f67d70a19280e1 |

Copy the value for your file into a plain text note. Compare it with the hash of the exact file you are about to run, not with a second copy you downloaded earlier.

## Verify the download on Windows

Open PowerShell in the folder that holds the downloaded file. Run the command below and read the value on the Hash line:

```text
Get-FileHash .\NewYorkCoin-core-wallet-v2.1.2-win-setup.exe -Algorithm SHA256
```

The default algorithm in newer PowerShell versions is SHA256, but naming it in the command keeps the result explicit. Compare every character with the value on the release page. The comparison ignores letter case, so upper and lower case letters count as the same value.

## Verify the download on macOS and Linux

On macOS, open Terminal and run `shasum -a 256` on the downloaded disk image. On Linux, run `sha256sum` on the downloaded archive, as shown here:

```text
shasum -a 256 NewYorkCoin-core-wallet-v2.1.2-macos.dmg
sha256sum NewYorkCoin-core-wallet-v2.1.2-linux.zip
```

Both commands print the hash first and the file name after it. Compare the hash with the value on the release page.

## What a matching hash proves

A matching hash proves that your file is the file the project published. It does not prove that the software has no bugs, and it does not judge the project. That is why the source check comes first: a hash from a post or a file-sharing page proves only that the file matches what that page says.

The guide to <a href="https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-official-website.md">which NewYorkCoin website is official</a> shows the only account and repository this guide treats as the source. It also explains why a site with the same name is not enough.

Our download page lists the three official file names and the supported systems: <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-download.md">get the NewYorkCoin wallet download</a> for Windows, macOS or Linux. Check that the file name on your disk matches the table exactly before you hash it.

## When the hash does not match

Delete the file and download it again from the release page. If the second file also differs, do not run it. Record the file name, the source and the values you saw, and report the mismatch on the official repository.

A file with a mismatched hash may also trigger an antivirus alert. Do not add an exception for it. Read <a href="https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-antivirus.md">why antivirus flags the NewYorkCoin wallet</a> to check a flagged file in the right order.

## FAQ

### How do I verify the NewYorkCoin download checksum on Windows?

Run `Get-FileHash .\NewYorkCoin-core-wallet-v2.1.2-win-setup.exe -Algorithm SHA256` in PowerShell and compare the Hash value with the one on the release page.

### How do I check the SHA-256 on macOS and Linux?

Run `shasum -a 256` on macOS or `sha256sum` on Linux against the downloaded file, then compare the printed hash with the release page.

### The checksum differs. What now?

Delete the file and download it again from the official release page. If the new file also differs, do not run it and report the mismatch with the file name and the values you saw.

### Do I hash the installer or the installed program?

Hash the file you downloaded, before you run it. The installed program is a different file with a different hash.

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
[NewYorkCoin wallet download page](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-download.md)
[Why antivirus flags the NewYorkCoin wallet](https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-antivirus.md)
[Which NewYorkCoin website is official](https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-official-website.md)
[Download the latest NewYorkCoin release](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest)
