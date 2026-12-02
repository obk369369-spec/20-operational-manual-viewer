# ChatGPT → Claude: 외부 완성형 개발 기능 조사 (2026-12-02)
상태: RESEARCH_ONLY / 설치 및 실제 기능 검증 미실행. 고객정보 및 비밀값 없음.
범위: 사용자가 제공한 4주 개발 로드맵(기초, 코딩, 자동화, 고급 시스템)을 전체 SDLC로 확장한 후보 목록. 운영 원본 및 기존 프로그램 변경 금지. 도구별 상업용 라이선스, 실제 비용, 호환성, 기능 E2E 확인 전 도입 확정 금지.
## 단계 및 후보
1. 검색 및 재사용: GitHub, GitLab, Awesome Selfhosted, Docker Hub, npm, PyPI, Hugging Face, Spec Kit, Cookiecutter, Copier.
2. Claude 확장: CLAUDE.md, Skills, Plugins, MCP, Hooks, Subagents, Agent Teams, Plan Mode, Checkpoints, permissions, sandbox, worktrees, headless, Agent SDK, remote control, scheduled tasks. 공식 https://code.claude.com/docs/en/overview ; https://github.com/anthropics/claude-plugins-official ; https://github.com/anthropics/skills
3. 개발 환경: Ubuntu, Docker Compose, Dev Containers, Ansible, OpenTofu, cloud-init, tmux, Tailscale, code-server, Coolify.
4. 설계/UI: Spec Kit, GitHub Issues/Projects, Mermaid, Penpot, OpenAPI, JSON Schema, Appsmith, Budibase, ToolJet, Lovable, Grist, NocoDB, Bootstrap, Tabulator, SheetJS, Vite, FastAPI, Streamlit.
5. 데이터: SQLite, DuckDB, PostgreSQL, PocketBase, IndexedDB/Dexie, OpenRefine, Pandas, Polars, openpyxl, xlrd/xlwt, LibreOffice, RapidFuzz, Pandera, Great Expectations.
6. 문서/OCR: Docling, OCRmyPDF, Tesseract, PaddleOCR, PyMuPDF, pdfplumber, python-docx, Pandoc, ReportLab, Stirling PDF, Paperless-ngx.
7. 웹 자동화: Playwright/CLI/MCP, Selenium, Scrapy, Beautiful Soup, TinyFish, Crawl4AI, changedetection.io; 적법한 접근만.
8. 워크플로우: Activepieces, n8n(별도 라이선스), Node-RED, Prefect, Airflow, cron/systemd timers, Celery/RQ, Temporal. 무한 반복 금지; 재시도 제한, 중복방지, 체크포인트, 승인 게이트.
9. 검증: pytest, Vitest, Playwright E2E, trace, Hypothesis, axe-core, k6, Schemathesis, ESLint, Ruff, mypy, pre-commit, Semgrep, Trivy, Gitleaks, OWASP ZAP/Dependency-Check, SBOM. 실제 입력→실행→출력→기대값 대조, 실패 시 원본 복구 및 SHA 비교.
10. 빌드/배포: GitHub Actions starter workflows, reusable workflows, Docker, GHCR, PyInstaller, Tauri, Render/Railway/Cloudflare Pages/Coolify 후보. GitHub Pages 상업용 SaaS 제한, Render 무료 웹서비스 유휴 중단. 무과금 24시간 보장 아님.
11. 운영/복구: Uptime Kuma, Prometheus/Grafana, Loki, OpenTelemetry, Sentry, Healthchecks, systemd, restic, BorgBackup, rclone, DB 백업, Git 태그/릴리스, Renovate/Dependabot.
12. 독립 감리: 기존 기준값 및 로그, 별도 검증 실행자, 변경 범위 제한, 실패 원인 분석, 회귀 테스트, 실행 증거와 원격 read-back. AI 자체 주장/커밋만으로 PASS 금지.
## 출처
https://github.com/github/spec-kit
https://awesome-selfhosted.net/
https://docs.github.com/en/actions/get-started/quickstart
https://docs.docker.com/compose/
https://openrefine.org/
https://github.com/docling-project/docling
https://github.com/ocrmypdf/OCRmyPDF
https://github.com/microsoft/playwright-mcp
https://playwright.dev/docs/trace-viewer
https://github.com/activepieces/activepieces
https://github.com/n8n-io/n8n
https://owasp.org/secure-my-app
https://render.com/docs/free
https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits
https://github.com/louislam/uptime-kuma
## 다음 단계
기존 도구의 실제 저장소와 실행환경 기준으로 기능 인벤토리, 기존 설치/미설치/중복 여부, 라이선스 및 비용, 실제 E2E 증거를 조사한다. 후보 목록은 포괄적 분류이지 전세계 모든 프로젝트 전수조사 결과가 아님.

## 독립 교차감리 요청 (2026-12-02)
기존 후보를 사실로 전제하지 말고 공식 문서, 저장소, 라이선스, 요금표, 릴리스로 검증. 외부 완성품 우선, 기존 자산 보존, 부족한 기능만 개발, 사용자 관찰자, API 최소화, 무료 우선. 실제 실행과 조사 완료 구분. 기존 운영 파일 수정/삭제/설치/배포/결제 금지.
### 전체 후보 인벤토리
A 검색: GitHub, GitLab, SourceForge, Awesome Selfhosted, Awesome, AlternativeTo, Docker Hub, npm, PyPI, Hugging Face, GitHub Spec Kit, Cookiecutter, Copier.
B Claude: Chat, Projects, Memory, Artifacts, Cowork, Code, CLAUDE.md, Skills, Plugins, MCP, Hooks, Subagents, Agent Teams, Background Agents, Plan Mode, Checkpoints, Git Worktrees, Permissions, Sandbox, Headless Mode, Agent SDK, GitHub Actions, Scheduled Tasks, Remote Control, Chrome, Context 관리, Session Resume, LSP, 공식 Skills/Plugins/MCP Registry.
C 환경: Ubuntu, Docker, Docker Compose, Dev Containers, GitHub Codespaces, VS Code, code-server, Ansible, OpenTofu, cloud-init, tmux, Tailscale, Portainer, Coolify.
D 설계: Spec Kit, GitHub Issues, GitHub Projects, Plane, OpenProject, Mermaid, draw.io, Excalidraw, Penpot, OpenAPI, Swagger UI, JSON Schema.
E 앱: Appsmith, Budibase, ToolJet, Lovable, Grist, NocoDB.
F UI: Bootstrap, Tailwind CSS, shadcn/ui, daisyUI, Tabler, AdminLTE, Tabulator, DataTables, AG Grid Community, Chart.js, Apache ECharts, FullCalendar, SortableJS, Form.io, Tiptap, Monaco Editor, PDF.js, i18next.
G 프레임워크: Vite, React, Vue.js, Svelte, Next.js, FastAPI, Flask, Django, Express, Streamlit, Gradio, Electron, Tauri, Flutter, Capacitor, uv, Poetry, npm, pnpm.
H DB: SQLite, DuckDB, IndexedDB, Dexie.js, PostgreSQL, MariaDB, Supabase, PocketBase, Appwrite, SQLAlchemy, Prisma, Alembic, DBeaver, DB Browser for SQLite, MinIO, Redis, Valkey, Meilisearch, Typesense, Qdrant, Chroma.
I 데이터: OpenRefine, KNIME, Pandas, Polars, SheetJS, ExcelJS, openpyxl, XlsxWriter, xlrd, xlwt, LibreOffice, Apache POI, Papa Parse, RapidFuzz, Dedupe, Great Expectations, Pandera, Pydantic, Frictionless, dbt Core, OpenRefine Operations. BIFF8 실제 규격 확인.
J 문서: Docling, OCRmyPDF, PyMuPDF, pdfplumber, Apache Tika, MarkItDown, Unstructured, Tesseract OCR, PaddleOCR, EasyOCR, Camelot, Tabula, python-docx, docxtpl, Pandoc, ReportLab, WeasyPrint, pypdf, Ghostscript, Poppler, Stirling PDF, Paperless-ngx, ExifTool, ImageMagick, FFmpeg, Whisper.
K 웹: Playwright, Playwright MCP, Playwright CLI, Selenium, Puppeteer, Scrapy, Beautiful Soup, lxml, Cheerio, Requests, HTTPX, Crawlee, Crawl4AI, Firecrawl, TinyFish, Browser Use, UI.Vision RPA, Robot Framework, changedetection.io, RSSHub, FreshRSS, Trafilatura.
L 자동화: n8n, Activepieces, Node-RED, Apache Airflow, Make, Zapier, Power Automate, Prefect, Dagster, Temporal, Kestra, Celery, RQ, APScheduler, cron, systemd Timers, Watchdog, inotify, Webhooks, RabbitMQ, Apache Kafka.
M 검사: ESLint, Prettier, Ruff, Black, Pylint, mypy, Pyright, TypeScript, SonarQube, Semgrep, pre-commit, Husky, ShellCheck, Hadolint, yamllint, EditorConfig, Renovate, Dependabot, Git bisect.
N 테스트: Playwright Test, Playwright Trace Viewer, pytest, unittest, Vitest, Jest, Cypress, Selenium Grid, Robot Framework, Hypothesis, fast-check, Schemathesis, Newman, WireMock, Testcontainers, Storybook, BackstopJS, axe-core, Lighthouse, k6, Locust, Apache JMeter, Coverage.py, Istanbul, Allure Report, diffoscope.
O 보안: OWASP ZAP, OWASP Dependency-Check, Trivy, Gitleaks, Syft, Grype, pip-audit, npm audit, Keycloak, Authentik, OpenBao, SOPS, age, Let's Encrypt, Caddy, Nginx, Fail2ban, Open Policy Agent, Microsoft Presidio, ScanCode Toolkit, FOSSology.
P AI: Claude Code/Cowork, Cursor, GitHub Copilot, OpenCode, Cline, Roo Code, Aider, OpenHands, Google Antigravity, Gemini CLI, LangGraph, CrewAI, AutoGen, Dify, Flowise, Langflow, Ollama, llama.cpp, Open WebUI, LlamaIndex, Haystack.
Q 패키징: PyInstaller, Nuitka, cx_Freeze, Inno Setup, NSIS, electron-builder, Tauri Bundler, Docker BuildKit, Vite, esbuild, Rollup, vite-plugin-singlefile, Pyodide, GitHub Releases, GHCR, Cosign.
R CI/CD: GitHub Actions, Starter Workflows, Reusable Workflows, GitLab CI/CD, Jenkins, Woodpecker CI, Drone CI, Argo CD, Flux, Release Please, semantic-release, Dependabot.
S 배포: GitHub Pages, Cloudflare Pages, Cloudflare Workers, Vercel, Netlify, Render, Railway, Fly.io, Supabase, Firebase, Hetzner Cloud, Vultr, Oracle Cloud, DigitalOcean, Coolify, Dokploy, Dokku, CapRover.
T 실행: systemd, Supervisor, PM2, Docker Restart Policy, Healthchecks, Uptime Kuma, Celery Flower, Kubernetes, K3s, Rundeck, AWX, Temporal.
U 감시: Uptime Kuma, Grafana, Sentry, Dozzle, Prometheus, Grafana Loki, OpenTelemetry, Netdata, Glances, Zabbix, Alertmanager, ntfy, Gotify, OpenSearch.
V 복구: Git, Git Tags, Claude Checkpoints, restic, BorgBackup, Kopia, Duplicati, rclone, Syncthing, rsync, SQLite Backup API, pg_dump, SHA-256, ZFS Snapshots, Btrfs Snapshots.
W 문서화: MkDocs, Material for MkDocs, Docusaurus, VitePress, Sphinx, JSDoc, TypeDoc, pdoc, Swagger UI, Mermaid, Pandoc, Antora.
X 판매: WooCommerce, Easy Digital Downloads, Gumroad, Lemon Squeezy, Paddle, Stripe, Fider, Chatwoot, FreeScout, Matomo, Umami.
### 적용 후보 (검증 전)
13 OpenRefine/SheetJS/Pandera/Playwright; 6 Beautiful Soup/Playwright/pytest; 16 Actions/Prefect/Healthchecks; 34 기존 시스템 유지/Grafana/Uptime Kuma; 42 Jinja2/docxtpl/Playwright; 52 Docling/OCRmyPDF/SQLite; 54 Awesome Selfhosted/GitHub/Docker Hub. 중복 검사 OpenRefine/RapidFuzz, 상세페이지 Playwright/Scrapy, 전수 검사 Playwright/pytest/Actions, 오류 감지 Sentry/Uptime Kuma, 복구 Git/restic/SHA-256.
### 추가 발굴
기존 기능 인벤토리, 중복/호환 탐지, 완성품 자동 탐색, 공급망 및 라이선스, 변경 영향, 요구사항 추적, 버튼 탐색, 테스트 생성/누락 탐지, 결함 발견/수정, 회귀 테스트, 독립 AI 감리, 통합 제어, 크레딧 중단 복구와 AI 간 인계, 규칙 기반 실행, 설치/업데이트 자동화, 증거 저장, 공통 기능 추출, 피드백 회귀 반영, 비용 제어, 오프라인 HTML, 로컬 개인정보 보호, DB 롤백, 격리 테스트.
### 개별 검증 필드
정확한 이름/홈페이지/저장소/문서/유지보수/릴리스/기능/유형/Claude Chat·Code·Cowork 지원 구분/MCP·Skills·Plugins/CLI/API/독립실행/오프라인/자체설치/Windows/Linux/Docker/난이도/사양/AI API/무료·유료 범위/사용량/서버비/숨은 비용/24시간/라이선스/상업사용·수정·재배포·판매/보안/호환/중복/무료 대체/우선순위/출처/실제 실행 여부.
### 결과 보고서
1 오류 검증 2 누락 기능 3 전체 통합 인벤토리 4 중복 제거 근거 5 Claude 자체 기능 6 비용 7 WIC 적용 후보 8 우선순위 9 통합 흐름도 10 설치·검증 계획(실행 아님) 11 최종 독립 감리와 한계. 공식 근거 없으면 HOLD; 세계 모든 프로젝트 전수조사 주장 금지. 기존 원본 변경 금지.
