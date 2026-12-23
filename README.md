![NewYorkCoin Node](assets/newyorkcoin-desktop-wallet-download-app-banner.png)

# NewYorkCoin Node: Full-Node Connection Notes for the NYC Network

Connection notes and network configuration for running a NewYorkCoin (NYC) full node. The downloads below are the companion NewYorkCoin desktop app.

<p align="center"><a href="https://github.com/nyc-coin/newyorkcoin-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v2.1.2

<p align="center"><a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`NewYorkCoin-core-wallet-v2.1.2-win-setup.exe`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`NewYorkCoin-core-wallet-v2.1.2-macos.dmg`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`NewYorkCoin-core-wallet-v2.1.2-linux.zip`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip) |


## What this repository does

This repository is the project's node resource: the place that collects connection details for the NewYorkCoin peer-to-peer network and links to the node software. The node itself ships with the companion desktop release in the main repository: the daemon `nycd`, the command-line client `nyc-cli`, the transaction utility `nyc-tx` and the wallet utility `nyc-wallet`.

A NewYorkCoin full node stores and validates the whole chain, relays blocks and transactions, and answers RPC calls from local tools. It listens on peer-to-peer port 17020 on mainnet and 27020 on testnet, and its RPC port is 17021 on mainnet and 27021 on testnet. The network protocol version is 70012, the legacy address prefix is `R`, the bech32 prefix is `nyc`, and payment requests use the `newyorkcoin:` URI scheme.

The chain launched in March 2014 and uses scrypt proof of work with 30-second blocks, Kimoto Gravity Well retargeting and AuxPoW merged mining with chain ID 1985. The node is the base for solo mining and for merged-mining pools that call the `getauxblock` RPC.

## Who uses it

Node operators use these notes to connect a fresh node to the network and keep it in step with the chain. Two groups rely on that most: miners and pool operators, who need a synced node for RPC work and `getauxblock`, and wallet users who want their own copy of the chain instead of trusting a third-party server.

Guide readers use the node for the checks that need a full copy of the chain: reading the block height, inspecting peers with `getpeerinfo`, and comparing the local chain with a public block explorer. The node repository links to the walkthroughs that cover each task, so a new operator can move from the ports and configuration to a running node without guessing.

## Setup

1. Download the companion desktop release for your system from the release page of the main repository and compare the SHA-256 value of the file with the published value.
2. Install the release. It contains `nycd`, `nyc-cli`, `nyc-qt`, `nyc-tx` and `nyc-wallet`.
3. Create `newyorkcoin.conf` in the data folder: `~/.newyorkcoin/` on Linux, and the NewYorkCoin application folder on Windows and macOS. With the daemon, pass `-datadir=<path>` to use a custom folder.
4. Add the peer lines published in the main repository README, dated April 2026: `24.52.248.184`, `37.59.20.42`, `66.70.182.1` and `85.19.25.38`.
5. Set `rpcuser` and `rpcpassword` in the same file, and keep the RPC port on localhost or behind a firewall.
6. Start `nycd`, then run `nyc-cli getconnectioncount`, `nyc-cli getblockcount` and `nyc-cli getpeerinfo` to confirm connections and progress.

The full walkthrough, with the config sample and the checks for each step, is in the <a href="https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-full-node.md">NewYorkCoin full node setup guide</a>. For peer troubleshooting, read the guide to <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-addnode-peers.md">add working peers in newyorkcoin.conf</a>.

## What the node exposes

- **Peer-to-peer port 17020** on mainnet and 27020 on testnet, protocol version 70012.
- **RPC port 17021** on mainnet and 27021 on testnet, with `rpcuser` and `rpcpassword` in `newyorkcoin.conf`.
- **`getauxblock` RPC** for AuxPoW merged mining with chain ID 1985, documented in the main repository README.
- **`getblockcount`, `getconnectioncount` and `getpeerinfo`** through `nyc-cli`, for height, peer count and peer details.
- **Service aliases** `newyorkcoind` and `newyorkcoin-cli`, used by service files on Linux.

Mining operators can follow the <a href="https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-mining-guide.md">NewYorkCoin mining guide</a> for the miner side, and the guide to <a href="https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-auxpow.md">NewYorkCoin merged mining and AuxPoW</a> for the `getauxblock` flow. To compare the local height with the network, use the <a href="https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-block-explorer.md">NewYorkCoin block explorer guide</a>.

## Keeping a node healthy

Check the block height and the peer count every week. When the height stops moving, read the connection count, the clock and the log in the data folder. When the node lags the explorer, restart it with the current release from the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">NewYorkCoin release page</a>.

Keep the data folder on a drive with free space for a chain above 13.2 million blocks. If the node loads a wallet with coins, back up `wallet.dat` while the node is stopped, as described in the <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-backup-location.md">wallet backup guide</a>.

## Common node checks

### How do I know the node is synced?

Compare `nyc-cli getblockcount` with the latest block height on a public block explorer and confirm that `getconnectioncount` is above zero. The node writes its progress to the log in the data folder, and a fresh sync starts from the March 2014 genesis block.

### Why does the node show no peers?

Check the `addnode` lines in `newyorkcoin.conf`, the system clock and the firewall on port 17020. The peer addresses in the main repository README are dated April 2026; addresses from forum posts do not belong in the file.

### Can the node run without the desktop window?

Yes. `nycd` is the daemon and `nyc-cli` is its command-line client. Start the daemon, then query connections, peers and block height from the terminal. The estimate of the chain size is above 13.2 million blocks, so give the data folder room on disk.

## Documentation and license

The main repository `newyorkcoin-wallet` holds the source code, the README with the chain parameters and the release files, and the code is published under the MIT License. The wallet guide hub explains setup, sync, backups and sending; the safety guide hub covers verification, fees and supply; and the mining guide hub covers scrypt mining, pools and merged mining.
