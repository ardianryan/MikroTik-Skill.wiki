# Network Operations Center (NOC) Operational Guide

This guide is designed for **Network Engineers, NOC Operators, and System Administrators** responsible for operating, monitoring, hardening, and maintaining physical MikroTik RouterOS v7 hardware and virtual Cloud Hosted Routers (CHR).

---

## Table of Contents

1. [Architecture & Connection Protocols](#1-architecture--connection-protocols)
2. [Interactive TUI Gateway & Dashboard](#2-interactive-tui-gateway--dashboard)
3. [Authentication & Error Diagnostics](#3-authentication--error-diagnostics)
4. [Daily Telemetry & Monitoring](#4-daily-telemetry--monitoring)
5. [10-Pillar Security Auditing](#5-10-pillar-security-auditing)
6. [Multi-WAN PCC & Deterministic Mangle Ordering](#6-multi-wan-pcc--deterministic-mangle-ordering)
7. [Zero-Trust WireGuard Provisioning](#7-zero-trust-wireguard-provisioning)
8. [30-Second Safe-Mode Watchdog](#8-30-second-safe-mode-watchdog)
9. [Fleet Management & Inventory](#9-fleet-management--inventory)
10. [Configuration Sanitization & Backups](#10-configuration-sanitization--backups)
11. [Captive Hotspot & Voucher Generation](#11-captive-hotspot--voucher-generation)
12. [Emergency Runbooks & Quick Reference](#12-emergency-runbooks--quick-reference)

---

## 1. Architecture & Connection Protocols

`mtik` operates a dual-engine communication architecture to guarantee uninterrupted connectivity to RouterOS v7 devices:

```text
┌─────────────────────────────────────────────────────────────┐
│                      mtik CLI / TUI                         │
└──────────────────────────────┬──────────────────────────────┘
                               │
            ┌──────────────────┴──────────────────┐
            ▼                                     ▼
   [REST Client Engine]                  [Binary API Socket]
   • Port: 443 (HTTPS) / 80 (HTTP)       • Port: 8728 (Plain) / 8729 (TLS)
   • Endpoint: /rest/...                 • Word-Length Encoded Frames
   • Native JSON parsing                 • Fallback when REST is disabled
   • 6-second aggressive timeout         • Works across legacy management
```

### Protocol Comparison
| Attribute | RouterOS v7 REST API | RouterOS Binary API Socket |
|---|---|---|
| **Port** | `443` (HTTPS) or `80` (HTTP) | `8728` (TCP) or `8729` (TLS) |
| **Data Format** | Structured JSON | Word-encoded frames (`/login`, `!re`, `!done`) |
| **RouterOS Requirement** | `www-ssl` or `www` enabled in `/ip service` | `api` or `api-ssl` enabled in `/ip service` |
| **Best For** | High-throughput audits, complex filters, REST microservices | Firewalled out-of-band networks or restricted WebFig setups |

### Enabling Required Services on RouterOS
To prepare a new RouterOS v7 router for `mtik`:
```routeros
# Enable REST API over HTTPS (Recommended)
/ip service set www-ssl disabled=no port=443

# (Optional) Enable REST API over HTTP for isolated management subnets
/ip service set www disabled=no port=80

# (Optional) Enable Binary API for fallback mode
/ip service set api disabled=no port=8728
```

---

## 2. Interactive TUI Gateway & Dashboard

When you launch `mtik` in an interactive terminal, the interface boots into a dedicated **Router Gateway & Login Screen** before granting access to sensitive router configuration panels.

### 2.1 The Router Gateway (Login Page)
```text
┌──────────────────────────────────────────────────────────────────────────────┐
│            MIKROTIK NETDEVOPS SUITE • ROUTER GATEWAY & LOGIN                 │
├──────────────────────────────────────────────────────────────────────────────┤
│  [1] PILIH ROUTER TERSIMPAN     [2] + TAMBAH ROUTER BARU                     │
│                                                                              │
│  DAFTAR ROUTER TERDAFTAR (FLEET):                                            │
│  Pilih router lalu tekan [Enter] untuk login & buka dashboard bersidebar.   │
│                                                                              │
│  ▶ core-router-01    192.168.88.1:443   admin      REST (443/80)  [RB5009]   │
│    edge-branch-02    10.10.0.1:8728     noc_ops    API (8728)     [hEX S]    │
│    datacenter-gw     172.16.1.1:443     operator   REST (443/80)  [CCR2004]  │
│                                                                              │
│ ──────────────────────────────────────────────────────────────────────────── │
│ [↑/↓] Pilih  [Enter] Login & Buka Dashboard  [A] Tambah  [D] Hapus  [Q] Keluar  │
└──────────────────────────────────────────────────────────────────────────────┘
```

#### Gateway Keybindings
| Key | Action |
|---|---|
| `[↑]` / `[↓]` | Select between registered fleet routers |
| `[Enter]` | Authenticate, test connectivity, and launch the sidebar dashboard |
| `[1]` | Switch to **Pilih Router Tersimpan** tab |
| `[2]` or `[A]` | Switch to **+ Tambah Router Baru** onboarding form |
| `[D]` | Delete highlighted router from local encrypted fleet store |
| `[Q]` | Exit application cleanly |

#### Onboarding a New Router (`[2]` or `[A]`)
The onboarding screen guides you through registering new router hardware:
- **Nama Label**: Human-readable device tag (e.g. `core-jkt-01`).
- **Host / IP**: IPv4 or IPv6 management address or FQDN.
- **Protocol / Mode**: Press `[Space]` to toggle between **REST API (443/80)** and **Binary API (8728)**.
- **Port**: Auto-fills `443` or `8728` based on selected mode.
- **Username**: Management username (e.g., `admin`).
- **Password**: Password input (masked as `••••••` on screen).
- **Model Hardware**: Router model note (e.g., `RB5009UG+S+IN`).

Press `[Enter]` on the final field to test connection, encrypt credentials into AES-256 vault, and enter the dashboard immediately.

---

### 2.2 The Full Sidebar Dashboard
Once connected, the TUI opens the complete operational console:

```text
┌───────────────────────┬──────────────────────────────────────────────────────┐
│ MTIK NETDEVOPS        │ TELEMETRY: core-router-01 (192.168.88.1)             │
├───────────────────────┼──────────────────────────────────────────────────────┤
│ 1. Telemetry          │ CPU Usage:  [████████░░░░░░░░░░░░] 38% (4 Cores)     │
│ 2. Audit (10-Pillar)  │ RAM Usage:  [████████████░░░░░░░░] 54% (512MB/1024MB)│
│ 3. Multi-WAN PCC      │ Storage:    [████░░░░░░░░░░░░░░░░] 18% (128MB Disk)  │
│ 4. WireGuard          │ Uptime:     48d 14h 22m                              │
│ 5. Hotspot Portal     │ RouterOS:   v7.24.4 (stable)                         │
│ 6. Bandwidth Monitor  ├──────────────────────────────────────────────────────┤
│ 7. Fleet Store        │ INTERFACE STATUS:                                    │
│ 8. Script Linter      │ • ether1 (WAN1)  ▲ UP   1000M Full-Duplex  TX: 45M   │
│ 9. Profiles           │ • ether2 (WAN2)  ▲ UP   1000M Full-Duplex  TX: 32M   │
│                       │ • bridge (LAN)   ▲ UP   10000M SFP+        RX: 77M   │
├───────────────────────┴──────────────────────────────────────────────────────┤
│ [↑/↓/1-9] Navigate  [Tab] Focus  [Enter] Action  [L] Switch Router  [Q] Quit │
└──────────────────────────────────────────────────────────────────────────────┘
```

#### Global Dashboard Navigation
- **`[1]` to `[9]`**: Jump directly to any menu tab.
- **`[L]`**: Return to the **Router Gateway** (Switch active router or add a new device).
- **`[r]`**: Force immediate data refresh.
- **`[q]`**: Quit the TUI.

---

## 3. Authentication & Error Diagnostics

When authenticating against physical routers, network conditions can fail in several distinct ways. `mtik` provides deterministic diagnostic messaging:

```text
                                  Connection Attempt
                                          │
                        ┌─────────────────┴─────────────────┐
                        ▼                                   ▼
             Fast Timeout (6s) Hit?               HTTP / Socket Code
                        │                                   │
              ┌─────────┴─────────┐                 ┌───────┴───────┐
              ▼                   ▼                 ▼               ▼
      [Port Closed / Drop]  [Host Dead]           [401]           [200]
      • Timeout Alert       • Check Subnet        • Bad User/Pass • Connected!
```

### Common Failure Modes & Quick Remediation

#### 1. `401 Unauthorized: Username atau Password Salah`
- **Cause**: The credentials provided do not match RouterOS user database.
- **Diagnostics on RouterOS**:
  ```routeros
  /user print
  /log print where topics~"system" and message~"login failure"
  ```
- **Fix**: Check caps lock, verify group permissions (`read`, `write`, `api`, `rest-api`), or reset password via console.

#### 2. `Koneksi Gagal (Timeout): Port REST/API tidak merespons (6s timeout)`
- **Cause**: Port 443/80/8728 is dropped by firewall filter or host IP is unreachable.
- **Diagnostics on RouterOS**:
  ```routeros
  # Check if port is listening
  /ip service print

  # Check if firewall is dropping input management packets
  /ip firewall filter print where chain="input"
  ```
- **Fix**: Ensure your management IP is allowed in `/ip service set www-ssl address=192.168.0.0/16` or firewall chain `input`.

#### 3. `ECONNREFUSED: Connection Refused`
- **Cause**: Router is reachable (responds to ARP/ICMP), but the service port is disabled.
- **Fix**: Run `/ip service enable www-ssl` or `/ip service enable api`.

---

## 4. Daily Telemetry & Monitoring

### 4.1 CLI Real-Time Bandwidth Monitor (`mtik monitor`)
Launch the terminal bandwidth stream across all network interfaces:
```bash
mtik monitor
```
```text
Interface            Status        Rx Throughput        Tx Throughput
----------------------------------------------------------------------
ether1-WAN1          RUNNING       84.2 Mbps            12.8 Mbps
ether2-WAN2          RUNNING       42.1 Mbps            8.4 Mbps
bridge-LAN           RUNNING       19.4 Mbps            122.5 Mbps
wireguard-hq         RUNNING       4.8 Mbps             4.2 Mbps
```

### 4.2 System Health & Resource Inspection
Check CPU frequency, temperature, voltage, and storage:
```bash
mtik telemetry
```
Output displays:
- CPU load across individual cores.
- Free and total physical RAM.
- Board health sensors (Temperature, SFP DDMI optical power, POE load).
- Active RouterOS firmware version and RouterBOOT firmware upgrade alerts.

---

## 5. 10-Pillar Security Auditing

The `mtik audit` engine executes a rigorous, automated inspection based on official MikroTik MTCNA, MTCRE, and MTCTCE enterprise security baselines.

```bash
mtik audit
```

### The 10 Security Pillars

```text
┌────────────────────────────────────────────────────────────────────────┐
│                   10-PILLAR SECURITY AUDIT ENGINE                      │
├────┬─────────────────────────────┬────────────────────────────────────┤
│ 1  │ DNS Open Resolver Check     │ UDP 53 open to WAN drop rules      │
│ 2  │ Service Port Hardening      │ Telnet, FTP, Winbox, API exposure  │
│ 3  │ Firewall Chain Consistency  │ Established/Related accept & drops │
│ 4  │ IPv6 Firewall Parity        │ Drops on unmanaged IPv6 WAN        │
│ 5  │ Bridge STP Loop Protection  │ RSTP/MSTP validation on bridges    │
│ 6  │ Password Complexity & User  │ Default admin account protection   │
│ 7  │ NTP & Clock Synchronization │ Time drift & logging accuracy      │
│ 8  │ Hairpin NAT Safety          │ Masquerade loop reflection         │
│ 9  │ SOCKS & Proxy Exposure      │ Unauthorized open proxies          │
│ 10 │ RoMON & MAC Discovery       │ MAC-Winbox/Ping leaks to WAN       │
└────┴─────────────────────────────┴────────────────────────────────────┘
```

### Audit Findings Classification
- **CRITICAL**: Immediate risk of compromise or DDoS participation (e.g. DNS open resolver amplifying UDP reflection attacks). Must be patched immediately.
- **WARN**: Sub-optimal hardening practice (e.g. unencrypted Telnet port 23 enabled, or IPv6 missing drop rules).
- **INFO / PASS**: Configuration verified compliant with enterprise hardening standards.

### Automated Remediation
Generate safe `.rsc` remediation scripts without applying them directly:
```bash
mtik audit --fix --dry-run
```
Inspect the colored diff. To apply changes using the safe-mode watchdog:
```bash
mtik audit --fix --safe-mode
```

---

## 6. Multi-WAN PCC & Deterministic Mangle Ordering

Multi-WAN Per Connection Classifier (PCC) allows load balancing and link aggregation across diverse Internet Service Providers.

### 6.1 The Mangle Order Rule
> **CRITICAL NOC RULE:** In RouterOS, Mangle rules are processed sequentially from index 0. If a packet matches a rule with `action=mark-routing`, it may bypass critical destination NAT or local routing tables.

`mtik` enforces the **Deterministic Mangle Hierarchy**:
```text
INDEX 0: Hairpin NAT & Local Bypass Rules
         chain=prerouting dst-address-type=local action=accept
         chain=prerouting dst-address=192.168.0.0/16 action=accept

INDEX 1: Sticky WAN Connection Marks (Incoming WAN response symmetry)
         chain=prerouting in-interface=WAN1 connection-mark=no-mark action=mark-connection new-connection-mark=WAN1_CONN

INDEX 2: PCC Hashing Division
         chain=prerouting per-connection-classifier=both-addresses:2/0 action=mark-connection new-connection-mark=WAN1_CONN
         chain=prerouting per-connection-classifier=both-addresses:2/1 action=mark-connection new-connection-mark=WAN2_CONN

INDEX 3: Routing Mark Injection
         chain=prerouting connection-mark=WAN1_CONN action=mark-routing new-routing-mark=to-WAN1
```

### 6.2 Generating Asymmetric PCC Configurations
For asymmetric links (e.g. WAN1: 200 Mbps, WAN2: 100 Mbps -> 2:1 ratio):
```bash
mtik pcc --wan1-ratio 2 --wan2-ratio 1 --wan1-if ether1 --wan2-if ether2
```

### 6.3 Validating RouterOS v7 FIB Routing Tables
RouterOS v7 strictly requires custom routing tables to be declared before they can be referenced in Mangle:
```routeros
# Required RouterOS v7 declaration:
/routing table add name=to-WAN1 fib
/routing table add name=to-WAN2 fib
```
`mtik` automatically verifies FIB tables before injecting marks.

---

## 7. Zero-Trust WireGuard Provisioning

Deploy encrypted tunnels with Curve25519 keypairs, client configs, and mobile QR codes in seconds.

### 7.1 Server Tunnel Setup
```bash
mtik wireguard create --name wg-noc --port 13231 --network 10.200.0.0/24
```

### 7.2 Client Device Provisioning
Generate an instant mobile client configuration:
```bash
mtik wireguard add-peer --interface wg-noc --client-name "noc-laptop-ryan" --client-ip 10.200.0.5/32 --qr
```
- A clean **ASCII QR code** renders directly inside your terminal for scanning with iOS/Android WireGuard app.
- The corresponding RouterOS peer command `/interface wireguard peers add ...` is executed on the router with strict `allowed-address`.

---

## 8. 30-Second Safe-Mode Watchdog

Prevent remote lockouts during high-risk firewall, routing, or IP address mutations.

### How the Watchdog Works
```text
1. Arming Watchdog
   `mtik` injects a temporary `/system schedule` task:
   /system schedule add name="MTIK_WATCHDOG" interval=30s on-event="/system backup load name=pre-change.backup"

2. Applying Changes
   Configuration changes applied via REST or Binary API.

3. Health Probe & Keepalive
   `mtik` verifies TCP/ICMP responsiveness and API heartbeat.

4. Confirmation & Disarm
   Upon verified health:
   /system schedule remove [find name="MTIK_WATCHDOG"]
   (If network drops, timer fires in 30s and reverts the change automatically!)
```

To run any mutation in safe mode:
```bash
mtik apply script.rsc --safe-mode
```

---

## 9. Fleet Management & Inventory

Manage multi-site router fleets across headquarters, branches, and datacenters.

### 9.1 Local Encrypted Fleet Store (`~/.mikrotik-skill/fleet.json`)
Passwords stored in the local fleet database are encrypted using **AES-256-GCM** with node machine key derivation:
```bash
# List all routers
mtik fleet list

# Register a router
mtik fleet add --name branch-malang --host 10.50.0.1 --user noc --port 443

# Connect directly to a fleet router
mtik branch-malang
```

### 9.2 Enterprise Inventory File (`inventory.yml`)
For CI/CD and large teams, commit an environment-variable backed inventory file:
```yaml
routers:
  - name: core-hq
    host: ${HQ_ROUTER_IP:-192.168.1.1}
    port: 443
    user: ${HQ_ROUTER_USER:-admin}
    password: ${HQ_ROUTER_PASS}
    model: CCR2004
    preferBinary: false
  - name: branch-surabaya
    host: 10.20.0.1
    port: 8728
    user: noc
    password: ${BRANCH_PASS}
    model: RB5009
    preferBinary: true
```

---

## 10. Configuration Sanitization & Backups

Never paste sensitive configurations into external LLMs or public tickets.

### Creating a Sanitized Snapshot
```bash
mtik backup --sanitize --output ./backups/sanitized-core.json
```

### Automatic Redaction Rules
| Sensitive Item | Replacement Pattern |
|---|---|
| Hardware MAC Addresses | `XX:XX:XX:XX:XX:XX` |
| Passwords & Hashes | `[REDACTED_SECRET]` |
| WireGuard Private Keys | `[REDACTED_WIREGUARD_PRIVATE_KEY]` |
| Router Serial Numbers | `[REDACTED_SERIAL]` |
| Pre-Shared Keys (IPsec/L2TP) | `[REDACTED_PSK]` |

---

## 11. Captive Hotspot & Voucher Generation

Generate modern, responsive HTML/CSS captive portals for guest and customer networks:

```bash
mtik hotspot generate --style modern-glass --brand "Mama Loesye Free WiFi" --output ./hotspot-bundle/
```
The output package contains:
- `login.html`: Glassmorphic, mobile-optimized captive login.
- `status.html`: Live session time, remaining bytes, and logout button.
- `alogin.html` & `rlogin.html`: Smooth redirects with error handlers.

---

## 12. Emergency Runbooks & Quick Reference

### Emergency Access Checklist
1. **Lost WebFig/REST Access**:
   ```bash
   # Connect via Binary API Port 8728 fallback
   mtik --binary --host 192.168.88.1 --user admin
   ```
2. **Locked Out by Firewall**:
   - Connect via MAC-Telnet or MAC-Winbox from adjacent Layer 2 switch port.
   - Run `/ip firewall filter disable [find chain=input]` to restore management access.
3. **Flapping Interface Diagnosis**:
   ```bash
   mtik logs --filter "link-down"
   ```

### Quick CLI Command Cheat Sheet
```bash
mtik                     # Open interactive Login Gateway & TUI Dashboard
mtik <router-name>       # Open TUI directly connected to specified fleet device
mtik audit               # Run 10-pillar security audit
mtik audit --fix         # Generate remediation script
mtik monitor             # Real-time interface bandwidth monitor
mtik fleet list          # Display all managed routers
mtik backup --sanitize   # Export sanitized configuration snapshot
mtik wireguard --qr      # Generate mobile WireGuard peer and QR code
```
