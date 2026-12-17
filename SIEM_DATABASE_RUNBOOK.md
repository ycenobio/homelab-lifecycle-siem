# Runbook: MariaDB Security Data Lake & Database Activity Monitoring

## 1. Architecture Overview
- **Database Host:** Debian Trixie (`localhost` / `192.168.50.2`)
- **Databases:**
  - `homelab_siem`: Ingests and deduplicates Suricata IDS alerts (`suricata_alerts`) from `dc1` (`192.168.50.10`).
  - `lapd_crime`: Historical crime analytics dataset (`crime_data`, 1M+ rows) with `STR_TO_DATE()` normalization.
- **Database Activity Monitoring (DAM):** MariaDB `server_audit` plugin (`/etc/mysql/mariadb.conf.d/99-audit.cnf`) logging `CONNECT`, `QUERY_DDL`, and `QUERY_DML` events to `/var/lib/mysql/server_audit.log`.

---

## 2. Operational Commands

### Sync Live Suricata Alerts Into MariaDB
```bash
/home/yovanny/labs/ccna/sync-siem-logs
```

### Query Top Suricata Signatures
```bash
mysql -u yovanny -p'y0vanny1!' homelab_siem -e "
SELECT signature, severity, COUNT(*) AS total_hits, MAX(event_time) AS last_seen
FROM suricata_alerts
GROUP BY signature, severity
ORDER BY total_hits DESC;
"
```

### Inspect Failed Logins & Database Access (`server_audit.log`)
```bash
# View failed login attempts (Return Code 1045 = Access Denied, 1698 = Socket Auth Denied)
sudo grep "FAILED_CONNECT" /var/lib/mysql/server_audit.log | tail -n 15

# View all activity targeting lapd_crime
sudo grep "lapd_crime" /var/lib/mysql/server_audit.log | tail -n 15
```

---

## 3. National Crime Data Lake & Audit Platform (Scrum / ITIL Operations)
* **Last Updated:** 2026-12-13
* **Status:** Sprint 1 & Sprint 2 Complete (Sprint 3 Remote HTTPS Tunnel Pending)
* **Database:** `national_crime_lake` (`incidents`: ~1.09M rows across Los Angeles, Chicago, New York, Seattle, Austin; `access_audit_log`)
* **Service Account:** `crime_app@localhost` (Least-privilege `SELECT, INSERT, UPDATE`)
* **Application Path:** `/home/yovanny/projects/crime-lake/app.py` (Port `5050`)

### Service Control Commands (Start / Stop / Status)
```bash
# Start web application in background
nohup python3 /home/yovanny/projects/crime-lake/app.py > /home/yovanny/projects/crime-lake/flask.log 2>&1 &

# Check running status & logs
pgrep -fa "crime-lake/app.py" && tail -n 10 /home/yovanny/projects/crime-lake/flask.log

# Stop web application
pkill -f "crime-lake/app.py" && pgrep -fa "crime-lake/app.py" || echo "Web app stopped."
```

### Multi-City ETL Ingestion Commands
```bash
# Pull latest records from Chicago, Seattle, and Austin
python3 /home/yovanny/projects/crime-lake/ingest_cities.py

# Pull paginated records from New York City
python3 /home/yovanny/projects/crime-lake/ingest_nyc.py
```

### Audit & Verification Queries
```bash
# Verify multi-city record counts
sudo mariadb -e "SELECT city, state_code, COUNT(*) AS total_rows, MIN(date_occ) AS earliest, MAX(date_occ) AS latest FROM national_crime_lake.incidents GROUP BY city, state_code ORDER BY total_rows DESC;"

# Inspect recent web/mobile visitor & query audit logs
sudo mariadb -e "SELECT event_time, username, client_ip, device_type, endpoint, query_params, rows_returned, response_status FROM national_crime_lake.access_audit_log ORDER BY audit_id DESC LIMIT 20;"
```

---

## Sprint 6: Linux Host-Based Intrusion & Privilege Escalation Detection (`journald` -> `dc1`)
- **Date Completed:** 2026-12-16
- **Architecture:**
  - **Sensor (`debian`):** `/opt/linux-auth-forwarder/auth_forwarder.py` managed by `linux-auth-forwarder.service` (`User=root`).
  - **Log Source:** Debian Trixie native `systemd-journald` (`journalctl -f -n 0 -o cat SYSLOG_IDENTIFIER=sudo SYSLOG_IDENTIFIER=sshd`), avoiding `rsyslog` disk overhead on 8 GB RAM hardware.
  - **Transport:** Normalized JSON over `UDP/5514` (`"app": "linux_auth"`, `"endpoint": "journald"`) to `dc1` (`192.168.50.10`).
- **SIEM Detection Rules (`/opt/crime-lake-siem/siem_detector.py` on `dc1`):**
  - `SSH_BRUTE_FORCE` (`CRITICAL`): `>= 5` `SSH_FAILED_LOGIN` or `SSH_INVALID_USER` events from the same `src_ip` within `60s` -> triggers `execute_soar_containment(src_ip)` (`CONTAINED_WITH_15M_TTL`).
  - `SUDO_PRIV_ESCALATION` (`HIGH`): Immediate alert on `SUDO_AUTH_FAILURE`, `SUDO_NOT_IN_SUDOERS`, or `SUDO_ROOT_SHELL` (`/bin/bash`, `/bin/sh`, `/usr/bin/su`).
- **Operations & Verification Commands:**
  - Check forwarder status on `debian`: `sudo systemctl status linux-auth-forwarder.service`
  - Trigger `SUDO_PRIV_ESCALATION` smoke test: `sudo /bin/bash -c "id" > /dev/null`
  - Inspect alerts on `dc1`: `ssh yovanny@192.168.50.10 "tail -n 5 /opt/crime-lake-siem/alerts.log"`

---

## Sprint 7: Suricata IDS + Custom SIEM Cross-Source Correlation (`eve.json` -> `siem_detector.py`)
- **Date Completed:** 2026-12-16
- **Architecture:**
  - **Least-Privilege Log Access:** Added `yovanny` (`crime-lake-siem.service` user) to the `evebox` group on `dc1` (`sudo usermod -aG evebox yovanny`) to read `/var/log/suricata/eve.json` (`0640 root:evebox`) without running the SIEM engine as `root`.
  - **Real-Time Inode-Safe Tailer:** Background thread (`tail_suricata_eve`) inside `/opt/crime-lake-siem/siem_detector.py` seeks to EOF, survives Suricata log rotation, logs `"app": "suricata_ids"` to `events.json`, and emits `SURICATA_IDS_ALERT` (`HIGH` for severity `<= 2`, `MEDIUM` for `>= 3`).
  - **Safety Allowlist:** `TRUSTED_IPS` (`127.0.0.1`, `192.168.50.2`, `192.168.50.10`, `10.0.0.226`) prevents accidental self-containment during lab testing.
- **Cross-Source Correlation Rule:**
  - `MULTI_VECTOR_INTRUSION` (`CRITICAL`): Correlates any Suricata IDS alert + any authentication failure (`web 401`, Windows `4625`, or Linux `SSH_FAILED_LOGIN`/`SSH_INVALID_USER`) from the same `src_ip` within `300s` (5 minutes) -> triggers `execute_soar_containment(src_ip)` (`CONTAINED_WITH_15M_TTL`).

---

## Sprint 8: Automated ITIL Post-Incident RCA & Timeline Generator (`rca_generator.py`)
- **Date Completed:** 2026-12-17
- **Architecture:**
  - **RCA Engine (`/opt/crime-lake-siem/rca_generator.py`):** Sweeps `events.json`, `audit.json`, `alerts.log`, and `soar_actions.log` for all records matching the contained attacker IP, reconstructs a chronological timeline, maps MITRE ATT&CK techniques, and outputs `/opt/crime-lake-siem/incidents/incident_<YYYYMMDD_HHMMSS>_<ip>.md`.
  - **SOAR Hook:** Triggered asynchronously (`sleep 0.5 && python3 /opt/crime-lake-siem/rca_generator.py <target_ip>`) inside `execute_soar_containment()` in `siem_detector.py` whenever containment succeeds (`CONTAINED_WITH_15M_TTL`).
- **Operations & Verification:**
  - Manual report generation: `python3 /opt/crime-lake-siem/rca_generator.py <attacker_ip>`
  - View generated reports on `dc1`: `ls -lh /opt/crime-lake-siem/incidents/`

---

## Sprint 9: Cross-Jurisdiction Public Missing-Persons Intelligence Module (`national_crime_lake`)
- **Date Completed:** 2026-12-17
- **Governance & Compliance Controls:**
  - Ingests strictly authorized public records (`https://api.fbi.gov/wanted/v1/list?poster_classification=missing`); zero restricted CJIS/NCIC/LEADS data.
  - Composite deduplication (`UNIQUE KEY uk_agency_case (source_agency, external_case_id)`) + automated lifecycle purge (`DELETE ... WHERE last_verified_at < sync_ts`) removes resolved cases promptly.
  - Protected by `@login_required()` RBAC, parameterized SQL, `markupsafe.escape` XSS sanitization, and `log_audit()` SIEM telemetry on `/missing-persons`.
- **Automated Daily Lifecycle Sync (`systemd` Timer):**
  - Service & Timer: `/etc/systemd/system/missing-persons-sync.service` + `missing-persons-sync.timer` (`OnCalendar=daily`, `RandomizedDelaySec=15m`, `Persistent=true`).
  - Manual sync trigger: `sudo systemctl start missing-persons-sync.service`
  - Check timer schedule: `systemctl list-timers missing-persons-sync.timer`
