# MikroTik RouterOS v7 NetDevOps Toolkit & MCP Server Wiki

Welcome to the official documentation and technical wiki for the **MikroTik RouterOS v7 NetDevOps Toolkit & MCP Server** (`mikrotik-skill`), engineered by [Ardian Ryan](https://github.com/ardianryan).

This project bridges modern software engineering, AI coding agents (Model Context Protocol), and enterprise networking for **MikroTik RouterOS v7** physical hardware and CHR (Cloud Hosted Router) instances.

---

## 🧭 Documentation Portal

Select your path below based on your role:

| Guide | Target Audience | Primary Focus |
|---|---|---|
| 📡 **[NOC Operational Guide](NOC-Operational-Guide)** | Network Engineers, NOC Operators, Sysadmins | Daily runbooks, TUI Gateway & Dashboard navigation, multi-WAN PCC, 10-pillar security audits, WireGuard setup, fleet management, safe-mode rollbacks, and fast troubleshooting. |
| 💻 **[Developer Guide](Developer-Guide)** | TypeScript Developers, AI Contributors, DevOps | Codebase architecture, dual-engine REST & Binary sockets, TUI rendering pipeline, MCP tool design, adding custom audit rules, testing with native Node runner, and packaging. |
| 🤖 **[MCP Server Reference](MCP-Server-Reference)** | Prompt Engineers, Agent Builders, IDE Users | Comprehensive specification of all 22 Model Context Protocol tools, parameter schemas, safety flags, and IDE configurations (Cursor, Antigravity, Windsurf, Claude Desktop). |

---

## ⚡ Quick Start

### 1. Zero-Install Instant Run
Run the full interactive Terminal UI (TUI) without installation:
```bash
npx mikrotik-skill
```

### 2. Global Installation
Install the CLI and MCP executables permanently via npm:
```bash
npm install -g mikrotik-skill
```
Verify the binaries:
```bash
mtik --version
mtik-mcp --help
```

### 3. Environment Variables (Single Device Default)
You can configure a target device globally via environment variables or manage multiple routers in the encrypted Fleet Store:
```bash
export MIKROTIK_HOST="192.168.88.1"
export MIKROTIK_PORT="443"
export MIKROTIK_USER="admin"
export MIKROTIK_PASSWORD="YourSecurePassword"
export MIKROTIK_USE_REST="true"     # Set false to force Binary API 8728
export MIKROTIK_INSECURE_TLS="true" # Ignore self-signed TLS certificates
```

---

## 🛠️ Key Capabilities Matrix

```text
┌────────────────────────────────────────────────────────────────────────┐
│                   MIKROTIK NETDEVOPS ARCHITECTURE                      │
├────────────────────────────┬───────────────────────────────────────────┤
│ Terminal UI (TUI)          │ Dual-Pane Dashboard, Hardware Gauges,     │
│                            │ Login Gateway & Router Selection Screen   │
├────────────────────────────┼───────────────────────────────────────────┤
│ Transport Protocols        │ Primary: Native RouterOS v7 REST (443/80) │
│                            │ Fallback: Binary API Socket (8728/8729)   │
├────────────────────────────┼───────────────────────────────────────────┤
│ Security & Guardrails      │ 10-Pillar Certified Audit Engine,         │
│                            │ 30-Sec Safe-Mode Watchdog Rollback        │
├────────────────────────────┼───────────────────────────────────────────┤
│ Routing Automation         │ Deterministic Mangle Order Engine,        │
│                            │ Asymmetric Multi-WAN PCC Calculator       │
├────────────────────────────┼───────────────────────────────────────────┤
│ Model Context Protocol     │ 22 Tool Functions for AI Coding Agents    │
│                            │ (Cursor, Windsurf, Claude Desktop, AGY)   │
├────────────────────────────┼───────────────────────────────────────────┤
│ Fleet Management           │ AES-256-GCM Encrypted Device Vault        │
└────────────────────────────┴───────────────────────────────────────────┘
```

---

## 🤝 Community & Support

- **Repository**: [github.com/ardianryan/MikroTik-Skill](https://github.com/ardianryan/MikroTik-Skill)
- **Issues & Bug Reports**: [GitHub Issues](https://github.com/ardianryan/MikroTik-Skill/issues)
- **Author**: Ardian Ryan ([me@ardianryan.com](mailto:me@ardianryan.com))
- **License**: GNU General Public License v3.0 (GPL-3.0)
