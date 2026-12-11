# Engineering Roadmap — Code My Resume (CMR)

This roadmap tracks verified engineering progress across **Code My Resume (CMR)** from architectural specification to v1.0.0 release.

---

## 🗺️ Milestone Overview

```mermaid
flowchart LR
    M1["Phase 1: Offline Scanner, Parsers & Models<br/>(v0.1.0)"] --> M2["Phase 2: Bootstrap, Engine & Exporters<br/>(v0.2.0)"]
    M2 --> M3["Phase 3: Context Wizard & TUI/Web<br/>(v0.3.0)"]
    M3 --> M4["Phase 4: GitHub Action & PyPI<br/>(v1.0.0)"]
```

---

## Phase 1: Core Offline Scanner, Parsers & Models (`v0.1.0`) — *Spec Complete, Coding Next*
- [x] Initial repository scaffolding, MIT `LICENSE`, `.gitignore`, `.editorconfig`, `.gitattributes`, and `.github/` CI/templates.
- [x] Packaging metadata in `pyproject.toml` & `requirements.txt` (`src`-layout `packages.find`, `package-data`, `google-genai`, `pdfplumber`, `httpx`, Python 3.10 `tomli`, `[dev]` & `[llms]` extras).
- [x] Complete specifications & starter templates (`PRD.md`, `ARCHITECTURE.md`, `PARSERS_SPEC.md`, `EXPORTERS_SPEC.md`, `PROMPT_ENGINEERING.md`, `SECURITY.md`, `TESTING_AND_QA.md`, `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `CHANGELOG.md`, `config.yaml`, `career_context.example.yaml`, `.env.example`).
- [ ] Populate `src/cmr/` package skeleton, bundled TTF fonts (`src/cmr/assets/fonts/`), `tests/conftest.py`, and Pydantic v2 schemas in `src/cmr/models.py` (`CMRConfig`, `ProjectProfile`, `CareerContext`, `ResumeAST`).
- [ ] `src/cmr/scanner/walker.py` & `detector.py`: Pruned `os.walk` traversal, `min_source_files` significance scoring, and all 4 workspace/multi-`.git` suite patterns (plus standalone Maven/Gradle, `.sln`/`.csproj`, Terraform/Helm, and `dbt`/Jupyter roots).
- [ ] `src/cmr/parsers/manifest_parser.py`: Workspaces-aware manifest parser + `devDependencies` + expanded `TAXONOMY_RULES` across JS/TS, Python, Java/Spring, C#/.NET, Go/Rust, IaC, and Data/ML.
- [ ] `src/cmr/parsers/topology_detector.py` & `infra_detector.py`: Structural classifier (Nx/microservices vs. `app.module.ts` modular monolith) + Docker/Terraform/Helm/Cloud Run/EC2/PM2/Nginx/EAS detection.
- [ ] `src/cmr/parsers/doc_parser.py`, `sanitizer.py` & `git_parser.py`: Offline full-file `*.md` & `*.ipynb` extractor, pre-persistence secret/IP/`confidential_terms` redaction, `Co-authored-by:` trails, explicit `authorship_status` (`no_git_history` vs `low_authorship_fork`), unmatched author hints, and per-repo fork filtering.
- [ ] CLI Step 1 (`cmr scan` + `--audit-access` + `--branch`/`--all-branches`/`--interactive`) emitting `.cmr/scan_report.json` with lazy offline imports + offline test suite (`tests/test_scanner.py`, `tests/test_parsers.py`).

---

## Phase 2: Scan-Bootstrapped & Hybrid Context, Synthesis & Stateless Exporters (`v0.2.0`)
- [ ] `cmr init-context`: Supports optional `--from-scan` *(discovered profiles, git dates, `project_groups`, `candidate_org_hints`)*, optional `--from-notes` *(brag doc / legacy resume import)*, and standalone hybrid templates (`manual_highlights`, `verified_stack_overrides`) + `.cmr/career_context.schema.json`.
- [ ] `src/cmr/engine/summarizer.py`, `context_merger.py` & `llm_client.py`: Optional `.cmr/cache/` SHA-256 Map-Reduce chunk summarization + context/hybrid merger (`role_progression`, `--preserve-locked`, orphan routing) + `google-genai` / Ollama / OpenAI / Anthropic client with structured JSON repair loop.
- [ ] `src/cmr/engine/validator.py`: Bullet-level `source_projects` topology check (plus unscanned NDA highlight grounding), allowlist (`verified_stack_overrides`) + `denied_claims` / `confidential_terms` guard, secret/IP leak verification, metric grounding, typo diagnostics, and LinkedIn cap check.
- [ ] Stateless exporters driven strictly by `ResumeAST` (`.cmr/resume_ast.json`) per `docs/EXPORTERS_SPEC.md`:
  * `markdown_exporter.py` (ATS-optimized Markdown)
  * `html_exporter.py` (Continuously flowing `@page` HTML)
  * `pdf_exporter.py` (Two-pass ReportLab `A4`/`LETTER` calibration engine with dynamic `stringWidth` headers, bundled TTF glyphs, hyperlinks, `KeepTogether`, zero manual `PageBreak()`, and proportional `pdfplumber` verification)
  * `github_exporter.py` (GitHub Profile `README.md` + `cmr diff` preview)
  * `linkedin_exporter.py` (LinkedIn Profile Pack enforcing exact `220` / `2,600` / `2,000` / `50` caps)
- [ ] Offline test suites `tests/test_engine.py` & `tests/test_exporters.py`.

---

## Phase 3: Interactive TUI, Job Tailoring & Local Web Studio (`v0.3.0`)
- [ ] Terminal UI (built with [Textual](https://textual.textualize.io/)) to inspect `scan_report.json`, configure anonymization/non-code impacts, and preview `ResumeAST`.
- [ ] Optional `--jd <job_description.txt>` ATS keyword coverage & ranking without fabricating ungrounded skills.
- [ ] Optional read-only public GitHub API scanner (`cmr scan --github <username>`) so users can index public/OSS repositories without cloning locally.
- [ ] Local web preview (`cmr web`) displaying side-by-side `ResumeAST` editor and live PDF preview.
- [ ] Multi-persona resume profiles (*Fractional CTO & Client Capabilities Dossier*, *Lead Full-Stack Architect*, *Distributed Systems Engineer*, *Cybersecurity & Platform Engineer*).

---

## Phase 4: GitHub Action & Public Release (`v1.0.0`)
- [ ] Official GitHub Action (`skr2270/code-my-resume-action`) to refresh GitHub profile READMEs on release tags.
- [ ] Multi-platform Docker image for sandboxed CI runs.
- [ ] Public PyPI release (`pip install code-my-resume`).
