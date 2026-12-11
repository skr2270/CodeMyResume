# Changelog

All notable changes to **Code My Resume (CMR)** will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- **Consulting & Contract Transition Support:**
  - Extended `RoleProgression` (`docs/ARCHITECTURE.md`, `career_context.example.yaml`) with optional `engagement_type` (`Full-Time` $\rightarrow$ `Retained Contract` transitions under one company), added `service_offerings` for independent consultants/Fractional CTO GitHub & LinkedIn CTAs (`docs/EXPORTERS_SPEC.md`), and added the *Fractional CTO & Client Capabilities Dossier* persona in `docs/ROADMAP.md`.
- **Cross-Document Freshness & Integrity Pass (`3e889c3`):**
  - Synced `docs/PARSERS_SPEC.md` cache keys (`prompt_version`, `map_chunk_chars`), `*.ipynb` cell parsing, and full `sanitizer.py` scope (`git remote -v`, `detected_author_candidates`, `--from-notes`, `manual_highlights`, `confidential_terms`).
  - Fixed numbered list formatting & `authorship_status == "low_authorship_fork"` alignment in `docs/EXPORTERS_SPEC.md`, added `CMRConfig` in `docs/ROADMAP.md`, updated `CONTRIBUTING.md` redaction note, and standardized ongoing education milestone examples to `Expected: 2027`.
- **Enterprise Stacks, Authorship Safeguards & Confidentiality Hardening (`73a6f6b`):**
  - Added `authorship_status` (`verified_author | low_authorship_fork | no_git_history | empty_repo`) so non-git ZIP/SVN archives are never flagged as forks, `Co-authored-by:` commit trailer parsing, and local `detected_author_candidates` hints (`docs/ARCHITECTURE.md`, `docs/PARSERS_SPEC.md`).
  - Expanded standalone root discovery & `TAXONOMY_RULES` for Java/Spring Boot, C#/.NET, Go/Rust web frameworks, Terraform/Helm/Ansible IaC, and Data/ML (`dbt_project.yml`, `*.ipynb`).
  - Added pre-LLM `confidential_terms` redaction (`[REDACTED_CLIENT]`), lazy offline LLM imports + `cmr scan --audit-access` for corporate InfoSec transparency, multi-promotion `role_progression`, `locked: true` (`--preserve-locked`) bullet preservation, optional `work_authorization`, `min_source_files` noise filtering, and `pdfplumber` sequential ATS reading-order validation (`Fixtures H–J` in `docs/TESTING_AND_QA.md`).
- **Git Remote/Branch Selection, Confidentiality Semantics & Sanitizer Coverage (`825c9da`):**
  - Added `git remote -v` + `git branch -a` discovery and interactive/all-branch selection to both `git_parser.py` (`cmr scan`) and `cmr diff` (`main`/`master`/multi-branch API & local resolution + `GITHUB_TOKEN`), stripping embedded credentials via `sanitizer.py`.
  - Extended `sanitizer.py` to scrub `--from-notes`, `manual_highlights`, `non_code_impacts`, and `git remote -v`; added `anonymized_label` semantics, orphan repo routing, reverse-chronological sorting, `TAXONOMY_RULES` field routing, `Tuple[str, str]` config validation, and `ai_workflow_note` / `certifications` rendering specs.
- **Hybrid Corporate / NDA Role Support (`85e7c8a`):**
  - Added `EmploymentAnchor.manual_highlights` & `EmploymentAnchor.verified_stack_overrides` (`docs/ARCHITECTURE.md`, `career_context.example.yaml`), optional `--scan` on `cmr generate` + `--from-notes` on `cmr init-context` (`docs/PRD.md`), unscanned role validation (`docs/PROMPT_ENGINEERING.md`), `Fixture G` (`docs/TESTING_AND_QA.md`), and explicit IT/DLP/NDA boundary guidance (`docs/SECURITY.md`, `README.md`), plus Phase 3 public GitHub read-only scanning (`cmr scan --github`) in `docs/ROADMAP.md`.
- **Pre-Implementation Specification, Hygiene & Export Contract Completion (`235b230`):**
  - [`docs/EXPORTERS_SPEC.md`](./docs/EXPORTERS_SPEC.md): Dedicated specification for ATS Markdown, Two-Pass ReportLab PDF (`A4`/`LETTER`, dynamic column widths, bundled TTF handling, proportional `pdfplumber` coordinates), continuously flowing HTML, GitHub `README.md` + `cmr diff`, and LinkedIn Pack caps.
  - Starter configuration & repository standards: [`config.yaml`](./config.yaml), [`career_context.example.yaml`](./career_context.example.yaml), [`.env.example`](./.env.example), [`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md), [`.editorconfig`](./.editorconfig), [`.gitattributes`](./.gitattributes), [`.github/workflows/ci.yml`](./.github/workflows/ci.yml), PR template, and issue templates.
- **Complete Specification Suite (`a51ce41`):**
  - [`docs/PRD.md`](./docs/PRD.md), [`docs/SECURITY.md`](./docs/SECURITY.md), [`docs/TESTING_AND_QA.md`](./docs/TESTING_AND_QA.md), [`CONTRIBUTING.md`](./CONTRIBUTING.md), and [`CHANGELOG.md`](./CHANGELOG.md).
- **Architecture & Packaging Baseline (`5363e56`):**
  - Upgraded `pyproject.toml` and `requirements.txt` to unified `google-genai`, `pdfplumber`, `httpx`, Python 3.10 `tomli`, `setuptools` `src`-layout discovery, and `[dev]` extras.

### Changed
- **SDK Compatibility, Config Typing & Pre-Aggregation Hardening (`ef33d14`):**
  - Replaced unbounded `Dict` fields in `ResumeAST` (`docs/ARCHITECTURE.md`) with typed `ContactInfo` and `List[CompetencyCategory]` for strict `google-genai` `response_schema` compatibility; added `CMRConfig`, optional `CareerContext.phone`, `CareerContext.max_flagship_projects`, and `EducationEntry.honors_or_gpa`.
  - Updated `git_parser.py` specification (`docs/PARSERS_SPEC.md`) to evaluate the `< 5%` fork threshold per child `.git` root *before* suite aggregation and documented deterministic language LOC percentage weights.
  - Hardened `.env.example` key-only parsing (`docs/SECURITY.md`), ReportLab `registerFontFamily()` + fallback sub-bullet trimming (`docs/EXPORTERS_SPEC.md`), `--dry-run` token estimation + word budgets + `prompt_version` cache keys (`docs/PRD.md`, `docs/PROMPT_ENGINEERING.md`), and Fixture F testing (`docs/TESTING_AND_QA.md`).
- **Education Date Best-Practice Alignment (`0fb1a64`):**
  - Updated `career_context.example.yaml`, `docs/PRD.md`, `docs/EXPORTERS_SPEC.md`, and `docs/PROMPT_ENGINEERING.md` to omit education `start_date` ("from" dates) by default (`Expected: ...` / `Graduated: ...` only).
- **Real-Workspace Compatibility & Layering Alignment (`235b230`):**
  - Decoupled offline deterministic parsing (`cmr.parsers`, `cmr scan`) from optional LLM Map-Reduce summarization (`cmr.engine.summarizer`), and aligned `v0.1.0` vs. `v0.2.0` milestones across `README.md` and `docs/ROADMAP.md`.
  - Extended `detector.py`, `manifest_parser.py`, `topology_detector.py`, `git_parser.py`, and `TAXONOMY_RULES` for npm/pnpm `workspaces`, `devDependencies`, modern Nx layouts (excluding `*-e2e`), unprefixed `backend/`/`mobile/` pairs, umbrella multi-platform suites, nested `.git` child aggregation, and Gradle/container runtimes.
  - Added `LinkedInSection`, bullet-level `source_projects` provenance, `denied_claims`, `ai_workflow_note`, and `schema_version` to Pydantic contracts; scrubbed synthetic placeholder examples in `docs/PRD.md` and `docs/PROMPT_ENGINEERING.md`.
  - Configured `.gitignore` exclusions for `.cmr/`, `.pytest_cache/`, `.ruff_cache/`, personal `career_context.yaml`, and stray `--db` handles.

## [0.1.0-alpha] - 2026-11-09

### Added
- Initial repository creation, MIT `LICENSE`, `README.md`, and foundational design documents (`ARCHITECTURE.md`, `PARSERS_SPEC.md`, `PROMPT_ENGINEERING.md`, `ROADMAP.md`).
