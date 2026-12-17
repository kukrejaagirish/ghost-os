# GHOST OS (`v0.5`)

> **Privacy-first, Debian 13 (Trixie) live security & OSINT operating system with fail-closed Tor routing, MAC randomization, and modular `ghost-tools`.**

![GHOST OS v0.5 Live Desktop](docs/images/03_desktop_v05.png)

---

## Why GHOST OS?

Traditional security distributions boot heavy desktop environments with dozens of background services, persistent state leaks, and unrouted network interfaces. **GHOST OS** is engineered from the ground up on **Debian 13 (Trixie)** with Linux kernel `6.12.121+deb13-amd64` to run fast in ~311 MiB RAM while enforcing strict operational security:

- **Fail-Closed Tor Routing (`ghost-mode`):** One command (`ghost-mode on`) locks down the host firewall to Tor-only (`nftables`/`iptables` fail-closed), randomizes network interface MAC addresses via `macchanger`, and disables Bluetooth radios.
- **Lean Live Footprint:** Boots to a clean XFCE desktop in ~311 MiB RAM with `0` failed systemd units and `28` purpose-built `ghost-*` CLI utilities.
- **Preinstalled Core + Modular `ghost-tools`:** Ships with essential network, forensic, and web-analysis tools out of the box (`nmap`, `tor`, `macchanger`, `wireshark`, `bettercap`, `ettercap`, `binwalk`, `gdb`, `impacket`, `masscan`, `dnsenum`, `dnsrecon`, `recon-ng`, `sleuthkit`, `foremost`, `calamares`), while keeping heavy suites (Metasploit, Burp Suite Community, hashcat) modular via `ghost-tools` on demand.
- **Live & Installable:** Includes `calamares` installer and live-boot squashfs overlay support.

---

## Live Operational Screenshots (Verified in QEMU)

### 1. Boot Menu & Kernel Initialization
![GHOST OS Boot Menu](docs/images/01_boot_menu.png)

### 2. Live Desktop & Welcome Environment
![GHOST OS Welcome Desktop](docs/images/02_desktop_welcome.png)

### 3. `ghost-mode on` — Fail-Closed Tor Firewall, MAC Randomization & Radio Kill
![GHOST OS Ghost Mode Tor Verification](docs/images/04_ghost_mode_tor.png)

### 4. `ghost-tools --list` — Preinstalled & On-Demand Security Arsenal
![GHOST OS Tools List](docs/images/05_ghost_tools_list.png)

---

## Quick Start & Verification

### Verify ISO Integrity (`v0.5`)
```bash
sha256sum ghost-os-0.5-amd64.iso
# Expected: 9b8377d04e01e7feb84a2225eac31ee79cfbbb7d807ecf1588218da160f70b0b
```

### Boot in QEMU / KVM
```bash
qemu-system-x86_64 \
  -m 2048 \
  -smp 2 \
  -cdrom ghost-os-0.5-amd64.iso \
  -boot d \
  -net nic -net user
```

### Core `ghost-mode` Commands
```bash
# Check current anonymity, Tor, firewall, and MAC status
ghost-mode status

# Enable fail-closed Tor-only firewall, randomize MAC, disable Bluetooth
sudo ghost-mode on

# Restore normal networking
sudo ghost-mode off

# List preinstalled and on-demand security modules
ghost-tools --list
```

---

## Architecture & Specs (`v0.5`)

| Component | Specification |
| :--- | :--- |
| **Base OS** | Debian 13 (Trixie) Live |
| **Kernel** | `6.12.121+deb13-amd64` (`x86_64`) |
| **Idle Memory** | ~311 MiB RAM |
| **Systemd Health** | `0` failed units on live boot |
| **Anonymity Engine** | `ghost-mode` (Tor fail-closed firewall + `macchanger` + RF kill) |
| **Custom Utilities** | `28` `ghost-*` scripts including `ghost-tools` & `ghost-selftest` |
| **ISO Size** | `965,017,600` bytes (`921 MiB`) |

---

## Changelog (`v0.5`)
- Updated desktop branding overlay across all 5 theme wallpapers (`black.jpg`, `ghost-dark.jpg`, `ghost-green.jpg`, `ghost-light.jpg`, `midnight.jpg`) to `stay invisible · v0.5` via `/live/zz-wallpaper.squashfs`.
- Verified live boot, `ghost-mode on/off` firewall & MAC randomization, `ghost-tools --list`, and outbound HTTPS (`HTTP/2 200`) in QEMU.

---

## Author

**Mr. Girish Ramesh Kukreja** — Cybersecurity Researcher  
- GitHub: [@kukrejaagirish](https://github.com/kukrejaagirish)  
- LinkedIn: [girish-ramesh-kukreja](https://www.linkedin.com/in/girish-ramesh-kukreja-a12b37365)  

## License
Licensed under the **GNU General Public License v3.0** (`GPL-3.0`). See [LICENSE](LICENSE) for details.
