# Hybrid Home Lab Lifecycle & SIEM Ingestion Pipeline

Deterministic Bash orchestration and event-driven telemetry collection for a hybrid home lab environment running **KVM/libvirt** on Debian alongside a bare-metal **Raspberry Pi 4 (ARM64) Samba Active Directory Domain Controller & Suricata IDS sensor**.

![Hybrid Home Lab Architecture](docs/architecture.png)

## Architecture Overview

| Node / Layer | Platform | Role & Services |
| :--- | :--- | :--- |
| **Hypervisor & SIEM Host** | Debian Trixie (`libvirt`/`KVM`) | Hosts guest VMs (`qemu:///system`), routes isolated subnet traffic via IPv4 forwarding, runs `systemd` user timers, and stores deduplicated alerts in **MariaDB (`homelab_siem`)**. |
| **Isolated Lab Network** | `ad-isolated-network` (`10.10.10.0/24`) | Private virtual bridge managed by `libvirt` + `dnsmasq` DHCP. |
| **Domain & IDS Sensor** | Raspberry Pi 4 ARM64 (`dc1.corp.internal`) | Runs **Samba Active Directory DC**, **Suricata IDS** (`/var/log/suricata/eve.json`), and **EveBox** web UI (`:5636`). |
| **Guest Workloads** | `win2k22` & `Debian-Automation-Gateway` | Windows Server 2022 domain member (static IP) and Linux automation/gateway node (DHCP). |

---

## Key Components

### 1. Deterministic Lifecycle Manager (`scripts/verify-lab`)
Replaces manual multi-terminal startup and teardown routines with a single idempotent CLI tool:
* **Host & Network Validation:** Verifies `/proc/sys/net/ipv4/ip_forward`, ICMP reachability to `dc1`, and Active Directory SRV DNS resolution (`_ldap._tcp.corp.internal`).
* **Non-Interactive Service Probes:** Executes `BatchMode=yes` SSH checks against `dc1` to confirm `samba-ad-dc`, `suricata`, `evebox`, and upstream WAN connectivity.
* **KVM Domain & Console Orchestration:** Boots `win2k22` and `Debian-Automation-Gateway` under `qemu:///system`, enumerates active `dnsmasq` DHCP leases, and launches `virt-viewer` detached in the background (`--viewer`).
* **Atomic Graceful Teardown (`--stop`):** Pauses `sync-siem-logs.timer` to avoid race conditions, executes a final synchronous SIEM log flush, sends ACPI shutdown signals to active KVM guests with a 60-second `domstate` polling loop, and powers off `dc1`.

### 2. Event-Driven SIEM Ingestion (`systemd/`)
* **`sync-siem-logs.timer`:** Triggers `sync-siem-logs.service` 2 minutes after boot and every 5 minutes while the lab is active (`OnUnitActiveSec=5min`).
* **`sync-siem-logs.service`:** Runs as a `oneshot` user unit, pulling Suricata alert records over SSH into MariaDB (`homelab_siem`) with execution telemetry logged to `journald`.

### 3. Least-Privilege Sensor Access (`sudoers/suricata-logs`)
* Scopes `NOPASSWD` sudo rules on `dc1` strictly to `cat`, `grep`, and `jq` against `/var/log/suricata/eve.json`, allowing non-interactive background SSH collection without `ssh -t` TTY allocation or broad root privileges.

---

## Quick Setup

### 1. Hypervisor Permissions & Default URI
```bash
sudo usermod -aG libvirt \$USER
echo 'export LIBVIRT_DEFAULT_URI="qemu:///system"' >> ~/.bashrc
source ~/.bashrc
```

### 2. Install `verify-lab` & Shell Aliases
```bash
sudo cp scripts/verify-lab /usr/local/bin/verify-lab
sudo chmod +x /usr/local/bin/verify-lab

cat << 'ALIASES' >> ~/.bashrc
alias lab-up='verify-lab --start --viewer && xdg-open http://192.168.50.10:5636 >/dev/null 2>&1 &'
alias lab-down='verify-lab --stop'
alias lab-siem='/usr/local/bin/sync-siem-logs'
ALIASES
source ~/.bashrc
```

### 3. Enable `systemd` User Timer
```bash
mkdir -p ~/.config/systemd/user
cp systemd/sync-siem-logs.* ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now sync-siem-logs.timer
```

---

## Daily Usage

| Command | Description |
| :--- | :--- |
| `lab-up` | Boots KVM guests, validates AD/Suricata/EveBox, starts the 5-min SIEM timer, displays DHCP leases, opens `win2k22` console, and launches EveBox UI. |
| `verify-lab` | Runs non-destructive health checks across host, `dc1`, KVM networks, and DHCP leases. |
| `lab-down` | Pauses the SIEM timer, performs a final log sync into MariaDB, and gracefully shuts down all VMs and `dc1`. |
