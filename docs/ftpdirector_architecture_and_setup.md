# 📘 FTPDirector — System Setup Log
**Environment:** `tgamdev01`  
**Purpose:** Establish a fresh baseline identical to production configuration  
**Maintainer:** *Khurram Subhani*  
**Initial Date:** 2025-10-31  

---

## 🧭 Project Overview & Plan

### 🎯 Objective
This project establishes a **fresh standalone Git-managed version** of FTPDirector located at `/opt/ftpdirector`, cloned directly from the current production environment.  
The objective is to **preserve production behavior**, fix existing issues, and progressively shape the codebase into a modular, maintainable application.

### 🧩 Repository Structure Philosophy
| Type | Purpose | Notes |
|------|----------|-------|
| `/opt/ftpdirector` | Primary working repository | Owned by `ftpdirector:newsfeeds` |
| `~/bintools/projects/ftpdirector` | Read-only reference archive | Contains older experimental builds |
| `/var/log/ftpdirector` | Centralized logs | Securely owned by service user |

### 🧠 Documentation Breakdown
| File | Purpose |
|------|----------|
| `ftpdirector_setup_log.md` | System-level setup, environment creation, and administrative actions *(this file)* |
| `version_history.md` | Tracks version numbers, bug fixes, and change summaries |
| `architecture_design.md` | Discussion document for architecture, design evolution, and structural planning |

Each document serves a distinct function — **no overlap**.  
All code modifications and release notes will live in `version_history.md`, while architectural discussions and design experiments will be captured in `architecture_design.md`.

---

## 🔄 Version Roadmap

| Version | Focus | Description |
|----------|--------|-------------|
| **v2.1.0** | Baseline | Fresh working copy directly from production |
| **v2.1.1** | Fix | Resolve application slowness and halting caused by `test.txt` log overload |
| **v2.1.2** | Fix | Eliminate dependency on `send2print.sh` and re-integrate logic into `ftpdirector.py` |
| **v2.1.3** | Fix | Same approach as above for `staffpix_transfer.sh` |
| **v2.2.0+** | Enhancement | Begin the *molding phase* — code restructuring, modularization, and scalability improvements |

---

## 🧩 Section 1 — Account & Group Setup
```bash
sudo groupadd -g 1002 newsfeeds
sudo groupadd -g 1019 ftpdirector
sudo groupadd -g 1007 send2print
sudo groupadd -g 1015 datafeeds
sudo groupadd -g 1020 sftpusers
sudo useradd -u 1004 -g newsfeeds -G sftpusers,send2print,datafeeds,ftpdirector -d /opt/ftpdirector -s /sbin/nologin ftpdirector
```

**Verification:**
```bash
id ftpdirector
# uid=1004(ftpdirector) gid=1002(newsfeeds) groups=1002(newsfeeds),1019(ftpdirector),1007(send2print),1015(datafeeds),1020(sftpusers)
```

---

## 🧩 Section 2 — Directory & Permissions Setup
```bash
sudo mkdir -p /opt/ftpdirector
sudo chown -R ftpdirector:newsfeeds /opt/ftpdirector
sudo chmod -R 750 /opt/ftpdirector

sudo mkdir -p /var/log/ftpdirector
sudo chown -R ftpdirector:newsfeeds /var/log/ftpdirector
sudo chmod 750 /var/log/ftpdirector
```

---

## 🧩 Section 3 — Next Planned Step
Initialize Git repository under the `ftpdirector` user:
```bash
cd /opt/ftpdirector
sudo -u ftpdirector git init
```

---

## 🧾 Notes
- UID/GID mappings replicate production (`prodsftpext01`).  
- The `/opt/ftpdirector` repository will serve as the *authoritative* environment for all future versions.  
- Each subsequent milestone will be committed and versioned under the `ftpdirector` user.  


### 🧾 File Ownership and Permissions Model (as of 2025-10-31)

**Objective:**  
Maintain a secure and production-aligned ownership model where core application assets are isolated under the service account, while shared feed directories remain accessible to other systems that exchange data with FTPDirector.

---

#### **User and Group Context**
| Element | Value |
|----------|--------|
| User | `ftpdirector` (UID 1004) |
| Primary Group | `newsfeeds` |
| Supplementary Groups | `sftpusers`, `send2print`, `stg-send2print`, `dev-send2print`, `datafeeds`, `ftpdirector` |

This mirrors the production environment to ensure seamless interoperability between development and live systems.

---

#### **Ownership Policy**

| Path | Owner | Group | Purpose |
|------|--------|--------|----------|
| `/opt/ftpdirector` | `ftpdirector` | `ftpdirector` | Main application and configuration area — restricted to service user. |
| `/opt/ftpdirector/docs` | `ftpdirector` | `ftpdirector` | Project documentation, not shared. |
| `/var/log/ftpdirector` | `ftpdirector` | `ftpdirector` | Application log directory — isolated from shared groups. |
| `/opt/ftpdirector/toSend` | `ftpdirector` | `newsfeeds` | Shared drop zone for feed transfers and SFTP users. |
| `/opt/ftpdirector/toSend/*` | `ftpdirector` | `newsfeeds` | Subdirectories and files retain shared access rights. |

---

#### **Rationale**
- **Isolation:** Core application components remain owned by the service, protecting integrity of the executable and configuration base.  
- **Collaboration:** `newsfeeds` group ownership for `toSend` enables interoperability with external ingestion, print, and datafeed systems.  
- **Security:** Controlled permissions prevent non-service users from modifying critical application or log data.  
- **Parity:** Mirrors production server behavior for accurate testing and deployment alignment.


