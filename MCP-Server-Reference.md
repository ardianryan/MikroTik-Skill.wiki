# Model Context Protocol (MCP) Server Reference

The **MikroTik Model Context Protocol Server** (`mtik-mcp`) equips AI coding assistants (Google Antigravity, Cursor, Windsurf, Claude Desktop, VS Code) with 22 structured, safe tools to inspect, validate, and manage MikroTik RouterOS v7 environments without hallucinations or lockouts.

---

## IDE Setup (Cursor, Claude, Antigravity, Windsurf)

You can automatically configure your IDE using the built-in installer:
```bash
# Auto-detects and installs MCP server into Cursor, Claude Desktop, and VS Code
mtik-mcp install
```

### Manual Configuration Snippets

#### 1. Claude Desktop (`claude_desktop_config.json`)
```json
{
  "mcpServers": {
    "mikrotik": {
      "command": "mtik-mcp",
      "env": {
        "MIKROTIK_HOST": "192.168.88.1",
        "MIKROTIK_PORT": "443",
        "MIKROTIK_USER": "admin",
        "MIKROTIK_PASSWORD": "YourPassword",
        "MIKROTIK_INSECURE_TLS": "true"
      }
    }
  }
}
```

#### 2. Cursor IDE (`.cursor/mcp.json`)
```json
{
  "mcpServers": {
    "mikrotik": {
      "command": "mtik-mcp"
    }
  }
}
```

---

## Catalog of MCP Tools (22 Tools)

### Diagnostics & Inspection

#### 1. `mikrotik_test_connection`
- **Description**: Verifies network connectivity and authentication against the target RouterOS device.
- **Parameters**: `device` (optional device name from fleet).
- **Returns**: RouterOS version, hardware model, uptime, and latency.

#### 2. `mikrotik_get_system_status`
- **Description**: Queries live CPU usage, memory utilization, disk space, and board temperature.
- **Parameters**: `device` (optional).

#### 3. `mikrotik_audit_security`
- **Description**: Executes the automated 10-Pillar Security Audit, analyzing DNS open resolvers, firewall input chains, service port hardening, and loop protections.
- **Parameters**: `fix` (boolean, optional remediation script generation), `device` (optional).

#### 4. `mikrotik_get_logs`
- **Description**: Retrieves recent log events filtered by topics (e.g. `firewall`, `wireless`, `critical`, `error`).
- **Parameters**: `filter` (string), `limit` (number).

#### 5. `mikrotik_get_wireless_clients`
- **Description**: Queries connected Wi-Fi clients on RouterOS v7 `/interface/wifi` subsystem with signal strength, tx/rx rate, and CCQ.

---

### Routing & Multi-WAN Automation

#### 6. `mikrotik_list_mangle`
- **Description**: Lists all `/ip firewall mangle` rules with explicit index sequence, connection marks, and routing marks.

#### 7. `mikrotik_force_routing`
- **Description**: Injects a traffic bypass or routing mark rule with deterministic index placement.
- **Parameters**: `srcAddress`, `dstAddress`, `routingMark`, `dryRun` (boolean).

#### 8. `mikrotik_calculate_pcc`
- **Description**: Calculates mathematically balanced Per-Connection-Classifier rules and routing tables for asymmetric multi-WAN configurations.
- **Parameters**: `wan1Ratio`, `wan2Ratio`, `wan1Interface`, `wan2Interface`.

---

### VPN & Zero-Trust Provisioning

#### 9. `mikrotik_provision_wireguard`
- **Description**: Generates Curve25519 keypairs, provisions a peer on the router, and produces an exportable client `.conf` and terminal ASCII QR code.
- **Parameters**: `interface`, `clientName`, `clientIp`, `listenPort`.

---

### Captive Portal & Identity

#### 10. `mikrotik_generate_hotspot_portal`
- **Description**: Bundles responsive, branded HTML/CSS captive portal templates for MikroTik Hotspot servers.
- **Parameters**: `style` (`modern-glass` | `minimal-dark` | `vibrant-warm`), `brandName`, `enableVoucher`.

#### 11. `mikrotik_manage_dhcp_lease`
- **Description**: Inspects, assigns static IP reservations, or removes dynamic DHCP leases on the router.

---

### Configuration Safety & Utilities

#### 12. `mikrotik_export_sanitized_config`
- **Description**: Produces a clean JSON configuration export with all MAC addresses, passwords, serials, and private keys cryptographically redacted.

#### 13. `mikrotik_lint_config`
- **Description**: Analyzes `.rsc` script text for deprecated RouterOS v6 syntax, cleartext secrets, and missing FIB flags.
- **Parameters**: `scriptText` (string).

#### 14. `mikrotik_migrate_filter`
- **Description**: Transpiles legacy RouterOS v6 routing filters into modern RouterOS v7 `if-then-reject;` syntax.

#### 15. `mikrotik_generate_template`
- **Description**: Fetches certified architecture templates for any of the 10 official certification tracks (MTCNA, MTCRE, MTCTCE, MTCWE, MTCSWE, MTCUME, MTCSE, MTCIPv6E, MTCINE, MTCENA).

#### 16. `mikrotik_list_devices`
- **Description**: Returns all managed routers registered in the encrypted local Fleet Store.

#### 17. `mikrotik_manage_poe`
- **Description**: Queries and toggles PoE power (`auto-on`, `forced-on`, `off`) on supported hardware (e.g. hEX S ether5).

#### 18. `mikrotik_manage_queues`
- **Description**: Inspects and configures Simple Queues and Queue Trees with modern CAKE / FQ-CoDel algorithms.

#### 19. `mikrotik_manage_container`
- **Description**: Inspects running Docker microservices on RouterOS v7 containers (status, RAM, restart).

#### 20. `mikrotik_get_adlist_status`
- **Description**: Queries DNS adblock feeds (`/ip dns adlist`) and download status.

#### 21. `mikrotik_rest_query`
- **Description**: Executes direct query against any RouterOS v7 REST path (e.g. `/ip/address`, `/system/resource`).

#### 22. `mikrotik_execute_command`
- **Description**: Safely executes a CLI command script on the router under watchdog guardrails.
