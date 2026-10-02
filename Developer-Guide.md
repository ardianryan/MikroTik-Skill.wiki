# Developer & Contributor Guide

Welcome to the **MikroTik RouterOS v7 NetDevOps Toolkit & MCP Server** Developer Guide. This document provides an exhaustive technical breakdown of the system architecture, dual-engine networking core, terminal UI rendering pipeline, Model Context Protocol (MCP) server implementation, safety rules, and local development practices.

---

## Table of Contents

1. [Architectural Overview](#1-architectural-overview)
2. [Dual-Engine Client Subsystem](#2-dual-engine-client-subsystem)
3. [Terminal UI (TUI) Engine Internals](#3-terminal-ui-tui-engine-internals)
4. [Model Context Protocol (MCP) Engine](#4-model-context-protocol-mcp-engine)
5. [Safety & Rule Validation Engines](#5-safety--rule-validation-engines)
6. [Pure Knowledge Engine & Serverless API](#6-pure-knowledge-engine--serverless-api)
7. [Local Development & Testing Workflow](#7-local-development--testing-workflow)
8. [Extensibility Guide: How to Add Features](#8-extensibility-guide-how-to-add-features)

---

## 1. Architectural Overview

The repository is built as a modular TypeScript project targeting Node.js >= 20:

```text
src/
├── cli/                 # Command-line interface entrypoints and yargs parsers
│   └── index.ts         # Binary executable 'mtik' dispatcher
├── client/              # RouterOS communication adapters
│   ├── types.ts         # Common network interfaces and router payloads
│   ├── rest-client.ts   # RouterOS v7 REST API HTTP/HTTPS client
│   ├── binary-client.ts # Raw TCP socket Binary API client (Port 8728/8729)
│   └── connection-manager.ts # Auto-fallback router connection coordinator
├── config/              # Device management and encrypted stores
│   ├── fleet.ts         # AES-256-GCM encrypted local fleet database
│   └── profile.ts       # YAML inventory parser and env resolution
├── mcp/                 # Model Context Protocol implementation
│   ├── index.ts         # MCP Server (22 certified tools for AI agents)
│   └── installer.ts     # Automatic IDE integration configurator
├── safety/              # Deterministic networking & security engines
│   ├── auditor.ts       # 10-Pillar Security Audit Engine
│   ├── linter.ts        # RouterOS v7 static syntax and security linter
│   ├── order-engine.ts  # Mangle table hierarchy validator
│   ├── pcc-calculator.ts# Asymmetric Per-Connection-Classifier generator
│   ├── sanitizer.ts     # PII, MAC, and credential redaction engine
│   ├── templates.ts     # Certified MTCNA-MTCINE architecture templates
│   ├── watchdog.ts      # 30-second automated rollback scheduler
│   └── wireguard.ts     # Curve25519 key generation & QR generator
├── server/              # Pure knowledge HTTP REST & OpenAPI engine
│   ├── http-server.ts   # Zero-credential serverless REST API
│   └── openapi.ts       # OpenAPI 3.1.0 schema generator
└── tui/                 # Zero-dependency raw Terminal UI engine
    ├── dashboard.ts     # Main TUI state machine (Gateway & Dashboard views)
    ├── screen.ts        # ANSI escape sequence double-buffered renderer
    └── utils.ts         # String metrics, padding, gauge visualizers
```

---

## 2. Dual-Engine Client Subsystem

Connecting reliably to RouterOS v7 requires handling diverse deployment realities: modern HTTPS REST APIs, plain HTTP on isolated out-of-band networks, and legacy port 8728 binary sockets.

### 2.1 The REST Client (`src/client/rest-client.ts`)
The `RouterOsRestClient` communicates with RouterOS v7 `/rest` endpoints using Node.js native `fetch`:

```typescript
export class RouterOsRestClient {
  private readonly baseUrl: string;
  private readonly authHeader: string;
  private readonly timeoutMs: number = 6000; // Strict 6-second timeout

  constructor(private readonly config: RouterConnectionConfig) {
    const protocol = config.useTls ? 'https' : 'http';
    this.baseUrl = `${protocol}://${config.host}:${config.port}/rest`;
    const creds = Buffer.from(`${config.user}:${config.password}`).toString('base64');
    this.authHeader = `Basic ${creds}`;
  }
```

#### Fast Timeout & Diagnostic Error Propagation
To prevent the CLI from hanging when contacting dead hosts or dropped ports, all requests are bounded by `AbortSignal.timeout(6000)`:

```typescript
try {
  const response = await fetch(`${this.baseUrl}${endpoint}`, {
    method: 'GET',
    headers: {
      'Authorization': this.authHeader,
      'Accept': 'application/json',
    },
    signal: AbortSignal.timeout(this.timeoutMs),
  });

  if (response.status === 401) {
    throw new Error('401 Unauthorized: Invalid username or password');
  }

  if (!response.ok) {
    throw new Error(`HTTP error ${response.status}: ${response.statusText}`);
  }

  return await response.json();
} catch (err: any) {
  if (err.name === 'TimeoutError' || err.message?.includes('aborted')) {
    throw new Error('Connection Failed (Timeout): REST/API port did not respond within 6 seconds.');
  }
  throw err;
}
```

### 2.2 The Binary Socket Client (`src/client/binary-client.ts`)
The `RouterOsBinaryClient` provides raw TCP/TLS socket communication with RouterOS native word-length encoding protocol (Ports 8728 / 8729).
- Encodes length prefixes (`0x00` - `0xFF`).
- Implements challenge-response authentication for RouterOS v6/v7 legacy mode and plain token authentication.
- Parses `!re` (reply items), `!trap` (errors), and `!done` (completion).

### 2.3 The Connection Manager (`src/client/connection-manager.ts`)
Orchestrates connections automatically:
1. Attempts `RouterOsRestClient` first.
2. If REST fails due to `ECONNREFUSED` or port closed, automatically falls back to `RouterOsBinaryClient`.
3. Caches successful connection strategy for subsequent commands.

---

## 3. Terminal UI (TUI) Engine Internals

`mtik` features a lightweight, dependency-minimal Terminal UI built directly on ANSI escape codes and raw terminal streams (`process.stdin.setRawMode(true)`).

### 3.1 Rendering Architecture (`src/tui/screen.ts`)
To prevent terminal flickering, the `Screen` class calculates screen geometry and uses direct cursor positioning:
```typescript
export class Screen {
  public moveTo(row: number, col: number): void {
    process.stdout.write(`\x1b[${row};${col}H`);
  }

  public clear(): void {
    process.stdout.write('\x1b[2J\x1b[H');
  }

  public hideCursor(): void {
    process.stdout.write('\x1b[?25l');
  }

  public showCursor(): void {
    process.stdout.write('\x1b[?25h');
  }
}
```

### 3.2 Visible String Width Calculation (`src/tui/utils.ts`)
Standard `.length` checks fail when strings contain ANSI color codes (Chalk). The helper `stringWidth` strips ANSI escape codes to ensure border alignments are pixel-perfect:
```typescript
export function stringWidth(str: string): number {
  // Strip ANSI escape sequences: \x1b\[[0-9;]*m
  const stripped = str.replace(/\x1b\[[0-9;]*m/g, '');
  return stripped.length;
}
```

### 3.3 State Machine: Gateway Mode vs Dashboard Mode
The main TUI controller (`src/tui/dashboard.ts`) maintains a high-level view state:
```typescript
export class TuiDashboard {
  private currentView: 'gateway' | 'dashboard' = 'gateway';
  private gatewayMode: 'select' | 'add' = 'select';
  private selectedFleetIndex: number = 0;
  private isConnecting: boolean = false;
  private gatewayError: string | null = null;
  // ...
```

#### Lifecycle Flow
```text
CLI Invoked (`mtik`)
        │
        ▼
Device provided in argv?
  ├── Yes ──▶ currentView = 'dashboard' (direct connect)
  └── No  ──▶ currentView = 'gateway'
                    │
                    ├── Gateway: Select Router from Fleet ──▶ [Enter] ──┐
                    └── Gateway: Add New Router Form      ──▶ [Enter] ──┤
                                                                        ▼
                                                             attemptConnectDevice()
                                                                        │
                                                    ┌───────────────────┴───────────────────┐
                                                    ▼                                       ▼
                                              Success (200 OK)                        Failure (401/Timeout)
                                                    │                                       │
                                          currentView = 'dashboard'               Stay in Gateway
                                          Launch full sidebar TUI                 Display Red Error Banner
```

---

## 4. Model Context Protocol (MCP) Engine

`mtik-mcp` exposes 22 certified tools to AI coding agents over standard I/O (stdio) and HTTP Server-Sent Events (SSE).

### 4.1 MCP Initialization (`src/mcp/index.ts`)
Built using `@modelcontextprotocol/sdk`:
```typescript
import { Server } from '@modelcontextprotocol/sdk/server/index.js';
import { StdioServerTransport } from '@modelcontextprotocol/sdk/server/stdio.js';

const server = new Server(
  { name: 'mikrotik-skill', version: '1.2.0' },
  { capabilities: { tools: {} } }
);
```

### 4.2 Safe Tool Registration Pattern
Tools that mutate router state enforce validation and safe-mode parameters:
```typescript
server.setRequestHandler(CallToolRequestSchema, async (request) => {
  const { name, arguments: args } = request.params;

  switch (name) {
    case 'mikrotik_audit_security':
      return await handleAuditSecurity(args);

    case 'mikrotik_calculate_pcc':
      return await handleCalculatePcc(args);

    case 'mikrotik_force_routing':
      // Requires dryRun check and safe-mode guardrail
      return await handleForceRouting(args);

    default:
      throw new Error(`Tool not found: ${name}`);
  }
});
```

---

## 5. Safety & Rule Validation Engines

### 5.1 Security Auditor (`src/safety/auditor.ts`)
Evaluates router configurations against 10 certification pillars:
- Inspects `/ip/dns`: Flags `allow-remote-requests=yes` without a corresponding `chain=input action=drop dst-port=53 in-interface-list=WAN` as `CRITICAL`.
- Inspects `/ip/service`: Flags unhardened services (`telnet`, `ftp`, `www`) without `address` whitelist masks as `WARN`.
- Inspects `/interface/bridge`: Flags `protocol-mode=none` as `CRITICAL` for MTCSWE compliance.
- Inspects `/ipv6/firewall/filter`: Flags absence of IPv6 input drops as `WARN`.

### 5.2 Deterministic Mangle Order Engine (`src/safety/order-engine.ts`)
Validates that Mangle rule placement does not violate the packet hierarchy:
```typescript
export class MangleOrderEngine {
  public static calculateSafeInsertionIndex(rules: MangleRule[]): number {
    let lastBypassIndex = -1;
    for (let i = 0; i < rules.length; i++) {
      if (this.isBypassRule(rules[i])) {
        lastBypassIndex = i;
      }
    }
    // Return index immediately following the last bypass rule
    return lastBypassIndex + 1;
  }
}
```

### 5.3 Configuration Sanitizer (`src/safety/sanitizer.ts`)
Applies regex masks before writing configurations to logs or external LLMs:
- **MAC Addresses**: `/(?:[0-9A-Fa-f]{2}[:-]){5}(?:[0-9A-Fa-f]{2})/g` -> `XX:XX:XX:XX:XX:XX`
- **Private Keys**: `/private-key="[^"]+"/g` -> `private-key="[REDACTED]"`
- **Passwords**: `/password="[^"]+"/g` -> `password="[REDACTED]"`

---

## 6. Pure Knowledge Engine & Serverless API

The repository contains an embedded HTTP server (`src/server/http-server.ts`) that serves certified RouterOS knowledge without requiring router hardware:
- Generates **OpenAPI 3.1.0** specifications (`/openapi.json`).
- Deploys as a Vercel serverless function (`api/index.ts`).
- Provides offline PCC calculations, WireGuard key generation, and certified template retrieval for external microservices and GPT Actions.

---

## 7. Local Development & Testing Workflow

### 7.1 Prerequisites
- **Node.js**: >= 20.0.0
- **npm**: >= 10.0.0
- **TypeScript**: 5.8+

### 7.2 Installation & Build
```bash
git clone https://github.com/ardianryan/MikroTik-Skill.git
cd MikroTik-Skill
npm install
npm run build
```

### 7.3 Running the Test Suite
The repository uses the native Node.js test runner (`tsx --test`):
```bash
npm test
```
All 77 test suites cover:
- Security Auditor pillar checks.
- Fleet store AES-256 encryption and decryption.
- Hotspot portal bundling.
- WireGuard Curve25519 keypair generation.
- TUI string width and box geometry calculations.
- Linter rule enforcement.

---

## 8. Extensibility Guide: How to Add Features

### 8.1 Adding a New Security Audit Rule
1. Open `src/safety/auditor.ts`.
2. Define the rule type in `AuditResult` interface.
3. Add the check function in `SecurityAuditor.auditConfig()`:
```typescript
// Example: Check for NTP synchronization
if (!config.systemNtpClient?.enabled) {
  findings.push({
    pillar: 'NTP & Clock Synchronization',
    severity: 'WARN',
    title: 'NTP Client Disabled',
    description: 'System clock drift can invalidate TLS certificates and log timestamps.',
    remediationRsc: '/system ntp client set enabled=yes servers=time.cloudflare.com',
  });
}
```
4. Add a unit test in `test/auditor.test.ts`.
5. Run `npm test` to verify.

### 8.2 Adding a New MCP Tool
1. Open `src/mcp/index.ts`.
2. Register the tool definition in the `ListToolsRequestSchema` array with clear JSON schema description and parameters.
3. Implement the tool handler in the `CallToolRequestSchema` switch statement.
4. Ensure dry-run and validation guards are respected.

### 8.3 Submitting Pull Requests
- Follow Conventional Commits: `feat(...)`, `fix(...)`, `docs(...)`, `test(...)`.
- Ensure all 77 tests pass cleanly.
- Verify `npm run build` generates zero TypeScript errors.
