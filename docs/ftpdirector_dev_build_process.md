# 📘 FTPDirector — Development Build Process Log
**Environment:** `tgamdev01`  
**Maintainer:** *Khurram Subhani*  
**Start Date:** 2025-10-31  

---

## 🧱 Phase 1 — Fresh Baseline Creation
- Created new repo under `/opt/ftpdirector`
- Established dedicated `ftpdirector` system user and matching groups  
- Set up `/var/log/ftpdirector`  
- Created folder structure under `/opt/ftpdirector`
- Added first documentation file (`ftpdirector_architecture_and_setup.md`)
- Initialized Git repo and tagged baseline `v2.1.0`

---

## 🧱 Phase 2 — Production Import
- Imported production copy (manual tgz extraction from `/tmp`)
- Verified structure and ownership
- Confirmed all files now owned by `ftpdirector:newsfeeds`
- Awaiting commit after inspection of untracked files

---

## 🧩 Notes
This document will serve as a **running build log** for the FTPDirector project.  
Each future development phase (v2.1.1 → v2.2.0+) will be recorded here, describing changes, reasoning, and decisions step by step.

