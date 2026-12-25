# DevOps Infrastructure Automation (Project One)

Automated, modular DevOps infrastructure built with **Ansible**, **Docker Compose**, **Nginx**, and **Certbot**, designed to deploy locally on **VMware Workstation (Ubuntu Server 24.04 LTS)** and migrate cleanly to **AWS EC2**.

## Target Architecture (Aligned with Assignment Specification)

Orchestrated from the local **WSL2 Ubuntu Ansible control node** across three Ubuntu Server 24.04 LTS machines:

| Machine | Hostname | Local Static IP (`VMnet8`) | Initial RAM Allocation | Host Software | Containerized Services |
| :--- | :--- | :--- | :---: | :--- | :--- |
| **Machine 01** | `vm01-cicd` | `192.168.159.101` | 3 GB (+2 GB swap) | OhMyZsh, Docker & Compose v2, `glab` *(or GitLab server — pending teacher confirmation)*, Ansible, **Nginx & Certbot (centralized proxy)** | **Jenkins** (custom container able to run `docker`, `docker compose`, `glab`, `ansible`), **Portainer** |
| **Machine 02** | `vm02-vpn` | `192.168.159.102` | 2 GB (+2 GB swap) | OhMyZsh, Docker & Compose v2 | **OpenVPN**, **Portainer** |
| **Machine 03** | `vm03-repo` | `192.168.159.103` | 5 GB (+2 GB swap) | OhMyZsh, Docker & Compose v2 | **SonarQube** (+ PostgreSQL), **Nexus Repository Manager** (Docker hosted repo on `docker-blob` & Helm hosted repo on `helm-blob`), **Portainer** |

> **Key Architectural Decisions:**
> - **Core Scope:** All three machines — **CI/CD (Machine 01)**, **VPN / OpenVPN (Machine 02)**, and **Repository & Code Quality (Machine 03)** — are core requirements.
> - **Centralized HTTPS Routing (Machine 01 Nginx + Certbot):** `jenkins.<domain>`, `sonar.<domain>` (upstream `192.168.159.103:9000`), and `nexus.<domain>` (upstream `192.168.159.103:8081`). Local testing uses local HTTPS; real certificates plan **DNS-01** after verifying Namecheap DNS API & Certbot plugin compatibility. **No public exposure of VMware VMs without explicit approval.**
> - **GitLab Scope (Pending Teacher Confirmation):** Both **GitLab self-hosted server** and **`glab` CLI** are documented in [docs/phase-1-infrastructure-plan.md](docs/phase-1-infrastructure-plan.md) until confirmed.
> - **16 GB Host Safety:** Combined allocations total 10 GB, so local work uses **sequential deployment and strict service-level memory limits** (do not assume all services run simultaneously without empirical testing).
> - **Cloud Reuse & Playbooks:** Local (`inventories/local`) and future AWS (`inventories/aws`) share reusable roles under `roles/`, with both **Setup Infra** and **Destroy/Reset Infra** playbooks.

## Repository Structure

```text
.
├── .github/            # CI workflows (ansible-lint, yamllint, syntax checks)
├── docker/             # Version-pinned Docker Compose files & custom Dockerfiles
├── docs/               # Phase-by-phase architecture, provisioning & runbooks
├── inventories/
│   ├── local/          # Local VMware Workstation inventory & group_vars
│   └── aws/            # Future AWS EC2 inventory & group_vars
├── playbooks/          # Setup, verification, backup, and safe reset playbooks
├── roles/              # Reusable, idempotent Ansible roles
├── scripts/            # Helper & validation scripts
└── templates/          # Shared Jinja2 templates (Nginx, Netplan, etc.)
```

## Implementation Phases

- [x] **Phase 1:** Environment inspection, repository scaffold & VM01 provisioning plan ([docs/phase-1-infrastructure-plan.md](docs/phase-1-infrastructure-plan.md))
- [ ] **Phase 2:** Create Machine 01 (`vm01-cicd`), configure static networking & SSH key authentication
- [ ] **Phase 3:** Configure WSL Ubuntu control node (Ansible) & verify connectivity
- [ ] **Phase 4:** Create Machine 02 (`vm02-vpn`) & Machine 03 (`vm03-repo`)
- [ ] **Phase 5:** Build reusable Ansible roles & deploy services sequentially (Jenkins custom image, OpenVPN, SonarQube, Nexus + `docker-blob`/`helm-blob`)
- [ ] **Phase 6:** Configure centralized Nginx reverse proxy & HTTPS (local TLS first, then DNS-01 Certbot after Namecheap compatibility check)
- [ ] **Phase 7:** Validation scripts, backup/recovery & safe destroy/reset playbooks
- [ ] **Phase 8:** AWS EC2 migration readiness & GitHub Actions linting
