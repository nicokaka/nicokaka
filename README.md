<div align="right">
  <a href="#versão-em-português-pt-br">Português (PT-BR)</a>
</div>

# Nícolas Oliveira

**IT & Security Engineer — Enterprise Infrastructure, AppSec & Agentic IT Operations**

5+ years managing enterprise infrastructure across 300+ endpoints — MDM/EMM governance, EDR, ZTNA, Active Directory, and Linux/Proxmox virtualization. Outside daily operations, I design and ship secure-by-design applications, AppSec tooling, and API-driven automation that replace fragile manual workflows.

Computing student at Universidade Federal Rural de Pernambuco (UFRPE) · Recife, Brazil

---

## Selected Engineering Work

### Security & AppSec Engineering

| Project | Problem & Architecture | Core Stack |
| :--- | :--- | :--- |
| **[AssetDock](https://github.com/nicokaka/assetdock)**<br/><sub>[API](https://github.com/nicokaka/assetdock-api) · [Web](https://github.com/nicokaka/assetdock-web) · [Live App](https://assetdock-web.vercel.app)</sub> | Multi-tenant IT Asset Management (ITAM) platform built around shared-schema tenant isolation, 5-role RBAC, server-side cookie sessions with `X-CSRF-Token` + M2M JWT, immutable audit trails, RFC 9457 error handling, and Testcontainers / Playwright testing. | `Java 21` `Spring Boot 3.5` `React 19` `TypeScript` `PostgreSQL 17` `Flyway` |
| **[Navodka](https://github.com/nicokaka/navodka-showcase)** | Cross-platform AppSec, Purple Team & Mini-ASPM hub. Unifies OWASP ASVS HTTP/TLS posture checks, anti-ReDoS secret scanning with mandatory pre-storage redaction, lockfile SCA (`OSV.dev` + `EPSS` + `CISA KEV`), universal SARIF 2.1.0 ingestion, scoped retesting, and sanitized PDF/HTML reporting. | `Python 3.11+` `SQLite WAL` `OWASP ASVS` `SARIF 2.1.0` `Docker` |
| **[Seifi](https://github.com/nicokaka/seifi)** | Zero-knowledge personal vault (*Active Development — Desktop Alpha `v0.1.0` / Mobile Beta*). Client-side `AES-256-GCM` encryption with `Master Key -> KEK -> DEK` key wrapping, `BIP-39` 12-word recovery, hardware-backed biometric unlock, and encrypted cloud sync. | `Tauri` `Rust` `TypeScript` `React Native` `SQLite` |
| **[Homelab Threat Detection](https://github.com/nicokaka/homelab-threat-detection)** | Hands-on detection engineering lab simulating real-world attack scenarios and automated host-level response mapped to `MITRE ATT&CK`. | `Python` `iptables` `Linux` `VirtualBox` |

### Production Platforms & SaaS

| Project | Problem & Architecture | Core Stack |
| :--- | :--- | :--- |
| **[Açucena Fleet / SmartPipa](https://github.com/nicokaka/gestao-acucena)** | Multi-tenant offline-first fleet and logistics SaaS in active production. Combines a React 19 admin/B2B portal, native Flutter Android app (`Drift` SQLite + OTA), iPhone/Web PWA (`IndexedDB` + 200m geofence), 54 Firebase Cloud Functions Gen 2, granular RBAC, fiscal engines, and `mTLS` banking integrations. | `React 19` `Flutter` `TypeScript` `Firebase Gen 2` `Firestore Rules` `mTLS` |
| **[MarketHunter](https://github.com/nicokaka/market-hunter-showcase)** | B2B trade intelligence platform turning public Brazilian import data into unit-cost analytics. Features browser-side streaming CSV ingestion, atomic staging-to-production swap, weighted `CIF/KG` invariant validation (33 automated tests), and PostgreSQL Row-Level Security (`RLS`). | `Next.js 16` `TypeScript` `Supabase` `PostgreSQL RLS` `Recharts` |

### Enterprise Automation & Fiscal Engineering

| Project | Problem & Architecture | Core Stack |
| :--- | :--- | :--- |
| **[Vigia Fiscal](https://github.com/nicokaka/vigia-fiscal-showcase)** | Autonomous regulatory monitoring engine polling multi-state SEFAZ portals, SOAP WebServices, and official gazettes with Google Gemini AI severity classification (`Critical` / `Attention` / `Info`), exponential-backoff resilience, and Teams/SMTP deadline alerts. | `Python` `Flask` `Playwright` `Gemini AI` `SQLite` `Docker` |
| **[Smart Service Desk Automator](https://github.com/nicokaka/smart-service-desk-automator)** | Native Windows desktop agent automating batch IT ticket workflows with a dual-path engine: direct REST API execution with automatic Playwright browser fallback plus AI-assisted classification. | `Electron` `Node.js` `Playwright` `Gemini AI` |
| **[Damarys FiscalLink](https://github.com/nicokaka/damarys-fiscallink)** | Zero-server, in-browser utility parsing multi-megabyte financial Excel workbooks locally via `SheetJS` to generate validated SPED (`E316`) / GNRE imports, cutting manual tax entry by ~80%. | `JavaScript` `SheetJS` `SPA` |
| **[HebronAutoXML](https://github.com/nicokaka/hebron-autoxml)** | Desktop utility automating Brazilian `NF-e` / `CT-e` XML retrieval directly from SEFAZ national endpoints via `A1` digital certificates with duplicate filtering and status reporting. | `Python` `SEFAZ SOAP` `A1 Certificate` |

Additional internal enterprise systems in production (source private):
- **EFD-REINF Hub Fiscal:** Multi-company fiscal reconciliation platform (`FastAPI` + `React 18` + `SQLite` + `Docker`) performing deterministic coordinate-based PDF extraction, `R-4020`/`R-2010` tax cross-auditing, and automated spreadsheet generation validated against real monthly closings.
- **Batch Tax Return Validator:** Automated sales-vs-return fiscal audit engine (`TypeScript` strict + `Oracle` staging integration, `88/88` automated tests) eliminating manual ERP invoice entry.

---

## Agentic IT Operations & API Automation

Beyond standalone applications, I build operational SDKs, CLIs, and AI-agent skill packs to manage corporate infrastructure programmatically via REST and OAuth 2.0 APIs:

- **MDM / EMM Lifecycle & Migration:** Automated device inventory lookups, policy diagnostics, compliance auditing, and cross-platform migration workflows across enterprise Android/mobile fleets.
- **Identity & Mail Governance (OAuth 2.0):** Programmatic user lifecycle administration, MFA/TOTP resets, group management, and forwarding controls for corporate mail tenants.
- **Telecom & Asset Reconciliation:** Automated PDF invoice parsing cross-referenced against carrier inventory spreadsheets to audit active lines, detect unused assets, and maintain historical ownership logs.

---

## Technical Stack

| Domain | Technologies & Practices |
| :--- | :--- |
| **Security & AppSec** | `OWASP ASVS` `RBAC` `Session + CSRF` `JWT` `Zero-Knowledge (AES-256-GCM / BIP-39)` `SARIF 2.1.0` `MITRE ATT&CK` `EDR` `ZTNA` `MDM/EMM` |
| **Backend & Data** | `Java 21` `Spring Boot 3.5` `Python` `FastAPI` `Flask` `Node.js` `Rust` `PostgreSQL 17` `Oracle / PL-SQL` `SQLite (WAL)` `Supabase RLS` `Flyway` |
| **Frontend & Mobile** | `React 19` `Next.js 16` `TypeScript` `Vite` `Tailwind CSS` `Flutter / Dart` `React Native` `Tauri` `Electron` `PWA (IndexedDB)` |
| **Infrastructure & Ops** | `Linux (Debian/Ubuntu)` `Proxmox VE` `VMware` `Docker` `Windows Server (Active Directory)` `GitHub Actions` `Nginx` `mTLS` |
| **Automation & AI** | `Playwright` `REST / OAuth 2.0 SDKs` `AI Agent Workflows & Skills` `Google Gemini AI` `PowerShell` `Bash` |

---

## Foundations & Education

- **B.Ed. / Degree in Computing (`Licenciatura em Computação`)** — Universidade Federal Rural de Pernambuco (UFRPE), Distance Learning *(In Progress)*
- **Completed Technical Training:**
  - *Google Cybersecurity Professional Certificate* — Foundations of Cybersecurity
  - *Cisco Networking Academy* — Networking Basics & Introduction to Cybersecurity

---

## Activity

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nicokaka/nicokaka/output/github-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/nicokaka/nicokaka/output/github-snake.svg" />
    <img alt="Contribution Activity Grid" src="https://raw.githubusercontent.com/nicokaka/nicokaka/output/github-snake-dark.svg" width="100%" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=nicokaka&theme=github_dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=nicokaka&theme=default" />
    <img alt="GitHub Activity Summary" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=nicokaka&theme=github_dark" width="660" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com/?user=nicokaka&theme=github-dark-blue&hide_border=true&date_format=j%20M%5B%20Y%5D" />
    <source media="(prefers-color-scheme: light)" srcset="https://streak-stats.demolab.com/?user=nicokaka&theme=default&hide_border=true&date_format=j%20M%5B%20Y%5D" />
    <img alt="GitHub Streak" src="https://streak-stats.demolab.com/?user=nicokaka&theme=github-dark-blue&hide_border=true&date_format=j%20M%5B%20Y%5D" height="175" />
  </picture>
</p>

---

## Contact

- **GitHub:** [github.com/nicokaka](https://github.com/nicokaka)
- **Email:** [nicolas.araujo.it@gmail.com](mailto:nicolas.araujo.it@gmail.com)

---

<details id="versão-em-português-pt-br">
<summary><strong>Versão em Português (PT-BR)</strong></summary>

### Sobre Mim

**Engenheiro de TI & Segurança — Infraestrutura Corporativa, AppSec & Operações Agênticas de TI**

Mais de 5 anos administrando infraestrutura corporativa com mais de 300 endpoints — governança de **MDM/EMM**, **EDR**, **ZTNA**, **Active Directory** e virtualização **Linux / Proxmox**. Em paralelo à operação diária, projeto e entrego sistemas *secure-by-design*, ferramentas de **AppSec** e automações orientadas a APIs para eliminar gargalos manuais.

Estudante de **Computação na UFRPE** (EAD) · Recife, PE

---

### Principais Projetos

#### Segurança & AppSec
- **[AssetDock](https://github.com/nicokaka/assetdock)** ([API](https://github.com/nicokaka/assetdock-api) · [Web](https://github.com/nicokaka/assetdock-web) · [App Online](https://assetdock-web.vercel.app)) — Plataforma multi-tenant de gestão de ativos de TI (ITAM) em `Java 21 / Spring Boot 3.5` + `React 19 / TypeScript` + `PostgreSQL 17`, com isolamento por organização, RBAC de 5 níveis, sessões em cookie `HttpOnly` + proteção CSRF, auditoria imutável e testes com Testcontainers e Playwright.
- **[Navodka](https://github.com/nicokaka/navodka-showcase)** — Hub multiplataforma de AppSec, Purple Team e Mini-ASPM em `Python` + `SQLite WAL`: postura HTTP/TLS (`OWASP ASVS`), detecção de segredos anti-ReDoS com mascaramento obrigatório pré-banco, SCA lockfile-first (`OSV.dev` + `EPSS` + `CISA KEV`), ingestor universal `SARIF 2.1.0`, reteste escopado e relatórios sanitizados em PDF/HTML.
- **[Seifi](https://github.com/nicokaka/seifi)** — Cofre pessoal *zero-knowledge* (*Desenvolvimento Ativo — Desktop Alpha `v0.1.0` / Mobile Beta*) com `Tauri`, `Rust` e `React Native`, criptografia `AES-256-GCM`, hierarquia `Master Key -> KEK -> DEK`, frase `BIP-39` e biometria no Keystore/Keyring.
- **[Homelab Threat Detection](https://github.com/nicokaka/homelab-threat-detection)** — Laboratório prático de engenharia de detecção e resposta automatizada mapeada ao framework `MITRE ATT&CK`.

#### Plataformas & SaaS em Produção
- **[Açucena Fleet / SmartPipa](https://github.com/nicokaka/gestao-acucena)** — SaaS multi-tenant *offline-first* de logística e gestão de frota em produção: painel web `React 19 + TypeScript`, app Android nativo (`Flutter` + `Drift` SQLite), PWA para iPhone (`IndexedDB` + geofence), `54` Firebase Cloud Functions Gen 2, matriz granular de permissões, motor fiscal e integração bancária via `mTLS`.
- **[MarketHunter](https://github.com/nicokaka/market-hunter-showcase)** — Plataforma B2B de inteligência de importação brasileira (`Next.js 16`, `TypeScript`, `Supabase PostgreSQL RLS`), com streaming ETL no navegador, swap atômico sem downtime e cálculo de custo ponderado `CIF/KG` validado por 33 testes automatizados.

#### Automação Corporativa & Engenharia Fiscal
- **[Vigia Fiscal](https://github.com/nicokaka/vigia-fiscal-showcase)** — Monitor regulatório autônomo (`Python`, `Flask`, `Playwright`, `Google Gemini AI`, `Docker`) para portais SEFAZ, WebServices SOAP e diários oficiais com triagem em 3 níveis de criticidade e alertas proativos.
- **[Smart Service Desk Automator](https://github.com/nicokaka/smart-service-desk-automator)** — Agente desktop (`Electron`, `Node.js`, `Playwright`, `Gemini AI`) com arquitetura dual-path (API REST + fallback em navegador) para operações em Service Desk.
- **[Damarys FiscalLink](https://github.com/nicokaka/damarys-fiscallink)** — Utilitário 100% offline no navegador (`JavaScript` + `SheetJS`) para conciliação e geração de importações SPED (`E316`) / GNRE, reduzindo ~80% da digitação manual.
- **[HebronAutoXML](https://github.com/nicokaka/hebron-autoxml)** — Aplicação desktop em `Python` para download automatizado de XMLs `NF-e` / `CT-e` na SEFAZ com certificado digital `A1`.
- **Sistemas Corporativos Internos (código privado):** *EFD-REINF Hub Fiscal* (`FastAPI` + `React 18` + `Docker` para conciliação determinística `R-4020`/`R-2010`) e *Validador Fiscal de Devoluções* (`TypeScript` strict + integração Oracle staging, `88/88` testes).

---

### Operações Agênticas de TI & Automação via APIs

Desenvolvo SDKs, CLIs e *Agent Skills* para operar infraestrutura corporativa via APIs REST e OAuth 2.0:

- **MDM / EMM:** consulta de inventário, diagnóstico de conformidade e automação de migração entre plataformas de gerenciamento móvel.
- **Identidade & E-mail Corporativo (OAuth 2.0):** provisionamento de contas, redefinição de MFA/TOTP, gestão de grupos e regras de encaminhamento.
- **Auditoria de Ativos & Telecom:** cruzamento automatizado entre faturas PDF e planilhas de inventário com histórico permanente de titulares.

---

### Formação

- **Licenciatura em Computação** — Universidade Federal Rural de Pernambuco (UFRPE), EAD *(Em andamento)*
- **Formações Concluídas:** *Google Cybersecurity (Foundations of Cybersecurity)* · *Cisco Networking Academy (Networking Basics & Introduction to Cybersecurity)*

</details>
