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
| Shipped tooling | Seven VS Code extensions and seven JetBrains plugins for X.509, HAProxy, NGINX, Apache, Caddy, Traefik, VCL and Windows Batch, plus an Orca plugin for Gitea, Forgejo and Codeberg issues. |
| Public traction | Live download stats from JetBrains Marketplace, VS Code Marketplace, and Open VSX |
| Security depth | PKI, X.509, TLS lint against Mozilla and TLSRef profiles, digital signatures, post-quantum signing, Auth0 approval flows |
| Architecture depth | Java/Spring modernization, PostgreSQL-backed benchmarks, observability labs |
| AI engineering | Agent approval flows, coding-agent harnesses, editorial pipelines, validation loops |

> I am not trying to look like a framework brochure. I care about tools that survive contact with production, certificates, logs, broken configs, real users, and the strange little corners where systems usually fail.

---

## Marketplace Traction

I build [GMM editor tools](https://gmmhub.net/products) for certificate inspection and infrastructure configuration. The versions below were verified on **December 28, 2026 at 12:08 UTC**. The badges update independently. Each product name links to its source code on GitHub.

### VS Code and Open VSX

Both registries list the same stable versions, shown in the Version column. The live version badge can show a newer pre-release. Use the version link for VS Code or the Open VSX badge for editors such as VSCodium.

All seven extensions work in VS Code Restricted Mode. In CertView, NGINX Config and Caddyfile, the features that run local programs or scan hosts at startup wait until you trust the workspace.

| Product | Version | What you can do | Live stats |
|---|---|---|---|
| [CertView](https://github.com/JuanTorchia/certificate-viewer-open-vscode)<br>[![CertView GitHub stars](https://img.shields.io/github/stars/JuanTorchia/certificate-viewer-open-vscode?style=flat-square&logo=github&label=stars)](https://github.com/JuanTorchia/certificate-viewer-open-vscode)<br>[Product page](https://gmmhub.net/products/certview-vscode) | [0.16.8](https://marketplace.visualstudio.com/items?itemName=gmm.certview) | Inspect X.509 chains, CSRs, CRLs, keys and system trust bundles. Manage JKS and PKCS#12 stores, validate cert-manager resources and check expiry with Certificate Radar and Remote Hosts Radar. Find certificates in kubeconfig, acme.json, SAML and JWKS files, flag Chrome's P-256 CA distrust and recognize SSH, PGP, minisign and WireGuard keys. | ![CertView VS Code extension version](https://vsmarketplacebadges.dev/version-short/gmm.certview.svg?subject=version&style=flat-square&color=0078d4) ![CertView VS Code Marketplace installs](https://vsmarketplacebadges.dev/installs-short/gmm.certview.svg?subject=installs&style=flat-square&color=0078d4) [![CertView Open VSX downloads](https://img.shields.io/open-vsx/dt/gmm/certview?style=flat-square&label=open%20vsx)](https://open-vsx.org/extension/gmm/certview) |
| [HAProxy Config](https://github.com/JuanTorchia/gmm-haproxy-vscode)<br>[![HAProxy Config GitHub stars](https://img.shields.io/github/stars/JuanTorchia/gmm-haproxy-vscode?style=flat-square&logo=github&label=stars)](https://github.com/JuanTorchia/gmm-haproxy-vscode)<br>[Product page](https://gmmhub.net/products/haproxy-config-vscode) | [0.15.5](https://marketplace.visualstudio.com/items?itemName=gmm.gmm-haproxy-vscode) | Validate HAProxy 2.4–3.5, resolve backends across `.cfg` files and flag routing, TLS and certificate issues. Keywords removed from HAProxy are errors that name their replacement. See the [pre-reload guide](https://gmmhub.net/haproxy-config-check). | ![HAProxy Config VS Code extension version](https://vsmarketplacebadges.dev/version-short/gmm.gmm-haproxy-vscode.svg?subject=version&style=flat-square&color=0078d4) ![HAProxy Config VS Code Marketplace installs](https://vsmarketplacebadges.dev/installs-short/gmm.gmm-haproxy-vscode.svg?subject=installs&style=flat-square&color=0078d4) [![HAProxy Config Open VSX downloads](https://img.shields.io/open-vsx/dt/gmm/gmm-haproxy-vscode?style=flat-square&label=open%20vsx)](https://open-vsx.org/extension/gmm/gmm-haproxy-vscode) |
| [NGINX Config](https://github.com/JuanTorchia/gmm-nginx-vscode)<br>[![NGINX Config GitHub stars](https://img.shields.io/github/stars/JuanTorchia/gmm-nginx-vscode?style=flat-square&logo=github&label=stars)](https://github.com/JuanTorchia/gmm-nginx-vscode)<br>[Product page](https://gmmhub.net/products/nginx-config-vscode) | [0.10.9](https://marketplace.visualstudio.com/items?itemName=gmm.gmm-nginx-vscode) | Check 841 directives, generate an ingress-nginx migration report with validated `HTTPRoute` drafts, convert configurations to Caddy or Traefik and run `nginx -t`. | ![NGINX Config VS Code extension version](https://vsmarketplacebadges.dev/version-short/gmm.gmm-nginx-vscode.svg?subject=version&style=flat-square&color=0078d4) ![NGINX Config VS Code Marketplace installs](https://vsmarketplacebadges.dev/installs-short/gmm.gmm-nginx-vscode.svg?subject=installs&style=flat-square&color=0078d4) [![NGINX Config Open VSX downloads](https://img.shields.io/open-vsx/dt/gmm/gmm-nginx-vscode?style=flat-square&label=open%20vsx)](https://open-vsx.org/extension/gmm/gmm-nginx-vscode) |
| [Apache Config](https://github.com/JuanTorchia/gmm-apache-vscode)<br>[![Apache Config GitHub stars](https://img.shields.io/github/stars/JuanTorchia/gmm-apache-vscode?style=flat-square&logo=github&label=stars)](https://github.com/JuanTorchia/gmm-apache-vscode)<br>[Product page](https://gmmhub.net/products/apache-config-vscode) | [0.3.5](https://marketplace.visualstudio.com/items?itemName=gmm.gmm-apache-vscode) | Check 731 httpd directives, `AllowOverride` rules, rewrite flags and TLS settings. Preview `.htaccess` conversions to nginx or Caddy. | ![Apache Config VS Code extension version](https://vsmarketplacebadges.dev/version-short/gmm.gmm-apache-vscode.svg?subject=version&style=flat-square&color=0078d4) ![Apache Config VS Code Marketplace installs](https://vsmarketplacebadges.dev/installs-short/gmm.gmm-apache-vscode.svg?subject=installs&style=flat-square&color=0078d4) [![Apache Config Open VSX downloads](https://img.shields.io/open-vsx/dt/gmm/gmm-apache-vscode?style=flat-square&label=open%20vsx)](https://open-vsx.org/extension/gmm/gmm-apache-vscode) |
| [Caddyfile](https://github.com/JuanTorchia/gmm-caddy-vscode)<br>[![Caddyfile GitHub stars](https://img.shields.io/github/stars/JuanTorchia/gmm-caddy-vscode?style=flat-square&logo=github&label=stars)](https://github.com/JuanTorchia/gmm-caddy-vscode)<br>[Product page](https://gmmhub.net/products/caddyfile-vscode) | [0.4.4](https://marketplace.visualstudio.com/items?itemName=gmm.gmm-caddy-vscode) | Validate imports, matchers and TLS settings, inspect certificates in CertView and format Caddyfiles. Highlight site addresses that use environment variables. Recognize FrankenPHP, Mercure, crowdsec, Coraza and other common plugin directives. | ![Caddyfile VS Code extension version](https://vsmarketplacebadges.dev/version-short/gmm.gmm-caddy-vscode.svg?subject=version&style=flat-square&color=0078d4) ![Caddyfile VS Code Marketplace installs](https://vsmarketplacebadges.dev/installs-short/gmm.gmm-caddy-vscode.svg?subject=installs&style=flat-square&color=0078d4) [![Caddyfile Open VSX downloads](https://img.shields.io/open-vsx/dt/gmm/gmm-caddy-vscode?style=flat-square&label=open%20vsx)](https://open-vsx.org/extension/gmm/gmm-caddy-vscode) |
| [Traefik Config](https://github.com/JuanTorchia/gmm-traefik-vscode)<br>[![Traefik Config GitHub stars](https://img.shields.io/github/stars/JuanTorchia/gmm-traefik-vscode?style=flat-square&logo=github&label=stars)](https://github.com/JuanTorchia/gmm-traefik-vscode)<br>[Product page](https://gmmhub.net/products/traefik-vscode) | [0.4.9](https://marketplace.visualstudio.com/items?itemName=gmm.gmm-traefik-vscode) | Resolve services and middleware across files. Check Traefik 3.8 options, indexed TLS domain labels, Kubernetes CRDs, Helm-templated CRDs and Gateway API resources. | ![Traefik VS Code extension version](https://vsmarketplacebadges.dev/version-short/gmm.gmm-traefik-vscode.svg?subject=version&style=flat-square&color=0078d4) ![Traefik VS Code Marketplace installs](https://vsmarketplacebadges.dev/installs-short/gmm.gmm-traefik-vscode.svg?subject=installs&style=flat-square&color=0078d4) [![Traefik Open VSX downloads](https://img.shields.io/open-vsx/dt/gmm/gmm-traefik-vscode?style=flat-square&label=open%20vsx)](https://open-vsx.org/extension/gmm/gmm-traefik-vscode) |
| [VCL Config](https://github.com/JuanTorchia/gmm-varnish-vscode)<br>[![VCL Config GitHub stars](https://img.shields.io/github/stars/JuanTorchia/gmm-varnish-vscode?style=flat-square&logo=github&label=stars)](https://github.com/JuanTorchia/gmm-varnish-vscode)<br>[Product page](https://gmmhub.net/products/vcl-config-vscode) | [0.5.7](https://marketplace.visualstudio.com/items?itemName=gmm.gmm-varnish-vscode) | Validate a Varnish configuration across `include` files, including `include +glob` patterns, look up VMOD signatures and check return actions and variables per target, from Varnish Cache 8.0 to Vinyl Cache 9.1. | ![VCL Config VS Code extension version](https://vsmarketplacebadges.dev/version-short/gmm.gmm-varnish-vscode.svg?subject=version&style=flat-square&color=0078d4) ![VCL Config VS Code Marketplace installs](https://vsmarketplacebadges.dev/installs-short/gmm.gmm-varnish-vscode.svg?subject=installs&style=flat-square&color=0078d4) [![VCL Config Open VSX downloads](https://img.shields.io/open-vsx/dt/gmm/gmm-varnish-vscode?style=flat-square&label=open%20vsx)](https://open-vsx.org/extension/gmm/gmm-varnish-vscode) |

### JetBrains IDEs

The Marketplace column shows the latest approved release at the time of the check. The last column lists newer GitHub tags awaiting JetBrains approval.

| Product | Marketplace | What you can do | In review |
|---|---|---|---|
| [CertView X.509](https://github.com/JuanTorchia/X-509-Certificate-Viewer)<br>[![CertView X.509 GitHub stars](https://img.shields.io/github/stars/JuanTorchia/X-509-Certificate-Viewer?style=flat-square&logo=github&label=stars)](https://github.com/JuanTorchia/X-509-Certificate-Viewer)<br>[Product page](https://gmmhub.net/products/certview-jetbrains) | [1.9.9](https://plugins.jetbrains.com/plugin/30727-certview-x-509)<br>![CertView X.509 JetBrains plugin version](https://img.shields.io/jetbrains/plugin/v/30727?style=flat-square&logo=jetbrains&label=stable) ![CertView X.509 JetBrains Marketplace downloads](https://img.shields.io/jetbrains/plugin/d/30727?style=flat-square&logo=jetbrains&label=downloads) | Inspect chains, CSRs, CRLs and PKCS#7 bundles. Manage JKS and PKCS#12 stores, including PBMAC1-protected files. Check revocation on demand with CRL fallback. Find certificates in kubeconfig, acme.json, SAML and JWKS files and flag Chrome's P-256 CA distrust. | — |
| [HAProxy Language Support](https://github.com/JuanTorchia/gmm-haproxy-jetbrains)<br>[![HAProxy Language Support GitHub stars](https://img.shields.io/github/stars/JuanTorchia/gmm-haproxy-jetbrains?style=flat-square&logo=github&label=stars)](https://github.com/JuanTorchia/gmm-haproxy-jetbrains)<br>[Product page](https://gmmhub.net/products/haproxy-jetbrains) | [0.10.7](https://plugins.jetbrains.com/plugin/35273-haproxy-language-support)<br>![HAProxy Language Support JetBrains plugin version](https://img.shields.io/jetbrains/plugin/v/35273?style=flat-square&logo=jetbrains&label=stable) ![HAProxy Language Support JetBrains Marketplace downloads](https://img.shields.io/jetbrains/plugin/d/35273?style=flat-square&logo=jetbrains&label=downloads) | Resolve `from`, `use_backend` and `default_backend` across configuration files, rename backends and open referenced certificates in CertView. Keywords removed from HAProxy are errors that name their replacement. | — |
| [NGINX Config](https://github.com/JuanTorchia/gmm-nginx-jetbrains)<br>[![NGINX Config GitHub stars](https://img.shields.io/github/stars/JuanTorchia/gmm-nginx-jetbrains?style=flat-square&logo=github&label=stars)](https://github.com/JuanTorchia/gmm-nginx-jetbrains)<br>[Product page](https://gmmhub.net/products/nginx-jetbrains) | [0.4.7](https://plugins.jetbrains.com/plugin/37051-nginx-config-gmm-)<br>![NGINX Config JetBrains plugin version](https://img.shields.io/jetbrains/plugin/v/37051?style=flat-square&logo=jetbrains&label=stable) ![NGINX Config JetBrains Marketplace downloads](https://img.shields.io/jetbrains/plugin/d/37051?style=flat-square&logo=jetbrains&label=downloads) | Generate an ingress-nginx migration report with Gateway API equivalents, validated `HTTPRoute` drafts and a cutover checklist. Check TLS settings and run `nginx -t`. | — |
| [Caddyfile](https://github.com/JuanTorchia/gmm-caddy-jetbrains)<br>[![Caddyfile GitHub stars](https://img.shields.io/github/stars/JuanTorchia/gmm-caddy-jetbrains?style=flat-square&logo=github&label=stars)](https://github.com/JuanTorchia/gmm-caddy-jetbrains)<br>[Product page](https://gmmhub.net/products/caddyfile-jetbrains) | [0.3.4](https://plugins.jetbrains.com/plugin/37054-caddyfile-gmm-)<br>![Caddyfile JetBrains plugin version](https://img.shields.io/jetbrains/plugin/v/37054?style=flat-square&logo=jetbrains&label=stable) ![Caddyfile JetBrains Marketplace downloads](https://img.shields.io/jetbrains/plugin/d/37054?style=flat-square&logo=jetbrains&label=downloads) | Resolve snippets and named routes across imports, inspect certificates and run `caddy validate`, `caddy adapt` and `caddy fmt`. Recognize FrankenPHP, Mercure, crowdsec and other common plugin directives. | — |
| [Traefik Config](https://github.com/JuanTorchia/gmm-traefik-jetbrains)<br>[![Traefik Config GitHub stars](https://img.shields.io/github/stars/JuanTorchia/gmm-traefik-jetbrains?style=flat-square&logo=github&label=stars)](https://github.com/JuanTorchia/gmm-traefik-jetbrains)<br>[Product page](https://gmmhub.net/products/traefik-jetbrains) | [0.3.10](https://plugins.jetbrains.com/plugin/37070-traefik-config-gmm-)<br>![Traefik JetBrains plugin version](https://img.shields.io/jetbrains/plugin/v/37070?style=flat-square&logo=jetbrains&label=stable) ![Traefik JetBrains Marketplace downloads](https://img.shields.io/jetbrains/plugin/d/37070?style=flat-square&logo=jetbrains&label=downloads) | Resolve middleware and services across the project without opening every file. Complete and validate Docker labels, Middleware CRDs, Helm-templated CRDs and Gateway API resources. | — |
| [VCL Config](https://github.com/JuanTorchia/gmm-varnish-jetbrains)<br>[![VCL Config GitHub stars](https://img.shields.io/github/stars/JuanTorchia/gmm-varnish-jetbrains?style=flat-square&logo=github&label=stars)](https://github.com/JuanTorchia/gmm-varnish-jetbrains)<br>[Product page](https://gmmhub.net/products/vcl-config-jetbrains) | [0.4.6](https://plugins.jetbrains.com/plugin/37188-vcl-config)<br>![VCL Config JetBrains plugin version](https://img.shields.io/jetbrains/plugin/v/37188?style=flat-square&logo=jetbrains&label=stable) ![VCL Config JetBrains Marketplace downloads](https://img.shields.io/jetbrains/plugin/d/37188?style=flat-square&logo=jetbrains&label=downloads) | Check VMOD imports and backend references across included files, including `include +glob` patterns. Navigate VCL definitions and flag migration issues for Varnish Cache 8.0 and Vinyl Cache 9.x. | — |
| [Batch & CMD Script Support](https://github.com/JuanTorchia/gmm-batch-jetbrains)<br>[![Batch & CMD Script Support GitHub stars](https://img.shields.io/github/stars/JuanTorchia/gmm-batch-jetbrains?style=flat-square&logo=github&label=stars)](https://github.com/JuanTorchia/gmm-batch-jetbrains)<br>[Product page](https://gmmhub.net/products/batch-cmd-jetbrains) | [0.2.0](https://plugins.jetbrains.com/plugin/37277-batch--cmd-script-support-gmm-)<br>![Batch & CMD Script Support JetBrains plugin version](https://img.shields.io/jetbrains/plugin/v/37277?style=flat-square&logo=jetbrains&label=stable) ![Batch & CMD Script Support JetBrains Marketplace downloads](https://img.shields.io/jetbrains/plugin/d/37277?style=flat-square&logo=jetbrains&label=downloads) | Edit `.bat` and `.cmd` scripts with a native parser, 15 inspections, quick fixes and rename support. Run scripts on Windows. | — |

### Orca

Community plugin published in the Orca Plugin Catalog and open source on GitHub.

| Product | Version | What you can do | Links |
|---|---|---|---|
| [GMM Gitea & Forgejo Issues](https://www.onorca.dev/plugins/JuanTorchia/gmm-gitea-orca) | [v0.1.0](https://github.com/JuanTorchia/gmm-gitea-orca/releases/tag/v0.1.0) | Browse and filter Gitea, Forgejo and Codeberg issues across multiple servers, comment or close/reopen issues and start Orca workspaces from an issue. | [Orca Plugin Catalog](https://www.onorca.dev/plugins/JuanTorchia/gmm-gitea-orca) · [GitHub](https://github.com/JuanTorchia/gmm-gitea-orca) |

---

## Web Products

Both sites are live, with interfaces in Spanish.

- [PLMfan](https://www.plmfan.com): an unofficial fan archive of the Argentine show *Paren la Mano*, with episodes since 2022 to search or browse by date and season.
- [Dos Bandejas](https://dj.juanchi.dev) (experimental): a two-deck DJ console in the browser that mixes local audio files and YouTube videos, with a crossfader and Auto-DJ.

---

## Selected Work by Problem

| Problem I care about | Public work | Evidence |
|---|---|---|
| Let APIs and agent tools charge without taking custody of funds | [MeterKit](https://github.com/JuanTorchia/meterkit) | [MeterKit 0.3.4](https://github.com/JuanTorchia/meterkit/releases/tag/v0.3.4) includes a TypeScript SDK, CLI and project generator for USDC payments via x402. The [public beta](https://meterkit.juanchi.dev) runs on Solana devnet only. |
| Make agent follow-through and document signing auditable | [DueBack](https://github.com/JuanTorchia/dueback), [SignLatch](https://github.com/JuanTorchia/signlatch) | [DueBack](https://bulbasour-503317.web.app) tracks a company’s promise until the evidence shows it was fulfilled. [SignLatch](https://signlatch.juanchi.dev) ties approval to the exact document and recipients before Foxit eSign. |
| Make certificate-heavy workflows less painful inside IDEs | [CertView for VS Code](https://github.com/JuanTorchia/certificate-viewer-open-vscode), [CertView X.509 for JetBrains](https://github.com/JuanTorchia/X-509-Certificate-Viewer) | Marketplace plugins, offline inspection, Certificate Radar, local development CA, keystore management, real download signal |
| Treat infrastructure config like code, not paste-in-terminal folklore | [HAProxy Config for VS Code](https://github.com/JuanTorchia/gmm-haproxy-vscode), [HAProxy Language Support for JetBrains](https://github.com/JuanTorchia/gmm-haproxy-jetbrains), [NGINX Config for VS Code](https://github.com/JuanTorchia/gmm-nginx-vscode), [NGINX Config for JetBrains](https://github.com/JuanTorchia/gmm-nginx-jetbrains), [Apache Config for VS Code](https://github.com/JuanTorchia/gmm-apache-vscode), [Caddyfile for VS Code](https://github.com/JuanTorchia/gmm-caddy-vscode), [Caddyfile for JetBrains](https://github.com/JuanTorchia/gmm-caddy-jetbrains), [Traefik Config for VS Code](https://github.com/JuanTorchia/gmm-traefik-vscode), [Traefik Config for JetBrains](https://github.com/JuanTorchia/gmm-traefik-jetbrains), [VCL Config for VS Code](https://github.com/JuanTorchia/gmm-varnish-vscode), [VCL Config for JetBrains](https://github.com/JuanTorchia/gmm-varnish-jetbrains), [Batch & CMD for JetBrains](https://github.com/JuanTorchia/gmm-batch-jetbrains) | Language servers for HAProxy, nginx, Apache, Caddy, Traefik, and Varnish/Vinyl Cache, plus Windows Batch/CMD inspections |
| Bring self-hosted Git issues into coding-agent workspaces | [GMM Gitea & Forgejo Issues](https://github.com/JuanTorchia/gmm-gitea-orca) | [Orca Plugin Catalog](https://www.onorca.dev/plugins/JuanTorchia/gmm-gitea-orca) (`v0.1.0`): browse Gitea, Forgejo and Codeberg issues and start Orca workspaces from an issue |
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

I am currently building around four connected lines of work:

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
    - "HAProxy, nginx, Apache, Caddy, Traefik and Varnish/Vinyl Cache configuration tooling"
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

## Currently Building

- Hardening **CertView** parsing, diagnostics, Marketplace polish, and contributor workflow.
- Improving **HAProxy Config**, **NGINX Config**, **Apache Config**, **Caddyfile**, **Traefik Config**, and **VCL Config** around production-shaped validation, TLS lint, and certificate checks.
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
| [gmm-gitea-orca](https://github.com/JuanTorchia/gmm-gitea-orca) | Orca plugin to browse Gitea, Forgejo and Codeberg issues and start workspaces from an issue. | TypeScript, Orca Plugin API, Gitea, Forgejo |
| [greengate](https://github.com/JuanTorchia/greengate) | Human-approved AI agents using Auth0 CIBA and Gemini. | Next.js, Auth0, Gemini, PostgreSQL |
| [pq-signing-demo](https://github.com/JuanTorchia/pq-signing-demo) | Post-quantum and hybrid signing prototype. | TypeScript, ML-DSA, SLH-DSA, ECDSA |
| [awesome-curated](https://github.com/JuanTorchia/awesome-curated) | Weekly developer-tool shortlist with source links and human review. | GitHub APIs, AI-assisted curation |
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
- **IDE tooling**: Certificate inspection, infrastructure configuration, VCL migration and Windows Batch/CMD support in the editor.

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
