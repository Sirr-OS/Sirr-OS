# SirrOS

[![Open Source Love](https://badges.frapsoft.com/os/v1/open-source.svg?v=102)](https://github.com/commander-z3r0?tab=repositories)
[![Build and Release SirrOS Phosh (Encrypted LUKS)](https://github.com/Sirr-OS/Sirr-OS/actions/workflows/release-encrypted-phosh.yml/badge.svg?branch=main)](https://github.com/Sirr-OS/Sirr-OS/actions/workflows/release-encrypted-phosh.yml)

**[SirrOS](https://sirr-os.github.io/)** is a privacy-focused Linux distribution for mobile devices, based on Mobian (Debian 13 "trixie"). *Sirr* means "secret" in Arabic. SirrOS hardens Mobian out of the box and adds tools for secure, anonymous communication, aimed at activists, journalists, privacy advocates and anyone who wants control over their phone.

## Highlights

- **Private by default networking**: randomized MAC addresses, no hostname sent over DHCP, no connectivity checks, and all DNS forced through `dnscrypt-proxy`.
- **Firewall enabled**: `nftables` with a restrictive default policy.
- **Full disk encryption**: LUKS with an easy passphrase manager ([SirrLuks](https://github.com/Sirr-OS/sirrluks)).
- **Anti-coercion**: [duress PIN for Phosh](https://github.com/Sirr-OS/phosh-pam-duress/), which unlocks normally while silently running a protective action.
- **Tor everywhere**: Carburetor, torsocks, proxychains and OnionShare.
- **Signed package repository**: SirrOS packages are delivered from a GPG-signed apt repository. The repository is pinned only for SirrOS's own packages, so it can never replace Debian or Mobian packages.
- **Automatic security updates**: `unattended-upgrades` installs Debian security, Debian, Mobian and SirrOS updates every day, over HTTPS, only while the phone is charging.
- **Authenticated time**: `chrony` syncs the clock only from NTS servers (cryptographically authenticated NTP), so nobody on the network can move your clock. `fake-hwclock` keeps the last known time after a battery drain, and DNSCrypt waits for the correct time, so there is nothing to fix by hand.
- **No serial console**: the kernel console and the login prompt on the UART (headphone jack serial port) are disabled, so a serial cable gives no boot log and no login. For a hardware cut as well, set privacy switch 6 to ON.
- **Hardened kernel**: sysctl settings hide kernel pointers and logs, block unprivileged BPF, perf, io_uring and cross-app ptrace, and ignore ICMP redirects. Boot parameters zero memory on allocation and free, separate slab caches, randomize the kernel stack and enable kernel lockdown (`confidentiality`) when the kernel supports it. User namespaces stay on for the Flatpak and browser sandboxes.

## Included Tools

| Tool           | Purpose |
|----------------|---------|
| Carburetor     | Tor connection manager for Phosh |
| torsocks       | Redirect applications through Tor |
| proxychains    | Force any TCP connection through a proxy (Tor, SOCKS, etc.) |
| onionshare     | Anonymous file sharing over Tor |
| dnscrypt-proxy | Encrypted DNS, set as the system resolver |
| nftables       | Firewall |
| macchanger     | Manual MAC address spoofing |
| LibreWolf      | Privacy-hardened web browser |
| KeePassXC      | Offline password manager |
| seahorse       | GUI for encryption keys and passwords |
| gnupg          | Encryption, signing and key management |
| cryptsetup     | Disk encryption management (LUKS) |
| thunderbird    | Email client with OpenPGP support |
| mat2           | Remove metadata from files |
| gtkhash        | Verify file checksums |
| unattended-upgrades | Automatic daily security updates |
| apt-listchanges | Show changelogs of upgraded packages |
| chrony         | Authenticated time sync (NTS) |
| fake-hwclock   | Keep the last known time across reboots and battery drains |

### SirrOS packages

| Package | Purpose |
|---------|---------|
| [sirrluks](https://github.com/Sirr-OS/sirrluks) | Change the disk encryption passphrase |
| [sirrat](https://github.com/Sirr-OS/sirrat) | Modem management through AT commands |
| [phosh-pam-duress](https://github.com/Sirr-OS/phosh-pam-duress/) | Duress PIN support in Phosh |
| [privacy-conf](https://github.com/Sirr-OS/privacy-conf) | DNS and network privacy defaults |
| sirros-theme, plymouth-theme-sirros | SirrOS look and boot splash |

## Package Repository

SirrOS ships its own signed apt repository at **https://sirr-os.github.io/apt**. It is preconfigured in the image, so no setup is needed.

To use it on an existing Mobian/Debian trixie arm64 system:

```sh
curl -fsSL https://sirr-os.github.io/apt/sirros.asc | sudo gpg --dearmor -o /usr/share/keyrings/sirros-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/sirros-archive-keyring.gpg] https://sirr-os.github.io/apt trixie main" | sudo tee /etc/apt/sources.list.d/sirros.list
sudo apt update
```

Signing key fingerprint:

```
7948 F31A 32D0 B533 365A  34B9 AFA6 B50E FDFA C8D3
```

Always check the fingerprint before trusting the key.

## Updates

SirrOS keeps itself up to date with `unattended-upgrades`:

- **Daily**: package lists are refreshed and updates are installed once a day. The package cache is cleaned every 7 days.
- **Trusted sources only**: Debian security, Debian `trixie`, Mobian and the SirrOS repository. All Debian sources use HTTPS.
- **Only on charger**: updates run only while the phone is charging, so a low battery never interrupts an upgrade.
- **No automatic reboot**: the disk is encrypted with LUKS, so the phone never restarts on its own. Restart it yourself after kernel updates.

Useful commands:

```sh
sudo unattended-upgrade --dry-run --debug   # see what would be upgraded
cat /var/log/unattended-upgrades/unattended-upgrades.log
sudo apt update && sudo apt upgrade        # upgrade manually at any time
```

## Time Sync

A correct clock matters for privacy: TLS and DNSCrypt certificates are only valid within a time window, so a wrong clock breaks encrypted DNS, and a clock an attacker can move lets expired certificates pass. SirrOS handles this on its own:

- **NTS only**: `chrony` uses Network Time Security servers from several independent operators (Cloudflare, Netnod, PTB, SIDN Labs, System76). Every time source must authenticate, at least two must agree, and NTP servers announced by DHCP are ignored. The plaintext `systemd-timesyncd` is removed.
- **No DNS needed for time**: the NTS servers' addresses are pinned in `/etc/hosts` and refreshed weekly over DNSCrypt. NTS still checks each server's TLS certificate, so a stale address can only make a server unreachable, never fake the time.
- **Survives an empty battery**: `fake-hwclock` saves the time every hour and at shutdown, so the phone boots near the right time instead of 1970. Until the first sync, only the certificate date check is skipped; certificate signatures are always verified.
- **DNSCrypt waits for the clock**: `dnscrypt-proxy` starts after the first authenticated sync, and is restarted automatically if the network only comes up later.

Useful commands:

```sh
timedatectl                 # "System clock synchronized: yes"
chronyc sources             # NTS servers in use
chronyc -N authdata         # NTS status of each server
```

## Installation

1. Download the latest SirrOS image and its `.sha256` file from the [official website](https://sirr-os.github.io/). Images are hosted on GoFile because they are larger than GitHub's 2 GB release limit.
2. Verify the download: `sha256sum -c <image>.sha256`. Signed checksums on GitHub Releases are on the roadmap.
3. Flash it to your device's eMMC or an SD card with `dd` or Etcher.
4. Boot the device and follow the two-boot method.
5. Connect to a network. The clock is set automatically with authenticated time (NTS), and DNSCrypt starts once the time is correct.
6. Enjoy a privacy-centered mobile experience.

## Roadmap

### Completed

- [x] Initial release based on Mobian
- [x] GitHub Pages website
- [x] GitHub Actions to build images
- [x] Core privacy tools (Carburetor, torsocks, dnscrypt-proxy, proxychains, etc.)
- [x] Disk encryption support (cryptsetup/LUKS)
- [x] dnscrypt-proxy as the default system resolver
- [x] Network privacy defaults (MAC randomization, no DHCP hostname, no connectivity check)
- [x] nftables firewall enabled by default
- [x] [LUKS passphrase manager](https://github.com/Sirr-OS/sirrluks)
- [x] [AT command manager](https://github.com/Sirr-OS/sirrat)
- [x] [Duress PIN support in Phosh](https://github.com/Sirr-OS/phosh-pam-duress/)
- [x] Signed SirrOS apt repository
- [x] Automatic security updates (`unattended-upgrades`)
- [x] HTTPS for all Debian package sources
- [x] Authenticated time sync (NTS)
- [x] UART serial console disabled
- [x] Kernel hardening (sysctl and boot parameters)

### In Progress

- [ ] Signed image releases (SHA256SUMS signed with the SirrOS key, published on GitHub Releases)
- [ ] AppArmor enforced by default
- [ ] Browser hardening profiles
- [ ] GUI helper for DNSCrypt-proxy status
- [ ] SirrOS hardened kernel builds

## Contributing

Contributions, bug reports and feature requests are welcome. Fork the repository, make your changes and open a pull request.

## License

SirrOS is open-source software licensed under the GNU General Public License v3.0.

***

**Privacy is a right. Take it back — in your pocket.**
