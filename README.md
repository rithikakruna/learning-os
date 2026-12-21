# Learning OS

A multi-tenant education management platform for colleges, universities and training institutes.

Learning OS puts admissions, students, faculty, timetables, attendance, assessments, examinations, fees, certificates, communication and reports into one application. Each institution gets its own isolated workspace and configures its own academic structure.

![NestJS](https://img.shields.io/badge/API-NestJS-E0234E) ![Next.js](https://img.shields.io/badge/Web-Next.js-000000) ![PostgreSQL](https://img.shields.io/badge/DB-PostgreSQL-4169E1) ![TypeScript](https://img.shields.io/badge/Language-TypeScript-3178C6)

> **Project status: working MVP under active development. Not production-ready.** The API, web app, database migrations and automated tests are in this repository. The full specification is in [docs/LEARNING_OS_COMPLETE_PRD.md](docs/LEARNING_OS_COMPLETE_PRD.md) and design notes are in [docs/DESIGN.md](docs/DESIGN.md). See [Current status](#current-status) and [Known limits](#known-limits) for what is and is not done.

## Contents

- [Why Learning OS](#why-learning-os)
- [Key features](#key-features)
- [Who uses it](#who-uses-it)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Current status](#current-status)
- [Known limits](#known-limits)
- [Scope](#scope)
- [Getting started](#getting-started)
- [Folder structure](#folder-structure)
- [Documentation](#documentation)
- [Contributing and license](#contributing-and-license)
- [Author](#author)

## Why Learning OS

Institutions often run on spreadsheets, paper records and several disconnected tools. That causes duplicate data entry, slow communication, hard-to-track fees and little visibility into performance.

Learning OS replaces that with one connected system:

- **One source of truth.** A student record created at admission is the same record used for attendance, results, fees and certificates.
- **Configurable, not one-size-fits-all.** A college with semesters and credits and a training institute with batches and modules (Course / Module / Trainer wording, pass/fail) both start from a category preset.
- **Isolated by design.** Every institution's data is separated at the application and database level.

## Key features

The specification defines 17 connected modules. The code covers them as follows (evidence is the module file in `api/src/modules` and the screen in `web/app/(app)`):

| # | Module | What it does | In the code |
|---|---|---|---|
| 01 | Institution management | Onboard institutions, profiles, settings | Yes |
| 02 | Authentication and users | Login, password reset, sessions, invitations, optional two-step sign-in | Yes |
| 03 | Roles and permissions | Role-based access with data scopes | Yes |
| 04 | Academic structure | Years, departments, programs, subjects, regulations | Yes |
| 05 | Admissions and enquiries | Public enquiry form, follow-ups, applications | Yes |
| 06 | Student management | Records, enrolment | Yes |
| 07 | Faculty and staff | Profiles and assignments | Yes |
| 08 | Courses and batches | Batches, course offerings, enrolment | Yes |
| 09 | Timetable | Scheduling | Yes |
| 10 | Attendance | Session-wise marking and reports | Yes |
| 11 | Learning materials | Files and links with visibility controls | Yes |
| 12 | Assessments and assignments | Submissions, evaluation | Yes |
| 13 | Examinations and results | Marks, grades, publication, revaluation, marksheets, transcripts | Yes |
| 14 | Fees and payments | Fee structures, offline payments, receipts, per-institution Razorpay test keys | Yes |
| 15 | Certificates | PDF certificates with QR codes and a public verification page | Yes |
| 16 | Communication | Announcements, email, in-app notifications, SMS adapter | Yes |
| 17 | Dashboards, reports and audit | Reports and audit history | Yes |

"In the code" means the module has an API file and screens. It does not mean the module has been validated with a real institution.

## Who uses it

| Role | Main use |
|---|---|
| Platform super admin | Creates and manages institutions |
| Institution admin | Configures and runs one institution |
| Principal or director | Monitors performance and reports |
| HOD or department admin | Manages a department |
| Faculty or trainer | Attendance, materials, assessments, marks |
| Accountant | Fees, payments, receipts |
| Student | Own courses, attendance, results, fees, certificates |
| Parent or guardian (optional) | Linked student's attendance, results and fees |

## Architecture

One application and one PostgreSQL database serve all institutions, and every request passes through the same checks.

```
Next.js web app (web/)  --HTTP-->  NestJS API (api/)  -->  PostgreSQL
                                   modules per domain       row-level security
                                   permissions + audit      per-institution isolation
```

Tenant isolation is designed in layers (see [docs/DESIGN.md](docs/DESIGN.md)): the authenticated user, the institution tied to that user's membership, backend permission and data-scope checks, PostgreSQL row-level security on tenant tables, and automated authorization and security tests in `api/test`.

## Tech stack

| Layer | Technology |
|---|---|
| Web | Next.js 16, React 19, TypeScript, Tailwind CSS 4 |
| API | NestJS 11, Node.js 24.7+, TypeScript, REST |
| Database | PostgreSQL 16 with row-level security, Drizzle ORM, SQL migrations |
| Documents | PDFKit (marksheets, transcripts, certificates), QR codes |
| Email | Nodemailer (SMTP optional) |
| Tests | Node's built-in test runner |

## Current status

Based on the project's own status notes (12 December 2026).

**Done and covered by tests:** published results cannot be recalculated, reopened or re-entered; a revised revaluation mark needs a second approver; marksheet and transcript PDFs are verifiable by code; two-step secrets are encrypted and attempts rate-limited; failed sign-ins and lockouts appear in audit history; the application database role cannot grant platform-admin; the API refuses to start on a public address without HTTPS and email.

**Still open:** required two-step sign-in for privileged roles, object storage and malware scan, real payment and email provider tests, privacy notice and retention, CI, hosting and backups, and validation of grade calculations against real institution data.

## Known limits

- Uploaded files are stored on local disk. There is no object storage and no malware scan.
- No backups, load testing or accessibility audit have been done.
- Online payment has been tested against a stand-in gateway only, not Razorpay itself. Email and SMS delivery are untested against real providers.
- Grade, SGPA/CGPA, fee and attendance calculations are tested against made-up data only.
- Hall tickets, attendance-based exam eligibility and an approval flow for late attendance edits are not built.
- Two-step sign-in is optional, not enforced. The public enquiry form has no CAPTCHA.

## Scope

The MVP goal is that one college can run a term safely with offline fees.

Not included in the MVP: AI features, advanced payroll, hostel, transport and library management, biometric attendance hardware, advanced university regulatory integrations, native mobile apps, platform subscription billing and live payment processing.

## Getting started

Needs Node.js 24.7 or newer. PostgreSQL is downloaded by `npm install`. Use a short folder path (for example `C:\dev\learning-os`); the bundled PostgreSQL cannot start from a deeply nested path.

```bash
npm install
npm run db:start      # leave this window open
```

In a second window:

```bash
npm run setup         # creates .env, the database and tables
npm run create-admin -- you@example.com "Your Name"
npm run dev           # API + web at http://localhost:3000
```

See `.env.example` for all settings (SMTP and SMS are optional). Run `npm test` to recreate a separate test database and run the unit and end-to-end tests. Test results are not published here.

Sign in, create an institution, then follow the dashboard checklist (academic year, departments, programs, staff, admissions).

## Folder structure

```
api/
  src/            NestJS API: modules/, permissions, services, migrations runner
  migrations/     SQL migrations
  test/           end-to-end, authorization, security, hardening and domain tests
web/
  app/            Next.js screens (signed-out pages and the signed-in app)
  components/ lib/
docs/             design notes and the product requirements document
scripts/          database and environment helpers
```

## Documentation

| Document | Description |
|---|---|
| [Product requirements (Markdown)](docs/LEARNING_OS_COMPLETE_PRD.md) | Modules, business rules, database design, API, security, acceptance criteria, open decisions |
| [Design notes](docs/DESIGN.md) | Design decisions for the interface and structure |

## Contributing and license

Issues and suggestions are welcome. Please reference the requirement or module you mean. No license has been chosen yet, so all rights are reserved by the project owner.

## Author

[rithikakruna](https://github.com/rithikakruna) · rithikakaruna173@gmail.com
