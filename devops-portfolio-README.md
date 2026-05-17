<div align="center">

# ⚙️ DevOps Portfolio

**Automating infrastructure. Eliminating toil. Building systems that heal themselves.**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin)](https://linkedin.com/in/YOUR_LINKEDIN)
[![GitHub](https://img.shields.io/badge/GitHub-sal--demon-181717?style=for-the-badge&logo=github)](https://github.com/sal-demon)

</div>

---

## 🛠️ Tech Stack

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![ArgoCD](https://img.shields.io/badge/ArgoCD-EF7B4D?style=flat-square&logo=argo&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

</div>

---

## 📦 Projects

---

### 🔁 Distributed Batch Pipeline
> *From a monolithic bash script to a production-grade distributed system*

**The problem:** Sequential pipelines are slow and fragile. One crash = restart from zero. One machine = no parallelism.

**What I built:** A multi-stage batch pipeline with enterprise-grade crash recovery, parallel processing across 100 threads, and automatic cloud upload — orchestrated entirely from CLI.

```
links.txt → [Node.js Scraper] → Raw JSON → [Python Extractor] → Structured Data → [MEGA Upload]
               ↑ Resume state       ↑ 100-thread parallel         ↑ Timestamped folder
```

**Key engineering decisions:**
- `tracking.json` — application-level state so any crash resumes from exact last position
- `ThreadPoolExecutor(100)` — file-level + post-level parallelism, not just sequential loops  
- 17-min cooldown between batch runs — built-in rate limit safety, no external tool needed
- Auto-organizer — loose files detected and routed to correct module automatically

**Results:**

| Metric | Value |
|--------|-------|
| Parallel threads | 100 (files) × 100 (posts) |
| Crash recovery | Zero data loss — resumes mid-run |
| Batch automation | 43 chunks, fully unattended |
| Cloud sync | Auto-upload with timestamp folders |

**Roadmap:** Docker → GitHub Actions CI/CD → Terraform IaC → Kubernetes Indexed Jobs + ArgoCD

[![Repo](https://img.shields.io/badge/View_Repo-181717?style=for-the-badge&logo=github)](https://github.com/sal-demon/distributed-batch-pipeline)

---

### 🐳 Stage 2 — Docker (Coming Soon)
> *Containerizing a multi-runtime pipeline (Node.js + Python + Bash) into one portable image*

**Challenge:** Three runtimes, one app — how do you ship it without "works on my machine"?

**Plan:** Multi-stage Dockerfile — builder stage (Node) + runtime stage (Python) + entrypoint (Bash orchestrator). Image versioned and pushed via GitHub Actions.

[![Status](https://img.shields.io/badge/Status-In_Progress-yellow?style=flat-square)]()

---

### ⚙️ Stage 3 — CI/CD with GitHub Actions (Coming Soon)
> *Push to main → tests run → image builds → registry updated. Zero human in the loop.*

[![Status](https://img.shields.io/badge/Status-Planned-lightgrey?style=flat-square)]()

---

### 🏗️ Stage 4 — Terraform IaC (Coming Soon)
> *Infrastructure as code. `terraform apply` = entire stack in 90 seconds. Reproducible, versioned, auditable.*

[![Status](https://img.shields.io/badge/Status-Planned-lightgrey?style=flat-square)]()

---

### ☸️ Stage 5 — Kubernetes + ArgoCD + GitOps (Coming Soon)
> *K8s Indexed Jobs: 3 pods run in parallel, each owns a shard of the input. Pod crash? Only that shard restarts. ArgoCD keeps cluster state synced to Git.*

[![Status](https://img.shields.io/badge/Status-Planned-lightgrey?style=flat-square)]()

---

## 📈 Build Progress

```
[✅] Stage 1 — Bash orchestration + Python ETL + crash recovery
[⏳] Stage 2 — Docker multi-stage containerization
[ ] Stage 3 — GitHub Actions CI/CD
[ ] Stage 4 — Terraform IaC + remote state
[ ] Stage 5 — Kubernetes Indexed Jobs + ArgoCD + Prometheus
```

---

## 🧠 Engineering Philosophy

- **Design for failure first** — every system will crash; what matters is recovery
- **Infrastructure is code** — if it's not in Git, it doesn't exist
- **Automation over heroics** — the best ops engineer is the one whose systems run without them
- **Observability before scale** — you can't fix what you can't see

---

<div align="center">

*Open to remote DevOps roles and freelance infrastructure projects.*  
**DM on LinkedIn if your pipeline is slow, manual, or fragile.**

</div>
