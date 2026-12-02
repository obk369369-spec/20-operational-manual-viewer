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
