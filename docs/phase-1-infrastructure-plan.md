# Phase 1: Local Infrastructure Preparation & VM01 Provisioning Plan

## 1. Host Environment Audit

| Component | Detected Value | Operational Impact |
| :--- | :--- | :--- |
| **Host OS** | Windows 11 Home Single Language (Build 26300) | Host hypervisor + WSL2 control node |
| **CPU** | AMD Ryzen 5 7535HS (6 cores / 12 threads) | Sufficient for 3 lightweight VMs |
| **RAM** | 15.32 GB total (~1 GB free while Docker Desktop runs) | **Critical constraint** — see Memory Optimization below |
| **Disk** | `C:` 255.88 GB free / `D:` 351.01 GB free | Store VMs on `D:\VMs\` to keep `C:` clean |
| **VMware** | VMware Workstation installed | `VMnet8` (NAT): `192.168.159.1/24`, `VMnet1` (Host-Only): `192.168.166.1/24` |
| **WSL2** | `Ubuntu` (26.04.1 LTS, user `e_nat`, Python 3.14.4, OpenSSH 10.2p1, Git 2.53.0), `docker-desktop` (Running) | Ansible **not installed** yet; no `~/.ssh` keys yet. Use `Ubuntu` as the Ansible control node |

---

## 2. Target Architecture & Component Clarification (Assignment-Aligned)

The infrastructure follows the **original Project One assignment specification**: a local Ansible control node (WSL2 Ubuntu) provisioning and resetting three Ubuntu Server 24.04 LTS machines.

### 2.1 Exact Service Placement

| Machine | Hostname | Static IP | Role | Host Packages | Containerized Services |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Machine 01** | `vm01-cicd` | `192.168.159.101` | CI/CD & Reverse Proxy | OhMyZsh, Docker Engine & Compose v2, `glab` *(or GitLab server — pending confirmation)*, Ansible, **Nginx & Certbot** | **Jenkins** (custom container), **Portainer** |
| **Machine 02** | `vm02-vpn` | `192.168.159.102` | VPN Server | OhMyZsh, Docker Engine & Compose v2 | **OpenVPN**, **Portainer** |
| **Machine 03** | `vm03-repo` | `192.168.159.103` | Repository & Code Quality | OhMyZsh, Docker Engine & Compose v2 | **SonarQube** (+ PostgreSQL), **Nexus Repository Manager** (Docker hosted repo on `docker-blob` & Helm hosted repo on `helm-blob`), **Portainer** |

- **Machine 01 (`vm01-cicd`):** Hosts CI/CD (Jenkins container + GitLab/`glab` + Ansible + Docker/Compose), Portainer, and centralized Nginx + Certbot HTTPS reverse proxy.
- **Machine 02 (`vm02-vpn`):** Core assignment requirement hosting **OpenVPN** and **Portainer**. OpenVPN remains part of the core scope.
- **Machine 03 (`vm03-repo`):** Hosts **SonarQube** (+ PostgreSQL with `vm.max_map_count=524288` & `fs.file-max=131072`), **Nexus Repository Manager** (automated Docker hosted repo on `docker-blob` and Helm hosted repo on `helm-blob` via Nexus REST API), and **Portainer**.
- **Portainer:** Deployed on **all three machines** (`Machine 01`, `Machine 02`, `Machine 03`) as a lightweight container (~40 MB RAM each).
- **Centralized Nginx + Certbot:** Hosted on **Machine 01 (`vm01-cicd`)** to terminate HTTPS and reverse proxy `jenkins.<domain>`, `sonar.<domain>`, and `nexus.<domain>`.

### 2.2 Explicit Tooling Distinctions

| Component | Where Installed | Exact Role & Implementation |
| :--- | :--- | :--- |
| **Jenkins host installation** | Machine 01 host OS | Host does **not** install bare-metal `jenkins` APT package. Machine 01 provides Docker Engine, Compose v2, persistent `jenkins_home`, Nginx reverse proxy, and Certbot. |
| **Jenkins container** | Docker container on Machine 01 | Custom Dockerfile built from version-pinned `jenkins/jenkins:<ver>-lts` with `docker-cli`, `docker-compose-plugin`, `glab`, and `ansible` installed inside, plus `/var/run/docker.sock` mounted (matched to host `docker` GID) so pipelines can execute `docker`, `docker compose`, `glab`, and `ansible`. |
| **GitLab vs. `glab` CLI *(Pending Teacher Confirmation)*** | Machine 01 *(scope TBD)* | **Both possibilities are preserved until teacher confirms:**<br>1. **`glab` CLI (GitLab CLI client):** Lightweight CLI (~30 MB, ~0 MB idle RAM) on Machine 01 host + inside Jenkins container for interacting with GitLab.com or an external GitLab server.<br>2. **GitLab Self-Hosted Server (GitLab CE):** Full GitLab server requiring **4–8 GB RAM alone** — would exceed Machine 01's 3 GB local allocation and require either sequential single-VM testing with expanded RAM or AWS EC2 (`t3.large`/`t3.xlarge`). |
| **Ansible installation** | 1) WSL2 Ubuntu control node<br>2) Machine 01 host<br>3) Inside Jenkins container | WSL2 Ubuntu runs infra setup/destroy playbooks against Machines 01–03. Machine 01 host + Jenkins container have Ansible so CI/CD jobs can run deployment playbooks. |
| **Docker & Docker Compose** | All 3 machines (`Machine 01`, `Machine 02`, `Machine 03`) | Installed from the official Docker APT repo (`docker-ce`, `docker-ce-cli`, `containerd.io`, `docker-compose-plugin`) to run Portainer on all 3 hosts plus Jenkins, OpenVPN, SonarQube, and Nexus via Docker Compose. |

---

## 3. Resource Planning & 16 GB Host Safety Strategy

### 3.1 Component Memory Breakdown (Service-Level Limits)

| Service / Component | Realistic RAM Footprint | Enforced Memory / JVM Limits |
| :--- | :--- | :--- |
| **Jenkins container** (VM01) | ~1.2–1.5 GB (+ build spikes) | `JAVA_OPTS=-Xms512m -Xmx1024m`, Compose `mem_limit: 1536m` |
| **OpenVPN** (VM02) | ~100–200 MB | Compose `mem_limit: 256m` |
| **SonarQube Web + CE + ES** (VM03) | ~2.2–2.6 GB combined | Web/CE `-Xmx512m` each, ES `-Xms512m -Xmx512m`, Compose `mem_limit: 2560m` |
| **PostgreSQL** (VM03) | ~256–384 MB | Compose `mem_limit: 512m` |
| **Nexus Repository Manager** (VM03) | ~1.6–2.0 GB RSS | `INSTALL4J_ADD_VM_PARAMS=-Xms512m -Xmx1024m -XX:MaxDirectMemorySize=512m`, Compose `mem_limit: 2048m` |
| **Ubuntu 24.04 + Docker + Portainer (+ Nginx)** | ~450–600 MB per VM | Minimized Ubuntu Server + Portainer (~40 MB) + Nginx (~20 MB) |

### 3.2 Initial Per-VM Allocations & Engineering Review

| Machine | Hostname | vCPU | Initial RAM | Swap | Disk (Thin) | Allocation Review |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **Machine 01** | `vm01-cicd` | 2 | **3 GB** | 2 GB | 30 GB | Sufficient for Jenkins + Portainer + Nginx + `glab` CLI. *(Tight if full GitLab CE server is required.)* |
| **Machine 02** | `vm02-vpn` | 1 | **2 GB** | 2 GB | 20 GB | Comfortable headroom for OpenVPN + Portainer + OS. |
| **Machine 03** | `vm03-repo` | 2 | **5 GB** | 2 GB | 40 GB | **Tight when SonarQube + Postgres (~2.8 GB) and Nexus (~1.8 GB) run together**; requires strict JVM caps, Compose `mem_limit`, and 2 GB swap, plus empirical testing before concurrent operation. |
| **Combined Total** | — | **5** | **10 GB** | **6 GB** | **90 GB** | **Do not assume all 3 VMs or all services run simultaneously on 16 GB host without testing.** |

### 3.3 Mandatory Host Safeguards & Sequential Deployment Strategy

Because the host has **15.32 GB total RAM** and Windows 11 + WSL2 require ~6–6.5 GB, follow these safeguards:

1. **Quit Docker Desktop** before powering on any VMware VM.
2. **Cap WSL2 memory** in `C:\Users\E_Nat\.wslconfig` (run `wsl --shutdown` after saving):
   ```ini
   [wsl2]
   memory=1536MB
   processors=2
   swap=2GB
   ```
3. **Sequential Deployment (Required Local Workflow):**
   - **Stage A:** Power on **only `vm01-cicd` (3 GB)** to configure and verify Jenkins, Docker, `glab`, Ansible, Portainer, and Nginx.
   - **Stage B:** Configure and verify **`vm02-vpn` (2 GB)** with OpenVPN and Portainer (VM01 + VM02 = 5 GB max).
   - **Stage C:** Power off VM02 (and VM01 during initial bring-up if needed), then configure and verify **`vm03-repo` (5 GB)** — bring up **SonarQube** and **Nexus** sequentially first, verify memory usage (`docker stats`, `free -h`), and only test them together on VM03 after confirming swap/heap stability.
   - **No Simultaneous Guarantee Without Testing:** Full concurrent operation of all 3 VMs and all services will not be assumed locally until empirically validated under load; AWS EC2 remains the target for unrestricted simultaneous operation.

---

## 4. VMware Networking & Domain Routing Architecture

### 4.1 VMware `VMnet8` (NAT) Plan
- **Subnet:** `192.168.159.0/24` · **Host (`VMnet8`):** `192.168.159.1` · **Gateway:** `192.168.159.2` · **DNS:** `1.1.1.1`, `8.8.8.8`
- **DHCP safety:** Verify `VMnet8` DHCP starts at `.128` or higher so `.101–.103` never collide.

### 4.2 Centralized Domain & HTTPS Routing (Machine 01 Nginx + Certbot)

| Subdomain | Terminated At | Upstream Target | Purpose |
| :--- | :--- | :--- | :--- |
| `jenkins.<domain>` | Machine 01 Nginx (`443`) | `http://127.0.0.1:8080` | Jenkins Web UI & Webhooks |
| `sonar.<domain>` | Machine 01 Nginx (`443`) | `http://192.168.159.103:9000` | SonarQube Web UI & Scanner API (on Machine 03) |
| `nexus.<domain>` | Machine 01 Nginx (`443`) | `http://192.168.159.103:8081` | Nexus UI, Docker & Helm Repositories (on Machine 03) |

### 4.3 HTTPS Certificate Strategy & Namecheap Compatibility Check
1. **Stage 1 — Local HTTPS Testing:** Use local TLS certificates (self-signed or local CA) + local hosts entries pointing `jenkins.<domain>`, `sonar.<domain>`, and `nexus.<domain>` to `192.168.159.101`.
2. **Stage 2 — Real Let's Encrypt Certificates (DNS-01):** Plan **DNS-01 validation** so trusted certificates can be issued without opening inbound router ports.
3. **Mandatory Pre-Selection Check (Namecheap DNS Automation):** Before choosing a Certbot DNS plugin in Phase 6, **verify Namecheap DNS API eligibility and plugin compatibility**:
   - Namecheap API access has account eligibility prerequisites (e.g., minimum spend/domain count and whitelisted source IP).
   - Official Certbot does **not** ship a first-party `certbot-dns-namecheap` plugin; evaluate whether to use a maintained third-party Certbot plugin, `acme.sh --dns dns_namecheap`, DNS delegation to Cloudflare/Route53 (first-party Certbot plugins), or manual DNS-01 TXT verification.
4. **No Public Exposure Rule:** **Do NOT expose VMware VMs to the public internet (no home router port forwarding)** without explicit approval.

---

## 5. Final VM01 (`vm01-cicd`) Provisioning Checklist

### Step 5.1: Host Pre-Flight
- [ ] Quit **Docker Desktop** to free host RAM.
- [ ] Create `C:\Users\E_Nat\.wslconfig` with `memory=1536MB` and run `wsl --shutdown`.
- [ ] Download **Ubuntu Server 24.04 LTS (AMD64)** ISO from https://ubuntu.com/download/server to `D:\ISOs\ubuntu-24.04-live-server-amd64.iso`.
- [ ] Confirm `VMnet8` NAT gateway is `192.168.159.2` and DHCP range does not include `.101–.103`.

### Step 5.2: Create `vm01-cicd` in VMware Workstation
- [ ] **Create a New Virtual Machine** -> **Custom (advanced)** -> **I will install the operating system later**.
- [ ] Guest OS: **Linux** -> **Ubuntu 64-bit**.
- [ ] Name: `vm01-cicd` | Location: `D:\VMs\vm01-cicd`.
- [ ] Processors: **1 processor, 2 cores**.
- [ ] Memory: **3072 MB (3 GB)**.
- [ ] Network: **NAT (`VMnet8`)**.
- [ ] Disk: **30 GB**, SCSI, **Split virtual disk into multiple files** (thin-provisioned; do not pre-allocate).
- [ ] **Customize Hardware**: Attach Ubuntu 24.04 ISO to CD/DVD; remove **Sound Card** and **Printer**.

### Step 5.3: Install Ubuntu Server 24.04 LTS
- [ ] Install type: **Ubuntu Server (minimized)**.
- [ ] Network (`ens33`) -> **Manual IPv4**:
  - Subnet: `192.168.159.0/24`
  - Address: `192.168.159.101`
  - Gateway: `192.168.159.2`
  - DNS: `1.1.1.1,8.8.8.8`
- [ ] Storage: Entire disk (LVM enabled; expand root LV to 100% of volume group if capped).
- [ ] Profile: Server name `vm01-cicd`, username `devops`, strong temporary password.
- [ ] SSH: Check **[X] Install OpenSSH server**.
- [ ] Featured Server Snaps: Leave **unchecked** (Docker will be installed via Ansible from official APT repo).
- [ ] Reboot and remove ISO media.

### Step 5.4: Baseline Snapshot & Verification
- [ ] Take VMware Snapshot: `01-clean-ubuntu-24.04-static-ip`.
- [ ] From Windows/WSL2: `ping 192.168.159.101` succeeds.
- [ ] From WSL2: `ssh devops@192.168.159.101` connects.
- [ ] Inside `vm01-cicd`:
  - `hostnamectl --static` returns `vm01-cicd`
  - `ip -4 addr show` shows `192.168.159.101/24`
  - `ping -c 2 google.com` succeeds
  - `free -h && df -h /` confirms ~3 GB RAM and root disk size
