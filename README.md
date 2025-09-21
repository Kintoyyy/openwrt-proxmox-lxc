# OpenWrt LXC Auto-Creation Script for Proxmox

This script automates the creation of an **OpenWrt LXC container** inside **Proxmox VE**.
It handles downloading the latest **stable** or **snapshot** OpenWrt rootfs, configuring networking, assigning storage, and optionally installing **LuCI** (web UI).

---

## ✨ Features

* Detects the **latest OpenWrt stable release** (or snapshot).
* Supports both **Stable** (manual version input allowed) and **Snapshot** (daily build) releases.
* Interactive selection of:

  * Storage pool
  * WAN/LAN network (bridges or physical devices)
  * Container ID, name, memory, CPU, storage size
  * LAN subnet and optional root password
* Auto-generates **WAN (DHCP)** and **LAN (static)** UCI config.
* Optional **LuCI installation** for snapshots.
* Protects against reusing container IDs or invalid inputs.
* Verifies and refreshes outdated snapshot templates (>1 day old).
* Provides a **summary + confirmation prompt** before creating the container.

---

## ⚙️ Requirements

Run this script **as root** on your Proxmox host.
Make sure these packages are installed:

```bash
apt update
apt install wget curl whiptail pve-container pve-manager bridge-utils bc
```

---

## 🚀 Quick Install

Run this one-liner on your **Proxmox host**:

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Kintoyyy/openwrt-proxmox-lxc/main/install.sh)"
```

---

## 📡 Network Configuration

* **WAN (eth0):** DHCP (IPv4 + DHCPv6)
* **LAN (eth1):** Static IP (default `192.168.0.1/24`, configurable)

> You must attach at least one interface (WAN or LAN) for networking.

---

## 🖥️ After Container Creation

* Enter container shell:

  ```bash
  pct exec <CTID> /bin/sh
  ```
* Check network config:

  ```bash
  uci show network
  ```
* Update packages:

  * Stable: `opkg update`
  * Snapshot: `apk update`
* Install LuCI:

  * Stable: `opkg install luci`
  * Snapshot: `apk add luci`

If LAN is configured, access LuCI via:
👉 `http://<LAN_IP>`

---

## 🔐 Password Management

* If you skipped root password, set it later:

  ```bash
  pct exec <CTID> passwd
  ```

---

## 📝 Defaults

* **Memory:** 256 MB
* **CPU Cores:** 2
* **Storage:** 0.5 GB
* **LAN Subnet:** `192.168.0.1/24`
* **Container:** Unprivileged, nesting enabled

Supported LAN prefixes: `/16`, `/22`, `/23`, `/24`.

---

## ⚠️ Limitations

* Only **x86\_64 OpenWrt** images are supported.
* Script requires `whiptail` (interactive menus).
* Snapshot rootfs uses `apk` instead of `opkg`.

---

## 🙏 Credits

This project is heavily inspired by [jaminmc/install\_openwrt\_proxmox.sh](https://gist.github.com/jaminmc/7e786a8947746439f7b8a8e2726e629d).
Big thanks to **jaminmc** for the original script idea.