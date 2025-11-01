# 📘 FTPDirector — Version History
**Environment:** `tgamdev01`  
**Maintainer:** *Khurram Subhani*  
**Start Date:** 2025-10-31

---

## 🧩 v2.1.0 — ✅ Baseline (Production Copy)
**Date:** 2025-10-31  
**Status:** ✔️ Active  
**Summary:**
- Fresh working copy imported from production environment.  
- Includes latest stable `ftpdirector.service` configuration.  
- Foundation for all subsequent bug fixes and enhancements.

---

## 🧩 v2.1.1 — ✅ Systemd Validation + Mock Mode Integration
**Date:** 2025-11-01  
**Status:** ✔️ Active  
**Tag:** `v2.1.1`  
**Author:** *Khurram Subhani*  
**Environment:** `tgamdev01`  
**Baseline:** `v2.1.0`

### 🔧 Summary
Systemd-validated release with proper service integration, directory permission alignment,  
and complete configuration refactor for mock-mode safety and logging stability.  
Fully operational under the `ftpdirector` account without dependency conflicts.

### 🚀 Key Enhancements
| Area | Description |
|:--|:--|
| **Systemd Integration** | Service file recreated under `/etc/systemd/system/ftpdirector.service` with correct SELinux label and mode `644`. Enabled successfully and confirmed via `systemctl status ftpdirector.service`. |
| **Logging Infrastructure** | `/var/log/FTPdirector` created with ownership `ftpdirector:ftpdirector` and mode `750`. Logging verified and active. |
| **Python Dependencies** | Installed and validated `pyinotify` (v0.9.6) for directory monitoring support. |
| **Directory Structure** | Verified `/opt/ftpdirector/FTPDIRECTOR_v2.1.1` ownership and added required `toSend` feed subdirectories. |
| **Configuration Update** | Added new `Config/dev.py` configuration file defining all mock feeds (`cp-National`, `cp_datafile`, `mathers`, `syncdix`, `prod_fip2`, `gpsqa3`) with `mockMode = True`. |
| **Logging Sanity** | Eliminated all “permission denied” and “missing feed” errors; directories auto-created on startup. |
| **System Validation** | Service runs continuously under systemd with correct permissions, mock mode enabled, and full logging verification. |

### 🧠 Verification Steps
```bash
sudo systemctl restart ftpdirector.service
sudo systemctl status ftpdirector.service
sudo tail -n 20 /var/log/FTPdirector/FTPDirector.log
```

**Expected log output:**
```
INFO - Producer started.
INFO - Consumer started.
INFO - Watching directory: /opt/ftpdirector
INFO - Ensured feed temp directory exists: ...
```

### 🪪 Notes
- This build runs in **DEV / MOCK mode** for safe testing (no live file transfers).  
- All required directories (`/opt/ftpdirector`, `/var/log/FTPdirector`, `/etc/systemd/system`) validated.  
- Prepares the foundation for v2.1.2 (Production mode enablement).  
- All files conform to standard ownership model: `ftpdirector:ftpdirector`.

**Signed-off-by:** Khurram Subhani  
**Date:** 2025-11-01 14:13 EDT  

---

<details>
<summary><span style="color:gray">🧩 v2.1.2 — Planned</span></summary>

**Focus:** Remove dependency on `send2print.sh`.  
**Goal:** Integrate print-transfer logic directly into `ftpdirector.py` for unified execution.

</details>

---

<details>
<summary><span style="color:gray">🧩 v2.1.3 — Planned</span></summary>

**Focus:** Remove dependency on `staffpix_transfer.sh`.  
**Goal:** Move logic back to centralized `ftpdirector.py` script.

</details>

---

<details>
<summary><span style="color:gray">🧩 v2.2.0 — Planned</span></summary>

**Focus:** Technical upgrade and structure refinement.  
**Goal:**  
- Refactor and modularize code components.  
- Implement enhanced error handling, transfer verification, and parallelism controls.  
- Introduce version-specific changelog tagging for precision documentation.

</details>

