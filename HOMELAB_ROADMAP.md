# Homelab Security Engineering Roadmap & ITIL Backlog
**Maintainer:** Yovanny Cenobio  
**Guiding Principles (ITIL 4):** Start where you are • Progress iteratively with feedback • Keep it simple and practical • Optimize and automate  
**Primary Goal:** Reinforce CompTIA Security+ (SY0-701) & Infrastructure/Detection Security Engineer skills on lean hardware (`8 GB` -> `16 GB` RAM upgrade planned).

---

## Completed Milestones (Sprints 1–6)
- [x] **Sprint 1 — Multi-City Crime Data Lake:** Normalized 1.09M+ public records across 5 U.S. jurisdictions into MariaDB (`national_crime_lake`) with composite deduplication.
- [x] **Sprint 2 — RBAC Portal & Audit Telemetry:** Built Python/Flask query portal with `admin`/`analyst` RBAC, parameterized SQL, and MariaDB `access_audit_log`.
- [x] **Sprint 3 — Zero-Trust Mesh & SIEM Pipeline:** Deployed Tailscale WireGuard access (`100.110.124.79`) and UDP/5514 JSON log streaming to Raspberry Pi SIEM (`dc1` / `192.168.50.10`).
- [x] **Sprint 4 — Automated SOAR Containment:** Built forced-command SSH (`id_ed25519_soar`) + `soar-block-ip` active response (`UFW` block on `TCP/5050`) with strict IPv4 validation and safety allowlists.
- [x] **Sprint 5 — Windows AD Telemetry, Bridge Quarantine & 15m TTL Recovery:** Streamed Windows Security Event IDs (`4625`, `4720`, `4728`) from `WIN2K22-SRV` (`10.10.10.75`), added `LIBVIRT_FWI` VM quarantine, and implemented 15-minute (`900s`) self-healing TTL auto-unblocking.
- [x] **Sprint 6 — Linux Host-Based Intrusion & Privilege Escalation Detection (`journald` -> `dc1`):** Deployed `linux-auth-forwarder.service` on Debian Trixie streaming `sudo`/`sshd` events over UDP/5514 to `siem_detector.py` (`SUDO_PRIV_ESCALATION` HIGH alert + `SSH_BRUTE_FORCE` CRITICAL auto-containment).

---

## Queued Backlog (Next Projects)

### [x] Sprint 7 (Project B): Suricata IDS + Custom SIEM Cross-Source Correlation (`eve.json` -> `siem_detector.py`)
- **Objective:** Tail `/var/log/suricata/eve.json` (`alert` events) on `dc1` (`192.168.50.10`) and correlate network IDS signatures (e.g., port scans or SQLi/XSS payloads) with host/application/AD logs.
- **Planned Detection Rule:**
  - `MULTI_VECTOR_INTRUSION` (`CRITICAL`): Trigger automated SOAR containment when the same source IP fires both a Suricata IDS alert and an application/AD/SSH authentication failure within 5 minutes.
- **Security+ (SY0-701) Alignment:** Multi-source SIEM correlation, false-positive reduction, and IDS/IPS integration.

### [x] Sprint 8 (Project C): Automated ITIL Post-Incident RCA ### Sprint 8 (Project C): Automated ITIL Post-Incident RCA & Timeline Generator Timeline Generator
- **Objective:** Trigger a Python reporting script whenever `soar-block-ip` executes containment to correlate all matching events for the attacker IP across `audit.json`, `events.json`, `alerts.log`, and `soar_actions.log`.
- **Deliverable:** Auto-generated Markdown **ITIL Incident & Root Cause Analysis (RCA) Report** (`incident_<timestamp>_<ip>.md`).
- **Security+ (SY0-701) Alignment:** NIST Incident Response lifecycle (Post-Incident Activity / Lessons Learned) & ITIL Incident Management.

### [x] Sprint 9 (Project D): Cross-Jurisdiction Public Missing-Persons Intelligence Module (`national_crime_lake`)
- **Objective:** Consolidate fragmented, publicly published missing-person bulletins across municipal/state/federal open portals (e.g., FBI Wanted/Missing API, Illinois & regional open-data feeds) into a normalized `missing_persons` table in `national_crime_lake` to eliminate cross-jurisdiction visibility delays.
- **Compliance & Data Governance Guardrails:**
  - Ingest **strictly authorized public records** (zero restricted CJIS/NCIC/LEADS data, zero unverified social-media posts or sensitive PII).
  - Implement automated status-sync/purge logic so resolved cases (`found`/`closed`) are promptly removed or updated.
  - Enforce RBAC (`analyst`/`admin`), parameterized queries, and SIEM `DATA_SCRAPING_BURST` monitoring on all searches.
- **Security+ (SY0-701) Alignment:** Data classification, PII minimization, lifecycle retention/purging, and RBAC auditability.

---

## Hardware Upgrade Milestone
- [ ] **RAM Expansion (`8 GB` -> `16 GB` DDR3L-1600 SO-DIMM):** Install second 8 GB module (`M471B1G73EB0-YK0`) in HP EliteBook 850 G2 to enable dual-channel memory mode and eliminate SSD swap pressure during concurrent VM + SIEM workloads.
