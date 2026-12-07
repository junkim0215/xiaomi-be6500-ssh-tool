# xiaomi-be6500-ssh-tool

PowerShell automation to obtain **temporary root SSH** on a Xiaomi BE6500 (RN02) router running stock firmware 1.0.64, as a prerequisite for installing OpenWrt.

The script opens a public-key-only Dropbear on LAN port 2222, then collects router diagnostics (`/proc/mtd`, `uname`, model, etc.) over SSH to help you plan an OpenWrt install.

> [!WARNING]
> - **Use only on devices you own.** Unauthorized access to devices you do not own is illegal.
> - This script uses a **Web API behavior flaw** (`set_global_enable` / `X-Cmd`). Xiaomi may patch it in a future firmware; it may stop working at any time.
> - **Verified only on firmware 1.0.64.** Other versions, other models, or factory-reset devices are untested.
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

Check:

```powershell
ssh -V
python --version
```

---

## Usage

### 1. Clone or download

```powershell
git clone https://github.com/<you>/xiaomi-be6500-ssh-tool
cd xiaomi-be6500-ssh-tool
```

Or just download `rn02-ssh-unlock.ps1` and place it anywhere.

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

1. Type `yes` to accept the terms.
2. Log in to the router web UI at `http://192.168.31.1` (or your LAN IP).
3. Copy the string **after `;stok=` and before the next `/`** in the URL bar.
4. Paste it at the `stok:` prompt.

The script will:

- Generate (or reuse) `%USERPROFILE%\rn02_key` (RSA 3072).
- Write `rn02-public\k.pub` and `rn02-public\bootstrap.sh`.
- Start a temporary HTTP server on `47802`.
- Verify command execution via `sleep 20` (a fast response means it did not execute).
- Download and run `bootstrap.sh` on the router.
- Wait for port 2222 to open.
- SSH in, run diagnostics, and save them to `%USERPROFILE%\rn02-diag.txt`.

### 4. Connect afterwards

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
| `-StrictHostKey` | off | Use a real `known_hosts` file with `StrictHostKeyChecking=accept-new` |
| `-Force` | off | Skip the terms prompt and the "kill existing server?" prompt |

Examples:

```powershell
# Run with defaults
powershell -ExecutionPolicy Bypass -File .\rn02-ssh-unlock.ps1

# Enable host-key verification for long-lived access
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
| `%USERPROFILE%\rn02-public\bootstrap.sh` | Script executed on the router |
| `%USERPROFILE%\rn02-run-YYYYMMDD-HHMMSS.log` | Full transcript of the run |
| `%USERPROFILE%\rn02-diag.txt` | Router diagnostics collected over SSH |

**None of these are committed.** The `.gitignore` blocks `rn02_key*`, `rn02-diag.txt`, `rn02-run-*.log`, and `rn02-public/`.

---

## Troubleshooting

### `Set-ExecutionPolicy : ... PositionalParameterNotFound`

You passed the script name to `Set-ExecutionPolicy`. Run as two commands (or use the `-File` form above):

```powershell
Set-ExecutionPolicy -Scope Process Bypass -Force
.\rn02-ssh-unlock.ps1
```

### `HTTP server start failed`

- Check Windows Firewall: allow Python on the **private** network only.
- If port 47802 is occupied: `-HttpPort 50000`.
- The script reuses an existing server if it already serves the same `k.pub`.

### `Command did NOT execute (too fast)`

The `sleep 20` verification returned in under 15 seconds. Likely causes:

- The stok has expired → log out of the router and log back in, get a fresh stok.
- The firmware version is different from 1.0.64 and the API behavior has changed.
- A stale browser session → try a private/incognito window.

### `script aborted early` in HTTP log

`bootstrap.sh` reached the router but `/k.pub` was not fetched. Causes:

- `dropbear` already running (`pidof dropbear` non-empty).
- `/etc/dropbear/authorized_keys` already exists.
- Router cannot reach the PC (firewall / wrong `PcIP`).

Clean up on the router and retry:

```sh
mv /etc/dropbear/authorized_keys /tmp/authorized_keys.bak 2>/dev/null
killall dropbear 2>/dev/null
```

### `ash: syntax error: unexpected word (expecting ")")`

Older BusyBox builds on the stock firmware cannot parse `(cmd) || (cmd) || cmd`. If you see this in the diagnostics stage, the SSH session **is** working (`uid=0(root)` already printed). Fix the `$remoteCmd` block in the script by removing the parentheses:

```bash
cat /proc/xiaoqiang/model 2>/dev/null || nvram get model 2>/dev/null || echo "(unknown)"
```

### Host key changed warning

Dropbear starts with `-R` by default, so each new session may generate a new host key. If you used `-StrictHostKey` and get a warning, remove the stale entry:

```powershell
ssh-keygen -R "[192.168.31.1]:2222" -f "$env:USERPROFILE\rn02_known_hosts"
```

For long-lived access, pin the host key on the router:

```sh
mkdir -p /data/rn02ssh
cp /etc/dropbear/dropbear_rsa_host_key /data/rn02ssh/dropbear_rsa_host_key
```

Then start Dropbear with `-r /data/rn02ssh/dropbear_rsa_host_key` instead of `-R`.

### `Python 3 not found`

```powershell
winget install Python.Python.3
```

Restart PowerShell afterwards so PATH is refreshed.

---

## Diagnostics for OpenWrt planning

The script saves `rn02-diag.txt` containing:

- `id`, `uname -a`
- Device model (`/proc/xiaoqiang/model` or `nvram get model`)
- `/proc/mtd` (partition names and sizes)
- `/proc/cmdline`
- Per-partition name mapping via `/sys/class/mtd/mtd*/name`
- `df -h`
- `/etc/openwrt_release` (should be `(none)` on stock)

**Before installing OpenWrt**, confirm support for the BE6500 (RN02) on the [OpenWrt Table of Hardware](https://openwrt.org/toh/start). The partition layout in `/proc/mtd` determines how and where any OpenWrt image must be written. Do not write to flash without a verified backup and recovery path.

---

## Credits

This script automates **Section 5 (Temporary root SSH)** of:

- **Soraray/BE6500-SSH-Tutorial**
  https://github.com/Soraray/BE6500-SSH-Tutorial
  "Xiaomi BE6500 (RN02) SSH Unlock and Persistence Guide"
  (2026-11-19; real-device verified on 2026-10-08 / 2026-10-09)

The original README is © its author. This repository does **not** reproduce it; it references it by link only.

---

## License

MIT — see [`LICENSE`](LICENSE).

The MIT license covers **the automation code in this repository only**. It does **not** cover the original tutorial document linked above.
