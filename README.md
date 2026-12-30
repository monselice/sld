# Soldo

> **This project has moved to [github.com/laspezia](https://github.com/laspezia).** All further development will take place there.

Soldo (SLD) is a coin of the CryptoNote family: ring signatures, one-time addresses, a block every 2 minutes. The proof of
work is Argon2d with 4 MB of memory, any computer can mine.

This is how it is from block 14 500 000 on, about the 29th of January 2027. Until then a block comes every 20 seconds and the proof of
work is a variant of CryptoNight. **Programs older than build 782 stop at that block, update before it.** What else changes there is in
`ReleaseNotes.txt`.

| Program | What it is |
|---|---|
| `sldd` | the node: keeps the chain, talks to other nodes, mines |
| `slddsvc` | the same node as a Windows service |
| `sldw` | the wallet in the console |
| `sldp` | the payment service with JSON-RPC, for shops and exchanges |
| `sldm` | a separate miner |

There is also `sldg` in the sources, it makes the first block of a new coin. `sldwhd`, the second wallet, is in the sources too but
not in the archives any more: what is good in it moves into `sldw`. To move a wallet there: `export_keys` in `sldwhd`, then
`sldw --generate-new-wallet mywallet --restore-keys --spend-key <private spend key> --view-key <private view key>`.

Releases: https://github.com/monselice/sld/releases

## Running a node

Start `sldd`. At the first start it puts `sldd.conf` next to itself: all the settings are there with explanations, commented
out. Remove the `#`, save, start again. The same names work in the command line with two dashes: `sldd --data-dir D:\sld`.

The chain is in the data directory, `%APPDATA%\sld` on Windows and `~/.sld` on Linux by default:

- `chain.data` - the blocks;
- `index` - the database that finds things in them. It can be deleted, the node will make it again from `chain.data`;
- `p2p.data` - the nodes we know of.

An older chain (`chain.data`, `idx.data`, `cache.data`, `chainidx.data`) is taken as it is: at the first start the index is
made from `chain.data`. The other three files are not needed any more. An older `sldd` cannot work with the files after that,
keep a copy if you may want to go back.

Turning the computer off without stopping the node is not a disaster: a few last blocks will be downloaded again.

Commands in the console of the node:

- `help` - all of them;
- `stat`, `connects`, `peers` - the state of the chain and of the network;
- `rollback 100` - take the last 100 blocks off and get them from the network again. The same as `sldd --rollback 100`;
- `start_mining <address> <threads>`, `stop_mining`;
- `checkpoints` - write `checkpoints.txt` from the chain of this node, see below;
- `exit`.

A node that has been off for a long time has to check a lot of new blocks. It uses half of the processor for that,
`check-threads` in `sldd.conf` changes it.

### As a Windows service

`slddsvc` is the same node without a window. It starts together with Windows, before anybody logs in, and is started again if it falls.
Stop `sldd` first: only one of them can work with a chain. Then in a console opened as administrator:

    slddsvc install --data-dir D:\sld

Without `--data-dir` it takes the folder from `sldd.conf`, or the usual one of the user who installs it. The other settings are in the
same `sldd.conf`, the log is `slddsvc.log` in the data directory.

- `slddsvc status`, `slddsvc stop`, `slddsvc start`;
- `slddsvc uninstall` - take it out, the chain stays;
- `slddsvc run` - work in this window without installing, to try.

The service has an account of its own that may only write to the folder with the chain. There is no console: to use its commands stop
the service and start `sldd`.

### Checkpoints

The program knows the hashes of some blocks: the chain up to the last of them is checked quickly, and nobody can replace it. Newer
ones can be added without a new program. The owner of a node that is known to be right types `checkpoints` in its console and gives
the file `checkpoints.txt` to the others. They put it next to `sldd` and start it again.

A node that has got onto a wrong branch goes back to the last right checkpoint by itself and takes the rest from the network again.
A damaged file, or one that does not agree with the program, stops the node. Take the file only from somebody you trust: a false one
leads the node to a false chain.

### A node alone

A node does not mine while it has no neighbours or has not caught up with them: nobody would take its blocks, and it would build a dead
branch of its own. `start_mining` may be given at any time, the work begins when there is somebody to show the blocks to.

If there has been nobody for 5 minutes and the network by the difficulty of the last blocks has less than 1 KH/s (4 KH/s after the
fork, Argon2 gives about four times more hashes on the same machines), the chain looks like such a branch. The node throws the last 100
blocks away and starts anew. It does so once, until there are neighbours or new blocks, and never touches the blocks under the checkpoints.

`below-minimum = true` in `sldd.conf`, or `--below-minimum`, forbids both. It is for the one who starts a network or keeps its last node.

### If the node finds nobody

Name a node you know in `sldd.conf`, a line for each:

    add-peer = node.example:33711
    add-peer = 192.0.2.1:33711
    add-peer = [2001:db8::1]:33711

Nodes in one home network find each other too once one of them is named. For the others to reach your node, port 33711 has to
be open in the firewall and on the router; the node asks the router itself by UPnP, `no-upnp = true` forbids it.

## Wallet

    sldw --generate-new-wallet mywallet
    sldw --wallet-file mywallet.wallet

The wallet needs a running node; `--daemon-address host:port` names one on another computer. If that node asks for a password,
put it there too: `--daemon-address name:password@host:port`. The same goes for `sldp` and `sldm`. Write down the seed of 24 words:
it restores the wallet when the file is lost.

1 SLD of the programs before build 782 is shown as 100 SLD now. It is the same money, but when you talk about a sum with somebody who has
an old program, say which one you mean.

Wallet files made by versions before 782 are read, and become about 900 times smaller when saved. An older program will not
open them after that.

## Building

CMake 3.21 or newer and a compiler with C++20, nothing else.

Windows, checked with Visual Studio 2026:

    cmake -S . -B build -A x64
    cmake --build build --config Release

Linux:

    sudo apt install build-essential cmake
    cmake -S . -B build
    cmake --build build

Linux programs can be made on Windows as well, with [Zig](https://ziglang.org) instead of a compiler and Ninja:

    cmake -S . -B linux -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_TOOLCHAIN_FILE=cmake/zig-linux.cmake -DZIG=C:/zig/zig.exe
    cmake --build linux

They need glibc 2.28 or newer: Debian 10, Ubuntu 20.04 and everything later.

Options: `-DSOLDO_WALLETS=OFF` builds the node only, `-DSOLDO_ARCH=native` makes programs for this processor only.

## Checks

- `ctest --test-dir build -C Release` - everything that needs neither the network nor the chain, about a minute.
- `tools/offline.ps1` - a node on its own: an empty chain, a few blocks, a restart.
- `tools/wallet.ps1` - a wallet from creation to a second opening on such a node.
- `replay` - a real chain through the present code, see `tests/replay/main.cpp`.
