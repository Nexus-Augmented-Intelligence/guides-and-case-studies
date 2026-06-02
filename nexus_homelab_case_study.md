# NexusOS Homelab: Building a Private Cloud Infrastructure from Scratch

**Author:** Alexander "Mander" Campbell  
**Completed:** May 31, 2026  
**Duration:** Single session, ~8 hours  
**Stack:** Proxmox VE 9.2 · Tailscale · Docker · Nextcloud AIO · Vaultwarden · Fail2ban  
**Live URL:** [cloud.nexusailab.org](https://cloud.nexusailab.org)

---

## Executive Summary

This project documents the full design and implementation of a self-hosted private cloud infrastructure built on a repurposed gaming desktop. Starting from Windows 11 with zero prior Proxmox experience, the system was architected, built, debugged, and deployed in a single session — resulting in a production-grade homelab running a secure mesh VPN, private cloud storage with real HTTPS, collaborative office suite, password manager, and automated security tooling.

The infrastructure is 100% open source, Microsoft-free, and designed from day one to scale with hardware upgrades. It serves as both a working private network for Mander and his friends, and the physical foundation for NexusOS — a consciousness-aware AI collaboration platform currently in development.

**Outcome:** A fully operational private cloud at `cloud.nexusailab.org` with valid SSL, accessible globally via Tailscale mesh VPN, deployed across isolated LXC containers on a Proxmox hypervisor — built from scratch in one afternoon.

---

## Problem Statement

### The Starting Point

ManderPC was a capable gaming desktop running Windows 11 with no server infrastructure. The goal was to transform it into a multi-purpose server while:

- Eliminating all Microsoft/proprietary cloud dependencies
- Creating a private network friends could join and use from anywhere
- Providing isolated environments for AI inference (NexusOS), file storage, and future services
- Maintaining a local workstation seat at the desktop while the machine runs as a server
- Building a foundation that scales gracefully as hardware is upgraded

### Constraints

- Single GPU (RTX 3070) — must be shared strategically between server workloads and AI inference
- CPU has no integrated graphics (i5-10600KF "KF" variant) — full headless operation required post-setup
- Single NVMe drive — storage must be architected for future HDD expansion without downtime
- Beginner CLI experience — architecture must be manageable via GUI day-to-day after initial setup

---

## Hardware

### ManderPC — Primary Server Node

| Component | Specification |
|---|---|
| CPU | Intel Core i5-10600KF · 6 cores / 12 threads · 4.8GHz boost · no iGPU |
| GPU | NVIDIA GeForce RTX 3070 · 8GB GDDR6 |
| RAM | 32GB DDR4 · 2666 MT/s |
| Storage | 954GB NVMe SSD |
| Motherboard | Gigabyte B460M DS3H AC-Y1 |
| PSU | 1000W (recently upgraded for headroom) |
| Network | Gigabit Ethernet + WiFi |
| Previous OS | Windows 11 Home 25H2 |

### Dell G7 — Interface Node

| Component | Specification |
|---|---|
| GPU | NVIDIA GeForce RTX 2070 |
| Role | Primary personal workstation, gaming, SSH/browser control of server |

### Supporting Devices

| Device | Role |
|---|---|
| Samsung Z Fold 5 (Android 16) | Tailscale mobile node |
| Arduino Uno Q | Edge node / mini Linux workstation |

---

## Architecture Design

### Core Design Principles

Three principles drove every architectural decision:

**Isolation.** Each service runs in its own LXC container or VM. One service crashing cannot affect others. A broken Nextcloud doesn't touch Tailscale. A misconfigured VM doesn't reach the host.

**Headless-first.** The desktop runs without a monitor, keyboard, or mouse. All management happens through the Proxmox web UI on the laptop over the local network — or over Tailscale from anywhere in the world.

**Upgrade-aware.** HDDs are arriving in weeks. New hardware is planned for months out. Every decision was made with clean migration paths in mind — data volumes separated from application volumes, ZFS for easy pool expansion, Tailscale subnet routing that survives IP changes.

### OS Selection: Proxmox VE over Bare Linux

Proxmox VE was chosen over Ubuntu Server or bare Linux after evaluating the full service roadmap.

| Factor | Proxmox VE | Bare Linux |
|---|---|---|
| Service isolation | VM/LXC per service | Manual Docker namespacing |
| Day-to-day management | Web UI at port 8006 | Terminal only |
| GPU passthrough | Built-in VFIO support | Possible but complex |
| Snapshots & rollback | ZFS-native | Requires setup |
| Filesystem | ZFS with pool expansion | ext4 or manual ZFS |
| Learning transfer | Debian base — all skills apply | Same |

The web UI was critical for the use case: after initial setup, the system needed to be manageable without terminal knowledge. Proxmox's dashboard makes container/VM lifecycle management accessible to anyone.

Proxmox is also Debian-based — every Linux skill learned here applies directly to bare metal systems, cloud VMs, and future infrastructure.

### Virtualization Strategy

Two container types are used strategically:

**LXC Containers** for network services: lightweight, share the host kernel, idle at ~200MB RAM rather than 1–2GB for a full VM. Used for Tailscale and Nextcloud.

**Full VMs** reserved for GPU passthrough (AI inference with RTX 3070) and isolated OS environments (desktop workstation). These require full hardware emulation for device passthrough and OS-level isolation.

### Network Architecture: Tailscale Mesh VPN

Tailscale was chosen over self-hosted WireGuard or port-forwarding based approaches.

**Key advantages for this use case:**
- Zero-config NAT traversal — works through Xfinity's network, hotel WiFi, mobile data, anything
- Friend onboarding = one invite link, one app install, done
- Subnet routing exposes the entire `10.0.0.0/24` LAN through one container — every new service is automatically reachable without reconfiguration
- Free tier supports 100 devices
- No exposed public IP required for private network access

One dedicated LXC container acts as a subnet router, advertising the local network to all Tailscale peers. When new containers are spun up, they're immediately reachable to all connected devices.

### GPU Ownership Model

With a single RTX 3070 and a CPU with no iGPU, GPU assignment required careful planning:

- **Phase 1–3:** GPU shared with host, provides display output during setup
- **Phase 4+:** RTX 3070 passed through to AI inference VM via VFIO — dedicated to CUDA workloads full time
- **Desktop workstation VM:** Uses virtual display (SPICE/VNC) — no GPU needed since this seat is for project/server work, not gaming
- **Gaming:** Handled entirely on the Dell G7 (RTX 2070) — no conflict

This eliminates the need for a second GPU while keeping AI inference at near-native GPU performance.

### Final Architecture

```
ManderPC — Proxmox VE 9.2 (nexus.mander.local · 10.0.0.148)
├── CT 100 — tailscale-hub (Ubuntu 24.04 LXC)
│   ├── Tailscale VPN daemon
│   └── Subnet router → 10.0.0.0/24
├── CT 101 — nextcloud (Ubuntu 24.04 LXC)
│   └── Docker → Nextcloud AIO v13.1.0
│       ├── Apache & Caddy (reverse proxy + SSL)
│       ├── PostgreSQL (database)
│       ├── Redis (cache)
│       ├── Nextcloud (core)
│       ├── Nextcloud Office (document editing)
│       ├── Nextcloud Talk (video/chat)
│       ├── Fulltextsearch
│       ├── Vaultwarden (password manager)
│       ├── Fail2ban (brute force protection)
│       ├── Scrutiny (drive health monitoring)
│       └── Memories Transcoder (media)
├── VM — AI Inference [Phase 4 · planned]
│   ├── Ubuntu Server
│   ├── CUDA + Ollama
│   ├── RTX 3070 (VFIO passthrough)
│   └── NexusOS backend
└── VM — Desktop Workstation [Phase 5 · planned]
    ├── Linux desktop environment
    └── SPICE virtual display → local monitor

Tailscale Mesh (mandertheman@gmail.com)
├── tailscale-hub      100.126.29.92    Subnet router → 10.0.0.0/24
├── manderlaptop       100.82.105.103   Primary interface node
└── alexanders-z-fold5 100.121.104.119  Mobile node
```

---

## Implementation

### Phase 1: Proxmox VE Installation

#### BIOS Configuration

The Gigabyte B460M DS3H required specific navigation to enable virtualization. A common point of confusion: this board does not show "Intel Virtualization Technology" and "IOMMU" as separate options. VT-d, located under the **Tweaker** tab rather than Settings → Advanced as most guides describe, enables all virtualization features as a single toggle on this chipset.

Settings confirmed before install:
- VT-d: Enabled (covers IOMMU and Intel VT-x on B460)
- Secure Boot: Disabled
- Boot priority: USB drive set to Option #1

#### Installation Configuration

Proxmox VE 9.2 was installed with the following key choices:

| Setting | Choice | Rationale |
|---|---|---|
| Filesystem | ZFS (RAID0) | Snapshots, rollback, future pool expansion |
| Hostname | `nexus.mander.local` | Consistent internal identity |
| Management IP | `10.0.0.148` | DHCP-assigned, noted for web UI access |

Install completed in approximately 8 minutes. Desktop booted to headless console with web UI address displayed — this is the last time a monitor was required.

#### Issue: Subnet Mismatch Blocked Web UI Access

**Symptom:** `ERR_CONNECTION_TIMED_OUT` accessing `https://10.0.0.148:8006` from the laptop immediately after install.

**Diagnosis:** `ipconfig` on the laptop revealed it was on `172.20.20.x` — a different subnet from the server's `10.0.0.x`. The laptop was connected to a secondary WiFi network rather than the primary router the desktop's ethernet cable was plugged into. Confirmed with `ping 10.0.0.148` → 100% packet loss.

**Resolution:** Connected laptop to correct WiFi network. Immediate access to Proxmox web UI.

**Takeaway:** Always verify subnet alignment between devices before diagnosing deeper network issues. `ipconfig` / `ip addr` takes 10 seconds and eliminates the most common cause.

#### Post-Install Repository Fix

Proxmox 9.2's default install points to enterprise repositories requiring a paid subscription. The `apt-get update` command returned `401 Unauthorized` from `enterprise.proxmox.com`.

**Complication:** Proxmox 9.2 migrated to the deb822 `.sources` format. Standard guides target `pve-enterprise.list` — this file does not exist in 9.2. The actual files are:

```
/etc/apt/sources.list.d/pve-enterprise.sources
/etc/apt/sources.list.d/ceph.sources
/etc/apt/sources.list.d/debian.sources
```

**Resolution:** The `.sources` files lacked an `Enabled:` key entirely, so `sed` commands silently failed to match. Both files were rewritten via heredoc to include `Enabled: no`, and the free community repos were added:

```bash
# Disable enterprise repos
cat > /etc/apt/sources.list.d/pve-enterprise.sources << 'EOF'
Types: deb
URIs: https://enterprise.proxmox.com/debian/pve
Suites: trixie
Components: pve-enterprise
Enabled: no
Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg
EOF

cat > /etc/apt/sources.list.d/ceph.sources << 'EOF'
Types: deb
URIs: https://enterprise.proxmox.com/debian/ceph-squid
Suites: trixie
Components: enterprise
Enabled: no
Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg
EOF

# Add free community repos
echo "deb http://download.proxmox.com/debian/pve bookworm pve-no-subscription" \
  > /etc/apt/sources.list
echo "deb http://download.proxmox.com/debian/ceph-squid bookworm no-subscription" \
  > /etc/apt/sources.list.d/ceph-free.list
```

**Result:** Clean `apt-get update` with zero errors. 21 security packages upgraded.

**Phase 1 result:** Proxmox VE 9.2 fully operational. Web UI accessible from laptop at `https://10.0.0.148:8006`. Repository configuration clean. System fully patched.

---

### Phase 2: Tailscale Network Hub

#### LXC Container Configuration

A key requirement for running Tailscale inside an unprivileged LXC container is TUN device access — not documented clearly in most guides. The container configuration required three additions before starting:

```ini
# /etc/pve/lxc/100.conf additions
features: keyctl=1,nesting=1
lxc.cgroup2.devices.allow: c 10:200 rwm
lxc.mount.entry: /dev/net/tun dev/net/tun none bind,create=file
```

**Issue encountered:** The `sed` command to add nesting to the features line produced a duplicate (`keyctl=1,nesting=1 nesting=1`) because the features key already existed in a different format. Caught by verifying with `cat /etc/pve/lxc/100.conf` before starting — corrected with a targeted replacement.

**Lesson:** Always verify config files after modification. Never assume `sed` matched correctly on first attempt.

#### Tailscale Installation and Configuration

```bash
# Inside container (pct exec 100 -- bash)
apt-get install -y curl
curl -fsSL https://tailscale.com/install.sh | sh

# Enable IP forwarding (required for subnet routing)
echo 'net.ipv4.ip_forward = 1' | tee -a /etc/sysctl.conf && sysctl -p
ethtool -K eth0 rx-udp-gro-forwarding on rx-gro-list off

# Bring up with subnet routing
tailscale up --advertise-routes=10.0.0.0/24 --accept-routes
```

#### Issue: Wrong OAuth Account

**Symptom:** After authenticating the Tailscale auth URL, `tailscale status` showed `ManderTheMan@` (GitHub account). The laptop and phone were registered to `mandertheman@gmail.com` (Google account). The two accounts are separate isolated Tailscale networks — peers cannot see each other across accounts.

**Resolution:**
```bash
tailscale logout
tailscale up --advertise-routes=10.0.0.0/24 --accept-routes
# Re-authenticated via new URL, explicitly selected Google login
```

**Lesson:** Tailscale's login page offers multiple OAuth providers. When multiple accounts exist, always verify the account before authenticating. The account mismatch is invisible until `tailscale status` is checked.

#### Result

```
100.126.29.92    tailscale-hub       mandertheman@  linux    -
100.121.104.119  alexanders-z-fold5  mandertheman@  android  -
100.82.105.103   manderlaptop        mandertheman@  windows  active; direct 10.0.0.242:41641
```

`active; direct` on the laptop confirms peer-to-peer connection — traffic is not being relayed through Tailscale's servers. Maximum speed, minimum latency.

Subnet route `10.0.0.0/24` approved in Tailscale admin panel. Container set to auto-start on Proxmox boot:

```bash
pct set 100 --onboot 1
```

**Phase 2 result:** Private mesh network live across 3 devices. Any future service on the `10.0.0.0/24` network is immediately accessible to all Tailscale peers without additional configuration.

---

### Phase 3: Nextcloud Private Cloud

#### Domain Verification Challenge

Nextcloud AIO v13 performs multi-layer domain validation that proved more complex than expected:

**Layer 1 — Frontend form validation:** Rejects IP addresses before submission. `SKIP_DOMAIN_VALIDATION=true` environment flag does not affect this layer.

**Layer 2 — Backend domaincheck container:** A dedicated Docker container (`nextcloud-aio-domaincheck`) spins up on port 443 and independently performs DNS resolution and TCP reachability checks. Local hostnames (`.lan`, `.local`) fail because they're not externally resolvable.

**Attempts made:**
1. IP address (`10.0.0.244`) → rejected by frontend form validation
2. `cloud.nexus.lan` with hosts file entries on laptop and container → rejected by domaincheck container (not externally resolvable)

**Resolution:** Used the production domain `cloud.nexusailab.org` (already owned). Process:

1. Added DNS A record in Squarespace: `cloud` → `24.10.129.142` (public IP from `curl ifconfig.me`)
2. Forwarded port 443 on Xfinity router to `10.0.0.244`
3. Verified reachability: `curl -I https://cloud.nexusailab.org` → SSL error (expected — no cert yet, but connection reached the server)
4. Submitted domain in AIO wizard → accepted
5. Let's Encrypt certificate issued automatically via Caddy

**Takeaway:** AIO v13's domain verification is stricter than documentation suggests. For local-only deployments, a Cloudflare Tunnel (bypasses port forwarding entirely) or a Caddy reverse proxy in front of AIO in proxy mode would be the cleaner approach. For production deployments with an owned domain, the process above is the correct path.

#### Hairpin NAT Issue

**Symptom:** After successful setup, accessing `cloud.nexusailab.org` from the same LAN as the server caused timeouts. The browser would time out instead of loading Nextcloud.

**Root cause:** Hairpin NAT (also called NAT loopback). When a device on the local network requests a domain that resolves to the network's own public IP, many consumer routers (including Xfinity's) do not loop the traffic back internally — they attempt to route it out to the internet and back in, which fails.

**Resolution:** Added a hosts file entry on the laptop to resolve the domain directly to the local IP, bypassing DNS and the router entirely:

```powershell
# Windows PowerShell (Admin)
Add-Content -Path "C:\Windows\System32\drivers\etc\hosts" `
  -Value "10.0.0.244 cloud.nexusailab.org"
```

External users (friends, mobile on cellular) hit the public DNS normally. Local users bypass the router entirely. Both paths work simultaneously.

**Takeaway:** Hairpin NAT is a near-universal issue when self-hosting with a real domain on a consumer router. Hosts file entries are the simplest fix. A more scalable solution is a local DNS resolver (Pi-hole or Unbound) that serves internal overrides — already available as an optional Nextcloud AIO container.

#### Deployed Service Stack

| Container | Purpose | Notes |
|---|---|---|
| Apache & Caddy | Reverse proxy + automatic SSL | Let's Encrypt cert via ACME |
| PostgreSQL | Database | Managed by AIO |
| Nextcloud | Core application | Files, photos, calendar, tasks, notes |
| Redis | Cache | Session and query caching |
| Nextcloud Office | Document editing | Open source, documents stay on server |
| Nextcloud Talk | Video calls and chat | WebRTC, no third-party relay |
| Fulltextsearch | Document search | Full text indexing |
| Vaultwarden | Password manager | Bitwarden-compatible API, self-hosted |
| Fail2ban | Brute force protection | Essential for public-facing server |
| Scrutiny | Drive health monitoring | SMART data, pre-failure alerting |
| Memories Transcoder | Media processing | Video transcoding for Memories app |
| Calendar & Contacts Backup | Data backup | Automated vCard/iCal export |
| Glances | System monitoring | Real-time resource dashboard |
| Prometheus Exporter | Metrics | Future monitoring stack integration |

**Phase 3 result:** Nextcloud AIO v13.1.0 live at `https://cloud.nexusailab.org` with valid HTTPS certificate. All 14 containers green. Full collaborative office suite, encrypted video calling, private password manager, and automated security tooling — running entirely on self-hosted infrastructure.

---

## Issues Encountered & Resolutions Summary

| Issue | Root Cause | Resolution | Skill Demonstrated |
|---|---|---|---|
| Laptop couldn't reach Proxmox web UI | Subnet mismatch — laptop on different WiFi network | Connected to correct network, verified with `ipconfig` + `ping` | Network diagnostics |
| `apt-get update` returning 401 errors | Proxmox 9.2 uses deb822 format — enterprise repos active by default | Rewrote `.sources` files via heredoc, added free repos | Package management, file formats |
| `sed` silently failed on repo files | `Enabled:` key absent — nothing to match | Switched from sed to full file rewrite | Debugging silent failures |
| LXC container config duplicate line | `sed` matched partial line, features key existed already | Verified with `cat` before start, targeted replacement | Config management |
| Tailscale on wrong account | Multiple OAuth providers — GitHub selected instead of Google | `tailscale logout`, re-authenticated with correct provider | Identity and auth management |
| `curl` missing in Ubuntu minimal template | Minimal template omits common tools | `apt-get install -y curl` first — now standard first step | Pattern recognition |
| Nextcloud AIO domain validation failure | AIO v13 performs multi-layer domain checks, rejects IPs and local domains | Used real domain, added DNS A record, forwarded port 443 | DNS, port forwarding, SSL |
| Hairpin NAT blocking local access | Consumer router doesn't loop traffic back for own public IP | Added hosts file entry to resolve domain to local IP | Networking, NAT behavior |

---

## Technology Stack Reference

| Layer | Technology | Version | Purpose |
|---|---|---|---|
| Hypervisor | Proxmox VE | 9.2 | VM/LXC orchestration, web management |
| Host OS | Debian GNU/Linux | 13 (Trixie) | Proxmox base |
| Filesystem | ZFS | — | Snapshots, pool expansion |
| VPN | Tailscale | 1.96+ | Mesh networking, subnet routing |
| Container runtime | Docker | 29.5.2 | Nextcloud service stack |
| Cloud platform | Nextcloud AIO | 13.1.0 | Private cloud, office, calendar |
| Password manager | Vaultwarden | latest | Bitwarden-compatible self-hosted vault |
| Web server / SSL | Apache + Caddy | — | Reverse proxy, Let's Encrypt automation |
| Database | PostgreSQL | — | Nextcloud data persistence |
| Cache | Redis | — | Session and query caching |
| Security | Fail2ban | — | Automated brute-force IP blocking |
| Monitoring | Scrutiny + Glances | — | Drive health, system resources |
| DNS | Squarespace DNS | — | Domain management for nexusailab.org |
| Certificate authority | Let's Encrypt | — | Automatic HTTPS via ACME |

---

## Planned Phases

### Phase 4 — AI Inference VM

**Goal:** Dedicated GPU compute for NexusOS AI backend.

**Plan:**
- Full Ubuntu Server VM with VFIO GPU passthrough (RTX 3070)
- CUDA toolkit, cuDNN
- Ollama for local LLM inference
- NexusOS backend stack (guild routing, avatar protocol, agent framework)
- Accessible to all Tailscale peers via subnet routing

**Complexity:** Highest of all phases. Requires IOMMU group verification, VFIO driver binding, and kernel module configuration. No iGPU means Proxmox goes fully display-free after passthrough — all management via web UI only.

### Phase 5 — Desktop Workstation VM

**Goal:** Local workstation seat at the desktop while server continues running.

**Plan:**
- Lightweight Linux desktop environment (XFCE or KDE Plasma)
- SPICE/VNC virtual display output to physical monitor
- No GPU required — workstation is for project and server management work
- Proxmox SPICE client or direct VNC from laptop

### Near-Term Expansion

- **HDD integration:** Add drives to Proxmox ZFS pool, migrate Nextcloud data volume from NVMe to dedicated storage
- **SMB file sharing:** Windows-compatible network shares for local file access
- **n8n workflow automation:** Content distribution pipeline for NexusOS publishing
- **Pi-hole DNS:** Local DNS with internal domain overrides (replaces hosts file patches)
- **Arduino Uno Q:** Add to Tailscale mesh as edge node for sensor/IO tasks
- **Game servers:** On-demand containers for Minecraft, Valheim, etc.

---

## Skills Demonstrated

### Systems & Infrastructure
- Hypervisor deployment and configuration (Proxmox VE)
- LXC container lifecycle management (create, configure, start, exec, persist)
- VM planning and GPU passthrough architecture
- ZFS filesystem selection and rationale
- BIOS configuration for enterprise virtualization features
- Headless server operation and remote management

### Networking
- Subnet architecture and diagnostics
- Mesh VPN deployment and subnet routing (Tailscale)
- DNS record management (A records, subdomain configuration)
- Port forwarding and NAT behavior
- Hairpin NAT identification and resolution
- SSL/TLS certificate automation (Let's Encrypt via ACME)

### Linux Administration
- Debian/Ubuntu package management
- deb822 repository format (Proxmox 9.2+)
- systemctl service management
- sysctl kernel parameter configuration
- Network interface configuration (ethtool, ip)
- Hosts file management

### Docker & Containers
- Docker Engine installation and verification
- Multi-container stack deployment (Nextcloud AIO)
- Container environment variable configuration
- Docker volume management

### Debugging & Problem Solving
- Systematic diagnosis before action (verify → isolate → resolve)
- Silent failure identification (sed on absent keys)
- Multi-layer system debugging (network → OS → application)
- Reading and interpreting service logs
- Iterative resolution with documented learning

---

## Reflections

This project demonstrated that production-grade self-hosted infrastructure is fully within reach for a motivated builder willing to treat every obstacle as a data point rather than a blocker. Eight distinct technical problems were encountered across the session. Every single one was resolved through diagnosis — not reinstallation, not workarounds.

The architecture reflects a systems-thinking approach: decisions made at Phase 1 (ZFS, LXC vs VM, subnet routing) paid off in Phases 2 and 3 without requiring rework. The platform is genuinely scalable — when new drives arrive, they slot into the existing ZFS pool. When Phase 4 begins, the AI VM joins the existing Tailscale mesh automatically. No part of the current build needs to be undone.

Most significantly: this is a learning platform that produces real value immediately. Friends can use the Nextcloud instance today. The Tailscale network is live today. Every skill acquired — Proxmox, LXC, Tailscale, Docker, DNS, SSL — transfers directly to enterprise environments, cloud infrastructure, and the larger NexusOS vision.

The physical foundation for NexusOS is built. The rest is software.

---

*Alexander "Mander" Campbell · nexusailab.org · May 2026*  
*Zero prior Proxmox experience → production private cloud in one session.*
