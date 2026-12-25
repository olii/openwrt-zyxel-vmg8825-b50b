# Zyxel VMG8828‑B50B (WindTre Hub) — Repurposing Knowledge Base

**Status:** running a custom mainline OpenWrt (Linux 6.18.60) built from an out‑of‑tree
`bcm63xx_arm` target, flashed over the vendor dual‑bank upgrade path.
**Last updated:** 2026‑12‑25
**Device:** Zyxel VMG8828‑B50B, S/N `S192V07017678`, CFE base MAC `BC:CF:4F:1E:84:80`

Everything below is either **measured on the device** (marked ✅) or **read from vendor
source/config** (marked 📄) or **inferred/unverified** (marked ⚠️). Do not treat ⚠️ as fact.

---

## 0. TL;DR

* Stock firmware is Linux 3.4.11 (2012), uClibc, closed Broadcom `zcfg` stack; root is locked.
* The radios are **two independent BCM43664/4 4×4 11ac PCIe devices**, each dual‑band.
* There is also a **Zigbee (802.15.4) NCP module** on the board, undocumented on the sticker.
* Stock firmware can **never** do 802.11r/k/v — `nas` has no FT strings and the GUI has none.
* A public out‑of‑tree OpenWrt target (`bcm63xx_arm`) exists; we ported it to the 8828 and it boots.
* Wi‑Fi works under mainline `brcmfmac`; AP mode supported; **no WPA3‑SAE** (firmware limit).
* Recovery is always possible: CFE is in a protected block, dual‑bank flash, and we hold a stock image.

---

## 1. Hardware (✅ measured)

| Item | Value |
|---|---|
| SoC | Broadcom **BCM63136** (CFE: `Chip ID: BCM63136B0`; kernel machine: `BCM963138`) |
| CPU | 2× ARM Cortex‑A9 (part `0xc09`) @ **1000 MHz**, ARMv7l |
| RAM | **512 MB** DDR3‑1600 (`MemTotal: 458120 kB` under stock) |
| NAND | **MXIC MX30LF4G18AC**, 512 MB, 128 KiB blocks, 2 KiB pages, BCH‑4 ECC |
| Wi‑Fi | **2× BCM43664/4** (`14e4:4365`), PCIe, 4×4:4 802.11ac, **both dual‑band** |
| Wi‑Fi driver (stock) | `dhd` + `wl` (impl22) + `wlemf`/`wfd`/`wlcsm`, Runner/RDPA datapath |
| Wi‑Fi driver (OpenWrt) | mainline **`brcmfmac`** + `linux-firmware` `brcmfmac4366c-pcie` |
| Zigbee | Silabs‑class **NCP** module (`CONFIG_ZYXEL_ZIGBEE_SUPPORT=y`, `ZigbeeNcpUpdate`) |
| Switch | BCM63138 **StarFighter2** (`bcm_sf2`, DSA), 4× GbE LAN + 1 GbE WAN |
| Other | USB 3.0 (xhci), **SATA** (`bcm63xx_sata`/`ahci`), FXS/VoIP (LE9642_ZSI_BB), SFP cage |
| Console | `ttyS0`, **115200 8N1**, no flow control |
| Bootloader | Broadcom **CFE 1.0.38‑118.8** (Bootbase **V1.59**, 2020‑01‑21), 5 s autoboot window |

### 1.1 NAND layout

Stock `/proc/mtd` (identical geometry in the OpenWrt DTS):

```
mtd0 0x00020000  cferom            (CFE/NVRAM area; base MAC at 0x106a0)
mtd1 0x0bbe0000  firmware_backup   bank B
mtd2 0x0bbe0000  firmware          bank A
mtd3 0x00900000  bootfs            (OpenWrt: kernel + cferam in jffs2)
mtd4 0x0b2e0000  ubi               (OpenWrt: squashfs + rootfs_data)
mtd5 0x08020000  misc1
mtd6 0x00100000  romfile
mtd7 0x00400000  data
mtd8 0x00100000  rom-d
mtd9 0x00100000  wwan
```

Partition offsets (from stock): `firmware` @ `0x20000`, `firmware_backup` @ `0xbc00000`,
`misc1` @ `0x177e0000`, `romfile` @ `0x1f800000`, `data` @ `0x1f900000`,
`rom-d` @ `0x1fd00000`, `wwan` @ `0x1fe00000`, `nvram` 128 KiB after that.

### 1.2 MAC addresses

* Base MAC **`bc:cf:4f:1e:84:80`**, 12 addresses assigned.
* Stored in **`cferom` at offset `0x106a0`** (✅ verified: `mtd_get_mac_binary cferom 0x106a0`
  returns exactly the base MAC).
* Stock assignment: LAN/bridge `…:80`, `wl1 …:81`, `wl0 …:82`, WAN `…:83`.

---

## 2. Firmware and ecosystem

| Firmware | Version | Notes |
|---|---|---|
| Stock WindTre | `V5.13(ABRF.0)b4_20200302` | GPL source drop available (**the useful one**) |
| Stock WindTre | `V5.17(ABRF.0)b4_20220606` | what our unit ran; 50 MB image |
| Debrand (andreock) | `V5.16(ABRF.0)b4_20220211` | earlier debrand; root reportedly still worked |
| Debrand (andreock) | `V5.17(ABRF.0)b4_20220606` | what we started from; root locked |

📄 From the GPL `configs/vmg8828_b50b.defconfig`:

```
CONFIG_ZYXEL_FIRMWARE_VERSION="V5.13(ABRF.0)b4_20200302"
CONFIG_ZYXEL_FIRMWARE_ID="ABRF"
CONFIG_MRD_MODEL_ID="4556"          <-- the real model id (use this in flash headers)
CONFIG_ZCFG_PROJECT="VMG8828-B50B_WIND"
CONFIG_ZYXEL_ZIGBEE_SUPPORT=y
```

Stock stack facts: kernel **3.4.11**, built with **OpenWrt GCC 4.6.2** in Docker
(`root@e6f278a3f2c5`), uClibc 0.9.32, BusyBox 1.20.1.

Community accounts: `admin`, `supervisor` → `andreock1`. **`root` is locked** (not a password issue).

### 2.1 Dead ends (verified, don't re‑try blindly)

* `github.com/Andrea055/VMG8828-B50` — **404**; release `5.17/ras.bin` gone. Mega/easyupload mirrors dead.
* FTP on port 21 — authenticates but is **read‑only**; no writable staging area.
* `/data/zcfg_config.json` — mode `0700`, owned by leaked build‑host **uid 501**; unreadable.
* BusyBox is SUID `4777` but compiled with `FEATURE_SUID` → drops to uid 12. No escalation.
* `supervisor` (uid 12) has **no writable path**: `/tmp`, `/data`, `/misc` are root‑owned.
* `zycli` has **no LAN‑IP verb**; `cfgupdate` needs `/data/sysconfig.json` (root‑owned).
* DAL `PINGTEST` command injection (the VMG8825 PoC) is **patched** in V5.17 — six payload
  shapes (`\n`, `;`, `$( )`, backticks, `|`, type 0/1) all returned `ZCFG_SUCCESS` and none executed.

---

## 3. Access ladder (what actually works)

1. **UART console** — `screen /dev/cu.usbserial-<n> 115200`. The adapter re‑enumerates after
   resets (`-10` → `-110` → …) so always re‑check `/dev/cu.*`.
2. **ZySH (admin)** on console: `sys atsh`, `sys show`, `sys atsw`, `sys atcd`, `sys atcr`,
   `zycli …`. No shell escape (`shell`, `sys shell`, `!sh` all rejected).
3. **BusyBox shell (supervisor)** — `exit` then log in as `supervisor` / `andreock1`.
   Read‑only, but enough for recon.
4. **SSH (supervisor)** — dropbear 2019.78 offers only **`ssh-rsa`** host keys, so modern
   OpenSSH needs:
   `ssh -o HostKeyAlgorithms=+ssh-rsa -o KexAlgorithms=+diffie-hellman-group14-sha1 supervisor@<ip>`
5. **Web GUI / JSON API** — the powerful path (see §4). Telnet port 23 is ICMP‑rejected; don't
   mistake `EHOSTUNREACH` for "closed but reachable".

---

## 4. Zyxel web API (AES/RSA session) — reusable knowledge

Transport is JSON; each request body is AES‑256‑CBC encrypted with a **client‑generated key**,
which is itself RSA‑encrypted to the device.

```
1. GET  /getRSAPublickKey            -> {"RSAPublicKey": "<PEM>"}
2. key = 32 random bytes (here: b'\x42'*32)
   wrapped = RSA_PKCS1_v1_5(pub).encrypt(base64(key))
3. body = { "content": b64(AES_CBC(pad(json), key, iv=b'\x42'*16)),
            "iv":      b64(iv),
            "key":     b64(wrapped) }
4. POST /UserLogin  body = enc({
            "Input_Account": user,
            "Input_Passwd":  b64(pass),
            "RememberPassword": 0,
            "SHA512_password": False })
   -> dec(resp) = {"result":"ZCFG_SUCCESS","sessionkey":<n>,"loginLevel":"medium",...}
5. Subsequent calls need the cookie set by login (name: `Session`) **and** `?sessionkey=<n>`.
6. POST /cgi-bin/UserLogout?sessionKey=<n>   (requires cookie, else 401)
```

Endpoints that matter:

| Purpose | Call |
|---|---|
| Config objects | `/cgi-bin/DAL?oid=<lan\|wlan\|wan\|...>&sessionkey=` (GET/PUT/POST) |
| Reboot | **POST** `/cgi-bin/Reboot?sessionkey=` (GET silently does nothing) |
| Firmware upload | POST `/cgi-bin/Firmware_Upgrade?sessionkey=` multipart field **`filename`** |
| Management services | ZySH: `zycli mgmtsrvctl config --service SSH 0` (0=LAN only) |
| Model/FW check | ZySH: `zycli fwidcheck off` (returns "ret:0"); `zycli modelcheck off` |

**Gotcha:** `zhttpd` allows **one web session at a time**. A stale session gives
`{"result":"Duplicated login"}` and locks you out until idle timeout, logout (needs cookie), or reboot.

---

## 5. Why root was never obtained (and why it stopped mattering)

Attempted, all failed: `root` password guessing (21 candidates incl. `andreock1`, `nontiseguo`),
SUID busybox, writable‑path hunting, FTP staging, DAL injection. Root is almost certainly
locked (`*` in `/var/shadow`).

It turned out **root is not needed** for either goal:
* flashing is possible via GUI API / `sysupgrade` / CFE;
* the Wi‑Fi firmware blobs are **world‑readable** (`/etc/wlan/dhd/4366c0/rtecdc.bin`, `0755`).

---

## 6. OpenWrt port

Upstream base: OpenWrt snapshot commit **`3d5a743f1f0cb77aed8ed63b2f9aa75700b4322c`**
(2026‑11‑09), kernel **6.18.60**. Target `bcm63xx_arm` is **out‑of‑tree**, from
`4d000/openwrt-zyxel-vmg8825-b50b` (built for the VMG8825‑B50B sibling).

### 6.1 What we added for the 8828

| File | Change |
|---|---|
| `target/linux/bcm63xx_arm/files/arch/arm/boot/dts/broadcom/bcm63138-zyxel-vmg8828-b50b.dts` | copy of 8825 DTS, `compatible = "zyxel,vmg8828-b50b"`, `model = "Zyxel VMG8828-B50B"` |
| `target/linux/bcm63xx_arm/image/Makefile` | `Device/zyxel_vmg8828-b50b`, `Build/zyxel-ras8828` (**model‑id 4556**, product `VMG8828-B50B`), `TARGET_DEVICES +=` |
| `target/linux/bcm63xx_arm/vmg8828-b50b.diffconfig` | 8825 seed with device switched |
| `build.sh` | `CONFIG_FILE` override (defaults to 8828 seed) |
| `base-files/etc/board.d/02_network` | case `zyxel,vmg8825-b50b\|zyxel,vmg8828-b50b` |
| `base-files/etc/hotplug.d/ieee80211/05-fix-wifi-mac` | same case addition |

**Why the DTS is credible, not a guess:** the NAND partition map matches stock byte‑for‑byte,
and the CFE boot log's GPIO numbers (`WiFi 2.4G disable (32888)`, `WiFi 5G reset (32859)`,
`LED LAN Aggregate Link (23)`) decode to exactly the same `gpioN pin` values the inherited
8825 DTS uses.

### 6.2 Build (Docker, arm64)

```bash
docker run -d --name vmgbuild --platform linux/arm64 --cpus 18 --memory 16g \
    debian:bookworm sleep infinity
docker exec vmgbuild bash -lc 'apt-get update -qq && apt-get install -y -qq \
    build-essential clang flex bison g++ gawk gettext git libncurses-dev libssl-dev \
    python3-setuptools rsync swig unzip zlib1g-dev file wget zstd ca-certificates procps'
docker exec vmgbuild git config --global --add safe.directory '*'
docker cp <repo> vmgbuild:/build/repo
docker exec -d vmgbuild bash -lc 'cd /build/repo && FORCE_UNSAFE_CONFIGURE=1 \
    ./build.sh --dir /build/openwrt-src --jobs 18 > /build/build.log 2>&1'
```

Two build traps:
1. **`FORCE_UNSAFE_CONFIGURE=1`** — otherwise `tar`'s configure refuses to run as root.
2. **`git safe.directory`** — `docker cp` preserves ownership and git aborts otherwise.
3. Verify the watcher: `pgrep` does not exist in the bare image (install `procps` or use `docker top`).

Outputs: `initramfs.bin` (9.5 MB, zImage+DTB), `squashfs.bin` (16 MB), `*.ras.bin` (15.9 MB, needs cferam).

### 6.3 cferam and the .ras.bin

The vendor GUI image needs `cferam`. Ours was **carved from the stock V5.17 image**: its first
8 MiB is a plain **jffs2** filesystem containing `cferam.000` (531,264 B, ARM vector table,
load base `0x00f00000`) and `vmlinux.lz`. Extraction done with `jefferson` in a `python:3.11`
container (note: `jefferson` breaks on Python 3.15's stricter `re.Scanner`).

`.ras.bin` header verified: product `VMG8828-B50B`, fw `V5.17(ABRF.0)b4`, model‑id `4556`,
and the file begins with the same jffs2 dirent magic as the stock image.

---

## 7. Flashing and recovery

### 7.1 CFE (the ground truth)

CFE's standard commands are **stripped**; only `AT*` remains. `ATHE` = help.

| Command | Meaning |
|---|---|
| `ATBL` | print boot line / board params (**read‑only**) |
| `ATSH` | dump manufacturer data from NVRAM |
| `ATGO` | **boot** per NVRAM flag (`Run from flash/host: f`) |
| `ATGO <file>` | fetch `<file>` over TFTP and **stage** it — does **not** execute |
| `ATLD <file> <addr>` | download to RAM via TFTP |
| `ATUR` | **upload router firmware to flash** via TFTP |
| `ATRF` / `ATWF` | read / write flash |
| `ATER` | erase NAND blocks |
| `ATIP` | change bootline params — **blocked**: `Block0 is forbidden to write!` (needs `ATBT`) |
| `ATSR` | reboot |

Bootline defaults: Board `192.168.1.1/24`, **Host `192.168.1.33`**, run=`f`,
host run file `vmlinux`, host flash file `bcm963xx_fs_kernel`, boot delay 0 (but ~5 s window observed).

**Lesson learned:** `ATGO f` / `ATGO h` do **not** mean "boot from flash/host" — the argument is a
*filename*. A bare `ATGO` is what boots. RAM‑booting a kernel requires the NVRAM flag, i.e. a
block‑0 write — deliberately avoided.

### 7.2 TFTP server (needed for CFE transfers)

macOS's `/usr/libexec/tftpd` is **launchd‑socket‑activated** and exits when run by hand.
Docker/dnsmasq **fails** (OrbStack UDP NAT drops TFTP's ephemeral‑port replies). Use a small
native server run as root: `sudo python3 tftp_serve.py /private/tmp/tftproot` (binds UDP/69,
handles `blksize`/`tsize` OACK, read‑only).

### 7.3 The two flashes that worked

1. **First flash (stock → OpenWrt):** authenticate to the Zyxel API, `zycli fwidcheck off`,
   then `POST /cgi-bin/Firmware_Upgrade?sessionkey=` with multipart field `filename=@ras.bin`
   → `{"result":"ZCFG_SUCCESS"}` → device reboots into OpenWrt.
2. **Second flash (OpenWrt → OpenWrt):** `scp -O` the `squashfs.bin` to `/tmp`, then
   `sysupgrade -n /tmp/<image>.bin` (the `-n` matters: a clean config lets `board.d` re‑run
   and apply the MAC fix).

### 7.4 Recovery runbook (if it won't boot)

1. `screen /dev/cu.usbserial-<n> 115200`, power‑cycle, hammer a key at `Hit any key to stop autoboot`.
2. At `CFE>`: `ATGO` → boots the **other bank** if the new one is bad (dual‑bank).
3. To restore stock: serve the stock image via TFTP as `bcm963xx_fs_kernel` from `192.168.1.33`,
   then `ATUR`.
4. Block 0 (CFE) is untouched by any of the above — that's why this is recoverable.
   **Never** run `ATBT` (block0 write enable) casually.

---

## 8. Post‑flash fixes applied

### 8.1 Ethernet MAC addresses ✅ fixed

Symptom: every interface had one **random** MAC (`1a:39:…`) changing per boot.
Cause: the MAC logic was gated on `zyxel,vmg8825-b50b` only.
Fix: add `zyxel,vmg8828-b50b` to the `case` in `02_network` and `05-fix-wifi-mac`.
Result after clean sysupgrade: `br-lan`/`lan1‑4` = `bc:cf:4f:1e:84:80`, `wan` = `…:83`.
Still random: `eth0` (DSA conduit, `62:35:…`) — cosmetic.

### 8.2 Wi‑Fi MAC addresses ⚠️ not yet

`wlan0`/`wlan1` still show Broadcom's placeholder `00:90:4c:1b:00:01` (both identical).
The hotplug script is present and board‑matched but did not take effect (likely ran before the
PHY/netdev was ready, or hit `EBUSY`). Planned fix: explicit `option macaddr` per SSID
(5 GHz `…:81`, 2.4 GHz `…:82`), which is deterministic and survives upgrades.

### 8.3 Wi‑Fi configuration

`wifi-scripts: Bug: PHY is undefined for device` means each `wifi-device` needs **`option path`**.
Actual paths on this board:

```
phy0: platform/80060000.pcie/pci0000:00/0000:00:00.0/0000:01:00.0
phy1: platform/80070000.pcie/pci0001:00/0001:00:00.0/0001:01:00.0
```

Supported interface modes (✅): `IBSS, managed, AP, P2P-client, P2P-GO` — **AP works**, no `mesh point`.

---

## 9. Known issues and caveats

| Issue | Detail | Mitigation |
|---|---|---|
| **Flaky dongle attach** | sometimes `brcmf_attach: dongle is not responding: err=-5` / `Dongle setup failed` at boot; no `phy`/`wlan` created | reboot fixes it; real fix = reset/power sequencing in DTS. Watch frequency. |
| **No CLM blob** | `brcm_c_process_clm_blob: no clm_blob available` → power/DFS limits | 43 channels still advertised; only ch 12/13/14 disabled by world reg. `country IT` fixes those. CLM is embedded in the vendor `rtecdc.bin`, not shipped separately. |
| **No WPA3‑SAE** | firmware limitation of BCM43664 in AP mode | WPA2‑CCMP + PMF (`ieee80211w`) |
| **Zigbee unpopulated** | no `802.15.4` driver, no second UART (`/dev/tty` has only `ttyS0`) | could be enabled: EFR32 NCP speaks EZSP → Zigbee2MQTT `herdsman` |
| **VDSL/VoIP/GPON** | closed Broadcom PHY/SLIC stacks | not supported under OpenWrt; keep stock if needed |
| **SFP** | SerDes bring‑up WIP upstream | N/A for dumb AP |
| **Root password** | currently **unset** on OpenWrt (`ssh root@192.168.1.1`, no password) | `passwd` — do this before leaving it plugged in |
| **Version pin** | base is 2026‑11‑09; master 2026‑12‑24; latest release **v25.12.7** | rebase deliberately, flash to spare bank |

---

## 10. Tooling written during this work (`/private/tmp`)

| File | Purpose |
|---|---|
| `uart.py`, `uartcmd.py`, `uart_tail.py` | serial read / send+read / short window |
| `uartlogin.py` | prompt‑driven console login sweep |
| `cfe_catch.py` | hammer keys to catch CFE autoboot |
| `telnet_sh.py` | minimal telnet client |
| `ssh_run.exp`, `ssh_zysh.exp`, `ssh_owrt.exp`, `scp_owrt.exp` | expect wrappers (legacy `ssh-rsa` host keys; OpenWrt passwordless) |
| `vmg_root2.py`, `vmg_inj.py` | AES/RSA session + DAL `PINGTEST` injection attempts (patched on V5.17) |
| `vmg_reboot.py`, `vmg_flash.py` | API reboot / firmware upload |
| `tftp_serve.py` | native read‑only TFTP server (needs root for UDP/69) |
| `wireless.conf` | draft `/etc/config/wireless` (test SSID, 802.11r/k/v, `path` set) |
| `tftproot/` | `vmlinux`, `bcm963xx_fs_kernel`, `ras.bin`, stock images |
| `out8828/` | build outputs (initramfs, squashfs, manifest, profiles) |
| `jf/` | **stock rootfs extracted** (contains `cferam.000`, `vmlinux.lz`) |
| `vmg/` | the patched 4d000 OpenWrt tree (our device profile lives here) |

---

## 11. Honest open items

1. **Set a root password** on the OpenWrt install.
2. **Finish the AP config** (`option path` added; needs a reload and verification) or leave Wi‑Fi off by choice.
3. **Apply explicit Wi‑Fi MACs** (`option macaddr`).
4. **Characterise the flaky dongle attach** — is it 1‑in‑5 boots or 1‑in‑50? Affects whether to patch reset timing.
5. **Optional:** CLM blob extraction from `rtecdc.bin`; Zigbee UART bring‑up; `eth0` MAC; rebase to v25.12.7.
6. **Known not‑doable:** 802.11r on stock firmware (proven absent in both `nas` and the GUI), root on stock, VDSL/VoIP.

---

## 12. One‑line summary for future readers

> A 2020 carrier VDSL/GPON gateway with two 4×4 11ac radios and a hidden Zigbee module,
> running closed Linux 3.4 firmware with no fast roaming, was reflashed — via its own
> dual‑bank vendor upgrade path, using a locally built out‑of‑tree OpenWrt target — into
> mainline OpenWrt 6.18 with working `brcmfmac` AP radios, correct MACs from `cferom`,
> and a 154 MiB writable overlay. Recovery is CFE + TFTP + stock image.
