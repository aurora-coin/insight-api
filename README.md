![Insight API reference repository for the Auroracoin block explorer](assets/aurora-wallet-desktop-app-banner.png)

# Insight API

The REST and WebSocket API behind the original Auroracoin block explorer, preserved as a reference repository. The downloads below are the companion Aurora Wallet desktop app.

<p align="center"><a href="https://github.com/aurora-coin/Auroracoin-Wallet-Desktop/blob/HEAD/COPYING"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/aurora-coin/Auroracoin-Wallet-Desktop/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - 2026.08.1.0

<p align="center"><a href="https://github.com/aurora-coin/Auroracoin-Wallet-Desktop/releases/latest/download/aurora-wallet-v2026.08.1.0.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/aurora-coin/Auroracoin-Wallet-Desktop/releases/latest/download/aurora-wallet-v2026.08.1.0.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/aurora-coin/Auroracoin-Wallet-Desktop/releases/latest/download/aurora-wallet-v2026.08.1.0.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`aurora-wallet-v2026.08.1.0.exe`](https://github.com/aurora-coin/Auroracoin-Wallet-Desktop/releases/latest/download/aurora-wallet-v2026.08.1.0.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`aurora-wallet-v2026.08.1.0.dmg`](https://github.com/aurora-coin/Auroracoin-Wallet-Desktop/releases/latest/download/aurora-wallet-v2026.08.1.0.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`aurora-wallet-v2026.08.1.0.zip`](https://github.com/aurora-coin/Auroracoin-Wallet-Desktop/releases/latest/download/aurora-wallet-v2026.08.1.0.zip) |


## What this repository does

This repository holds the service that turned a running Auroracoin node into a queryable index. It walked blocks as they arrived, stored the addresses, transactions and unspent outputs in a database, and answered HTTP requests from the explorer front end that displayed them. A WebSocket channel pushed new blocks and transactions to open browser sessions, which is what made the explorer feel live instead of reload-based.

The API covers the questions an explorer asks: the latest blocks, a block by height or hash, a transaction by identifier, the balance and history of an address, the unspent outputs an address can spend and the status of the node behind the service. `pools.json` in the repository root maps mining pool addresses to names, which is how the explorer labelled coinbase outputs by pool.

The code is a Node.js service that sits on top of the node layer published in the bitcore-node repository. It reads a configuration file that names the node it should follow, connects to that node over its local interface and keeps its index in a database that survives restarts. When the node falls behind, the indexer catches up from the last stored block rather than rebuilding from genesis.

## Who uses it

Developers building an explorer or a block explorer style dashboard for a scrypt-based chain read this repository to see how the indexing loop, the address history query and the WebSocket push were assembled. It is a complete worked example of the pattern: a node for validation, a service layer for storage and an API for presentation.

Researchers use the pool mapping and the address indexing to reconstruct the mining history of the network. Holders who want to confirm that an old transaction existed use the explorer that ran on this service, and the article on the [on-chain transfer checklist](https://github.com/aurora-coin/aurora-wallet-docs/blob/HEAD/docs/30-on-chain-transfer-checklist.md) explains how to read a confirmation count without depending on any single explorer.

## Setup

The service installs with `npm install` and starts with `node insight.js` from the repository root. It expects a companion bitcore-node instance already running and named in its configuration file, together with a database connection. `package.json` lists the exact dependency versions of the period, and `pools.json` can be edited before the first start to match the pool addresses you want labelled.

For a current wallet there is nothing to install here. The section above downloads the Aurora Wallet installer, and the [install on Linux](https://github.com/aurora-coin/aurora-wallet-docs/blob/HEAD/docs/05-install-linux.md) article shows the unpack and launch steps for the archive build.

## Contents

`lib/` holds the API routes, the indexer and the database models. `test/` holds the test suite that covers the routes and the indexing logic. `pools.json` holds the pool address map, `package.json` holds the dependency list and scripts, and `.travis.yml` records the continuous integration configuration used when the service was published.

The API is consumed by the front end in the insight-ui repository, and the node layer it depends on lives in the bitcore-node repository.

## How the index stays current

The service follows the node rather than the network. On start it reads the height stored in its database, asks the node for the blocks that came after it and indexes them in order until it reaches the tip. A node that is still catching up simply delays the indexer, and nothing is lost while it waits.

The address index is the expensive part. Every transaction output is written against the address that can spend it, which is what makes an address page instant instead of a scan of the chain. Rebuilding that index means walking the chain again, so the database is treated as part of the deployment rather than as a cache that can be dropped.

The WebSocket channel publishes new blocks and transactions to connected browsers. A client that reconnects asks for the current height and continues from there, which keeps an explorer session consistent after a network drop or a laptop waking from sleep.

Operators of the period tuned the database separately from the node, because the two have different write patterns: the node appends blocks, while the index writes many small rows per block. A disk that handled the node comfortably could still struggle with the index.

The pool map in `pools.json` deserves a note. It labels a coinbase output by the address that received it, which is how an explorer shows a pool name instead of a bare address. Editing that file is the whole process for adding a pool.

## Documentation and license

Guides, release notes and checksum instructions live in the [aurora-wallet-docs repository](https://github.com/aurora-coin/aurora-wallet-docs), and the article on [legacy repositories](https://github.com/aurora-coin/aurora-wallet-docs/blob/HEAD/docs/29-legacy-repositories-explained.md) puts this service in the context of the wider Auroracoin stack.

The code is published under the license recorded in the repository files, with the original upstream copyright notices retained. The Auroracoin Foundation publishes it so that the explorer history of the network stays readable.
