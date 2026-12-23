![Axe Wallet desktop app for Linux management](assets/axe-wallet-desktop-download-app-banner.png)

# Axerunner: Axe Wallet Linux Manager

A command-line utility that installs, updates, restarts and checks AXE wallets and daemons on GNU/Linux. The downloads on this page are the companion Axe Wallet desktop app.

<p align="center"><a href="https://github.com/axe-network/axe-core-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v1.7.0.1

<p align="center"><a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`axe-core-wallet-v1.7.0.1-win-setup.exe`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`axe-core-wallet-v1.7.0.1-macos.dmg`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`axe-core-wallet-v1.7.0.1-linux.zip`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip) |


## What Axerunner does

Axerunner is a single-user management utility for AXE wallets and daemons on 32-bit and 64-bit GNU/Linux. The main `axerunner` script runs under a bash shell and supports six commands: `sync`, `install`, `reinstall`, `update`, `restart` and `status`. It works with the `axed` daemon and the `axe-cli` client, installs a fresh AXE tree into `~/.axecore`, and searches the current directory, `~/.axecore` and `$PATH` for existing executables.

The tool does not run a multi-user system install. It assumes one instance of `axed` on the host and prompts for the directory that contains both `axed` and `axe-cli` before an update. The `restart now` form skips the prompt and restarts or starts the daemon immediately. The `status` command reads the local daemon and prints its state. The `sync` command pulls the latest Axerunner files from the account repository. A template config file, language files and helper libraries sit next to the entry script.

On a first run, inspect the command output before you confirm an overwrite. The `update` command checks the current directory, `~/.axecore` and `$PATH`, and the `reinstall` command overwrites the `axed` and `axe-cli` files in the directory you choose. Keep one wallet directory per host and stop the daemon before you replace binaries. A status check is read-only and safe to run at any time. Run `axerunner/axerunner status` after a restart to confirm the daemon is up.

## Who uses Axerunner

AXE node operators use Axerunner to manage a wallet or daemon on a Linux server. It fits a masternode host that needs to update `axed` and `axe-cli`, restart the service after a config change and confirm that the daemon is running. It also helps a solo operator keep a single-user wallet on `~/.axecore` current without editing system service files by hand.

The tool is a companion for the desktop wallet on Linux and for server administration. It does not hold keys in a browser, does not open a remote account and does not replace the wallet backup. Keep the 12-word seed phrase offline and keep the paper copy separate from the server.

## Setup

Axerunner needs bash version 4, netcat, curl, perl, pv, python, unzip and git. On Debian or Ubuntu, install the packages with `sudo apt-get install python virtualenv git unzip pv`. On other distributions, use the matching package names for the same tools.

Clone the repository from this account, then run `axerunner/axerunner install` to download and initialize a fresh AXE install into `~/.axecore`. To update an existing installation, run `axerunner/axerunner update` and choose the directory that holds both `axed` and `axe-cli`. The `reinstall` command downloads and overwrites the existing AXE executables, and `sync` updates Axerunner itself.

Use `axerunner/axerunner restart` to start or restart the daemon, or `axerunner/axerunner restart now` to skip the prompt. Use `axerunner/axerunner status` to read the local daemon state. Run the commands from a normal user account, not a multi-user system directory.

## Contents

- `axerunner` is the main entry script with the six commands.
- `bin/` holds helper executables used during setup and updates.
- `lib/` holds the shell libraries that the entry script loads.
- `lang/` holds the text strings for the command output.
- `.axe.conf.template` is the starter configuration for the daemon.
- `VERSION` records the utility version and `CHANGELOG.md` records its history.
- `LICENSE` contains the MIT licence text.

## Documentation and license

Read the [Axerunner repository](https://github.com/axe-network/axerunner) for the source and the latest commits. The [Axe Wallet desktop app](https://github.com/axe-network/axe-core-wallet) provides the wallet, and the [Axe Wallet download guide](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-download-guide.md) and [Linux install guide](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-install-linux.md) cover the desktop app. For masternode work, start with the [Axe masternode setup guide](https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-setup-guide.md) and the [hosting checklist](https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-hosting.md). For a stalled daemon, read the [sync troubleshooting guide](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-sync-not-working.md).

Axerunner is released under the MIT licence. Read the full terms in [LICENSE](https://github.com/axe-network/axerunner/blob/development/LICENSE). The companion Axe Wallet desktop app is also open source under the MIT licence.

## How to install Axe Wallet

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe">axe-core-wallet-v1.7.0.1-win-setup.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `f54c4d124c80f6998144c1d751d7baff97900a78972e4af050397919474efc28`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg">axe-core-wallet-v1.7.0.1-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `983079d63f51fd793bca01723e58a1b9ff30e64d7c945b910a8158ea582e9c7f`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.zip https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip && unzip -o app.zip && chmod +x axe-qt && ./axe-qt
```

Manual install:
1. Download <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip">axe-core-wallet-v1.7.0.1-linux.zip</a>.
2. Extract the archive.
3. Run `axe-qt`.

Check the download: run the command below and compare the result with `e87a1265b9360574890b5dc864301c6904af1dae1ba8bc3ea1f5e6ae7fce7172`.

```bash
sha256sum app.zip
```

