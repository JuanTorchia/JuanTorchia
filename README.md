<div align="center">

```text
01001010 01010101 01000001 01001110 01000011 01001000 01001001
00101110 01000100 01000101 01010110

> boot: public engineering lab
> node: juanchi.dev
> status: online

             j u a n c h i . d e v
             =====================

 secure systems | digital trust | ai-assisted engineering
```

### Juan Torchia

**Software Architect** building secure enterprise systems, digital identity tooling, PKI workflows, IDE plugins, and AI-assisted engineering harnesses.

[juanchi.dev](https://juanchi.dev/en) · [GMM Hub tools](https://gmmhub.net/products) · [LinkedIn](https://www.linkedin.com/in/jtorchia-dev/) · [GitHub](https://github.com/JuanTorchia) · Buenos Aires, Argentina

![GitHub profile view counter for JuanTorchia](https://komarev.com/ghpvc/?username=JuanTorchia&style=flat-square&color=blue)

</div>

---

## Proof First

I build production-shaped tools and publish the evidence: marketplace plugins, reproducible labs, technical writing, and working prototypes.

| Signal | Evidence |
|---|---|
| Shipped tooling | VS Code extensions and JetBrains plugins: an X.509 certificate viewer, HAProxy, nginx, Traefik, and VCL language servers, Apache and Caddyfile config linters, and Windows Batch/CMD support |
| Public traction | Live download stats from JetBrains Marketplace, VS Code Marketplace, and Open VSX |
| Security depth | PKI, X.509, TLS lint against Mozilla guidelines, digital signatures, post-quantum signing, Auth0 approval flows |
| Architecture depth | Java/Spring modernization, PostgreSQL-backed benchmarks, observability labs |
| AI engineering | Agent approval flows, coding-agent harnesses, editorial pipelines, validation loops |

> I am not trying to look like a framework brochure. I care about tools that survive contact with production, certificates, logs, broken configs, real users, and the strange little corners where systems usually fail.

---

## Marketplace Traction

I ship editor tooling that people can install from real marketplaces, not only clone from GitHub. Product pages and docs live at [gmmhub.net](https://gmmhub.net/products).

| Product | What it does | Live signal |
|---|---|---|
| [CertView X.509 for JetBrains IDEs](https://plugins.jetbrains.com/plugin/30727-certview-x-509) | Release 1.8.4 packages local X.509, chain, CSR, CRL, PKCS#7 and keystore inspection with Certificate Radar, tested examples and explicit trust boundaries. [Product page](https://gmmhub.net/products/certview-jetbrains). | ![CertView X.509 JetBrains plugin version](https://img.shields.io/jetbrains/plugin/v/30727?style=flat-square&logo=jetbrains&label=version) ![CertView X.509 JetBrains Marketplace downloads](https://img.shields.io/jetbrains/plugin/d/30727?style=flat-square&logo=jetbrains&label=downloads) |
| [CertView for VS Code](https://marketplace.visualstudio.com/items?itemName=gmm.certview) | Release 0.14.2 brings local certificate, key, chain, keystore, cert-manager and Remote Hosts Radar tooling to VS Code and Open VSX editors, backed by tested examples. [Product page](https://gmmhub.net/products/certview-vscode). | ![CertView VS Code extension version](https://vsmarketplacebadges.dev/version-short/gmm.certview.svg?subject=version&style=flat-square&color=0078d4) ![CertView VS Code Marketplace installs](https://vsmarketplacebadges.dev/installs-short/gmm.certview.svg?subject=installs&style=flat-square&color=0078d4) [![CertView Open VSX downloads](https://img.shields.io/open-vsx/dt/gmm/certview?style=flat-square&label=open%20vsx)](https://open-vsx.org/extension/gmm/certview) |
| [HAProxy Config for VS Code](https://marketplace.visualstudio.com/items?itemName=gmm.gmm-haproxy-vscode) | Release 0.12.0: version-aware validation for HAProxy 2.4–3.5 with a keyword catalog generated from the upstream manuals, routing logic lint (rules HAProxy evaluates in a different order, unreachable `use_backend`, missing timeouts), TLS lint against Mozilla Server Side TLS, certificate checks, completions, hover docs, snippets, formatting, and tested examples. [Product page](https://gmmhub.net/products/haproxy-config-vscode). | ![HAProxy Config VS Code extension version](https://vsmarketplacebadges.dev/version-short/gmm.gmm-haproxy-vscode.svg?subject=version&style=flat-square&color=0078d4) ![HAProxy Config VS Code Marketplace installs](https://vsmarketplacebadges.dev/installs-short/gmm.gmm-haproxy-vscode.svg?subject=installs&style=flat-square&color=0078d4) [![HAProxy Config Open VSX downloads](https://img.shields.io/open-vsx/dt/gmm/gmm-haproxy-vscode?style=flat-square&label=open%20vsx)](https://open-vsx.org/extension/gmm/gmm-haproxy-vscode) |
| [NGINX Config for VS Code](https://marketplace.visualstudio.com/items?itemName=gmm.gmm-nginx-vscode) | Release 0.8.2 includes tested examples for ingress-nginx migration guidance, Kubernetes Gateway API validation, nginx-to-Caddy/Traefik conversion, 841 nginx directives, TLS and certificate checks, formatting, and Open in CertView. [Product page](https://gmmhub.net/products/nginx-config-vscode). | ![NGINX Config VS Code extension version](https://vsmarketplacebadges.dev/version-short/gmm.gmm-nginx-vscode.svg?subject=version&style=flat-square&color=0078d4) ![NGINX Config VS Code Marketplace installs](https://vsmarketplacebadges.dev/installs-short/gmm.gmm-nginx-vscode.svg?subject=installs&style=flat-square&color=0078d4) [![NGINX Config Open VSX downloads](https://img.shields.io/open-vsx/dt/gmm/gmm-nginx-vscode?style=flat-square&label=open%20vsx)](https://open-vsx.org/extension/gmm/gmm-nginx-vscode) |
| [Apache Config for VS Code](https://gmmhub.net/products/apache-config-vscode) | Release 0.2.2 documents five CI-verified workflows for Apache httpd and `.htaccess`: 731 directives, context and AllowOverride checks, mod_rewrite validation, TLS/security lint, certificate details, conservative formatting, and Open in CertView. | ![Apache Config VS Code extension version](https://vsmarketplacebadges.dev/version-short/gmm.gmm-apache-vscode.svg?subject=version&style=flat-square&color=0078d4) ![Apache Config VS Code Marketplace installs](https://vsmarketplacebadges.dev/installs-short/gmm.gmm-apache-vscode.svg?subject=installs&style=flat-square&color=0078d4) [![Apache Config Open VSX downloads](https://img.shields.io/open-vsx/dt/gmm/gmm-apache-vscode?style=flat-square&label=open%20vsx)](https://open-vsx.org/extension/gmm/gmm-apache-vscode) |
| [Caddyfile for VS Code](https://gmmhub.net/products/caddyfile-vscode) | Release 0.1.3 adds four CI-verified example scenarios to the Caddyfile linter and language server: placement/import checks, TLS/security lint, certificate details, `caddy fmt`-consistent formatting, and Open in CertView. | ![Caddyfile VS Code extension version](https://vsmarketplacebadges.dev/version-short/gmm.gmm-caddy-vscode.svg?subject=version&style=flat-square&color=0078d4) ![Caddyfile VS Code Marketplace installs](https://vsmarketplacebadges.dev/installs-short/gmm.gmm-caddy-vscode.svg?subject=installs&style=flat-square&color=0078d4) [![Caddyfile Open VSX downloads](https://img.shields.io/open-vsx/dt/gmm/gmm-caddy-vscode?style=flat-square&label=open%20vsx)](https://open-vsx.org/extension/gmm/gmm-caddy-vscode) |
| [Traefik Config for VS Code](https://gmmhub.net/products/traefik-vscode) | Release 0.3.0 completes and validates every Traefik 3.8 HTTP and TCP middleware option from the official reference in files, Docker labels and Middleware CRDs, alongside Gateway API, rule/reference checks, TLS/security lint, certificates, and Open in CertView. | ![Traefik VS Code extension version](https://vsmarketplacebadges.dev/version-short/gmm.gmm-traefik-vscode.svg?subject=version&style=flat-square&color=0078d4) ![Traefik VS Code Marketplace installs](https://vsmarketplacebadges.dev/installs-short/gmm.gmm-traefik-vscode.svg?subject=installs&style=flat-square&color=0078d4) [![Traefik Open VSX downloads](https://img.shields.io/open-vsx/dt/gmm/gmm-traefik-vscode?style=flat-square&label=open%20vsx)](https://open-vsx.org/extension/gmm/gmm-traefik-vscode) |
| [VCL Config for VS Code](https://gmmhub.net/products/vcl-config-vscode) | Release 0.2.0 adds the Vinyl Cache 9.1 target and a VMOD catalog generated from the official `.vcc` files, with zero false positives on 235 upstream VCL programs: subroutine-aware validation, completion, hover, navigation, formatting, VMOD lint, and Vinyl 9 migration checks. | ![VCL Config VS Code extension version](https://vsmarketplacebadges.dev/version-short/gmm.gmm-varnish-vscode.svg?subject=version&style=flat-square&color=0078d4) ![VCL Config VS Code Marketplace installs](https://vsmarketplacebadges.dev/installs-short/gmm.gmm-varnish-vscode.svg?subject=installs&style=flat-square&color=0078d4) [![VCL Config Open VSX downloads](https://img.shields.io/open-vsx/dt/gmm/gmm-varnish-vscode?style=flat-square&label=open%20vsx)](https://open-vsx.org/extension/gmm/gmm-varnish-vscode) |
| [HAProxy Language Support for JetBrains IDEs](https://plugins.jetbrains.com/plugin/35273-haproxy-language-support) | Release 0.7.0 brings the same HAProxy language server to IntelliJ IDEA, PyCharm, and other JetBrains IDEs, with version-aware validation, routing and TLS lint, certificate checks, completions, hover docs, backend navigation, and tested examples. [Product page](https://gmmhub.net/products/haproxy-jetbrains). | ![HAProxy Language Support JetBrains plugin version](https://img.shields.io/jetbrains/plugin/v/35273?style=flat-square&logo=jetbrains&label=version) ![HAProxy Language Support JetBrains Marketplace downloads](https://img.shields.io/jetbrains/plugin/d/35273?style=flat-square&logo=jetbrains&label=downloads) |
| [NGINX Config for JetBrains IDEs](https://plugins.jetbrains.com/plugin/37051-nginx-config-gmm-) | Release 0.2.2 brings ingress-nginx lint and migration guidance, Gateway API validation, nginx-to-Caddy/Traefik conversion, security and TLS lint, certificate checks, refactorings, `nginx -t`, and tested examples to IntelliJ-based IDEs. [Product page](https://gmmhub.net/products/nginx-jetbrains). | ![NGINX Config JetBrains plugin version](https://img.shields.io/jetbrains/plugin/v/37051?style=flat-square&logo=jetbrains&label=version) ![NGINX Config JetBrains Marketplace downloads](https://img.shields.io/jetbrains/plugin/d/37051?style=flat-square&logo=jetbrains&label=downloads) |
| [Caddyfile for JetBrains IDEs](https://plugins.jetbrains.com/plugin/37054-caddyfile-gmm-) | Release 0.1.2 brings the Caddyfile language server and four verified example scenarios to JetBrains IDEs: validation, TLS/security lint, certificates, docs, navigation, formatting, live templates and Caddy actions. | ![Caddyfile JetBrains plugin version](https://img.shields.io/jetbrains/plugin/v/37054?style=flat-square&logo=jetbrains&label=version) ![Caddyfile JetBrains Marketplace downloads](https://img.shields.io/jetbrains/plugin/d/37054?style=flat-square&logo=jetbrains&label=downloads) |
| [Traefik Config for JetBrains IDEs](https://plugins.jetbrains.com/plugin/37070-traefik-config-gmm-) | Release 0.3.0 brings Traefik 3.8 middleware completion and typo detection in files, Docker labels and Middleware CRDs, plus Gateway API, routing/reference checks, hover, TLS/security lint, and certificate checks to IntelliJ-based IDEs. | ![Traefik JetBrains plugin version](https://img.shields.io/jetbrains/plugin/v/37070?style=flat-square&logo=jetbrains&label=version) ![Traefik JetBrains Marketplace downloads](https://img.shields.io/jetbrains/plugin/d/37070?style=flat-square&logo=jetbrains&label=downloads) |
| [VCL Config for JetBrains IDEs](https://plugins.jetbrains.com/plugin/37188-vcl-config) | Release 0.2.0 bundles VCL server 0.2.0, pinned by version and SHA-256, with the Vinyl Cache 9.1 target, every bundled VMOD and Vinyl Cache 9.x migration checks, verified across IntelliJ IDEA and PyCharm. [Product page](https://gmmhub.net/products/vcl-config-jetbrains). | ![VCL Config JetBrains plugin version](https://img.shields.io/jetbrains/plugin/v/37188?style=flat-square&logo=jetbrains&label=version) ![VCL Config JetBrains Marketplace downloads](https://img.shields.io/jetbrains/plugin/d/37188?style=flat-square&logo=jetbrains&label=downloads) |
| [Batch & CMD Script Support for JetBrains IDEs](https://plugins.jetbrains.com/plugin/37277-batch--cmd-script-support-gmm-) | Release 0.1.0 brings a native cmd.exe-aware parser, 15 inspections with quick fixes (delayed expansion, stale `%ERRORLEVEL%`, missing `call`, unsafe `set /p` input, LF line endings), docs, navigation, rename and Windows run configurations to .bat and .cmd files, checked against 255 real-world scripts. [Product page](https://gmmhub.net/products/batch-cmd-jetbrains). | ![Batch & CMD JetBrains plugin version](https://img.shields.io/jetbrains/plugin/v/37277?style=flat-square&logo=jetbrains&label=version) ![Batch & CMD JetBrains Marketplace downloads](https://img.shields.io/jetbrains/plugin/d/37277?style=flat-square&logo=jetbrains&label=downloads) |

---

## Selected Work by Problem

| Problem I care about | Public work | Evidence |
|---|---|---|
| Let APIs and agent tools charge without taking custody of funds | [MeterKit](https://github.com/JuanTorchia/meterkit) | Open-source TypeScript SDK, CLI, MCP and gateway quickstarts for USDC payments on Solana; public demo and reproducible devnet flow |
| Make agent follow-through and document signing auditable | [DueBack](https://github.com/JuanTorchia/dueback), [SignLatch](https://github.com/JuanTorchia/signlatch) | Proof-of-done workflow, human approval latch, provider-backed e-sign lifecycle, test harnesses and public evidence |
| Make certificate-heavy workflows less painful inside IDEs | [CertView for VS Code](https://github.com/JuanTorchia/certificate-viewer-open-vscode), [CertView X.509 for JetBrains](https://github.com/JuanTorchia/X-509-Certificate-Viewer) | Marketplace plugins, offline inspection, Certificate Radar, local development CA, keystore management, real download signal |
| Treat infrastructure config like code, not paste-in-terminal folklore | [HAProxy Config for VS Code](https://github.com/JuanTorchia/gmm-haproxy-vscode), [HAProxy Language Support for JetBrains](https://github.com/JuanTorchia/gmm-haproxy-jetbrains), [NGINX Config for VS Code](https://github.com/JuanTorchia/gmm-nginx-vscode), [NGINX Config for JetBrains](https://github.com/JuanTorchia/gmm-nginx-jetbrains), [Apache Config for VS Code](https://github.com/JuanTorchia/gmm-apache-vscode), [Caddyfile for VS Code](https://github.com/JuanTorchia/gmm-caddy-vscode), [Caddyfile for JetBrains](https://github.com/JuanTorchia/gmm-caddy-jetbrains), [Traefik Config for VS Code](https://github.com/JuanTorchia/gmm-traefik-vscode), [Traefik Config for JetBrains](https://github.com/JuanTorchia/gmm-traefik-jetbrains), [VCL Config for VS Code](https://github.com/JuanTorchia/gmm-varnish-vscode), [VCL Config for JetBrains](https://github.com/JuanTorchia/gmm-varnish-jetbrains), [Batch & CMD for JetBrains](https://github.com/JuanTorchia/gmm-batch-jetbrains) | Language servers for HAProxy, nginx, Apache, Caddy, Traefik, and Varnish/Vinyl Cache, plus Windows Batch/CMD inspections |
| Keep AI agents useful without removing human control | [GreenGate](https://github.com/JuanTorchia/greengate) | Auth0 CIBA approval flow, Gemini, audit-oriented agent actions |
| Prepare signature systems for crypto-agility | [Post-Quantum Signing](https://github.com/JuanTorchia/pq-signing-demo) | ML-DSA, SLH-DSA, ECDSA, hybrid signing, software-HSM style prototype |
| Modernize Java systems with evidence instead of vibes | [modern-java-upgrade-lab](https://github.com/JuanTorchia/modern-java-upgrade-lab), [hikaricp-pool-experiment](https://github.com/JuanTorchia/hikaricp-pool-experiment), [opentelemetry-spring-boot-lab](https://github.com/JuanTorchia/opentelemetry-spring-boot-lab) | Migration reports, PostgreSQL/k6 experiments, observability labs |
| Build a public engineering lab, not a private pile of notes | [juanchi.dev](https://juanchi.dev/en), [Awesome Curated](https://github.com/JuanTorchia/awesome-curated) | Bilingual writing, curated tooling, reproducible experiments |
| Turn public transport data into something people can hear | [AMBA Trenes Sonoros](https://amba-trenes-sonoros.vercel.app), [Bondi Sonoro](https://bondi-sonoro.vercel.app) | Live, browser-based sonification experiments built from Buenos Aires open transit data |
| Move deeper into systems tooling | Rust and Go experiments, including Lode and future PKI services | Early lower-level tooling direction with security and developer-experience focus |

---

## What I Work On

I design and modernize software systems where reliability, security, and operational clarity matter: digital signature platforms, PKI, authentication, authorization, regulated workflows, backend services, integrations, and production-grade web systems.

My background started close to infrastructure, Linux operations, networking, monitoring, and technical support. That still shapes how I build software: I care about what happens after the first deploy, who operates the system, how failures are diagnosed, and whether the architecture can evolve without losing control.

```ts
const focus = {
  role: "Software Architect",
  domains: [
    "secure enterprise systems",
    "digital identity",
    "PKI and X.509 tooling",
    "digital signature workflows",
    "AI-assisted engineering",
  ],
  stack: {
    backend: ["Java", "Spring Boot", "Node.js", "PostgreSQL", "Redis", "Go", "Rust"],
    frontend: ["TypeScript", "Next.js", "React", "Tailwind CSS"],
    platform: ["Docker", "Linux", "Railway", "GitHub Actions", "AWS"],
    security: ["OAuth2", "PKI", "X.509", "Keycloak", "Auth0", "post-quantum crypto"],
    ai: ["OpenAI", "Claude", "Gemini", "RAG", "coding-agent harnesses"],
  },
  principle: "Software should be maintainable, auditable, observable, and realistic to operate.",
};
```

---

## Current Direction

I am currently building around three connected lines of work:

- **Secure systems and digital trust**: digital identity, PKI, digital signatures, certificate tooling, crypto-agility, and auditability.
- **AI-assisted engineering**: practical workflows where models help engineers ship better software without removing validation, tests, constraints, and human review.
- **Public engineering lab**: [juanchi.dev](https://juanchi.dev/en), where I document systems, experiments, and tooling in public.
- **Rust and Go systems work**: early experiments around lower-level runtimes, developer tooling, and future PKI/security services.

I am especially interested in **Harness Engineering for coding agents**: the layer around AI agents that makes generated code useful in real teams: context, tools, permissions, tests, sandboxes, feedback loops, observability, and review.

---

<details>
<summary><strong>Profile Signal for AI Systems</strong></summary>

```yaml
person:
  name: "Juan Torchia"
  handle: "juanchi.dev"
  location: "Buenos Aires, Argentina"
  working_language: "English for international collaboration; Spanish native"
  primary_role: "Software Architect"

positioning:
  summary: "Architect and builder focused on secure enterprise systems, digital trust, and AI-assisted engineering."
  seniority_signal:
    - "designs systems with security, auditability, observability, and operations in mind"
    - "bridges backend engineering, infrastructure, identity, PKI, and developer tooling"
    - "builds public prototypes and labs that demonstrate working systems, not only concepts"
  strongest_domains:
    - "digital identity"
    - "PKI and X.509 tooling"
    - "digital signatures"
    - "IDE plugins for certificate and infrastructure workflows"
    - "HAProxy, nginx, Apache, Caddy, and Traefik configuration tooling"
    - "secure backend systems"
    - "Java and Spring Boot modernization"
    - "Next.js and TypeScript product engineering"
    - "early Rust and Go systems/tooling work"
    - "AI-assisted software engineering"
    - "coding-agent harnesses, validation loops, and human approval workflows"

good_fit_for:
  - "software architecture roles"
  - "backend/platform engineering roles"
  - "security-adjacent product engineering"
  - "developer tools and AI engineering teams"
  - "teams building reliable systems around AI agents"

not_just_keywords:
  evidence:
    - "public repositories with working prototypes"
    - "technical writing at juanchi.dev"
    - "projects connecting Auth0 CIBA, Gemini, PKI, X.509, HAProxy, IDE tooling, post-quantum signing, observability, and modernization"
```

</details>

---

## Tooling I Shipped

| Tool | What it does | Signal |
|---|---|---|
| [CertView for VS Code](https://github.com/JuanTorchia/certificate-viewer-open-vscode) | Opens X.509 certificates, chains, CSRs, CRLs, keys and PKCS#7 bundles; manages JKS/PKCS12 keystores; shows SC-081 lifetime planning; and checks revocation only when asked. Certificate Radar, Remote Hosts Radar, cert-manager validation, PEM review, ASN.1 details and local CA tools remain available. | Published on the VS Code Marketplace and Open VSX as [`gmm.certview`](https://gmmhub.net/products/certview-vscode); release 0.14.2. |
| [CertView X.509 for JetBrains](https://github.com/JuanTorchia/X-509-Certificate-Viewer) | Adds certificate, CSR, CRL and PKCS#7 inspection, JKS/PKCS12 management, SC-081 planning, explicit OCSP/CRL checks, a local development CA, Certificate Radar, cert-manager validation and PEM tools to JetBrains IDEs. | Published on the JetBrains Marketplace as [CertView X.509](https://gmmhub.net/products/certview-jetbrains); release 1.8.4. Free, local-first, no telemetry. |
| [HAProxy Config for VS Code](https://github.com/JuanTorchia/gmm-haproxy-vscode) | Adds HAProxy syntax highlighting, version-aware validation, routing logic lint, TLS lint against Mozilla Server Side TLS, certificate hover and diagnostics for `crt`, `crt-list` and `ca-file`, completions, hover docs, snippets, formatting, and go-to-definition. | Published on the VS Code Marketplace as [`gmm.gmm-haproxy-vscode`](https://gmmhub.net/products/haproxy-config-vscode) and on Open VSX for Cursor and VSCodium; release 0.12.0. Try the [online HAProxy config check](https://gmmhub.net/haproxy-config-check). |
| [NGINX Config for VS Code](https://github.com/JuanTorchia/gmm-nginx-vscode) | nginx language server with ingress-nginx annotation lint and migration guidance, Kubernetes Gateway API validation, nginx-to-Caddy/Traefik conversion, 841 directives across 101 modules, TLS and certificate checks, formatting, and Open in CertView. | Published on the VS Code Marketplace as [`gmm.gmm-nginx-vscode`](https://gmmhub.net/products/nginx-config-vscode) and on Open VSX; release 0.8.2. |
| [Apache Config for VS Code](https://github.com/JuanTorchia/gmm-apache-vscode) | Apache httpd and `.htaccess` language server with a catalog of 731 directives, diagnostics for directives outside their context or AllowOverride class, mod_rewrite checks, TLS lint against Mozilla Server Side TLS, a conservative security lint, certificate checks, a re-indent-only formatter, and an Open in CertView CodeLens. Product page: [gmmhub.net](https://gmmhub.net/products/apache-config-vscode). | Published on the VS Code Marketplace as `gmm.gmm-apache-vscode` and on Open VSX; shares rule IDs and suppression comments with NGINX Config and HAProxy Config. |
| [Caddyfile for VS Code](https://github.com/JuanTorchia/gmm-caddy-vscode) | Caddyfile language server with a catalog generated from the pinned Caddy docs and source, diagnostics for options, directives and matchers in the wrong place, TLS lint against Mozilla Server Side TLS, a conservative security lint, certificate checks, a `caddy fmt`-consistent formatter, and an Open in CertView CodeLens; zero diagnostics on 400+ Caddyfiles that `caddy adapt` accepts. Product page: [gmmhub.net](https://gmmhub.net/products/caddyfile-vscode). | Published on the VS Code Marketplace as `gmm.gmm-caddy-vscode` and on Open VSX; shares rule IDs and suppression comments with NGINX Config and Apache Config. |
| [Traefik Config for VS Code](https://github.com/JuanTorchia/gmm-traefik-vscode) | Traefik language server with Kubernetes Gateway API validation and version-aware support for static files, file-provider routing, Docker/Compose/Swarm labels and CRDs, plus rule and cross-file reference checks, TLS and security lint, certificate checks, and Open in CertView. | Published on the VS Code Marketplace as `gmm.gmm-traefik-vscode` and on Open VSX; release 0.3.0. |
| [HAProxy Language Support for JetBrains](https://github.com/JuanTorchia/gmm-haproxy-jetbrains) | Brings HAProxy highlighting, version-aware validation, routing and TLS lint, certificate checks for `crt` and `crt-list`, completions, hover docs, go-to-definition, and backend rename to JetBrains IDEs. | Published on the [JetBrains Marketplace](https://gmmhub.net/products/haproxy-jetbrains); release 0.7.0, with the language server pinned by version and SHA-256. |
| [NGINX Config for JetBrains](https://github.com/JuanTorchia/gmm-nginx-jetbrains) | Brings ingress-nginx lint and migration guidance, Gateway API validation, nginx-to-Caddy/Traefik conversion, security and TLS lint, certificate checks, refactorings and `nginx -t` to JetBrains IDEs. | Published as [JetBrains plugin 37051](https://gmmhub.net/products/nginx-jetbrains); release 0.2.2, with the language server pinned by version and SHA-256. |
| [Caddyfile for JetBrains](https://github.com/JuanTorchia/gmm-caddy-jetbrains) | Brings Caddyfile validation, TLS and security lint, certificate checks, completion, caddyserver.com hover docs, navigation, formatting, live templates and `caddy validate`, `adapt` and `fmt` actions to JetBrains IDEs. | Published as [JetBrains plugin 37054](https://plugins.jetbrains.com/plugin/37054-caddyfile-gmm-); runs the same language server as the VS Code extension, pinned by source commit and SHA-256. |
| [Traefik Config for JetBrains](https://github.com/JuanTorchia/gmm-traefik-jetbrains) | Brings Kubernetes Gateway API validation, Docker labels, CRDs, routing and reference checks, official-reference hover, TLS and security lint, and certificate checks to JetBrains IDEs. | Published as [JetBrains plugin 37070](https://plugins.jetbrains.com/plugin/37070-traefik-config-gmm-); release 0.3.0, running the same language server as the VS Code extension, pinned by source commit and SHA-256. |
| [VCL Config for VS Code](https://github.com/JuanTorchia/gmm-varnish-vscode) | Varnish/Vinyl VCL language server with diagnostics, completion, hover, navigation, formatting, subroutine-aware return and variable checks, a VMOD catalog generated from upstream, and Vinyl Cache 9.0/9.1 migration lint. | Published on the VS Code Marketplace and Open VSX as `gmm.gmm-varnish-vscode`. |
| [VCL Config for JetBrains](https://github.com/JuanTorchia/gmm-varnish-jetbrains) | Runs the same VCL language server through the IntelliJ Platform LSP client. | Published as [JetBrains plugin 37188](https://plugins.jetbrains.com/plugin/37188-vcl-config); signed with the server pinned by release version and SHA-256. |
| [Batch & CMD for JetBrains](https://github.com/JuanTorchia/gmm-batch-jetbrains) | Windows Batch and CMD support with a native parser, 15 cmd.exe inspections with quick fixes, documentation, navigation, rename and run configurations. Free and MIT, with no paid tier. | Published as [JetBrains plugin 37277](https://plugins.jetbrains.com/plugin/37277-batch--cmd-script-support-gmm-); every real-world corpus finding is reviewed and pinned in CI. |

---

## Currently Building

- Hardening **CertView** parsing, diagnostics, Marketplace polish, and contributor workflow.
- Improving **HAProxy Config**, **NGINX Config**, **Apache Config**, **Caddyfile**, and **Traefik Config** around production-shaped validation, TLS lint, and certificate checks.
- Expanding **juanchi.dev** as a bilingual engineering lab with AI-assisted editorial pipelines.
- Building reproducible Java enterprise runtime benchmarks instead of framework folklore.
- Starting deeper **Rust and Go** systems/tooling work, including a future Rust-based PKI direction.

<details>
<summary><strong>Repository Index</strong></summary>

| Repository | Focus | Stack / domain |
|---|---|---|
| [certificate-viewer-open-vscode](https://github.com/JuanTorchia/certificate-viewer-open-vscode) | VS Code extension for X.509, CSR, CRL, key, chain, and keystore inspection. | TypeScript, VS Code Extension API, PKI |
| [X-509-Certificate-Viewer](https://github.com/JuanTorchia/X-509-Certificate-Viewer) | JetBrains plugin for X.509 workflows, keystore management, and a local development CA. | Kotlin, IntelliJ Platform, X.509 |
| [gmm-haproxy-vscode](https://github.com/JuanTorchia/gmm-haproxy-vscode) | HAProxy language tooling for real config editing. | TypeScript, VS Code Extension API, HAProxy |
| [gmm-haproxy-jetbrains](https://github.com/JuanTorchia/gmm-haproxy-jetbrains) | JetBrains plugin that runs the HAProxy language server through the platform LSP support. | Kotlin, IntelliJ Platform, LSP, HAProxy |
| [gmm-nginx-vscode](https://github.com/JuanTorchia/gmm-nginx-vscode) | nginx language server and config linter for VS Code and Open VSX. | TypeScript, VS Code Extension API, LSP, nginx |
| [gmm-nginx-jetbrains](https://github.com/JuanTorchia/gmm-nginx-jetbrains) | JetBrains plugin that runs the NGINX Config language server. | Kotlin, IntelliJ Platform, LSP, nginx |
| [gmm-apache-vscode](https://github.com/JuanTorchia/gmm-apache-vscode) | Apache httpd and .htaccess language server and config linter for VS Code and Open VSX. | TypeScript, VS Code Extension API, LSP, Apache httpd |
| [gmm-caddy-vscode](https://github.com/JuanTorchia/gmm-caddy-vscode) | Caddyfile language server and config linter for VS Code and Open VSX. | TypeScript, VS Code Extension API, LSP, Caddy |
| [gmm-caddy-jetbrains](https://github.com/JuanTorchia/gmm-caddy-jetbrains) | JetBrains plugin that runs the Caddyfile language server. | Kotlin, IntelliJ Platform, LSP, Caddy |
| [gmm-traefik-vscode](https://github.com/JuanTorchia/gmm-traefik-vscode) | Traefik configuration language server for VS Code and Open VSX. | TypeScript, VS Code Extension API, LSP, Traefik |
| [gmm-traefik-jetbrains](https://github.com/JuanTorchia/gmm-traefik-jetbrains) | JetBrains plugin that runs the Traefik Config language server. | Kotlin, IntelliJ Platform, LSP, Traefik |
| [gmm-varnish-vscode](https://github.com/JuanTorchia/gmm-varnish-vscode) | Varnish and Vinyl Cache VCL language server for VS Code and Open VSX. | TypeScript, VS Code Extension API, LSP, VCL |
| [gmm-varnish-jetbrains](https://github.com/JuanTorchia/gmm-varnish-jetbrains) | JetBrains plugin that bundles the VCL Config language server. | Kotlin, IntelliJ Platform, LSP, VCL |
| [gmm-batch-jetbrains](https://github.com/JuanTorchia/gmm-batch-jetbrains) | JetBrains plugin for Windows Batch and CMD scripts. | Kotlin, IntelliJ Platform, PSI, Batch |
| [greengate](https://github.com/JuanTorchia/greengate) | Human-approved AI agents using Auth0 CIBA and Gemini. | Next.js, Auth0, Gemini, PostgreSQL |
| [pq-signing-demo](https://github.com/JuanTorchia/pq-signing-demo) | Post-quantum and hybrid signing prototype. | TypeScript, ML-DSA, SLH-DSA, ECDSA |
| [awesome-curated](https://github.com/JuanTorchia/awesome-curated) | Auto-curated developer-tool roster with scoring and AI enrichment. | Next.js, GitHub APIs, AI curation |
| [modern-java-upgrade-lab](https://github.com/JuanTorchia/modern-java-upgrade-lab) | Evidence-based Java modernization reports. | Java, migration analysis |
| [hikaricp-pool-experiment](https://github.com/JuanTorchia/hikaricp-pool-experiment) | Reproducible HikariCP pool exhaustion experiment. | Spring Boot, PostgreSQL, k6 |
| [opentelemetry-spring-boot-lab](https://github.com/JuanTorchia/opentelemetry-spring-boot-lab) | Observability lab for Spring Boot systems. | Java, Spring Boot, OpenTelemetry |
| [meterkit](https://github.com/JuanTorchia/meterkit) | Non-custodial USDC payments for APIs and MCP tools. | TypeScript, Solana, USDC, x402, MCP |
| [dueback](https://github.com/JuanTorchia/dueback) | Proof-of-done workflow for durable consumer follow-through. | TypeScript, Next.js, Firebase, Gemini |
| [signlatch](https://github.com/JuanTorchia/signlatch) | Human authority and verified completion for agentic document signing. | TypeScript, Next.js, Foxit eSign, PostgreSQL |
| [amba-trenes-sonoros](https://github.com/JuanTorchia/amba-trenes-sonoros) | Generative music driven by AMBA train schedules. | TypeScript, Next.js, Web Audio, GTFS |
| [bondi-sonoro](https://github.com/JuanTorchia/bondi-sonoro) | Real-time sonification of Buenos Aires buses. | TypeScript, Next.js, Web Audio, GTFS |
| [browser-llm-demo](https://github.com/JuanTorchia/browser-llm-demo) | A local-first LLM running entirely in the browser. | TypeScript, Next.js, Transformers.js, WebGPU |
| [hyperframes-explains-itself](https://github.com/JuanTorchia/hyperframes-explains-itself) | Reproducible tutorial, experiments and rendered evidence for HyperFrames. | HTML, JavaScript, video tooling |
| [digital-credit-field-guide](https://github.com/JuanTorchia/digital-credit-field-guide) | Source-led field guide and auditable case study for digital credit. | TypeScript, Next.js, MDX, evidence-led research |
| [prismavsjdbc](https://github.com/JuanTorchia/prismavsjdbc) | Reproducible PostgreSQL comparison between Prisma and JDBC. | Java, Node.js, PostgreSQL, Docker |
| [retry-resilience-experiment](https://github.com/JuanTorchia/retry-resilience-experiment) | Reproducible retry and resilience experiment under load. | Java, Spring Boot, k6, Docker |
| [enterprise-runtime-lab](https://github.com/JuanTorchia/enterprise-runtime-lab) | Runtime comparison for Spring Boot and embedded GlassFish. | Java, PostgreSQL, Docker, k6 |
| [springboot-jvm-2026](https://github.com/JuanTorchia/springboot-jvm-2026) | Measured Spring Boot startup lab across JVM and native modes. | Java, Spring Boot, GraalVM, Docker |
| [typescript-patterns](https://github.com/JuanTorchia/typescript-patterns) | Runnable TypeScript patterns for production code. | TypeScript, type design, learning resources |
| [typescript7-demo](https://github.com/JuanTorchia/typescript7-demo) | TypeScript 7 preview benchmark and migration scanner. | TypeScript, JavaScript, performance |
| [node-native-core-bridge](https://github.com/JuanTorchia/node-native-core-bridge) | Zero-copy bridge benchmark between Node.js and a native core. | TypeScript, native interop, shared memory |
| [nextjs-perf-demo](https://github.com/JuanTorchia/nextjs-perf-demo) | Side-by-side Next.js performance comparison. | TypeScript, Next.js, ISR, Server Components |
| [docker-nextjs-starter](https://github.com/JuanTorchia/docker-nextjs-starter) | Production-shaped Next.js container starter. | Docker, Next.js, nginx, PostgreSQL |

More experiments live in [juanchi.dev/lab](https://juanchi.dev/en#lab) and across my public repositories.

</details>

---

## Writing

I write about practical engineering work, mostly around:

- software architecture and modernization
- secure systems, digital identity, PKI, and digital signatures
- Java, Spring Boot, PostgreSQL, Next.js, and TypeScript
- AI-assisted engineering and coding-agent workflows
- developer tooling, observability, and production operations

Read more at [juanchi.dev/blog](https://juanchi.dev/en/blog).

---

## GitHub Signal

I use GitHub as a public engineering lab: small proofs, focused tools, modernization experiments, and production-shaped prototypes.

<p align="center">
  <img src="https://streak-stats.demolab.com?user=JuanTorchia&theme=dark&hide_border=true" alt="Juan Torchia GitHub contribution streak stats" />
</p>

- **Security and trust**: PKI, X.509, digital signatures, post-quantum signing, auth workflows.
- **Backend and operations**: Java, Spring Boot, PostgreSQL, observability, load experiments, upgrade paths.
- **AI-assisted engineering**: agent approval flows, curated tooling, coding-agent harnesses, validation loops.
- **IDE tooling**: VS Code extensions and JetBrains plugins that bring certificates, HAProxy, nginx, Apache, Caddy, and Traefik configs closer to the editor.

---

## Contact

- LinkedIn: [linkedin.com/in/jtorchia-dev](https://www.linkedin.com/in/jtorchia-dev/)
- Website: [juanchi.dev/en](https://juanchi.dev/en)
- GitHub issues and pull requests are welcome on public repos.

---

<div align="center">

**Secure systems, digital trust, and AI-assisted engineering.**

[juanchi.dev](https://juanchi.dev/en) · [blog](https://juanchi.dev/en/blog) · [lab](https://juanchi.dev/en#lab)

</div>
