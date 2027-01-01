# LearnGraph AI · NITER

LearnGraph AI helps students follow a concept graph, practice with quizzes and track progress toward course certificates. Teachers manage classes, review AI-generated questions, publish assessments and grade project submissions.

## Run locally on macOS or Linux

Install Python 3 and Docker Desktop with Docker Compose 2.24.4 or later. Start Docker and run these commands from the repository root.

```sh
python3 configure.py
docker compose -f compose.yml -f compose.local.yml up -d --build --wait
docker compose -f compose.yml -f compose.local.yml exec web python manage.py migrate
docker compose -f compose.yml -f compose.local.yml exec web python manage.py setup_roles
docker compose -f compose.yml -f compose.local.yml exec web python manage.py createsuperuser
```

Open [LearnGraph AI](http://localhost:8001) or [Django administration](http://localhost:8001/admin/). Keep the generated `.env` private. Add a Groq key to enable AI tutoring and question generation. Local email appears in the web service logs by default.

[Windows setup and email configuration](START-HERE.md) · [Project assignments](PROJECT-ASSIGNMENTS.md) · [Upgrade guide](UPGRADE-PORTAL.md) · [Deployment](DEPLOYMENT.md)

## About this version

This version includes NITER branding, a local Docker configuration on port 8001 and a fix that keeps code answer choices distinct when they differ in case or punctuation.

Course certificates use 40% quiz + 60% assignment, minimum 70% overall and 50% per component. Complete all required concepts and published assignments; teacher release is required. See the upgrade guide for the full evidence policy and [VALIDATION-PORTAL.md](VALIDATION-PORTAL.md) for validation limits.

## Included

| Feature | How it works |
|---|---|
| Student overview | Class roster, per-student subject mastery and assessment history, scoped to assigned teachers |
| Class/batch management | Create/rename classes, administrator teacher assignment, email-based enrollment and removal |
| Question approval | Pending/approved/rejected workflow with reviewer/time; AI and CSV content require review |
| Assignments & exams | Scheduled MCQ assignments; server-timed exams, saved answers, attempt limits, immutable answer snapshots, result release |
| Bulk import | UTF-8 CSV template, row validation, 1 MB / 500-row limit, atomic import into pending review |
| AI usage | Administrator dashboard for provider calls, successful/failed requests, latency and token counts |
| Audit log | Scoped portal records for management actions and content-admin edits, without prompts/passwords |
| Reports | Filter by class, review submitted results, export formula-safe CSV |
| Certificates | Passing-score eligibility, release gate, English-name PDF, unique UUID, QR verification and revocation |
| PostgreSQL | Production/default database through DATABASE_URL; migrations and persistent Docker volume |
| Production stack | Gunicorn, WhiteNoise, Redis counters, Caddy HTTPS, private backend ports, container configuration |
| GitHub | Clean source, secret exclusions/scanner, pinned dependency lock, PostgreSQL CI and Dependabot configuration |

The previous learning capabilities remain: animated sign-in/signup, password recovery, personal concept graph/progress, practice quizzes, saved chat, private text notes, note-reference retrieval, study goals and revision scheduling. No old accounts, database files, keys or Git history are included.

## Main routes

| Route | Who uses it |
|---|---|
| `/` | Signed-in learning overview |
| `/workspace/` | Student goals, private notes and saved conversations |
| `/assessments/` | Enrolled assessments, attempt results and certificates |
| `/teach/` | Teacher/admin overview |
| `/teach/questions/` | Review drafts or generate AI drafts for class subjects |
| `/teach/reports/` | Class-scoped reports and certificate revocation |
| `/teach/usage/` | Administrator-only AI metrics |
| `/teach/audit/` | Scoped action records |
| `/admin/` | Administrator accounts, subjects/concepts and content records |
| `/certificates/<uuid>/verify/` | Public certificate status after recipient consent |

## Installation and publication

- Local: Python + Docker Desktop, then `setup.bat` and `start.bat`.
- Linux: `sh setup.sh`, then `docker compose up -d web`.
- Production VPS/domain: follow [DEPLOYMENT.md](DEPLOYMENT.md).
- Application services use PostgreSQL and Redis; normal mode does not fall back to SQLite.
- Developer-only test settings can use in-memory SQLite when no DATABASE_URL is supplied. CI uses PostgreSQL 16.
- Real email and AI require your own SMTP/Groq settings. No external messages or API calls are made by installation.

## Fresh content flow

1. Administrator creates subjects and concepts in Django admin.
2. Administrator creates teacher accounts (or promotes verified signups to Staff + Teacher group).
3. Teacher creates a class, or administrator creates and assigns it.
4. Student signs up and verifies email; teacher enrolls the account.
5. Teacher authors/imports/generates draft questions and reviews them.
6. Teacher creates and publishes an assignment/exam.
7. Student attempts it. The server grades answers; the browser cannot supply the score.
8. After closing, teacher releases results, finalizing any unfinished attempts using saved answers.
9. A student who passes a certificate-enabled exam may consent to public verification, choose an English certificate name and download the PDF.

Certificates are completion records for the assessment, not accredited qualifications. Assessments support multiple-choice questions and teacher-graded projects with text and optional repository links. Course-note retrieval accepts pasted text, not PDF uploads. Approved question banks are shared by subject; teachers can review subjects of their assigned classes. Student records remain class-scoped.

## Validation

See [VALIDATION.md](VALIDATION.md) for performed checks and remaining deployment checks. Run `verify.bat` against your local Docker/PostgreSQL environment. The included CI workflow repeats the application tests using PostgreSQL when pushed to GitHub.

Dependencies are pinned in `requirements.lock.txt`, which Docker and CI use. `requirements.txt` records the intended direct version ranges. Review dependency updates and regenerate the lock after testing. Certificate fonts are bundled with their license in `academy/fonts/`.
