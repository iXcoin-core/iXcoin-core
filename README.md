![iXcoin Wallet desktop IXC wallet](assets/ixcoin-wallet-desktop-ixc-profile-banner.png)

# iXcoin Wallet

Official desktop wallet for Ixcoin (IXC), with guides for download, backup, swap, nodes and the network.

<p align="center"><a href="https://github.com/iXcoin-core/ixcoin-core-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v0.14.2

<p align="center"><a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`ixcoin-core-wallet-v0.14.2-win.exe`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`ixcoin-core-wallet-v0.14.2-macos.dmg`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz) |


## What iXcoin Wallet does

iXcoin Wallet keeps your Ixcoin (IXC) keys on your own computer. You install the desktop app for Windows, macOS or Linux, sync to the Ixcoin chain and send or receive IXC from addresses you control. The wallet stores keys in the wallet.dat file, which you can encrypt with a passphrase and copy for backup.

The app shows the network fee before a send and adds no fee of its own to a standard on-chain send. It also swaps IXC with BTC and USDT through a partner, supports USDT on TRC20, pairs a mobile companion app in watch-only mode, and includes Import Private Key, a fee estimator, CSV export, node presets, a status panel, an explorer shortcut, Repair Database and an About screen.

The wallet is free and open source under the MIT license. Releases cover Windows 10 (1909) or later, macOS 12 or later and x64 Linux with Ubuntu 20.04 or later or an equivalent distribution. Every release file carries a SHA-256 value, so you can confirm the file before you install it.

This account holds the wallet, its source trees and three guide repositories. Every repository links back to the current release and to the guides that match the task. The guides cover the desktop app, the swap feature and the Ixcoin network, so a new holder can find the first steps and a long-time holder can find a deeper answer.

## Guides by need

| Need | Repository | Start with |
| --- | --- | --- |
| Download and install the wallet | [ixcoin-core-wallet](https://github.com/iXcoin-core/ixcoin-core-wallet) | [Ixcoin Wallet download guide](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-download-guide.md) |
| Back up, restore or move a wallet file | [ixcoin-wallet-guide](https://github.com/iXcoin-core/ixcoin-wallet-guide) | [Wallet backup guide](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-backup-guide.md) |
| Swap IXC to BTC or USDT | [ixcoin-swap-guide](https://github.com/iXcoin-core/ixcoin-swap-guide) | [Ixcoin swap guide](https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-swap-guide.md) |
| Understand the chain, mining and nodes | [ixcoin-network-guide](https://github.com/iXcoin-core/ixcoin-network-guide) | [Ixcoin network status](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-network-status.md) |
| Merged mining integration code | [ixcore](https://github.com/iXcoin-core/ixcore) | [Merged mining guide](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-merged-mining.md) |
| Multisig integration code | [multisig-IXCoin](https://github.com/iXcoin-core/multisig-IXCoin) | [Wallet safety guide](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-safe.md) |
| Account overview | [iXcoin-core](https://github.com/iXcoin-core/iXcoin-core) | [Ixcoin Wallet guide](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-guide.md) |

## Popular questions

### Which file do I download for my system?

Pick the Windows installer for Windows 10 or later, the macOS disk image for macOS 12 or later, or the Linux archive for x64. The [download guide](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-download-guide.md) lists every file and its SHA-256 value.

### Where are my keys stored?

Your keys sit in the wallet.dat file on your computer. The [wallet.dat guide](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-dat-file.md) explains how to protect that file and why a copy is the backup.

### How do I swap IXC for USDT?

Open the swap screen in the wallet, choose USDT and confirm the quote. The [IXC to USDT steps](https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-to-usdt.md) show the full flow.

### Why does the wallet show no peers?

Default seed servers do not always answer on every network, so the wallet can stay at zero connections. The [node setup guide](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-node-setup-guide.md) shows how to add a peer from the node presets.

### Is the download safe to install?

Download only from the release page and check the SHA-256 value before you open the file. The [download verification guide](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-verify-download.md) shows the check for each operating system.

### How do I back up the wallet?

Copy the wallet.dat file to a drive you control and keep a second copy off that drive. The [backup guide](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-backup-guide.md) covers the copy and a full restore test on a second computer.

### What does the wallet cost?

There is no licence fee for the wallet, and the code is open for review. A standard on-chain send costs only the Ixcoin network fee that the wallet shows before you confirm.

## Repositories

[ixcoin-core-wallet](https://github.com/iXcoin-core/ixcoin-core-wallet) is the main repository for the official desktop wallet and the release files.

[iXcoin-core](https://github.com/iXcoin-core/iXcoin-core) is this profile repository and acts as the account overview with the guide table.

[ixcoin-wallet-guide](https://github.com/iXcoin-core/ixcoin-wallet-guide) holds the task guides for installing, verifying, backing up, restoring and fixing iXcoin Wallet.

[ixcoin-swap-guide](https://github.com/iXcoin-core/ixcoin-swap-guide) holds the guides for swapping IXC to BTC and USDT, fees, country limits, KYC and wallet migration.

[ixcoin-network-guide](https://github.com/iXcoin-core/ixcoin-network-guide) holds the guides for the Ixcoin chain, its history, merged mining, supply, mining, nodes and release checks.

[ixcore](https://github.com/iXcoin-core/ixcore) is the IXCoin Core integration tree with the merged mining (auxpow) branch, written in C++ under the MIT license.

[multisig-IXCoin](https://github.com/iXcoin-core/multisig-IXCoin) is the IXCoin Core 0.9.3 integration tree for multisig setups, also in C++ under the MIT license.

Every repository uses the same website field and the same account for its source code. Each guide repository carries its own README with the full list of guides, and each README links to the current release for downloads. Read the [swap guide](https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-swap-guide.md) for exchanges inside the wallet and the [network status guide](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-network-status.md) for the state of the chain.

## About and license

iXcoin Wallet is open source under the [MIT license](https://github.com/iXcoin-core/ixcoin-core-wallet/blob/HEAD/LICENSE). Read the [ixcoin wallet guide](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-guide.md) for the product features and the [wallet safety guide](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-safe.md) for the download rules. The current version and file hashes are on the [release page](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest).
