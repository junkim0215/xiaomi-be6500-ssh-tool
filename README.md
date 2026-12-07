# xiaomi-be6500-ssh-tool

PowerShell automation to obtain **temporary root SSH** on a Xiaomi BE6500 (RN02) router running stock firmware 1.0.64, as a prerequisite for installing OpenWrt.

The script opens a public-key-only Dropbear instance on LAN port `2222` and drops you directly into an interactive root SSH shell (or collects router diagnostics when `-Diagnostics` is passed).

한국어: [README.ko.md](README.ko.md)

> [!WARNING]
> - **Use only on devices you own.** Unauthorized access to devices you do not own is illegal.
> - This script uses a **Web API behavior flaw** (`set_global_enable` / `X-Cmd`). Xiaomi may patch it in a future firmware; it may stop working at any time.
> - **Verified only on firmware 1.0.64.** Other versions, other models, or factory-reset devices are untested.
> - **Temporary access only:** Port `2222` closes whenever the router reboots. Re-run the script to reopen it, or follow the upstream guide for persistence.
> - Do **not** proceed to any flash operation (OpenWrt install, `mtd write`, etc.) without a **full backup and a working recovery path** (Telnet, UART, or TFTP).
> - The default SSH options **skip host-key verification** (`UserKnownHostsFile=NUL`, `StrictHostKeyChecking=no`). This is intended for **short-lived wired-LAN access only**. For WAN, public networks, or long-lived use, pass `-StrictHostKey`.

---

## Requirements

| Item | Notes |
| --- | --- |
| Windows 10/11 + PowerShell 5.1 | Windows PowerShell (not ISE) |
| Python 3 | `python`, `py`, or `python3` on PATH |
| OpenSSH client | Included in Windows 10/11 by default |
| Network | Wired LAN connection to the router |
| Router | Xiaomi BE6500 Standard Edition (RN02), stock firmware 1.0.64 |

Verify prerequisites:

```powershell
ssh -V
python --version
```

---

## Usage

### 1. Clone or download

```powershell
git clone https://github.com/junkim0215/xiaomi-be6500-ssh-tool
cd xiaomi-be6500-ssh-tool
```

Or download `rn02-ssh-unlock.ps1` directly and run it from any folder.

### 2. Run

**Recommended** — no execution policy change required:

```powershell
powershell -ExecutionPolicy Bypass -File .\rn02-ssh-unlock.ps1
```

Alternative (session-scoped bypass):

```powershell
Set-ExecutionPolicy -Scope Process Bypass -Force
.\rn02-ssh-unlock.ps1
```

> Do not run in **PowerShell ISE** — `Read-Host` may not behave correctly. Use a regular PowerShell window or Windows Terminal.

### 3. Follow the prompts

1. Type `yes` to accept the terms of use.
2. Log in to the router web UI at `http://192.168.31.1` (or your LAN IP).
3. Copy the string **after `;stok=` and before the next `/`** in the browser URL bar.
4. Paste it at the `stok:` prompt.

The script will:

- Generate (or reuse) `%USERPROFILE%\rn02_key` (RSA 3072).
- Write `rn02-public\k.pub` and `rn02-public\bootstrap.sh`.
- Start a temporary HTTP server on `47802` (or reuse an existing matching server).
- Verify command execution via `sleep 20` (a fast response means it did not execute).
- Remove any stale `/tmp/b.sh`, fetch `bootstrap.sh`, and execute it on the router.
- Wait for port `2222` to open, stop the temporary HTTP server, and open an interactive SSH shell (or save `%USERPROFILE%\rn02-diag.txt` if `-Diagnostics` is used).

### 4. Reconnect afterwards

While the router stays powered on without rebooting, you can reconnect anytime:

**Default mode** (host-key verification skipped):

```powershell
ssh -i "$env:USERPROFILE\rn02_key" -p 2222 `
  -o UserKnownHostsFile=NUL -o StrictHostKeyChecking=no `
  -o PubkeyAcceptedAlgorithms=+ssh-rsa -o HostkeyAlgorithms=+ssh-rsa `
  root@192.168.31.1
```

**Strict mode** (`-StrictHostKey` runs):

```powershell
ssh -i "$env:USERPROFILE\rn02_key" -p 2222 `
  -o UserKnownHostsFile="$env:USERPROFILE\rn02_known_hosts" `
  -o StrictHostKeyChecking=accept-new `
  -o PubkeyAcceptedAlgorithms=+ssh-rsa -o HostkeyAlgorithms=+ssh-rsa `
  root@192.168.31.1
```

> `PubkeyAcceptedAlgorithms=+ssh-rsa` and `HostkeyAlgorithms=+ssh-rsa` are required because Dropbear 2017.75 only supports `ssh-rsa`, which OpenSSH 8.8+ disables by default.

---

## Options

| Option | Default | Description |
| --- | --- | --- |
| `-RouterIP` | `192.168.31.1` | Router LAN IP |
| `-PcIP` | auto-detect | PC LAN IP |
| `-KeyPath` | `$env:USERPROFILE\rn02_key` | RSA private key path (created if missing) |
| `-HttpPort` | `47802` | HTTP server port for bootstrap delivery |
| `-StrictHostKey` | off | Use `%USERPROFILE%\rn02_known_hosts` with `StrictHostKeyChecking=accept-new` |
| `-Force` | off | Skip the terms prompt and the "kill existing server?" prompt |
| `-Diagnostics` | off | Non-interactive mode: collect router diagnostics into `rn02-diag.txt` and exit |

Examples:

```powershell
# Open an interactive root SSH shell (default)
powershell -ExecutionPolicy Bypass -File .\rn02-ssh-unlock.ps1

# Collect router diagnostics for OpenWrt planning and exit
powershell -ExecutionPolicy Bypass -File .\rn02-ssh-unlock.ps1 -Diagnostics

# Enable host-key verification
powershell -ExecutionPolicy Bypass -File .\rn02-ssh-unlock.ps1 -StrictHostKey

# Non-default router IP and HTTP port
powershell -ExecutionPolicy Bypass -File .\rn02-ssh-unlock.ps1 -RouterIP 192.168.1.1 -HttpPort 50000
```

---

## Output files

| Path | Purpose |
| --- | --- |
| `%USERPROFILE%\rn02_key` | RSA private key (keep local, never commit) |
| `%USERPROFILE%\rn02_key.pub` | Public key |
| `%USERPROFILE%\rn02-public\k.pub` | Copy served to the router during bootstrap |
| `%USERPROFILE%\rn02-public\bootstrap.sh` | Idempotent script executed on the router |
| `%USERPROFILE%\rn02-run-YYYYMMDD-HHMMSS.log` | Full transcript of the run (`stok` is masked on exit; review before sharing) |
| `%USERPROFILE%\rn02-diag.txt` | Router diagnostics collected when `-Diagnostics` is passed |

**None of these are committed.** The `.gitignore` blocks `rn02_key*`, `rn02-diag.txt`, `rn02-run-*.log`, and `rn02-public/`.

---

## Troubleshooting

### `Set-ExecutionPolicy : ... PositionalParameterNotFound`

You passed the script name to `Set-ExecutionPolicy`. Run as two separate commands (or use the `-File` form above):

```powershell
Set-ExecutionPolicy -Scope Process Bypass -Force
.\rn02-ssh-unlock.ps1
```

### `HTTP server start failed`

- Check Windows Firewall: allow Python on the **private** network only.
- If port `47802` is occupied: `-HttpPort 50000`.
- The script automatically reuses an existing HTTP server if it already serves the matching `k.pub`.

### `Command did NOT execute (too fast)`

The `sleep 20` verification returned in under 15 seconds. Likely causes:

- The `stok` has expired → log out of the router web UI, log back in, and copy a fresh `stok`.
- The firmware version is different from `1.0.64` and the API behavior has changed.
- A stale browser session → try a private/incognito window.

### `/k.pub GET not seen` or port `2222` did not open

`bootstrap.sh` was fetched or executed, but port `2222` failed to start. Likely causes:

- Windows Firewall blocked inbound connections from the router to your PC on port `47802`.
- Auto-detected `PcIP` picked the wrong network adapter (e.g., VPN or virtual switch) → pass `-PcIP <your-lan-ip>` explicitly.

### Host key changed warning

Dropbear starts with `-R` by default, so each new Dropbear start generates a new host key. If you used `-StrictHostKey` and get a host-key mismatch warning after a reboot, remove the stale entry:

```powershell
ssh-keygen -R "[192.168.31.1]:2222" -f "$env:USERPROFILE\rn02_known_hosts"
```

To persist the same host key across sessions, copy it to `/data/rn02ssh` on the router:

```sh
mkdir -p /data/rn02ssh
cp /etc/dropbear/dropbear_rsa_host_key /data/rn02ssh/dropbear_rsa_host_key
```

Then start Dropbear with `-r /data/rn02ssh/dropbear_rsa_host_key` instead of `-R`.

### `Python 3 not found`

```powershell
winget install Python.Python.3
```

Restart PowerShell afterwards so `PATH` is refreshed.

---

## Diagnostics for OpenWrt planning

Running with `-Diagnostics` saves `rn02-diag.txt` containing:

- `id`, `uname -a`
- Device model (`/proc/xiaoqiang/model` or `nvram get model`)
- `/proc/mtd` (partition names and sizes)
- `/proc/cmdline`
- Per-partition name mapping via `/sys/class/mtd/mtd*/name`
- `df -h`
- `/etc/openwrt_release` (should be `none` on stock)

**Before installing OpenWrt**, confirm support for the BE6500 (RN02) on the [OpenWrt Table of Hardware](https://openwrt.org/toh/start). The partition layout in `/proc/mtd` determines how and where any OpenWrt image must be written. Do not write to flash without a verified backup and recovery path.

---

## Credits

This script automates **Section 5 (Temporary root SSH)** of:

- **Soraray/BE6500-SSH-Tutorial**
  https://github.com/Soraray/BE6500-SSH-Tutorial
  "Xiaomi BE6500 (RN02) SSH Unlock and Persistence Guide"
  (2026-11-19; real-device verified on 2026-10-08 / 2026-10-09)

The original README is © its author. This repository does **not** reproduce it; it references it by link only.

This README and the script were made with assistance of DeepSeek and Gemini.

---

## License

MIT — see [`LICENSE`](LICENSE).

The MIT license covers **the automation code in this repository only**. It does **not** cover the original tutorial document linked above.
