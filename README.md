# Learning OS

Multi-tenant education management SaaS for colleges and training institutes. NestJS API, Next.js web app and one PostgreSQL database with row-level security isolating each institution.

> **Status: working MVP under active development.** Not production-ready. See [Current status](#current-status) and [Known limits](#known-limits).

## Problem statement

Colleges and training institutes run admissions, timetables, attendance, fees, exams and certificates in separate tools or spreadsheets. Each institution has different rules (credit grading versus pass/fail, "Course/Module/Trainer" wording versus "Subject/Faculty"). Learning OS puts these into one multi-tenant platform where each institution's data is isolated.

## Objectives

- One platform for many institutions with strict tenant isolation (row-level security).
- Configurable per institution category: a college starts with credit grading; a training institute starts with Course / Module / Trainer wording and pass/fail.
- Role-based access with auditable actions.
- Result integrity: published results cannot be recalculated or edited outside a controlled revaluation.

## Technologies used

NestJS (API), Next.js (web), PostgreSQL 16 with row-level security (bundled PostgreSQL for local development), Node.js 24.7+, TypeScript, Node's built-in test runner.

## Implemented modules

Taken from the API modules (`api/src/modules`) and web screens (`web/app/(app)`):

| Area | Evidence in the repo |
|---|---|
| Institutions and settings | `institutions.ts`, `settings` and `institutions` screens |
| Academic structure (years, departments, programs, subjects, regulations, batches) | `academic.ts`, `courses.ts` |
| Admissions and public enquiry form | `admissions.ts`, `enquire` page |
| Students, staff and users | `people.ts`, `accounts.ts` |
| Timetable and attendance | `attendance.ts`, `timetable` screens |
| Learning materials and assessments | `learning.ts`, `materials`, `assessments` |
| Fees (including offline fees and per-institution Razorpay test keys) | `fees.ts` |
| Exams, results, revaluation, marksheets and transcripts | `exams.ts`, `certificates.ts` |
| Certificates with public verification page (`/verify/<code>`) | `certificates.ts`, `verify` page |
| Communication and notifications | `comms.ts` |
| Reports | `reports.ts` |
| Audit history, role permissions, two-step sign-in (optional) | `permissions.ts`, `audit` screen |

## Current status

Based on the project's own status document (12 December 2026):

**Done (covered by tests):** published results cannot be recalculated, reopened or re-entered; a revised revaluation mark needs a second approver; marksheet and transcript PDFs verifiable by code; two-step secrets encrypted and attempts rate-limited; failed sign-ins and lockouts in audit history; the application database role cannot grant platform-admin; the API refuses to start on a public address without HTTPS and email.

**Still open:** required two-step sign-in for privileged roles, object storage and malware scan, real payment and email provider tests, privacy notice and retention, CI/hosting/backups, validation of grade calculations against real institution data.

## Known limits

- Uploaded files are stored on local disk. There is no object storage and no malware scan.
- No backups, load testing or accessibility audit have been done.
- Online payment has been tested against a stand-in gateway only, not Razorpay itself. Email and SMS delivery are untested against real providers.
- Grade, SGPA/CGPA, fee and attendance calculations are tested against made-up data only.
- Hall tickets, attendance-based exam eligibility and an approval flow for late attendance edits are not built.
- Two-step sign-in is optional, not enforced. The public enquiry form has no CAPTCHA.

## Architecture

```
Next.js web app (web/)  --HTTP-->  NestJS API (api/)  -->  PostgreSQL
                                   modules per domain       row-level security
                                   permissions + audit      per-institution isolation
```

## Folder structure

```
api/
  src/            NestJS API: modules/, permissions, services, migrations runner
  migrations/     SQL migrations
  test/           end-to-end, authorization, security, hardening and domain tests
web/
  app/            Next.js screens (signed-out pages and the signed-in app)
  components/ lib/
docs/             design notes, PRD analysis, status and audit
scripts/          database and environment helpers
```

## Installation

Needs Node.js 24.7 or newer. PostgreSQL is downloaded by `npm install`. Use a short folder path (for example `C:\dev\learning-os`); the bundled PostgreSQL cannot start from a deeply nested path.

```bash
npm install
npm run db:start      # leave this window open
```

In a second window:

```bash
npm run setup         # creates .env, the database and tables
npm run create-admin -- you@example.com "Your Name"
```

See `.env.example` for all settings (SMTP and SMS are optional).

## Execution

```bash
npm run dev           # API + web at http://localhost:3000
npm test              # recreates a separate test database; runs unit and end-to-end tests
npm run build && npm start
```

Sign in, create an institution, then follow the dashboard checklist (academic year, departments, programs, staff, admissions).

## Screenshots and results

No screenshots are included yet; they will be added using demo data only. Test results are not published here until re-run for this repository.

## Future enhancements

Enforced two-step sign-in, object storage, real payment and email tests, CI and hosting, hall tickets, privacy and retention features.

## Author

[rithikakruna](https://github.com/rithikakruna) · rithikakaruna173@gmail.com
