# Security, Privacy & Threat Model (`SECURITY.md`)

**Code My Resume (CMR)** inspects private developer workspaces, git histories, infrastructure configs, and operational runbooks. Security and confidentiality are foundational design constraints.

---

## 1. Core Security & Privacy Principles

1. **Local-First & Zero Telemetry:** CMR does not phone home, collect telemetry, or upload repositories to third-party servers.
2. **Offline-First & Zero Business-Code Ingestion (`cmr scan`):** Default scanning (`cmr scan`) executes 100% locally using lazy imports (never importing `google-genai` or `httpx` in offline mode), reads only manifests, deployment configs, git metadata, notebook markdown/imports, and `*.md` files—never opening business-logic `.ts`/`.py`/`.java` source bodies. Run `cmr scan --audit-access` to print an exact read-only manifest of touched filepaths for corporate InfoSec review.
3. **Strict Zero-Read File Blocklist:** Credential files, private keys, and runtime environment files are never opened or parsed:
   * `.env`, `.env.*` *(only `.env.example` / `.env.template` are parsed—strictly extracting `line.split("=", 1)[0]` key names and discarding values after `=` so accidental default passwords never ingest)*
   * `*.pem`, `*.key`, `*.p12`, `*.keystore`, `*.jks`
   * `google-services.json`, `GoogleService-Info.plist`, `*service-account*.json`
   * `id_rsa*`, `id_ed25519*`, `.npmrc`, `.pypirc`
4. **Optional 100% Air-Gapped Mode (`Ollama`):** Users handling private local repositories can synthesize `ResumeAST` exclusively through a local Ollama daemon (`OLLAMA_BASE_URL`) with zero external API traffic.
5. **Corporate Endpoint, DLP & NDA Compliance:** CMR must **never** be used to bypass corporate IT/MDM software approvals, Data Loss Prevention (DLP) policies, or NDA boundaries. Engineers working inside locked-down corporate environments should run CMR exclusively on personal hardware using **Hybrid / Context-Only Mode** (`manual_highlights` + `verified_stack_overrides` in `career_context.yaml` paired with any permitted personal/OSS repos)—never copying proprietary employer source code off work machines.

---

## 2. Threat Boundary & Mandatory Pre-Persistence Redaction (`sanitizer.py`)

```text
[Local Repos / Notes / Git Remotes] ──> [sanitizer.py (Mandatory Redaction)] ──> [.cmr/*.json / .yaml / .cmr/cache/ & Cloud LLM]
   • .env BLOCKED                         • Scrubs docs, infra, git remote -v,      • Zero raw IPs, tokens, or URIs
   • *.key BLOCKED                          --from-notes & manual_highlights          ever persist or leave disk
```

`sanitizer.py` inspects **all strings** from `cmr.parsers` (`doc_parser`, `infra_detector`, `topology_detector`, and `git remote -v` URLs) **AND** user-supplied narrative inputs (`cmr init-context --from-notes`, `CareerContext.manual_highlights`, `CareerContext.non_code_impacts`) **before** persisting `.cmr/scan_report.json` / `.cmr/career_context.yaml`, writing `.cmr/cache/`, or sending prompts to a cloud LLM (`google-genai`, OpenAI, Anthropic):

| Sensitive Pattern | Detection Scope & False-Positive Exclusions | Replacement Token |
| :--- | :--- | :--- |
| **Public IPv4 Addresses** | Valid `0–255` dotted quads excluding RFC 1918 (`10.x`, `172.16–31.x`, `192.168.x`), `127.0.0.1`, `0.0.0.0`, and semantic/SDK version strings (`v1.2.3.4`, `16.0.10`, `10.0.22621.1`). Includes commented CORS IPs in server bootstrap configs if ever read by `infra_detector`. | `[REDACTED_IP]` |
| **API Keys, Tokens & Auth URLs** | Google (`AIza...`), OpenAI (`sk-...`), GitHub (`ghp_...`, `github_pat_...`), AWS (`AKIA...`), Slack (`xoxb-...`), high-entropy storefront tokens, and embedded HTTPS git credentials (`https://user:token@github.com`) | `[REDACTED_TOKEN]` |
| **JWTs & Bearer Headers** | `eyJ[A-Za-z0-9_-]+\.eyJ[A-Za-z0-9_-]+` and `Authorization: Bearer ...` | `[REDACTED_JWT]` |
| **Database Connection URIs** | `postgres(ql)?://[^:]+:[^@]+@`, `mongodb(\+srv)?://[^:]+:[^@]+@`, `redis(s)?://[^@]*@` | `[REDACTED_URI]` |
| **SSH / Private Host Commands** | `ssh root@...`, `scp ...@...:` | `[REDACTED_SSH]` |
| **Confidential Aliases & Domains** | Brand short-names, internal staging hostnames, and client codenames configured in `confidential_terms` (`CareerContext` / `EmploymentAnchor`) | `[REDACTED_CLIENT]` |

---

## 3. Post-Synthesis Leak Verification (`validator.py`)

Even after `sanitizer.py` cleans inputs, `validator.py` inspects the final `ResumeAST` (`resume_ast.json`) before any exporter runs:
1. Fails (Exit Code `2` in `--strict` mode) if any `[REDACTED_*]` marker accidentally appears in generated resume copy.
2. Fails if any non-local IPv4 address, bearer token, or connection string pattern matches in `ResumeAST` fields.
3. Enforces `CareerContext.excluded_directories`, `denied_claims`, and `anonymize_employer` / `anonymized_label` rules so omitted names, redacted employers, or stale claims never appear in outputs (`excluded_directories` omits the entry entirely; `anonymize_employer: true` preserves achievements under `anonymized_label` while stripping the real company name).

---

## 4. Public Docs & `.gitignore` Hygiene

* Intermediate workspace artifacts (`.cmr/`), `.env` API keys, generated PDFs/HTMLs, and personal `career_context.yaml` files are ignored in [`.gitignore`](../.gitignore) so users never accidentally commit phone numbers, API keys, or confidential employer histories to public repositories.
* Starter templates (`career_context.example.yaml`, `docs/PRD.md`, `.env.example`) must always use synthetic placeholder data rather than real credentials or personal phone numbers.

---

## 5. Vulnerability Disclosure

If you discover a security issue, secret bypass pattern, or path-traversal edge case in CMR:
* **Contact:** `sk.r.2270@gmail.com` (Sai Kumar Rayavarapu — Maintainer)
* **SLA:** Initial acknowledgment within 48 hours; patch target within 7 business days.
* Please do **not** open public GitHub issues for unpatched secret-leak vulnerabilities.
