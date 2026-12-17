# Homelab Security Engineering, SIEM/SOAR & Data Governance Platform

An end-to-end security engineering, threat detection, and data-governance architecture built across **9 iterative ITIL 4 sprints** on lean Linux + Raspberry Pi hardware.

## Architecture Highlights (Sprints 1–9)
- **Multi-Jurisdiction Data Lake & Governance:** Normalized 1.09M+ public crime records and live **FBI Public Missing-Persons API** feeds into MariaDB (`national_crime_lake`) with composite deduplication and automated lifecycle purging of resolved cases.
- **RBAC Web Portal:** Python/Flask portal enforcing `admin`/`analyst` RBAC, parameterized SQL, XSS output escaping, and MariaDB + SIEM audit logging.
- **Multi-Source Telemetry & Correlation:** Streams web audit logs, Linux `systemd-journald` (`sshd`/`sudo`), Windows Server 2022 AD Security events (`4625`, `4720`, `4728`), and Suricata IDS `eve.json` alerts into a custom Python correlation engine (`MULTI_VECTOR_INTRUSION`).
- **Automated SOAR & ITIL RCA:** Executes forced-command Ed25519 SSH containment (`UFW` + `LIBVIRT_FWI` with self-healing 15-minute TTL) and auto-generates MITRE ATT&CK **ITIL Post-Incident RCA Markdown Reports**.

## System Architecture
```mermaid
flowchart TB
    subgraph External["Authorized Public Data Feeds"]
        FBI["FBI Missing Persons API & Municipal Open Data"]
    end
    subgraph Host["Debian Workstation & KVM Hypervisor"]
        ETL["ETL Pipeline<br/>(Deduplication & Lifecycle Purge)"]
        DB[("MariaDB Data Lake<br/>1.09M+ Incidents | Missing Persons | Audit Log")]
        Portal["RBAC Flask Portal (:5050)<br/>Admin/Analyst Auth • Parameterized SQL"]
        HIDS["Linux HIDS Forwarder<br/>(systemd-journald: sshd & sudo)"]
        FW["Host Firewall & Bridge Quarantine<br/>(UFW + LIBVIRT_FWI • 900s TTL)"]
    end
    subgraph Guest["Windows Server 2022 AD"]
        AD["Windows Security Logs<br/>(Event IDs 4625, 4720, 4728)"]
    end
    subgraph Pi["Raspberry Pi SIEM / SOAR Node"]
        Suricata["Suricata IDS<br/>(eve.json Real-Time Tailer)"]
        SIEM["Custom Python SIEM Engine<br/>(Cross-Source 5m Correlation)"]
        SOAR["SOAR Active Response<br/>(Forced-Command Ed25519 SSH)"]
        RCA["ITIL Post-Incident RCA Generator<br/>(MITRE ATT&CK Markdown Timeline)"]
    end
    FBI -->|HTTPS JSON| ETL
    ETL -->|Upsert & Purge| DB
    Portal <-->|SQL Queries & Audit| DB
    Portal -->|App Telemetry UDP/5514| SIEM
    HIDS -->|Auth & Sudo JSON UDP/5514| SIEM
    AD -->|AD Security JSON UDP/5514| SIEM
    Suricata -->|IDS Alerts| SIEM
    SIEM -->|CRITICAL Trigger| SOAR
    SOAR -->|Forced-Command SSH| FW
    SOAR -->|Post-Containment Hook| RCA
```
