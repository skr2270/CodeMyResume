# Parsers, Topology & Telemetry Specification

This document defines how **Code My Resume (CMR)** extracts verified technical signals deterministically offline inside `src/cmr/parsers/`. All string outputs emitted by `src/cmr/parsers/` pass through `sanitizer.py` before persisting to `.cmr/scan_report.json`.

---

## 1. Manifest Parser (`manifest_parser.py`)

### 1.1 Supported Manifests, Workspaces & Python 3.10 Compatibility

| Ecosystem | Manifest File | Primary Keys Extracted | Parsing & Grouping Notes |
| :--- | :--- | :--- | :--- |
| **Node.js / TypeScript** | `package.json` | `name`, `dependencies`, curated `devDependencies`, `workspaces`, `scripts` | Built-in `json`. Recursively traverses npm/yarn `workspaces` globs (e.g., `apps/*`) and child-tier sub-manifests (`backend/`, `mobile/`) while ignoring build caches like `.next/`. |
| **Python** | `pyproject.toml`, `requirements.txt` | `[project.dependencies]`, `[project.optional-dependencies]`, `[tool.poetry.dependencies]`, pinned reqs | Uses `tomllib` (3.11+) with `tomli` fallback on Python 3.10. |
| **Android / JVM** | `build.gradle`, `build.gradle.kts`, `pom.xml` | `dependencies`, `ndk`, `compileSdk` / `targetSdk`, ProGuard/R8 flags | Regex/XML block parser (extracts Spring/Kafka/Hibernate artifacts, SDK targets, R8 shrinking). |
| **Flutter / Dart** | `pubspec.yaml` | `dependencies`, `dev_dependencies` | Uses `pyyaml`. |
| **Go / Rust / PHP / .NET** | `go.mod`, `Cargo.toml`, `composer.json`, `*.sln`, `*.csproj` | `require`, `[dependencies]`, `[workspace.members]`, `PackageReference`, solution projects | TOML/JSON/XML/line parsers (`*.sln` aggregates multi-project .NET repos). |
| **Data, ML & Notebooks** | `dbt_project.yml`, `*.ipynb` | Imported Python packages + notebook Markdown cells | Parses JSON cells cleanly while stripping large cell image/binary outputs. |
| **IaC & Monorepo Orchestrators** | `*.tf`, `Chart.yaml`, `ansible.cfg`, `nx.json`, `turbo.json`, `pnpm-workspace.yaml` | Providers/helm charts, `plugins`, workspace globs, child `apps/*/project.json` | Recognizes pure Terraform/Helm/Ansible repos without app manifests and modern Nx layouts (`!*-e2e`). |
| **Container Runtimes** | `Dockerfile*` | `FROM <base-image>`, exposed ports, multi-stage builders | Extracts verified runtimes (`node:22-alpine`, `python:3.11-slim`). |

### 1.2 `devDependencies` Inclusion & `TAXONOMY_RULES`
Build/language tooling (`typescript`, `vite`), CSS engines (`tailwindcss`), and testing frameworks (`vitest`, `jest`, `@playwright/test`, `@testing-library/react`, `pytest`, `ruff`) routinely reside in `devDependencies` or `[project.optional-dependencies].dev`. `manifest_parser.py` therefore merges `dependencies` **and** `devDependencies` cleanly, matching lowercase normalized package names plus user `config.yaml` `taxonomy_overrides`:

```python
TAXONOMY_RULES = {
    # Languages & Tooling (merged with source file-extension LOC weights)
    "typescript": ("TypeScript", "Languages"),
    "vite": ("Vite", "Full-Stack & Mobile"),

    # Backend, RPC, Auth & Observability
    "@nestjs/core": ("NestJS", "Backend & Distributed"),
    "@nestjs/jwt": ("NestJS JWT Auth", "Security & Compliance"),
    "passport": ("Passport.js", "Security & Compliance"),
    "bcrypt": ("bcrypt", "Security & Compliance"),
    "@nestjs/throttler": ("NestJS Rate Limiting", "Security & Compliance"),
    "@grpc/grpc-js": ("gRPC", "Backend & Distributed"),
    "@nestjs/observe": ("NestJS Observe (APM)", "Backend & Distributed"),
    "nestjs-pino": ("Pino Structured Logging", "Backend & Distributed"),
    "@socket.io/redis-adapter": ("Socket.IO Redis Adapter", "Backend & Distributed"),
    "fastify": ("Fastify", "Backend & Distributed"),
    "express": ("Express.js", "Backend & Distributed"),
    "@apollo/server": ("Apollo GraphQL", "Backend & Distributed"),
    "bullmq": ("BullMQ Distributed Queues", "Backend & Distributed"),
    "socket.io": ("Socket.io / WebSockets", "Backend & Distributed"),

    # Frontend, State & Creative Graphics
    "next": ("Next.js", "Full-Stack & Mobile"),
    "react": ("React", "Full-Stack & Mobile"),
    "three": ("Three.js (WebGL)", "Full-Stack & Mobile"),
    "@react-three/fiber": ("React Three Fiber", "Full-Stack & Mobile"),
    "tailwindcss": ("Tailwind CSS", "Full-Stack & Mobile"),
    "@tailwindcss/postcss": ("Tailwind CSS v4", "Full-Stack & Mobile"),
    "gsap": ("GSAP", "Full-Stack & Mobile"),
    "lenis": ("Lenis Smooth Scroll", "Full-Stack & Mobile"),
    "framer-motion": ("Framer Motion", "Full-Stack & Mobile"),
    "zustand": ("Zustand", "Full-Stack & Mobile"),
    "@reduxjs/toolkit": ("Redux Toolkit", "Full-Stack & Mobile"),
    "@apollo/client": ("Apollo Client", "Full-Stack & Mobile"),
    "pdf-lib": ("pdf-lib", "Document Intelligence"),

    # Mobile, Native & Push Messaging
    "react-native": ("React Native", "Full-Stack & Mobile"),
    "expo": ("Expo SDK", "Full-Stack & Mobile"),
    "expo-notifications": ("Expo Notifications", "Full-Stack & Mobile"),
    "@shopify/react-native-skia": ("Shopify React Native Skia", "Full-Stack & Mobile"),
    "react-native-vision-camera": ("React Native Vision Camera", "Full-Stack & Mobile"),
    "@notifee/react-native": ("Notifee", "Full-Stack & Mobile"),
    "@react-native-firebase/app": ("Firebase Mobile SDK", "Full-Stack & Mobile"),
    "graphql-request": ("GraphQL Request", "Full-Stack & Mobile"),

    # Cloud SDKs, Databases & Queues
    "@aws-sdk/client-s3": ("AWS S3 SDK", "DevOps, Cloud & Deploy"),
    "firebase-admin": ("Firebase Admin / FCM", "DevOps, Cloud & Deploy"),
    "pg": ("PostgreSQL", "Databases & Data"),
    "typeorm": ("TypeORM", "Databases & Data"),
    "prisma": ("Prisma ORM", "Databases & Data"),
    "drizzle-orm": ("Drizzle ORM", "Databases & Data"),
    "ioredis": ("Redis", "Databases & Data"),
    "mongoose": ("MongoDB", "Databases & Data"),

    # Testing & Quality Assurance
    "@playwright/test": ("Playwright E2E", "Testing & QA"),
    "vitest": ("Vitest", "Testing & QA"),
    "jest": ("Jest", "Testing & QA"),
    "@testing-library/react": ("React Testing Library", "Testing & QA"),
    "pytest": ("Pytest", "Testing & QA"),
    "ruff": ("Ruff", "Testing & QA"),

    # Java / JVM & Enterprise Corporate Backends
    "spring-boot-starter-web": ("Spring Boot", "Backend & Distributed"),
    "spring-boot-starter": ("Spring Boot", "Backend & Distributed"),
    "hibernate-core": ("Hibernate ORM", "Databases & Data"),
    "spring-kafka": ("Apache Kafka", "Backend & Distributed"),
    "kafka-clients": ("Apache Kafka", "Backend & Distributed"),
    "junit-jupiter": ("JUnit 5", "Testing & QA"),
    "micrometer-core": ("Micrometer", "DevOps, Cloud & Deploy"),

    # C# / .NET Enterprise
    "microsoft.aspnetcore": ("ASP.NET Core", "Backend & Distributed"),
    "microsoft.entityframeworkcore": ("Entity Framework Core", "Databases & Data"),
    "mediatr": ("MediatR", "Backend & Distributed"),
    "xunit": ("xUnit", "Testing & QA"),

    # Go & Rust Services
    "github.com/gin-gonic/gin": ("Gin", "Backend & Distributed"),
    "github.com/gofiber/fiber": ("Fiber", "Backend & Distributed"),
    "github.com/labstack/echo": ("Echo", "Backend & Distributed"),
    "tokio": ("Tokio Async", "Backend & Distributed"),
    "axum": ("Axum", "Backend & Distributed"),
    "actix-web": ("Actix Web", "Backend & Distributed"),
    "sqlx": ("SQLx", "Databases & Data"),

    # Data Engineering, AI & ML
    "pandas": ("pandas", "Machine Learning & AI"),
    "scikit-learn": ("scikit-learn", "Machine Learning & AI"),
    "pyspark": ("PySpark", "Machine Learning & AI"),
    "langchain": ("LangChain", "Machine Learning & AI"),
    "langgraph": ("LangGraph", "Machine Learning & AI"),
    "openai": ("OpenAI SDK", "Machine Learning & AI"),
    "transformers": ("Hugging Face Transformers", "Machine Learning & AI"),
    "sqlalchemy": ("SQLAlchemy", "Databases & Data"),
    "celery": ("Celery Distributed Tasks", "Backend & Distributed"),
    "dbt-core": ("dbt", "Databases & Data"),

    # IaC, Platform Engineering & Observability
    "terraform": ("Terraform", "DevOps, Cloud & Deploy"),
    "helm": ("Helm", "DevOps, Cloud & Deploy"),
    "ansible": ("Ansible", "DevOps, Cloud & Deploy"),
    "argocd": ("ArgoCD", "DevOps, Cloud & Deploy"),
    "prometheus": ("Prometheus", "DevOps, Cloud & Deploy"),
    "@opentelemetry/api": ("OpenTelemetry", "DevOps, Cloud & Deploy"),
    "opentelemetry-api": ("OpenTelemetry", "DevOps, Cloud & Deploy"),

    # Python, Document Intelligence & Computer Vision
    "reportlab": ("ReportLab", "Document Intelligence"),
    "pdfplumber": ("pdfplumber", "Document Intelligence"),
    "openpyxl": ("OpenPyXL", "Document Intelligence"),
    "mediapipe": ("MediaPipe", "Computer Vision"),
    "@mediapipe/tasks-vision": ("MediaPipe Tasks Vision", "Computer Vision"),
    "torch": ("PyTorch", "Machine Learning & AI"),
    "fastapi": ("FastAPI", "Backend & Distributed"),
    "pydantic": ("Pydantic v2", "Backend & Distributed"),
    "typer": ("Typer CLI", "Backend & Distributed"),
    "rich": ("Rich TUI", "Backend & Distributed"),
}
```

### 1.3 `TAXONOMY_RULES` Domain $\rightarrow$ `ProjectProfile` Field Routing
Matched normalized skill names route deterministically from their canonical taxonomy domain into `ProjectProfile`:

| Taxonomy Domain | Destination Field on `ProjectProfile` |
| :--- | :--- |
| `"Languages"` | Merged with source LOC extension weights into `languages` |
| `"Databases & Data"` | `databases` *(sorted & deduplicated)* |
| `"Testing & QA"` | `testing_tools` *(sorted & deduplicated)* |
| `"DevOps, Cloud & Deploy"` | `deployment_targets` *(merged with `infra_detector.py`)* |
| All other application/runtime domains (`"Backend & Distributed"`, `"Full-Stack & Mobile"`, `"Document Intelligence"`, `"Computer Vision"`, `"Machine Learning & AI"`, `"Security & Compliance"`) | `frameworks` *(preserving full domain mapping for `ResumeAST.competency_matrix`)* |

---

## 2. Structural Topology Detector (`topology_detector.py`)

CMR verifies disk structure before emitting architectural claims:

| Classification | Structural Evidence Checked on Disk | Grounded Terminology Output |
| :--- | :--- | :--- |
| **`distributed_microservices`** | Presence of `nx.json` / `apps/*` / `services/*` containing $\ge 2$ non-test (`!*-e2e`, `!*-test`) subdirectories with independent entrypoints (`src/main.ts`, `main.py`, `cmd/*/main.go`) or independent `Dockerfile`/`project.json`. | *"Architected N distributed microservices inside an Nx/workspace monorepo..."* |
| **`modular_monolith`** | Single application entrypoint (`src/main.ts` / `main.py`) with a root wiring file (e.g., `src/app.module.ts` importing `N` non-framework feature `*Module` classes, or modular Python packages). | *"Engineered a domain-driven modular architecture featuring N business domain modules..."* |
| **`polyglot_fullstack_workspace`** | Single `ProjectProfile` uniting `2+` runtime tiers: sibling `.git` repos (`*-backend`, `*-portal`, `*-web`, `*-admin`, `*-mobile`, `*-react-native`, `FluxRush*`), or unprefixed sub-apps (`backend/`, `mobile/`, `web/`), or `.code-workspace` suites. | *"Led end-to-end full-stack architecture spanning backend APIs, web portal, admin console, and mobile client..."* |
| **`standalone_app`** | Single web, mobile, or backend application (including single-app npm workspaces such as `apps/web/`). | *"Built and deployed [Web / Mobile / API] application..."* |
| **`cli_or_library`** | CLI entrypoint (`pyproject.toml` `[project.scripts]`, Go/Rust binary) or reusable library package. | *"Engineered modular CLI / library..."* |

---

## 3. Infrastructure & Deployment Detector (`infra_detector.py`)

Inspects deployment artifacts (never reading `.env` secrets) without assuming unverified orchestrators like Kubernetes:
* **Containers, IaC & Serverless Run:** `Dockerfile*`, `docker-compose*.yml`, `*.tf` (Terraform providers/modules), `ansible.cfg` / playbooks, `cloudbuild.yaml`, `service.yaml` (Cloud Run), `k8s/`, `helm/`, `Chart.yaml`, `argocd/`.
* **Edge & Mobile CI/CD:** `vercel.json`, `netlify.toml`, `eas.json`, `app.json`, `app.config.*`, `.github/workflows/*.yml`, `fastlane/`, `android/app/build.gradle` (ProGuard/R8, NDK ABI/page alignment).
* **Server, Reverse Proxy & Process Management:** `ecosystem.config.*` (PM2 process counts, EC2 `/home/ec2-user` hints), `*.nginx.conf`, `*SSL*.md` runbooks, `Procfile`.
* **Cloud Services & FinOps:** Verified references to AWS (`EC2`, `RDS`, `ElastiCache`, `S3`, `CloudFront`), GCP (`Cloud Run`, `Pub/Sub`, `Secret Manager`, `FCM v1`), Redis TLS clusters, and PostgreSQL/PostGIS extensions.

---

## 4. Offline Documentation Parser & Full-File Discovery (`doc_parser.py`)

`doc_parser.py` inside `cmr.parsers` is **100% deterministic and offline** (zero LLM dependency during Phase 1 parsing). Optional LLM Map-Reduce digestion runs later via `cmr.engine.summarizer`.

### 4.1 Exhaustive Discovery & Case-Insensitive Noise Exclusion
* Discovers **ALL `*.md` files** (plus Markdown cells inside non-trivial Jupyter `*.ipynb` notebooks) across every workspace tree outside `walker.py`'s pruned directories (`node_modules`, `.next`, `temp/`, `vault/`, `baseline/`, `appstore-screenshots/`, `.agents/`).
* Applies **case-insensitive** exclusions (`SESSION_JOURNAL.md`, `TODO.md`, `to-do.md`, `apple-review-reply*.md`) and skips oversized raw dumps exceeding `config.scanner.max_file_size_bytes` (`250 KB` default) with a warning logged.

### 4.2 Dynamic Tiering & Anti-Recency Weighting
1. **Tier `1A` — Root & System Specs:** `README.md` (including sibling `*-portal`, `*-admin`, `*-mobile` docs), `ARCHITECTURE.md`, `SYSTEM_DESIGN.md`, `PRD.md`, `database-schema.md`.
2. **Tier `1B` — Domain, Runbook & Deployment Docs:** All remaining product/operational docs (`*RUNBOOK*.md`, `*SETUP*.md`, `*SSL*.md`, `*OBSERVABILITY*.md`, `*publishing*.md`, `*flow*.md`, `*rules*.md`).
3. **Tier `2` — Point-in-Time Logs & Audits (Capped Budget):** Case-insensitive match on `changelog`, `audit_summary`, `audit-summary`, `review`, `walkthrough`, `release_notes`.

### 4.3 Full-File Scanning & Heading-Boundary Chunking
* **100% Top-to-Bottom File Inspection:** Reads the complete content of every eligible `.md` file—never truncating after opening paragraphs.
* **Noise Stripping & Structural Split:** Removes base64 URIs, long JSON dumps, and fenced code blocks $> 30$ lines, then extracts deterministic regex metrics (`\d+%`, `ms`, `FPS`, `$`, `₹`, migration/module/screen/test counts), `candidate_org_hints`, and Markdown heading chunks (`H1`–`H3`, ~`10,000` chars) stored in `ProjectProfile.doc_chunks`.
* **Optional Map-Reduce (`engine/summarizer.py`):** When `cmr scan --summarize` or `cmr generate` runs, every chunk $\le 8,000$ chars passes in full; larger files run Map summarization per heading chunk and store digests in `.cmr/cache/` keyed by `(file_path, sha256(sanitized_content), model_id, prompt_version, map_chunk_chars)`.

---

## 5. Multi-Repo Git Telemetry, Branch Selection & Fork Exclusion (`git_parser.py`)

Because multi-repo suites (`GJI/`, `RME/`, `GestureGame/`) hold `.git` inside child directories rather than at the suite root, and key feature work often lives across multiple branches or remotes:
1. **Child `.git` Enumeration & Parallel Collection:** Discovers all `.git` directories inside `ProjectProfile.root_path` and collects per-repo telemetry cleanly using bounded `ThreadPoolExecutor` workers (sorting output paths deterministically).
2. **Remote & Branch Inspection (`git remote -v` + `git branch -a`):**
   * Runs `git remote -v` to detect `origin` vs `upstream` remotes and stores scrubbed `remote_urls` (passing through `sanitizer.py` first to strip any embedded HTTPS PAT tokens or private IPs/SSH hosts).
   * Runs `git branch -a` to enumerate all local and remote-tracking branches (`main`, `master`, `develop`, `remotes/origin/*`, excluding third-party `upstream/*` noise unless explicitly selected).
   * **Interactive vs Default Mode:** With `--interactive` on `cmr scan`, displays discovered remotes and branches so the user can choose specific branch(es) or scan **all** of them; in default non-interactive mode, respects `config.git.default_branch_scope` (`"all"` scans local + `origin/*` refs, or override via `--branch` / `--all-branches`).
3. **Author Attribution & Squash/Co-Authored Trails:**
   * Matches `git shortlog -s -e` **and** parses `Co-authored-by:` commit trailers (`git log --format="%an <%ae>%n%b"`) across the selected branch scope case-insensitively against `CareerContext.git_author_emails` (including `*@users.noreply.github.com`) and git config `user.email`.
   * Emits unmatched high-commit author entries (`name <email> (N commits)`) into `ProjectProfile.detected_author_candidates` (kept strictly local and scrubbed before cloud LLM calls) so `cmr init-context --interactive` prompts users about forgotten work/college emails.
4. **Explicit `authorship_status` & Per-Repo Fork Filtering BEFORE Aggregation *(Critical)*:**
   * Missing `.git` folders (`ZIP`, `SVN`, legacy archives) record `authorship_status = "no_git_history"` (`is_fork_or_low_authorship = False`) so valid codebases are **never** misclassified as forks simply because `user_commit_share_pct == 0.0`. Fresh repos with zero commits record `"empty_repo"`.
   * On initialized repos with commits, evaluates `user_commit_share_pct < min_user_commit_share_pct` (`5.0%`) **independently on each child `.git` repo before merging** into the parent `ProjectProfile`. Only repos failing this check set `authorship_status = "low_authorship_fork"` and `is_fork_or_low_authorship = True` so an embedded upstream fork (`12,000` upstream commits) cannot drag an authored sibling repo below `5%`.
5. **Repo Significance & Language Weight Rules:**
   * Tracks `source_file_count`, `commit_count`, and `significance_score`; directories below `config.scanner.min_source_files` (`3`) are flagged low-signal so tutorial/scratch folders don't displace flagship projects.
   * Language weights (`ProjectProfile.languages: Dict[str, float]`) sum to `100.0%` by counting non-minified source lines per extension (excluding `*.min.js`, lockfiles, `node_modules`, build artifacts) across non-forked repos.

---

## 6. Deterministic Pre-Persistence & Pre-LLM Sanitizer (`sanitizer.py`)

`sanitizer.py` scrubs **all parser strings** (`doc_parser`, `infra_detector`, `topology_detector`, and `git_parser` `git remote -v` / `detected_author_candidates`) **plus** Hybrid user inputs (`--from-notes`, `manual_highlights`, `non_code_impacts`, and `confidential_terms`) *before* `.cmr/` state persists to disk or hits Cloud LLMs:

1. **Zero `.env` & Secret File Ingestion:** `.env`, `.env.*` (only `.env.example`/`.env.template` key names strictly via `split("=", 1)[0]`), `*.pem`, `*.key`, `*.p12`, `*.keystore`, `*.jks`, `google-services.json`, `GoogleService-Info.plist`, `*service-account*.json`, `id_rsa*`, `id_ed25519*`, `.npmrc`, `.pypirc` are never opened.
2. **Version-Safe Public IPv4 Redaction:** Validates `0–255` octets and excludes RFC 1918 (`10.x`, `172.16–31.x`, `192.168.x`), `127.0.0.1`, `0.0.0.0`, and dot-quad version/SDK strings (`v1.2.3.4`, `16.0.10`, `10.0.22621.1`) before rewriting server IPs to `[REDACTED_IP]`.
3. **Credential, Remote Token & Alias Redaction:** Redacts API keys (`AIza...`, `sk-...`, `ghp_...`, `github_pat_...`, `AKIA...`, `xoxb-...`), embedded git HTTPS PAT URLs, JWTs (`eyJ...`), `Authorization: Bearer ...`, DB URIs (`postgres://user:pass@host`), SSH commands (`ssh user@host`), and `confidential_terms` aliases/internal hostnames to `[REDACTED_TOKEN]`, `[REDACTED_JWT]`, `[REDACTED_URI]`, `[REDACTED_SSH]`, and `[REDACTED_CLIENT]`.
