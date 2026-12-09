<div align="right">
  <a href="README.md">English</a> · <strong>Português (PT-BR)</strong>
</div>

# Nícolas Oliveira

**Engenheiro de TI & Segurança — Infraestrutura Corporativa, AppSec & Operações Agênticas de TI**

Mais de 5 anos administrando infraestrutura corporativa com mais de 300 endpoints — governança de **MDM/EMM**, **EDR**, **ZTNA**, **Active Directory** e virtualização **Linux / Proxmox**. Em paralelo à operação diária, projeto e entrego sistemas *secure-by-design*, ferramentas de **AppSec** e automações orientadas a APIs para substituir fluxos manuais frágeis.

Estudante de Computação na Universidade Federal Rural de Pernambuco (UFRPE) · Recife, PE

---

## Principais Projetos

### Segurança & AppSec

| Projeto | Problema & Arquitetura | Stack Principal |
| :--- | :--- | :--- |
| **[AssetDock](https://github.com/nicokaka/assetdock)**<br/><sub>[API](https://github.com/nicokaka/assetdock-api) · [Web](https://github.com/nicokaka/assetdock-web) · [App Online](https://assetdock-web.vercel.app)</sub> | Plataforma multi-tenant de gestão de ativos de TI (ITAM) construída com isolamento de tenant em schema compartilhado, RBAC de 5 papéis, sessões em cookie `HttpOnly` com `X-CSRF-Token` + JWT M2M, auditoria imutável, erros padronizados em RFC 9457 e testes com Testcontainers e Playwright. | `Java 21` `Spring Boot 3.5` `React 19` `TypeScript` `PostgreSQL 17` `Flyway` |
| **[Navodka](https://github.com/nicokaka/navodka-showcase)** | Hub multiplataforma de AppSec, Purple Team e Mini-ASPM. Unifica checagens de postura HTTP/TLS (`OWASP ASVS`), detecção de segredos anti-ReDoS com mascaramento obrigatório pré-banco, SCA lockfile-first (`OSV.dev` + `EPSS` + `CISA KEV`), ingestor universal `SARIF 2.1.0`, reteste escopado e relatórios sanitizados em PDF/HTML. | `Python 3.11+` `SQLite WAL` `OWASP ASVS` `SARIF 2.1.0` `Docker` |
| **[Seifi](https://github.com/nicokaka/seifi)** | Cofre pessoal *zero-knowledge* (*Desenvolvimento Ativo — Desktop Alpha `v0.1.0` / Mobile Beta*). Criptografia `AES-256-GCM` no cliente com hierarquia `Master Key -> KEK -> DEK`, recuperação via frase `BIP-39` de 12 palavras, desbloqueio biométrico em hardware e sincronização criptografada em nuvem. | `Tauri` `Rust` `TypeScript` `React Native` `SQLite` |
| **[Homelab Threat Detection](https://github.com/nicokaka/homelab-threat-detection)** | Laboratório prático de engenharia de detecção simulando cenários reais de ataque e resposta automatizada em nível de host mapeada ao framework `MITRE ATT&CK`. | `Python` `iptables` `Linux` `VirtualBox` |

### Plataformas & SaaS em Produção

| Projeto | Problema & Arquitetura | Stack Principal |
| :--- | :--- | :--- |
| **[Açucena Fleet / SmartPipa](https://github.com/nicokaka/gestao-acucena)** | SaaS multi-tenant *offline-first* de logística e gestão de frota em produção. Combina painel web admin/B2B em React 19, app Android nativo (`Flutter` + `Drift` SQLite + OTA), PWA para iPhone/Web (`IndexedDB` + cerca geográfica de 200m), `54` Firebase Cloud Functions Gen 2, RBAC granular, motor fiscal e integrações bancárias via `mTLS`. | `React 19` `Flutter` `TypeScript` `Firebase Gen 2` `Firestore Rules` `mTLS` |
| **[MarketHunter](https://github.com/nicokaka/market-hunter-showcase)** | Plataforma B2B de inteligência comercial transformando dados públicos de importação brasileira em analytics de custo unitário. Possui streaming ETL de CSVs no navegador, swap atômico sem downtime, cálculo ponderado de `CIF/KG` validado por 33 testes automatizados e Row-Level Security (`RLS`) no PostgreSQL. | `Next.js 16` `TypeScript` `Supabase` `PostgreSQL RLS` `Recharts` |

### Automação Corporativa & Engenharia Fiscal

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

## Operações Agênticas de TI & Automação via APIs

Além de aplicações completas, desenvolvo SDKs operacionais, CLIs e *Agent Skills* para operar infraestrutura corporativa programaticamente via APIs REST e OAuth 2.0:

- **Ciclo de Vida & Migração MDM / EMM:** consulta automatizada de inventário, diagnóstico de políticas, auditoria de conformidade e fluxos de migração entre plataformas para frotas móveis corporativas.
- **Governança de Identidade & E-mail (OAuth 2.0):** administração programática de contas, redefinição de MFA/TOTP, gestão de grupos e regras de encaminhamento em ambientes corporativos.
- **Reconciliação de Ativos & Telecom:** extração automatizada de faturas em PDF cruzada com planilhas de inventário para auditar linhas ativas, detectar ativos ociosos e manter histórico permanente de titulares.

---

## Stack Técnica

| Domínio | Tecnologias & Práticas |
| :--- | :--- |
| **Segurança & AppSec** | `OWASP ASVS` `RBAC` `Session + CSRF` `JWT` `Zero-Knowledge (AES-256-GCM / BIP-39)` `SARIF 2.1.0` `MITRE ATT&CK` `EDR` `ZTNA` `MDM/EMM` |
| **Backend & Dados** | `Java 21` `Spring Boot 3.5` `Python` `FastAPI` `Flask` `Node.js` `Rust` `PostgreSQL 17` `Oracle / PL-SQL` `SQLite (WAL)` `Supabase RLS` `Flyway` |
| **Frontend & Mobile** | `React 19` `Next.js 16` `TypeScript` `Vite` `Tailwind CSS` `Flutter / Dart` `React Native` `Tauri` `Electron` `PWA (IndexedDB)` |
| **Infraestrutura & Ops** | `Linux (Debian/Ubuntu)` `Proxmox VE` `VMware` `Docker` `Windows Server (Active Directory)` `GitHub Actions` `Nginx` `mTLS` |
| **Automação & IA** | `Playwright` `SDKs REST / OAuth 2.0` `Workflows & Skills Agênticas` `Google Gemini AI` `PowerShell` `Bash` |

---

## Formação & Base Técnica

- **Licenciatura em Computação** — Universidade Federal Rural de Pernambuco (UFRPE), EAD *(Em andamento)*
- **Formações Técnicas Concluídas:**
  - *Google Cybersecurity Professional Certificate* — Foundations of Cybersecurity
  - *Cisco Networking Academy* — Networking Basics & Introduction to Cybersecurity

---

## Atividade

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nicokaka/nicokaka/output/github-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/nicokaka/nicokaka/output/github-snake.svg" />
    <img alt="Grade de Atividade de Contribuições" src="https://raw.githubusercontent.com/nicokaka/nicokaka/output/github-snake-dark.svg" width="100%" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=nicokaka&theme=github_dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=nicokaka&theme=default" />
    <img alt="Resumo de Atividade no GitHub" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=nicokaka&theme=github_dark" width="660" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com/?user=nicokaka&theme=github-dark-blue&hide_border=true&date_format=j%20M%5B%20Y%5D" />
    <source media="(prefers-color-scheme: light)" srcset="https://streak-stats.demolab.com/?user=nicokaka&theme=default&hide_border=true&date_format=j%20M%5B%20Y%5D" />
    <img alt="Sequência de Contribuições no GitHub" src="https://streak-stats.demolab.com/?user=nicokaka&theme=github-dark-blue&hide_border=true&date_format=j%20M%5B%20Y%5D" height="175" />
  </picture>
</p>

---

## Contato

- **GitHub:** [github.com/nicokaka](https://github.com/nicokaka)
- **E-mail:** [nicolas.araujo.it@gmail.com](mailto:nicolas.araujo.it@gmail.com)
