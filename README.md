<a name="en"></a>
<div align="right">
  <a href="#selected-engineering-work">Projects</a> · <a href="#agentic-it-operations--api-automation">IT Ops</a> · <a href="#technical-stack">Stack</a> · <a href="#activity">Activity</a> · <a href="#contact">Contact</a> &nbsp;|&nbsp; <a href="#pt-br">🇧🇷 Português</a>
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

<a name="pt-br"></a>
<div align="right">
  <a href="#en">🇺🇸 English</a> · <a href="#technical-stack">Stack Técnica</a> · <a href="#activity">Atividade</a>
</div>

## 🇧🇷 Português (PT-BR)

### Sobre Mim

**Engenheiro de TI & Segurança — Infraestrutura Corporativa, AppSec & Operações Agênticas de TI**

Mais de 5 anos administrando infraestrutura corporativa com mais de 300 endpoints — governança de **MDM/EMM**, **EDR**, **ZTNA**, **Active Directory** e virtualização **Linux / Proxmox**. Em paralelo à operação diária, projeto e entrego sistemas *secure-by-design*, ferramentas de **AppSec** e automações orientadas a APIs para substituir fluxos manuais frágeis.

Estudante de Computação na Universidade Federal Rural de Pernambuco (UFRPE) · Recife, PE

---

### Principais Projetos

#### Segurança & AppSec

| Projeto | Problema & Arquitetura | Stack Principal |
| :--- | :--- | :--- |
| **[AssetDock](https://github.com/nicokaka/assetdock)**<br/><sub>[API](https://github.com/nicokaka/assetdock-api) · [Web](https://github.com/nicokaka/assetdock-web) · [App Online](https://assetdock-web.vercel.app)</sub> | Plataforma multi-tenant de gestão de ativos de TI (ITAM) construída com isolamento de tenant em schema compartilhado, RBAC de 5 papéis, sessões em cookie `HttpOnly` com `X-CSRF-Token` + JWT M2M, auditoria imutável, erros padronizados em RFC 9457 e testes com Testcontainers e Playwright. | `Java 21` `Spring Boot 3.5` `React 19` `TypeScript` `PostgreSQL 17` `Flyway` |
| **[Navodka](https://github.com/nicokaka/navodka-showcase)** | Hub multiplataforma de AppSec, Purple Team e Mini-ASPM. Unifica checagens de postura HTTP/TLS (`OWASP ASVS`), detecção de segredos anti-ReDoS com mascaramento obrigatório pré-banco, SCA lockfile-first (`OSV.dev` + `EPSS` + `CISA KEV`), ingestor universal `SARIF 2.1.0`, reteste escopado e relatórios sanitizados em PDF/HTML. | `Python 3.11+` `SQLite WAL` `OWASP ASVS` `SARIF 2.1.0` `Docker` |
| **[Seifi](https://github.com/nicokaka/seifi)** | Cofre pessoal *zero-knowledge* (*Desenvolvimento Ativo — Desktop Alpha `v0.1.0` / Mobile Beta*). Criptografia `AES-256-GCM` no cliente com hierarquia `Master Key -> KEK -> DEK`, recuperação via frase `BIP-39` de 12 palavras, desbloqueio biométrico em hardware e sincronização criptografada em nuvem. | `Tauri` `Rust` `TypeScript` `React Native` `SQLite` |
| **[Homelab Threat Detection](https://github.com/nicokaka/homelab-threat-detection)** | Laboratório prático de engenharia de detecção simulando cenários reais de ataque e resposta automatizada em nível de host mapeada ao framework `MITRE ATT&CK`. | `Python` `iptables` `Linux` `VirtualBox` |

#### Plataformas & SaaS em Produção

| Projeto | Problema & Arquitetura | Stack Principal |
| :--- | :--- | :--- |
| **[Açucena Fleet / SmartPipa](https://github.com/nicokaka/gestao-acucena)** | SaaS multi-tenant *offline-first* de logística e gestão de frota em produção. Combina painel web admin/B2B em React 19, app Android nativo (`Flutter` + `Drift` SQLite + OTA), PWA para iPhone/Web (`IndexedDB` + cerca geográfica de 200m), `54` Firebase Cloud Functions Gen 2, RBAC granular, motor fiscal e integrações bancárias via `mTLS`. | `React 19` `Flutter` `TypeScript` `Firebase Gen 2` `Firestore Rules` `mTLS` |
| **[MarketHunter](https://github.com/nicokaka/market-hunter-showcase)** | Plataforma B2B de inteligência comercial transformando dados públicos de importação brasileira em analytics de custo unitário. Possui streaming ETL de CSVs no navegador, swap atômico sem downtime, cálculo ponderado de `CIF/KG` validado por 33 testes automatizados e Row-Level Security (`RLS`) no PostgreSQL. | `Next.js 16` `TypeScript` `Supabase` `PostgreSQL RLS` `Recharts` |

#### Automação Corporativa & Engenharia Fiscal

| Projeto | Problema & Arquitetura | Stack Principal |
| :--- | :--- | :--- |
| **[Vigia Fiscal](https://github.com/nicokaka/vigia-fiscal-showcase)** | Motor autônomo de monitoramento regulatório que consulta portais estaduais da SEFAZ, WebServices SOAP e diários oficiais com classificação de criticidade via Google Gemini AI (`Crítico` / `Atenção` / `Informativo`), retry com backoff exponencial e alertas de prazo via Teams/SMTP. | `Python` `Flask` `Playwright` `Gemini AI` `SQLite` `Docker` |
| **[Smart Service Desk Automator](https://github.com/nicokaka/smart-service-desk-automator)** | Agente desktop nativo para Windows que automatiza fluxos em lote de chamados de TI com motor dual-path: execução direta via API REST com fallback automático em navegador Playwright e classificação assistida por IA. | `Electron` `Node.js` `Playwright` `Gemini AI` |
| **[Damarys FiscalLink](https://github.com/nicokaka/damarys-fiscallink)** | Utilitário zero-servidor executado 100% no navegador via `SheetJS` para parsing local de planilhas financeiras pesadas e geração de importações SPED (`E316`) / GNRE validadas, reduzindo ~80% da digitação manual. | `JavaScript` `SheetJS` `SPA` |
| **[HebronAutoXML](https://github.com/nicokaka/hebron-autoxml)** | Aplicação desktop em `Python` para download automatizado de XMLs `NF-e` / `CT-e` diretamente nos webservices nacionais da SEFAZ via certificado digital `A1`, com filtragem de duplicidades e relatório de status. | `Python` `SEFAZ SOAP` `A1 Certificate` |

Sistemas corporativos internos adicionais em produção (código privado):
- **EFD-REINF Hub Fiscal:** Plataforma multiempresa de conciliação fiscal (`FastAPI` + `React 18` + `SQLite` + `Docker`) para extração determinística de PDFs por coordenadas, auditoria cruzada `R-4020`/`R-2010` e exportação automatizada validada contra fechamentos mensais reais.
- **Batch Tax Return Validator:** Motor automatizado de auditoria fiscal entre notas de saída e devoluções (`TypeScript` strict + integração de staging Oracle, `88/88` testes automatizados) eliminando lançamento manual no ERP.

---

### Operações Agênticas de TI & Automação via APIs

Além de aplicações completas, desenvolvo SDKs operacionais, CLIs e *Agent Skills* para operar infraestrutura corporativa programaticamente via APIs REST e OAuth 2.0:

- **Ciclo de Vida & Migração MDM / EMM:** consulta automatizada de inventário, diagnóstico de políticas, auditoria de conformidade e fluxos de migração entre plataformas para frotas móveis corporativas.
- **Governança de Identidade & E-mail (OAuth 2.0):** administração programática de contas, redefinição de MFA/TOTP, gestão de grupos e regras de encaminhamento em ambientes corporativos.
- **Reconciliação de Ativos & Telecom:** extração automatizada de faturas em PDF cruzada com planilhas de inventário para auditar linhas ativas, detectar ativos ociosos e manter histórico permanente de titulares.

---

### Formação & Base Técnica

- **Licenciatura em Computação** — Universidade Federal Rural de Pernambuco (UFRPE), EAD *(Em andamento)*
- **Formações Técnicas Concluídas:**
  - *Google Cybersecurity Professional Certificate* — Foundations of Cybersecurity
  - *Cisco Networking Academy* — Networking Basics & Introduction to Cybersecurity

---

### Contato

- **GitHub:** [github.com/nicokaka](https://github.com/nicokaka)
- **E-mail:** [nicolas.araujo.it@gmail.com](mailto:nicolas.araujo.it@gmail.com)
- **Voltar:** [🇺🇸 English](#en) · [Stack Técnica](#technical-stack) · [Atividade](#activity)
