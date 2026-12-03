# GeoCoin-Start

### GeoCoin on desktop and mobile

Desktop wallet and node for **Windows, Linux, and Apple silicon macOS**. **GeoCoin for Android** is a mobile wallet with local and light-wallet modes, QR payments, and CPU/GPU mining.

[Get the v0.3.13 release](https://github.com/TheTimkol/geocoin-start/releases/tag/v0.3.13) · [All releases](https://github.com/TheTimkol/geocoin-start/releases) · [macOS installation guide](MACOS-START.md)

> GeoCoin-Start is an unofficial community project and is not maintained by the original GeoCoin developers.

## Platforms

| Platform | Current package | What it offers |
| --- | --- | --- |
| **Android 8+ · ARM64** | [GeoCoin APK](https://github.com/TheTimkol/geocoin-start/releases/download/v0.3.13/GeoCoin-0.7.4-arm64.apk) | Mobile wallet with local or light mode, send/receive QR, transaction history, and CPU/GPU mining on compatible devices. |
| **Windows 10/11 · x64** | [Installer](https://github.com/TheTimkol/geocoin-start/releases/download/v0.3.13/GeoCoin-Start-Setup.exe) | Desktop wallet and node, CPU/GPU mining, transaction tools, Android wallet gateway, and miner RPC access for a trusted network. |
| **Linux · x86_64** | [Debian/Ubuntu package](https://github.com/TheTimkol/geocoin-start/releases/download/v0.3.13/geocoin-client_0.1.3-3_amd64.deb) · [Portable archive](https://github.com/TheTimkol/geocoin-start/releases/download/v0.3.13/GeoCoin-linux-x86_64-0.1.3-3-portable.tar.gz) | Desktop node UI and live log, Android wallet gateway with QR pairing, LAN miner-RPC discovery, CPU RPC miner, and OpenCL GPU miner. The Debian package requires glibc 2.35 or newer. |
| **macOS 14+ · Apple silicon** | [DMG](https://github.com/TheTimkol/geocoin-start/releases/download/v0.3.13/GeoCoin-Start-v0.3.13-macos-arm64-wallet-gateway.dmg) · [Portable archive](https://github.com/TheTimkol/geocoin-start/releases/download/v0.3.13/GeoCoin-Start-v0.3.13-macos-arm64-wallet-gateway-portable.tar.gz) | Desktop wallet and node, live node and subminer logs, Android wallet gateway with QR pairing, and miner RPC access with LAN discovery. Tested on macOS 15.7.2. |

The current GitHub release is **GeoCoin-Start v0.3.13**. Verify downloads with [SHA256SUMS.txt](https://github.com/TheTimkol/geocoin-start/releases/download/v0.3.13/SHA256SUMS.txt). macOS has a separate [checksum file](https://github.com/TheTimkol/geocoin-start/releases/download/v0.3.13/GeoCoin-Start-v0.3.13-macos-arm64-wallet-gateway-SHA256SUMS.txt).

## Android wallet modes

The Android app includes a GeoCoin ARM64 node, a local wallet, a light wallet, and a CPU/GPU miner. The wallet stays on the phone in both wallet modes; the difference is where the blockchain is kept and which node supplies chain data.

| Mode | Where the node and chain run | Best for |
| --- | --- | --- |
| **Local wallet + local node** | The node runs on the phone, downloads the chain from peers, and stores its data in the app's private storage. The wallet uses this node directly. | Users who want their phone to run its own node and have enough storage, network access, and battery for synchronization. |
| **Light wallet + desktop wallet gateway** | A full, synchronized node runs on a Windows, Linux, or macOS computer. The phone keeps an encrypted wallet copy and asks that node for balances and history; it does not download the full chain. | Everyday mobile use when the chain is too large for the phone or the phone should not spend time syncing it. |

**Light mode does not put the wallet in the cloud.** Import an encrypted .dat wallet copy on the phone and unlock it there. The phone derives addresses and signs payments locally; it sends only the signed transaction to the desktop gateway. The gateway never needs the wallet file, wallet password, or private keys. The phone's local node can stay stopped in this mode. The copy on the phone is separate from the wallet file on the computer, so export a fresh copy when the wallet changes.

The connected node supplies the phone's view of balances, transaction history, fees, and confirmations. It can observe which public addresses the phone checks and which signed transactions it broadcasts. Light mode relies on that node's view of the chain; it does not independently verify consensus with SPV proofs. For best privacy and trust, connect to a node you control.

### Pair the phone with your desktop node

1. Start and fully synchronize GeoCoin-Start on the computer. Its node must have complete address history available for the wallet.
2. In the computer's **Node** page, open **Light wallet on your phone**, select the computer's private network address, and enable the wallet gateway.
3. Show the pairing QR. It contains the gateway address and temporary connection credentials; it can also include a public receiving address.
4. On Android, open **Nodes → Remote nodes → Wallet gateway**, scan the QR, confirm the computer address and network, then open or import the encrypted wallet copy.
5. Refresh the light wallet to load the balance and newest transactions. Keep the computer node running when you need current balance, history, or send access.

For access away from home, connect the phone and computer through a trusted VPN. The built-in gateway uses HTTP, so do not expose its RPC port directly to the public Internet or use it on an untrusted Wi-Fi network. Treat the pairing QR like a password.

## Mining and remote nodes

Mining is a separate connection from the light-wallet gateway:

- **Mine through the phone's local node:** the phone needs its own node running and synchronized. Choose CPU, GPU, or both. GPU mining requires a compatible device with OpenGL ES 3.1 or newer.
- **Mine through a remote miner node:** the desktop node supplies mining work and accepts submitted results, while the phone performs the CPU/GPU hashing. The phone does not need to download the full chain for this mining connection. Set a public reward address and use the dedicated miner username and password.
- **Wallet gateway:** provides the light wallet with chain data and accepts signed payments. It is not a mining service.
- **Miner RPC:** serves mining work only. It does not grant wallet access and must not use a wallet private key or administrator RPC password.

On the desktop, enable miner RPC and optional LAN discovery. On Android, use **Nodes → Remote nodes → RPC miner → Find nodes in Wi-Fi**, confirm the address shown on the computer, enter the miner credentials and reward address, then select **Remote node** on the Mining page. The phone and computer need to be on the same trusted network for automatic discovery; a VPN or manual endpoint can be used when they are on different networks.

## Which setup should I use?

- **The phone has limited storage:** use **Light wallet** with your own always-on desktop node. The computer keeps the growing blockchain; the phone keeps its encrypted wallet and app data.
- **You want to mine on the phone without storing the chain there:** configure **Remote node → RPC miner**. This is independent of the light-wallet connection; set up both only if you also want light-mode balance and payment access.
- **You want the phone itself to run a node:** use **Local wallet + local node** and allow enough free storage for the full chain. Blockchain data grows over time, so storage requirements depend on chain growth and node configuration.
- **The computer is offline:** the light wallet cannot refresh current chain data or publish a payment through that gateway. The local-node mode can work independently after its own chain is synchronized.

Use Wi-Fi for initial synchronization, keep enough free disk space on the machine storing the chain, and keep a backup of the encrypted wallet file. Mining can use substantial battery and generate heat; Android runs it as a foreground service with a notification, and the system may pause work under thermal or power pressure.

## Wallet, node, and app features

- Send GeoCoin with a fee estimate and confirmation screen; import a recipient from a QR image or scan one with the camera. Receive to an existing or new address and display, copy, or export its QR.
- View transaction history newest first, with amount, fee, status, address, transaction ID, and page sizes of 15, 30, or 50 entries. Mainnet transaction IDs can open in the GeoCoin Explorer.
- Create or restore encrypted wallet files, back up a .dat file, change its password, and import/export a 64-character hexadecimal private key for one address. A .dat backup is the way to preserve the whole wallet.
- View node synchronization and peers, inspect a live node log, and review mining rate and block-reward statistics. Desktop clients also expose miner RPC controls and the Android wallet gateway where listed above.
- Android supports Russian and English, light and dark themes, classic tabs or a slide-out menu, app lock, selectable notifications, and background mining through an Android foreground service.

### Desktop-specific tools

- The Windows client includes a first-run guide, light/dark themes, Russian, English, Simplified Chinese, Brazilian Portuguese, and Italian, plus optional app PIN, Windows Hello on supported systems, inactivity lock, Windows notifications, per-user startup, and a manual update check.
- macOS offers Classic and Modern layouts, adjustable glass transparency in Modern layout, node and miner-RPC logs, and a menu-bar option to keep the node running after the window closes. Choose **Quit** to stop the client.
- Linux includes the Qt node interface and OpenCL GPU miner in this release. The Debian package requires glibc 2.35 or newer.

The local node stores its chain on the device running it; wallet files stay on the device where you import them. A desktop is a better place for a large, continuously growing chain than a phone when you want to use Android in light mode.

The test network is isolated from mainnet and has separate chain data and wallet state. Test-network balances are not mainnet funds.

## Network and wallet safety

GeoCoin uses peer-to-peer node connections to synchronize the blockchain. RPC is a separate application interface for wallet-gateway or miner clients; it is not the peer network. Keep RPC access on the computer itself, a trusted LAN, or a VPN. Never forward an RPC port to the public Internet. Use the separate wallet-gateway and miner credentials for their intended roles.

The application is an unofficial community redistribution of [GeoCoin](https://github.com/NoemaCrypt/GeoCoin). The Android app bundles the native GeoCoin node and adds a mobile wallet and miner.

## Build

The Windows x64 desktop build requires the .NET 10 SDK. From the repository root, run:

~~~powershell
powershell -ExecutionPolicy Bypass -File installer\GeoCoinStart\InstallerBuild.ps1
~~~

Without a trusted Authenticode certificate, the Windows installer is unsigned and Windows may show an unknown-publisher warning. The macOS app is ad hoc signed. See [MACOS-START.md](MACOS-START.md) for Mac installation and checksum instructions.

## Attribution

- Original project and developer: [NoemaCrypt / GeoCoin](https://github.com/NoemaCrypt/GeoCoin)
- Official GeoCoin v0.1.3 release: [release page](https://github.com/NoemaCrypt/GeoCoin/releases/tag/v0.1.3)
- GeoCoin symbol: [geocoin.network](https://geocoin.network/)
- Community redistributor and GeoCoin-Start developer: [TheTimkol](https://t.me/TheTimkol)
