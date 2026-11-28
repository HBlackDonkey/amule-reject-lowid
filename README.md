# aMule: "RejectLowIDUploads" patch

🇫🇷 [Version française](README.fr.md)

> **Unofficial patch, not affiliated with the aMule project.**

A small patch for aMule that lets you **refuse upload requests coming from LowID clients**.
Friends (your aMule friends list) are always exempt.

- Option **off by default**, enabled by hand in `amule.conf`
- Minimal patch: 3 files, ~25 added lines (`Preferences.h`, `Preferences.cpp`, `UploadQueue.cpp`)
- No effect on your own downloads, only on requests made to you
- Written for **aMule 3.2.0** (tag `3.2.0` of [amule-org/amule](https://github.com/amule-org/amule))

## Versions

| File | Target | Status |
|---|---|---|
| `reject-lowid-uploads-3.2.0.patch` | tag `3.2.0` | **tested in real use** (see below), recommended |
| `reject-lowid-uploads-master.patch` | `master` at commit `14f6e1237` (2026-11-28) | applies and **compiles** (`amuled`), **not tested in real use** |

`master` moves fast (the upload queue code has already changed since 3.2.0, so the 3.2.0 patch no longer applies
there as is): the `master` patch may stop applying. If so, port the 3 changes by hand.

## What was tested

The tests below concern the **3.2.0** patch.

Built from the sources of tag **3.2.0** on **Linux Mint 22**, patch applied without conflict.
Tested on a real profile (~140,000 shared files, HighID):

| Component | Result |
|---|---|
| `amule` (monolithic GUI) | LowID clients are refused |
| `amuled` (daemon) | LowID clients are refused |
| `amulecmd` | works with the patched daemon |
| `amulegui` (remote GUI) | works; after "Preferences → OK", `RejectLowIDUploads=1` is still in the daemon's `amule.conf` (also after a clean shutdown) |
| `amuleweb` | responds normally, the upload list is displayed |
| `amuleapi` | responds normally (`/api/v1/status`, `/api/v1/clients`) |

Observed in use: ~5 HighID users uploading at ~30 MB/s, CPU ~19 % of one core, ~1 GB of RAM.

**Not tested**: Windows, macOS. Use at your own risk, no support guaranteed.

## Why / why not

LowID only means that the client's TCP port is not reachable from the outside (NAT not configured, ISP-side CGNAT…). It says **nothing** about what the client shares.

This patch reflects a matter of principle: not serving as a download source for clients that did not make their port reachable. Consequences to be aware of:

- A large part of the eD2k network is LowID: you **mechanically reduce** the number of peers that can download from you
- You also block LowID clients who have no choice (CGNAT imposed by the ISP, no solution for the user)
- aMule's credit system remains the "normal" mechanism to favor those who share with you; this patch is only a coarse filter on top of it

## Installation (Linux, build from source)

### 1. Dependencies (Debian/Ubuntu/Mint)

```bash
sudo apt install cmake pkg-config build-essential git \
  libwxgtk3.2-dev libcrypto++-dev libssl-dev zlib1g-dev libbz2-dev \
  libupnp-dev libboost-dev gettext libglib2.0-dev libmaxminddb-dev
```

### 2. Get the sources and apply the patch

```bash
git clone --branch 3.2.0 https://github.com/amule-org/amule.git amule-3.2.0
cd amule-3.2.0
git apply /path/to/reject-lowid-uploads-3.2.0.patch
git status --short    # expected: 3 modified files
```

If `git apply` fails on another aMule version, the context around the modified lines has changed: port the 3 changes of the patch by hand.

### 3. Build

GUI client only (monolithic):

```bash
cmake -B build -DBUILD_MONOLITHIC=YES -DBUILD_DAEMON=NO
cmake --build build -j"$(nproc)" --target amule
```

Or everything (daemon, remote GUI, command line, web):

```bash
cmake -B build -DBUILD_MONOLITHIC=YES -DBUILD_DAEMON=YES -DBUILD_REMOTEGUI=YES \
  -DBUILD_AMULECMD=YES -DBUILD_WEBSERVER=YES -DBUILD_AMULEAPI=YES
cmake --build build -j"$(nproc)"
```

Allow 15 to 30 minutes for `amule` alone, longer for the full build.
The binaries are in `build/src/` (`amule`, `amuled`, `amulecmd`, `amulegui`); `amuleweb` is in
`build/src/webserver/src/` and `amuleapi` in `build/src/webapi/`.

### 4. Replace your aMule

An AppImage cannot be patched: run your compiled binary instead.

```bash
mkdir -p ~/bin
cp build/src/amule ~/bin/amule
# full build: also copy amuled, amulecmd, amulegui, amuleweb, amuleapi
```

Your `~/.aMule/` profile (servers, friends, shares, config) is reused as is.
Remember to update your launcher/shortcut if it points to the AppImage.

**`amuleweb` without `make install`**: the templates are not found. Copy them from the sources
and name the template at launch:

```bash
mkdir -p ~/.aMule/webserver
cp -r src/webserver/default ~/.aMule/webserver/
amuleweb -h 127.0.0.1 -p 4712 -P 'EC_PASSWORD' -A 'WEB_PASSWORD' -t default
```

### 5. Enable the option

With aMule (or `amuled`) **closed**, edit `~/.aMule/amule.conf`, section `[eMule]`, and add:

```ini
RejectLowIDUploads=1
```

Start aMule again. There is no checkbox in the interface: the option does not write itself to the file.

### 6. Check

In the **Log** tab (or in `~/.aMule/logfile` with the daemon), each refusal appears as:

```
Local Client Protocol: Rejected upload request from X.X.X.X: LowID client, RejectLowIDUploads is enabled
```

The message only appears when a LowID client actually contacts you; it may take a few minutes
(being connected with a HighID helps).
You can also check that the right binary is running:

```bash
strings ~/bin/amule | grep "RejectLowIDUploads is enabled"
```

### Disable

Set `RejectLowIDUploads=0` (or remove the line) in `amule.conf` with aMule closed, then restart.

## Known limitations

- **No interface**: setting only through `amule.conf`; the option is not exposed to remote clients
  (`amulegui`, `amuleweb`, `amuleapi`), so it cannot be changed remotely. It is however **preserved** when
  preferences are saved from a remote GUI.
- **Edit `amule.conf` with the program closed**: aMule rewrites the file on exit.
- **Chatty log**: one line per refusal, and the same IPs come back regularly (normal protocol behavior)
- **Exempting someone**: add them to your aMule friends list
- The patch has to be reapplied for every new aMule version you build

## License

aMule is distributed under the GNU GPL v2 or later. This patch is a derivative work and is distributed under
the same terms (see `LICENSE`): you may share and modify it freely, keeping the license if you distribute a binary.
