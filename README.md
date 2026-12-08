# Total Dance | Enterprise Management Platform

**From Registration to Integrated Organizational Operations**

![Python 3.11](https://img.shields.io/badge/Python-3.11-blue)
![Flask](https://img.shields.io/badge/Backend-Flask-black)
![SQLite](https://img.shields.io/badge/Database-SQLite-blue)
![Public portfolio case study](https://img.shields.io/badge/Repository-Public%20Case%20Study-blueviolet)

*Case study updated December 7, 2026.*

### Quick Navigation

| Product and operations | Architecture and delivery |
| --- | --- |
| [Executive Overview](#executive-overview) | [Technology Stack](#technology-stack) |
| [Engineering Highlights](#engineering-highlights) | [Visual Walkthrough](docs/platform-walkthrough.md) |
| [Business Problem](#business-problem) | [Technical Architecture and Engineering Decisions](#technical-architecture-and-engineering-decisions) |
| [Platform Evolution](#platform-evolution) | [Engineering Scale and Quality Assurance](#engineering-scale-and-quality-assurance) |
| [Enterprise Functional Architecture](#enterprise-functional-architecture) | [Security and Data Integrity](#security-and-data-integrity) |
| [Core Platform Capabilities](#core-platform-capabilities) | [Production Engineering and Product Lifecycle](#production-engineering-and-product-lifecycle) |
| [System in Action](#system-in-action) | [My Role](#my-role) |
| [Current Development and Product Roadmap](#current-development-and-product-roadmap) | [Professional Competencies](#professional-competencies) |

## Executive Overview

I designed and developed a comprehensive enterprise management platform for Total Dance Development Program / Dancical Productions, a nonprofit performing arts and education organization.

Originally deployed as a seven-step registration application, the system has evolved into an integrated operational platform connecting enrollment, financial administration, program management, scheduling, attendance, volunteer coordination, fundraising, communications, document management and an installable Family Portal.

Drawing on my experience in financial management, business operations and organizational leadership, I translated complex operational requirements into a full-stack software solution supported by relational database architecture, automated workflows, secure access controls and structured release management.

My responsibilities encompass the entire product development lifecycle, from requirements analysis and solution architecture through development, testing, deployment, production support and continuous improvement.

This repository serves as a public portfolio case study. Proprietary application source code and organizational data remain private.

## Engineering Highlights

| Evidence | Engineering scope |
| --- | --- |
| December 7 local application audit | 150 user tables in the audited local SQLite schema, 57 tracked Python database migration scripts, and 110 tracked Python test modules. |
| Historical release checkpoint | 1,322 unique test identifiers successfully validated across 1,524 executions, with zero failures, errors, or skips at that checkpoint. |
| Reporting and analytics | Seven standard administrative reports, CSV, Excel, and PDF reporting, and a configurable report builder spanning enrollment, finance, fundraising, and volunteer data. |
| Scheduling and platform design | Recurring activities with occurrence revisions, integrated administrative and family workflows, and an installable Progressive Web Application architecture. |

Live registration is the documented production baseline. The broader platform is described at its audited implementation stage, with newer features subject to the activation and acceptance status in the [product roadmap](#current-development-and-product-roadmap). The December 7 audit verified a focused Python pass. Current full-suite validation remains incomplete. See [Engineering Scale and Quality Assurance](#engineering-scale-and-quality-assurance).

## Business Problem

The organization needed to replace fragmented registration and administrative workflows. A single registration could involve multiple students, different programs and classes, tuition and fee schedules, health and emergency contact information, agreements, volunteer commitments, fundraising requirements, and administrative approval.

The first production release supported live student registration. Feedback exposed cases that the original single-student model could not handle well, including family-level fees, lifetime registration, fees already paid, birthdate handling, administrative corrections, and improved document delivery. I used that feedback to design a family-based model that could support multiple students and preserve existing production records and financial history. The same work revealed a broader need to coordinate scheduling, attendance, family communications, and administrative oversight throughout the season.

## Platform Evolution

| Month | Development milestones |
| --- | --- |
| September 2026 | Registration, the move to a family-based architecture, tuition calculations, administrative verification, and automated registration packets. |
| October 2026 | Financial administration and reporting, Family Portal foundations, communications, class scheduling, and attendance. |
| November 2026 | Versioned activity scheduling, recurring occurrences, reviewed publication workflows, and notification integration. |
| December 2026 | Expanded Family Portal, device sessions, private document publication, volunteer operations, an administrative Resources Center, PWA refinements, and isolated testing infrastructure. |

The first release's use for live registration is the documented production baseline. The table records development milestones. Live acceptance and activation are tracked separately in the [product roadmap](#current-development-and-product-roadmap).

## Enterprise Functional Architecture

The domains share one application and relational data foundation. Enrollment connects family and student records to finance and program operations. Portal access, communications, and published documents carry relevant information back to families.

```mermaid
flowchart TB
    subgraph Records["Families and enrollment"]
        Enrollment["Registration and Enrollment"]
        Families["Family and Student Management"]
        Enrollment --> Families
    end
    subgraph Operations["Finance and program operations"]
        Finance["Financial Management"]
        Reporting["Reporting and Analytics"]
        Classes["Class Scheduling and Attendance"]
        Events["Activity and Event Management"]
        Volunteers["Volunteer Management"]
        Fundraising["Fundraising"]
        Finance --> Reporting
        Events --> Volunteers
        Fundraising --> Finance
    end
    subgraph Access["Access, communications, and documents"]
        Communications["Communication Center"]
        Portal["Family Portal and PWA"]
        Documents["Documents and Resources"]
        Auth["Authentication and Access Management"]
        Auth --> Portal
        Documents --> Portal
        Communications --> Portal
    end
    Enrollment --> Finance
    Enrollment --> Classes
    Events --> Communications
    Records --> App["Shared Total Dance application"]
    Operations --> App
    Access --> App
    App --> Data["Relational data foundation"]
```

## Core Platform Capabilities

These capabilities are implemented in the application. Production activation and live acceptance have their own status in the [product roadmap](#current-development-and-product-roadmap).

### Registration and Enrollment

- Register multiple students in one family workflow, securely save and resume in-progress registrations, and enroll by season.
- Select programs and classes dynamically for each student and calculate registration fees and tuition from those selections.
- Capture electronic agreements and give administrators a verification workflow for activating registrations, including lifetime and previously paid fee cases.

### Financial Management

- Calculate tuition at the family level and support monthly, quarterly, and single-payment schedules.
- Record payments made outside the platform, accept family payment reports, and verify and allocate received funds. Track outstanding balances, payment histories, and verified financial states.
- Generate financial statements and automated reminders, and administer late fees and waivers.

### Reporting and Analytics

- Run seven standard administrative reports and export to CSV, Excel, or PDF.
- Build custom reports with field selection, grouping, preview, and export.
- Review financial and operational information in administrative dashboards.

### Scheduling and Event Management

- Schedule one-off, daily, weekly, and monthly activities, including timed, overnight, multi-day, and all-day events.
- Use stable occurrence identities and versioned schedules to preserve revision history through rescheduling, cancellation, and restoration.
- Review publication snapshots and request participant reconfirmation after material changes.
- Validate time-zone and daylight-saving behavior for scheduled activities.

### Attendance and Participation

- Record class attendance and event participation responses against student rosters and specific occurrences.
- Preserve an audit history for administrative attendance corrections.

### Volunteer Management

- Offer volunteer positions, shifts, and reservations to families through the Family Portal. Community volunteers receive email invitations and use scoped sign-up links. No dedicated Community Volunteer Portal exists.
- Enforce capacity, overlap rules, and booking and cancellation deadlines.
- Capture work reports, verify them administratively, and track verified volunteer hours.
- Flexible assignment functionality awaits activation or acceptance.

### Fundraising

- Track existing fundraising requirements, credits, and progress.
- The redesigned ledger uses integer cents and supports campaign policy revisions, ticket batches with locked pricing, financial revisions, allocations, and reconciliation. This development implementation awaits verified production activation.

### Communication Center

- Manage a shared administrative mailbox with rich-text composition, drafts, contacts, and threaded inbound and outbound messages.
- Process email webhooks and review delivery status.
- Publish audience-scoped announcements and schedule notifications with read-state tracking.

### Family Portal and Progressive Web Application

- Give guardians secure access to linked student records, calendars, attendance, financial information, payment reporting, published documents, and volunteer participation.
- Support a responsive PWA with home screen installation guidance, a service worker, push subscriptions, and app badges. Physical-device installation and live native push delivery remain pending independent verification.

### Document and Resource Management

- Generate branded PDF registration packets with application-level electronic signatures and authorized-officer countersignatures.
- Preserve fully signed originals and publish private documents to authorized recipients.
- Use the administrative Resources Center to organize resources and protect access to files.

## Technology Stack

| Category | Verified technologies and techniques |
| --- | --- |
| Backend | Python, Flask, Werkzeug, Jinja2 |
| Frontend | HTML, CSS, JavaScript, Tiptap, Node.js, esbuild |
| Database | SQLite, SQL, relational database architecture |
| Integrations | Resend, Svix, REST APIs, webhooks, Web Push, VAPID |
| Reporting and documents | ReportLab, openpyxl, pypdf, Pillow |
| Security | Flask-WTF, Flask-Limiter, Cryptography, content sanitization, scoped access controls |
| Infrastructure | Git, GitHub, PythonAnywhere, WSGI, virtual environments, database migrations, background workers |

## Technical Architecture and Engineering Decisions

Administrators and guardians use web interfaces backed by Flask. Operational records are persisted in SQLite. The application authorizes access to private files and coordinates email and push work through external integrations and background workers.

```mermaid
flowchart LR
    Admin["Administrative web interface"] --> App["Flask application via WSGI"]
    Family["Family Portal and installable PWA"] --> App
    App --> DB[("SQLite persistence")]
    App --> Files[("Private document and attachment storage")]
    App --> Workers["Background workers"]
    Workers --> DB
    Workers --> Email["Resend email integration"]
    Email -->|"Svix-signed webhooks"| App
    Workers --> Push["Web Push infrastructure with VAPID"]
    Push -->|"Service worker notifications"| Family
```

| Engineering decision | Business problem addressed |
| --- | --- |
| Separate families, students, seasons, enrollments, and financial records | One household can manage multiple students while student choices, seasonal obligations, and historical financial records stay traceable. |
| Stable occurrence identities and immutable revision history | Changes to a schedule preserve the connection to participation, attendance, and the original schedule. |
| Reviewed publication snapshots and participant reconfirmation | Administrators can review the schedule families will see, and participants can confirm again when material details change. |
| UTC storage for timed schedules and studio-local interpretation | Timed events have a consistent reference while calendars and recurrence rules follow studio-local dates, times, and daylight-saving transitions. |
| Verified financial states and transactional allocation | Administrative review controls when a reported payment affects balances, and allocations and related updates are recorded together. |
| Concurrent volunteer reservation safeguards | Capacity and overlap rules hold when families attempt to reserve shifts at the same time. |
| Separate administrator and family sessions | Access follows the responsibilities and records associated with each user context. |
| Scoped access to documents and attachments | Publication and file access follow the permissions of the intended recipients. |
| Write-once preservation of signed documents | A finalized registration packet remains available as originally signed, even when later records change. |
| Idempotent processing, audit trails, and migration safeguards | Retries can avoid duplicate effects, corrections can be traced, and production records and financial history can survive schema changes. |

## Engineering Scale and Quality Assurance

| Measure | Scope | Result |
| --- | --- | --- |
| Registration workflow | Implemented application | Seven steps |
| Standard reports | Implemented application | Seven administrative reports |
| Standard export formats | Implemented application | Three formats |
| User tables | December 7 audited local database schema | 150 |
| Tracked Python migration scripts | December 7 application audit | 57 |
| Tracked Python test modules | December 7 application audit | 110 |
| Unique test identifiers successfully validated | Historical release checkpoint | 1,322 |
| Test executions | Same historical checkpoint | 1,524 with zero failures, errors, or skips |

At the December 7 audit, the focused Python run passed 28 tests. The broader guarded run encountered isolation-runner compatibility issues. The Node run recorded one pass and three failures related to test fixtures and environment setup. Current verification covers the focused Python run, and full-suite validation remains incomplete.

I use automated tests with synthetic records and isolated test databases to exercise workflows without using production data. Migration checks cover applying schema changes and preserving existing records. Regression testing reviews previously working workflows before release, with production data protected through environment separation and pre-release backups.

## Security and Data Integrity

- **Identity and access.** Role-based authorization, password hashing, login throttling, session validation and revocation, and scoped access to private files.
- **Request and content protection.** CSRF protection, webhook signature verification, and content sanitization.
- **Record integrity.** Transactional updates, foreign-key and uniqueness constraints, audit history, and stale-version checks that prevent outdated edits from overwriting newer changes.

## Production Engineering and Product Lifecycle

I use Git and GitHub for feature development and controlled merges, with separate development and production configurations and Python virtual environments. The documented live registration baseline runs on PythonAnywhere via WSGI. Production credentials and integration keys are kept outside source control.

I back up the database before production changes and validate migrations that update the live schema while preserving existing records. Release gates include targeted regression checks, migration validation, and deployment smoke checks. After deployment, I check compilation, imports, and affected end-to-end workflows. Newer local implementations go through release review and live acceptance before I treat them as part of the verified production baseline.

Live registration feedback shaped the family-based redesign and the subsequent expansion into enterprise operations. I continue to use support findings and operational feedback to prioritize requirements, design changes, test them, and deliver controlled releases.

## My Role

I serve as Treasurer and Co-Director and am the platform's designer and developer. I use firsthand knowledge of the organization's operations and financial policies to guide product development, requirements analysis, and business process modeling.

I own solution architecture, full-stack software development, relational database design, and financial systems engineering. I automate workflows, integrate external APIs, test changes, manage deployment and releases, provide production support, and use operational feedback to continuously improve the product.

## System in Action

The [platform walkthrough](docs/platform-walkthrough.md) follows administrative and family-facing workflows in more detail. Captures use test application records. Organizational branding, program names, and event context are shown as part of the interface. Accounting and marketing items labeled **Future** represent planned work.

### Administrative Operations

![Administrative dashboard with outstanding tasks and operational summary cards](docs/admin-dashboard.png)

*The dashboard brings registration review, pending payments, communications follow-up, and volunteer work into one administrative queue.*

### Financial Administration

![Tuition installment schedule above a recorded payment history](docs/payment-schedule-history.png)

*Staff can preview schedule changes and review installments, balances, and recorded transactions for a demonstration account.*

### Reporting and Analytics

![Custom report fields, filters, grouping, and ordered columns](docs/custom-report-configuration.png)

*Staff can combine fields across operational domains, narrow the results, and arrange columns before previewing a report.*

### Activities and Scheduling

![Monthly administrative calendar with class and activity entries](docs/administrative-calendar.png)

*The calendar gives staff an organization-wide schedule view with class and session-status filters.*

### Volunteer Management

![Volunteer positions, capacity, deadlines, and reservation status](docs/volunteer-management.png)

*Event coordinators can review coverage, compare reserved and available spots, and manage family and community sign-ups.*

### Communication Center

![Communication Center inbox with a test integration message](docs/communication-center.png)

*The shared mailbox gives staff a single place to manage correspondence and navigate financial communication workflows.*

### Family Portal

![Family Portal desktop dashboard with student cards and household summaries](docs/family-portal-dashboard.png)

*The desktop dashboard gives guardians a starting point for student information, family finances, events, and volunteer activity.*

<img src="docs/family-portal-mobile.png" alt="Family Portal mobile dashboard with Home Screen installation guidance" width="360">

*The mobile dashboard keeps student information within reach and offers guidance for adding the portal to the Home Screen.*

<img src="docs/family-portal-notifications.png" alt="Mobile Family Portal in-app notification drawer" width="360">

*The notification drawer shows test updates, unread indicators, and read-state controls. This view demonstrates in-app behavior.*

<img src="docs/family-volunteer-opportunities.png" alt="Mobile volunteer opportunities showing progress and a selectable shift" width="360">

*Guardians can see verified and pending hours and reserve an available shift from the Family Portal.*

The mobile views demonstrate responsive layouts, in-app notifications, and volunteer sign-up. Physical-device installation and native push delivery remain pending independent verification.

## Current Development and Product Roadmap

| Status | Scope |
| --- | --- |
| Implemented platform capabilities | The documented live registration baseline and the implementations described above, including finance, reporting, scheduling, attendance, communications, guardian access, volunteer workflows, fundraising tracking, and document management. |
| Implemented and awaiting production activation or acceptance | The redesigned fundraising ledger awaits verified production activation. Flexible volunteer assignments await activation or acceptance. Live acceptance remains open for newer Family Portal, document publication, Resources Center, volunteer, and PWA workflows. Live push delivery requires independent verification. |
| Future development | Integrated payment processing, accounting reports and marketing modules labeled Future, dancewear and merchandise management, and sponsorship management. |

## Professional Competencies

- **Business and product development** — Requirements analysis, process modeling, product ownership, and iteration from operational feedback.
- **Software engineering** — Full-stack development, relational modeling, API integration, workflow automation, and secure access design.
- **Financial systems** — Tuition and fee policy modeling, payment verification and allocation, financial reporting, and auditability.
- **Production engineering** — Automated testing, migration validation, controlled releases, and production support.
