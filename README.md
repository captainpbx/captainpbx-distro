# CaptainPBX — Next-Generation Voice PBX on Debian Trixie

[![Platform](https://img.shields.io/badge/OS-Debian%2013%20%28Trixie%29-blue)](https://www.debian.org)
[![Tenancy](https://img.shields.io/badge/Multi--Tenant-Fail--Closed%20Records-purple)](#2-fail-closed-multi-tenant-isolation)
[![Security](https://img.shields.io/badge/Security-Captain%20Shield%20%7C%20nftables-green)](#3-security-architecture-captain-shield-mfa-trust--audit)
[![MFA](https://img.shields.io/badge/Auth-Captain%20Auth%20%7C%20TOTP%20MFA-red)](#b-captain-auth-multi-factor-authentication)
[![API](https://img.shields.io/badge/API-OpenAPI%20v3.0%20%7C%20REST%20%2Fapi%2Fv1-brightgreen)](#4-developer-friendly-openapi--integration)
[![Audit](https://img.shields.io/badge/Audit-Captain%20Audit%20%7C%20Redacted%20Trail-orange)](#d-captain-audit-universal-redacted-trail)
[![Insights](https://img.shields.io/badge/Insights-Captain%20Insights%20%7C%20Multi--Domain%20Analytics-blueviolet)](#6-captain-insights-real-time-operational--multi-domain-reporting)
[![Testing](https://img.shields.io/badge/Testing-PHPUnit%20%7C%20Automated%20Suite-blue)](#-automated-testing--quality-assurance-phpunit)
[![Insights](https://img.shields.io/badge/Analytics-Real--time%20Insights-teal)](#-system--call-insights)
[![PHP](https://img.shields.io/badge/PHP-8.4%20%7C%20Symfony-7A86B8)](https://symfony.com)
[![Frontend](https://img.shields.io/badge/UI-React%20%7C%20TypeScript%20%7C%20Vite-61DAFB)](https://react.dev)
[![Engine](https://img.shields.io/badge/Telephony-Asterisk%20PJSIP-FF6600)](https://www.asterisk.org)

> **CaptainPBX** is a modern, security-first telecommunications control plane and Debian-based appliance that treats voice communication as a software product—decoupling business logic, web APIs, and system administration from media execution.

**Download:** the installer image and first-boot steps are in [RELEASES.md](RELEASES.md). Signed module packages for Captain Update Center are in [CHANNEL.md](CHANNEL.md). Bugs, feature requests, and sponsorship notes are in [captainpbx-issues](https://github.com/captainpbx/captainpbx-issues).

**Contact:** [crew@captainpbx.com](mailto:crew@captainpbx.com).

---

## 📌 Why CaptainPBX?

Classic open-source PBX platforms were traditionally built by placing a web GUI on top of raw configuration files (`extensions.conf`, `pjsip.conf`). This legacy model led to security risks (web processes running as `root`), brittle multi-tenancy hacks, and difficult API integration.

**CaptainPBX completely inverts this model:**

1. **Domain Logic Lives in Code**: `User`, `Identity`, `Tenant`, `Extension`, and `Device` are distinct entities with explicit database joins—not squeezed into Asterisk files.
2. **Asterisk is Strictly Media**: The Asterisk engine only handles SIP and RTP. Captain Core compiles and injects generated configuration fragments (`*_captain.conf`). PHP never edits `/etc/asterisk` directly.
3. **The OS is an Allowlist**: Operating system privileges are isolated. Application workers run as an unprivileged `captain` user, while privileged system changes go through a lightweight, allowlisted Unix socket daemon (`captain-system-agent`).
4. **API-First & Automation Ready**: Everything in the UI is backed by versioned `/api/v1` REST endpoints with OpenAPI specs, making CaptainPBX natively ready for **Voice AI agents, CRM integration, and billing automation**.

### What "Game Changer" Actually Means (Boundaries over Slogans)
* **Fail-Closed Tenancy**: `tenant_id` from the browser is never trusted; server-side resolution is mandatory.
* **Default-Deny & GeoIP Security**: Captain Shield (`nftables`) enforces default-deny host security with GeoIP country filtering and dynamic IDS bans, keeping core databases and media interfaces completely dark to the public WAN.
* **Universal Redacted Audit**: Platform-wide audit hooks capture every UI CRUD operation (Admin SPA & User Portal), authentication attempt, and database write while automatically redacting passwords, API tokens, and SIP secrets.
* **Captain Insights & Multi-Domain Reporting**: Real-time operational dashboards and specialized analytics across Queues (27 report categories), IVR navigation, Conference rooms, and Call Policies with instant CSV, PDF, and JSON exports.
* **Automated PHPUnit QA**: Enterprise regression testing framework built into  and module trees ensuring domain isolation, API integrity, and Asterisk config compilation.
* **Dedicated User Portal**: Independent React SPA workspace giving extension owners self-service access to voicemail, call recordings, directories, and MFA security without admin privileges.
* **Identity Port**: Local logins and TOTP today; OIDC/SAML/LDAP can attach without rewriting user entities.
* **Privilege Split**: `captain` (application) · `asterisk` (media engine) · `root` (only inside `captain-system-agent`).
* **Isolated Event Lanes**: CDR/CEL, queue facts, and BLF presence do not share one Redis firehose.
* **Non-Blocking Parallel Jobs**: Scheduler enqueues jobs; BullMQ workers execute PHP processes in parallel.

---

## 🏢 Who Is CaptainPBX For?

| Audience | Key Benefits & Value Proposition |
| :--- | :--- |
| **Developers & Voice AI Builders** | Versioned `/api/v1` REST APIs, OpenAPI `/api/docs` specs, JWT bearer tokens, Redis event streams, BullMQ queues, and destination objects for AI call handling. |
| **MSPs & Hosted Operators** | True fail-closed multi-tenancy, custom FQDN `sip_domains`, tenant-scoped API tokens, and shared engine efficiency. |
| **Security-Conscious Teams** | Default-deny `nftables` host firewall, GeoIP filtering, dynamic IDS ban rules, mandatory TOTP MFA, and immutable redacted audit logging. |
| **Contact Centers, Operators & Support Teams** | Captain Insights suite: Real-time system/call dashboards, 27 queue report categories, IVR menu analytics, Conference room usage, Call Policy compliance, and instant CSV/PDF/JSON exports. |
| **Open Source Community** | Modern stack (Symfony PHP 8.4, React, MariaDB, Redis) on Debian 13—easy to extend, maintain, and contribute without legacy framework constraints. |

---

## 🏗️ System Architecture Overview

CaptainPBX uses a **four-tier privilege split** to separate administrative HTTP traffic, background jobs, system privileges, and voice media.

```mermaid
flowchart TB
  subgraph ClientSurfaces [Client Interfaces]
    AdminSPA[Admin SPA - React / Vite]
    UserPortal[User Portal - React]
    SIPPhones[SIP / WebRTC Endpoints]
  end

  subgraph EdgeSecurity [OS Edge & Host Security]
    Shield[Captain Shield - nftables Firewall]
    Nginx[Nginx Reverse Proxy]
    Trust[Captain Trust - ACME & TLS Mgmt]
  end

  subgraph AppLayer [App Layer - User: captain]
    Core[Captain Core - Symfony / PHP 8.4]
    Mods[Product Modules]
    Workers[captain-jobs - BullMQ Workers]
    Events[captain-events - AMI Event Pump]
  end

  subgraph PrivOS [Privileged OS - Root Daemon]
    Agent[captain-system-agent - Unix Socket]
  end

  subgraph DataLayer [Data Persistence]
    DB[(MariaDB - Tenant Records)]
    Redis[(Redis - Event Streams & Queues)]
  end

  subgraph MediaEngine [Media Engine - User: asterisk]
    Ast[Asterisk PJSIP Engine]
  end

  AdminSPA -->|HTTPS| Shield
  UserPortal -->|HTTPS| Shield
  SIPPhones -->|SIP / RTP| Shield
  Shield -->|Allowlisted HTTPS| Nginx
  Shield -->|Allowlisted SIP| Ast
  Trust -->|Deploys TLS Certs| Nginx
  Trust -->|Deploys TLS Certs| Ast
  Nginx --> Core
  Core --> Mods
  Core --> DB
  Core --> Redis
  Core -->|Allowlisted Verbs| Agent
  Agent -->|ACME Cert Verification| Trust
  Events --> Redis
  Workers --> Redis
  Workers --> Core
  Ast -->|AMI / CEL Events| Events
  Core -->|Generated *_captain.conf| Ast
```

---

## 1. Operating System & Non-Root Architecture (Debian 13)

The CaptainPBX ISO runs on **Debian 13 (Trixie)**. The core security model rests on strict system user privilege separation to ensure that a web vulnerability cannot compromise the operating system.

```mermaid
flowchart LR
  subgraph DebianOS [Debian 13 Privilege Isolation]
    UserCaptain[User: captain<br>PHP-FPM, Web App, Workers, CLI]
    UserAsterisk[User: asterisk<br>PJSIP Engine, Media, RTP]
    UserRoot[User: root<br>captain-system-agent Daemon]
  end

  UserCaptain -->|Allowlisted JSON Verbs over Unix Socket| UserRoot
  UserCaptain -->|Write Generated Config Fragments| UserAsterisk
```

### User Privilege Split Rules

| User Account | Execution Responsibilities | Security Restrictions & Must NOT Do |
| :--- | :--- | :--- |
| **`captain`** | PHP-FPM pool, CLI tasks, BullMQ job workers, `captain-events` ingest pump | `shell_exec`, `passthru`, `exec`, and `system` are disabled in `php.ini`. Cannot edit `/etc/asterisk` or invoke raw `sudo`. |
| **`asterisk`** | PJSIP channel engine, RTP audio handling, dialplan execution | Isolated from MariaDB administrative tables, web sessions, and system configuration. |
| **`root`** | Runs only the `captain-system-agent` daemon listening on a local Unix socket | Accepts only named, allowlisted JSON verbs (`firewall.apply`, `acme.renew`, `timezone.set`). Accepts no arbitrary shell strings. |

---

## 2. Fail-Closed Multi-Tenant Isolation

Multi-tenancy in CaptainPBX is enforced at the database repository level using a **fail-closed model**. Every tenant-owned database table carries a mandatory `tenant_id`.

```mermaid
flowchart TB
  subgraph PlatformCtx [Platform Scope]
    PA[Platform Administrator]
  end

  subgraph TenantA [Tenant 1: Acme Corp]
    AdminA[Tenant Admin] --> ExtA[Extensions: 1001, 1002]
    AdminA --> DomA[SIP Domain: pbx.acme.com]
  end

  subgraph TenantB [Tenant 2: Globex Corp]
    AdminB[Tenant Admin] --> ExtB[Extensions: 1001, 1002]
    AdminB --> DomB[SIP Domain: pbx.globex.com]
  end

  PA -->|Manages Platform| TenantA
  PA -->|Manages Platform| TenantB
  ExtA -.-x|Fail-Closed Database Guard| ExtB
```

### Multi-Tenant Guarantees

* **Server-Side Tenant Context**: Client browsers cannot inject or forge `tenant_id`. The tenant scope (`TenantContext`) is validated server-side during request authentication.
* **Overlapping Extension Numbers**: Extension numbers are unique within a tenant. Tenant 1 and Tenant 2 can both assign extension `1001` without conflict.
* **Custom SIP Domains**: Each tenant registers against its custom FQDN (`sip_domain`), isolating registration traffic on shared Asterisk infrastructure.
* **Tenant-Scoped API Tokens**: REST API tokens are bound to a specific tenant ID at mint time and cannot hop across tenants.
* **Isolated Media Files**: Recordings, voicemail, and MOH audio files are stored in tenant-isolated paths.

---

## 3. Security Architecture: Captain Shield (nftables) , Captain Auth (MFA) and Captain Trust

CaptainPBX treats host defense, identity authentication, certificate management, and auditing as core built-in products.

```mermaid
flowchart TB
  Packets[Incoming WAN Traffic] --> Shield{1. Captain Shield<br>nftables Firewall}
  Shield -->|Banned IP / Bad GeoIP / Threat Feed| Drop[DROP Packet]
  Shield -->|Allowlisted IP| Trust[2. Captain Trust<br>Nginx TLS / ACME Certs]
  Trust --> Auth{3. Captain Auth<br>TOTP MFA Verification}
  Auth --> Core[4. Captain Core REST API]
  Core --> Audit[5. Captain Audit<br>Universal Redacted Log]
```

### A. Captain Shield (Host Protection & Firewall)
* **Default Deny**: Administrative paths (HTTPS 443, SSH 22) and SIP signaling (5060/5061) are locked by default until explicitly allowlisted by IP, CIDR, or FQDN.
* **Always Dark on WAN**: Internal infrastructure services (AMI 5038, ARI, MariaDB 3306, Redis 6379) are strictly bound to internal interfaces and have no UI toggle to expose them to the WAN.
* **Intrusion Detection System (IDS)**: Automatically detects web login failures, SIP REGISTER/auth failures, or SSH attempts and applies temporary/permanent bans.
* **GeoIP Filtering**: Restricts Admin and SIP access by country using DB-IP Lite on the appliance.
* **Community Threat Feeds**: Integrated with community-driven threat intelligence feeds to block known scanners while preserving local allowlists.
* **Emergency Rules**: Console-based panic open/lockdown and self-ban prevention.

### B. Captain Auth (Multi-Factor Authentication)
* **Native TOTP MFA**: Supports authenticator apps (Google Authenticator, Authy) and single-use emergency backup codes for web identities (Admin SPA & User Portal).
* **Configurable Enforcement Policy**:
  * **Off**: Password-only authentication.
  * **Optional**: Users may enroll TOTP voluntarily.
  * **Required**: Forces MFA enrollment before allowing portal or admin access.
* **Tenant Policy Control**: Platform admins enforce MFA policies per tenant.

### C. Captain Trust (Automated TLS & Certificates)
* **TLS Management**: Platform-wide inventory for self-signed certificates, custom PEM uploads, and automated **ACME HTTP-01 renewals** (Let's Encrypt).
* **Automated Deployment**: Automatically deploys certificates to Nginx and Asterisk PJSIP via `captain-system-agent`.

### D. Captain Audit (Universal Redacted Trail)
* **Universal Operations Audit**: Captures every UI CRUD operation (Create, Read/View, Update, Delete across Admin SPA & User Portal), administrative change, authentication event (sign-in/sign-out), and database write.
* **Platform-Level Repository Hook**: Intercepts state changes inside Captain Core Records before persistence—ensuring audit logging cannot be bypassed by controllers or background scripts.
* **Automatic Secret Redaction**: Automatically sanitizes sensitive data, replacing raw passwords, SIP credentials, and API tokens with `[redacted]` before entries are written.
* **Tenant & Appliance Scoped**: Audit events preserve tenant isolation context, allowing tenant admins to review their own operational trail while platform admins maintain full appliance-wide audit visibility.

### E. Captain Bridge (OS Agent)
* Exposes safe system administration (timezones, IPv4 configuration, hostnames, system updates) via allowlisted JSON verbs sent to `captain-system-agent`.

---

## 4. Developer-Friendly OpenAPI & Integration

Everything accessible in the Admin SPA or User Portal is backed by a clean, versioned REST API catalog designed for integrators and Voice AI developers.

```mermaid
flowchart LR
  CRM[CRM / Billing Systems] -->|Bearer JWT| API["REST API (/api/v1/*)"]
  AI[Voice AI / Automated Agents] -->|Bearer JWT & AMI Events| API
  WebUI[Admin / User SPA] -->|Session + CSRF| API
  API --> CTX[TenantContext Guard]
  CTX --> Core[Captain Core Platform]
```



### Integration Capabilities

* **OpenAPI Documentation**: Interactive documentation available at `/api/docs` and per-module OpenAPI definitions at `/api/docs/{moduleId}`.
* **Versioned JSON Endpoints**: Clean `/api/v1/` endpoints for managing extensions, users, queues, IVRs, and destinations.
* **JWT & API Tokens**: Support for short-lived JWT access tokens and granular, long-lived API tokens with resource-level permissions (Read/Write/Admin).
* **System API**: **Integrations → System API** issues per-organization tokens with presets (provisioning, routes, voice, reporting) and shows the full OpenAPI reference, split by area.
* **Captain Connect**: **Integrations → Captain Connect** connects an app to live calls in three steps: signed webhooks with retries, an event list and live event WebSocket, click-to-call and call control, caller lookup, screen pop, app-driven call flows, and live call audio (listen or two-way talk) in the standard JSON media-stream format.
* **Real-time Event Streams**: Asterisk AMI events broadcast over Redis Streams for live call monitoring, CRM screen pops, and speech analytics integration.

---


## 5. Automated Testing & Quality Assurance (PHPUnit)

CaptainPBX enforces continuous quality assurance through a native PHPUnit testing architecture embedded directly within  and individual product modules ().



### Key Testing Capabilities

* **Comprehensive Module Coverage**: Every product module owns unit and integration test suites covering controller endpoints, DBAL/ORM repository queries, and event listeners.
* **Tenant Isolation Verification**: Programmatically verifies fail-closed  guards to prevent cross-tenant data leaks or unauthorized relationship joins.
* **Domain & Entity Rules**: Validates explicit entity relationships (, , , ) and role permissions.
* **Configuration Compiler Validation**: Unit tests execute the Asterisk config compiler against mock tenant states, verifying generated  file syntax before deployment.
* **CI/CD Pipeline Ready**: Integrates seamlessly with continuous integration pipelines for automated regression testing on every pull request or appliance build.

---

## 6. Software Stack & Architecture Components

CaptainPBX uses modern, enterprise-proven software skills with Light and Dark theme user experience options across all interfaces.

```mermaid
flowchart TB
  AdminSPA[React + TypeScript Admin SPA]
  UserPortal[React User Portal SPA]
  Nginx[Nginx Web Server / TLS]
  PHP[PHP 8.4 + Symfony Framework]
  Core[Captain Core Platform]
  Modules[CaptainPBX Modules]
  DB[(MariaDB Database)]
  Redis[(Redis Streams & BullMQ Queues)]
  Asterisk[Asterisk PJSIP Media Engine]

  AdminSPA --> Nginx
  UserPortal --> Nginx
  Nginx --> PHP
  PHP --> Core
  Core --> Modules
  Core --> DB
  Core --> Redis
  Core --> Asterisk
```

| Technology | Architectural Role | Value Proposition |
| :--- | :--- | :--- |
| **PHP 8.4 / Symfony** | HTTP Kernel, Routing, Dependency Injection, Console | Enterprise framework stability; no homegrown PHP framework hacks. |
| **React + TypeScript + Vite** | Admin SPA & User Portal | Fast, modular UI components with built-in Light & Dark theme support. |
| **MariaDB** | Product Data Source of Truth | Relational integrity with fail-closed tenant queries. |
| **Redis** | Async Queues & Event Streams | Handles BullMQ background jobs, presence BLF, and AMI streams without touching SQL hot paths. |
| **Asterisk (PJSIP)** | Telephony Media Engine | Dedicated strictly to SIP signaling, RTP bridging, and dialplan execution. |
| **Debian 13 (Trixie)** | Appliance Operating System | Stable, long-term support Linux foundation. |

---

## 7. Captain Insights: Real-Time Operational & Multi-Domain Reporting

CaptainPBX features an independent, comprehensive reporting engine—**Captain Insights**—that transforms raw telephony event streams into actionable operational data without impacting live call processing.



### A. Real-Time Operational Dashboards & System Metrics
* **Live System Monitoring**: Real-time visibility into active call channels, concurrent call peaks, SIP endpoint registration states, trunk utilization, CPU/Memory health, and  heartbeats.
* **Asynchronous Queue & Worker Health**: Live tracking of BullMQ background job queues, worker slot occupancy, and execution throughput.
* **Proactive Operational Alerting**: Instant UI notifications for queue capacity breaches, trunk gateway degradation, and system load spikes.

### B. Modern Queue Analytics (27 Report Categories)
* **Comprehensive Queue Performance**: 27 dedicated reporting categories covering queue operations (performance, abandoned calls, overflow trends, peak hours), call detail records, SLA/ASA (Average Speed of Answer) calculations, and agent scorecards (missed rings, pause reasons).
* **Short Hangup Exclusions**: Automatically filters out brief calls (default < 5 seconds) to prevent abandoned call rate distortion and protect SLA accuracy.
* **Agent & Outlier Analysis**: Pinpoints handle-time outliers, agent availability trends, and queue distribution heatmaps across weekdays and hours.

### C. IVR Navigation Analytics & Keypress Heatmaps
* **Menu Traversal Analysis**: Detailed tracking of caller journeys through nested IVR trees, identifying primary call drivers and menu flow efficiency.
* **Keypress Heatmaps & Exit Points**: Visual breakdowns of option selections, invalid keypress frequency, caller drop-off points, and menu timeout events.
* **Return-to-IVR & Loop Detection**: Detects callers looping back through menus, enabling operators to optimize IVR menu prompts and routing rules.

### D. Conference Room Analytics
* **Conference Room Utilization**: Tracks active conference room concurrency, duration, and bridge occupancy trends across tenants.
* **Participant & Speaker Statistics**: Reports on participant count, join/leave timestamps, individual talk time, and active speaker statistics.
* **Bridge Quality & Capacity**: Monitors bridge resource allocation to prevent audio degradation during large conference sessions.

### E. Call Policy & Security Compliance Reporting
* **Outbound Route & DID Usage**: Monitors outbound route selection, trunk distribution, DID utilization, and carrier cost optimization.
* **Blocked & Policy Violation Logging**: Audits unauthorized destination call attempts, toll-fraud prevention blocks, rate-limit triggers, and restricted number attempts.
* **Emergency Call Alerts**: Immediate logging and notification of emergency service dialing across all tenants.

### F. Multi-Format Export & API Integration
* **Instant File Exports**: One-click generation of **CSV**, **JSON**, and publication-ready **PDF reports**.
* **REST API Access**: Every report is accessible programmatically via versioned  endpoints for seamless integration with external Business Intelligence (BI) tools and custom dashboards.

---

## 8. Modern Visual IVR Builder & Unified Destination Engine

CaptainPBX features a modern IVR creation canvas backed by a unified destination routing architecture.



### Key Capabilities

* **Dual Interface**: Supports both a **Visual Canvas Graph** and a **Form-Based Editor** operating on a single unified graph model.
* **Flexible Step Actions**: Configurable step nodes including Play Audio, Collect Keypress, Route to Destination (Queue, Voicemail, Extension, Sub-IVR), and Hang Up.
* **Timeout & Retry Handling**: Customizable retry limits, invalid option fallbacks, Music on Hold (MOH) selections, and direct extension dialing toggles.
* **Unified Destination Catalog**: All IVR menus, inbound DID routes, ring groups, and feature codes direct traffic through a single, consistent destination routing engine.

---

## 9. User Portal & Self-Service Workspace

The **User Portal** is an independent React Single Page Application (SPA) designed to empower extension owners, desk staff, and contact center agents with self-service capabilities without exposing system or tenant administration settings.



### User Portal Features

* **Voicemail & Call Recording Management**: Listen, download, archive, or delete personal voicemail messages and recorded calls directly in the browser.
* **Directory & Personal Phonebooks**: Instant search across corporate directories, personal contacts, favorites, and team extension rosters.
* **Device & Key Configuration**: Inspect assigned SIP endpoints, WebRTC softphones, line appearances, and programmable BLF desk phone keys.
* **Self-Service Security**: Inbuilt enrollment wizard for  TOTP multi-factor authentication and emergency backup code management.
* **Call Rules & Forwarding**: Set personal call forwarding, do-not-disturb (DND) status, and custom ring duration preferences.
* **Live Emergency Alerts (Captain Code)**: Staff alerted by an emergency code see it in the portal at once, answer *I'm responding* or *Cannot*, and authorized staff can call a code or declare *All clear* from the browser.

---

## 10. Captain Apps: Captain Remind & Captain Code

**Captain Apps** are ready-made solutions built on top of the phone system. They reuse the PBX's own extensions, ring groups, paging, outbound routes, prompts and call records, so there is nothing extra to install or integrate.

### A. Captain Remind — Automated Reminder Calls
Automatic calls that remind people about anything (appointments, payments, renewals, deliveries) and record their answer.

* **Ready-Made Templates**: Templates for healthcare, finance, education, services and more, set to Monday–Friday 10:00–16:00 by default; every message, key and rule stays editable.
* **Keypad Answers**: The person presses a key to confirm, cancel, ask for a change or be transferred to staff; anything that needs a person lands on the **Today** worklist.
* **Audio Your Way**: Text read by Captain AI, or your own recording or upload, for the message and for every key's reply.
* **Safe Calling**: Calling hours, daily caps, retries, opt-out list, consent setting and answering-machine handling.
* **Test Before Live**: Test calls with a step-by-step tracker and a readiness checklist before a reminder type goes live.
* **Reminder Analytics**: Reach, confirmation and success rates, trends, a weekday × hour heat map, and CSV export.

### B. Captain Code — Emergency Code Manager
Emergency codes for hospitals, clinics, care homes, schools, factories, hotels and other sites: staff dial one number, the site hears it overhead, the right people are called, and every answer is recorded.

* **Your Own Codes**: Name, number to dial, priority, color, description and wording are all yours; start blank or from ready-made hospital sets (US plain language, US color codes, UK NHS, Australia, Canada) or a small-site set.
* **How a Code Is Called**: From any phone, optionally asking to confirm and for the room or location number; from the web; or from the user portal with *press and hold*. Who may call each code can be limited to chosen teams and extensions.
* **Everyone Alerted at Once**: Overhead announcements through existing **page groups**, and individual calls to **ring groups**, **extensions** and **mobile numbers**. Whoever answers presses 1 (*responding*) or 2 (*cannot*); unanswered calls are retried.
* **Emergency Priority**: Emergency and urgent codes are never refused because too many calls are in progress.
* **Built to Keep Working**: Everything needed to call a code runs inside the phone system, so codes still work if the web interface or event service is down; missed records are recovered from the phone system's own journal.
* **Live Incidents**: An active-incident board and portal alerts that stay only while someone still needs to act; acknowledge, add notes, change location, repeat the announcement, retry an alert, then **All clear** or **False alarm**. Incidents are never deleted.
* **Who Manages Incidents**: Chosen teams and extensions see the controls in the user portal; picking people is built for organizations with 1,000+ extensions.
* **Captain Code Reports**: Incidents by code, answers by channel, daily trend, weekday × hour heat map, busiest locations, time to first *responding*, and a full timeline per incident, with CSV, JSON, PDF and print.

> Captain Code helps staff call for help. It is not a fire alarm, mass-notification or nurse-call system and does not replace one. See [DISCLAIMER.md](DISCLAIMER.md).

---

## 🔄 Traditional Telephony Stacks vs. CaptainPBX Comparison Matrix

| Feature / Dimension | Traditional Telephony Stack | CaptainPBX Modern Control Plane |
| :--- | :--- | :--- |
| **Core Architecture** | Web GUI wrapper over Asterisk configuration files | Decoupled control plane built on Symfony, React, & MariaDB |
| **System Security** | Web server frequently runs as `root` with `sudo` access | Strict non-root `captain` user with allowlisted `captain-system-agent` |
| **Host Defense** | Manual iptables scripts or third-party add-ons | Native `nftables` firewall (Captain Shield) with GeoIP & IDS |
| **Multi-Tenancy** | Requires separate server instances or virtual machines | Enforced fail-closed multi-tenancy on a shared media engine |
| **API & Automation** | Custom PHP scripts or unversioned endpoints | Fully versioned `/api/v1` REST catalog with OpenAPI specifications |
| **Authentication** | Basic password authentication | Native TOTP Multi-Factor Authentication (Captain Auth) |
| **Certificate Management**| Manual Certbot command-line execution | Automated ACME HTTP-01 management (Captain Trust) in web UI |
| **Automated Testing & QA** | Manual or ad-hoc test scripts | Inbuilt PHPUnit test suite for Core platform services & modules |
| **Queue Analytics** | Basic third-party addon scripts | 27 built-in report categories with SLA math & PDF exports |
| **System Insights** | Manual CLI commands and log parsing | Real-time dashboards for calls, IVRs, conferences, & policies |
| **Reminder Calls** | Separate dialer products or custom scripts | Captain Remind: templates, keypad answers, worklist & analytics built in |
| **Emergency Codes** | Separate paging or alerting appliances | Captain Code: overhead + call-outs + portal alerts, incident timeline & reports |

---

## Documentation

| Document | Description |
| :--- | :--- |
| 💿 **[Download and install](RELEASES.md)** | Installer image, checksum, and first boot. |
| 📖 **[Architecture overview](architecture.md)** | Privilege levels, system agent, jobs, and network flows. |
| 🧠 **[Core architecture](core-architecture.md)** | Domain entities (`User`, `Identity`, `Extension`, `Device`) and how modules depend on each other. |
| 🔑 **[Key design principles](key-design-principles.md)** | Security, tenancy, the API, and the built-in services. |
| 🛡️ **[Captain Shield](shield.md)** | Host firewall: allow lists, SIP, countries, and intrusion bans. |
| 🧾 **[Captain Audit](captain-audit.md)** | Redacted trail of admin, portal, and sign-in changes. |
| 📊 **[Captain Insights](captain-insights.md)** | Queue, IVR, call, conference, and policy reports. |
| 🏢 **[Multi-tenant](multi-tenant.md)** | One appliance, isolated tenants, SIP domains, and caps. |
| 📞 **[Register a SIP phone](sip-registration.md)** | SIP server address, real FQDN, and organization SIP domain. |
| 📘 **[Guides](guides/README.md)** | The admin menu, in order, with a short setup page for each item. |
| 🐛 **[Issues and requests](https://github.com/captainpbx/captainpbx-issues)** | Where to report a bug, ask for a feature, and read about sponsorship. |

---

## License

CaptainPBX is free and open source software under the **GNU Affero General Public License v3.0 or later** ([LICENSE](LICENSE)), with additional terms under section 7 of that license ([NOTICE](NOTICE)):

- **Keep the attribution.** Every user interface must keep "Powered by CaptainPBX", a link to the source code and a link to the license.
- **No rebranding or white labelling.** The CaptainPBX names and logos are not licensed. A fork must use its own name and must not be presented as CaptainPBX. See [TRADEMARKS.md](TRADEMARKS.md).
- **Share your changes.** If you modify CaptainPBX and let people use it over a network, you must offer them your source code, as the AGPL requires.
- **Telecom responsibility.** The software comes with no warranty. Emergency calling, toll fraud, carrier charges, recording consent and lawful use are the operator's responsibility. See [DISCLAIMER.md](DISCLAIMER.md), which the administrator accepts in the setup wizard.

---
### ⚖️ Legal, Trademarks &amp; Attributions
* **Asterisk®**: Asterisk® is a registered trademark of Sangoma Technologies. CaptainPBX is an independent open-source control plane and appliance and is not sponsored by, endorsed by, or affiliated with Sangoma Technologies.
* **GeoIP Data**: Includes IP geolocation data from [DB-IP Lite](https://db-ip.com/db/lite.php), licensed under the [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/).
* **Threat Intelligence**: Threat intelligence feed integration powered by [APIBAN](https://apiban.org/).
