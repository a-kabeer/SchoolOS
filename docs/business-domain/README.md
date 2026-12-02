
# Unified School Management System — Business Domain Documentation

**Base product:** SchoolOS  
**Reference repositories:** eSchool; Education-Portal (including its separately bundled OpenEduCat ERP 19.0)  
**Method:** read-only source inspection; documentation-only output  
**Status:** source-backed business domain baseline and target workflow specification

## Purpose

This documentation defines the business domains and user-friendly operating workflows for a unified School Management System built on SchoolOS. It deliberately separates:

- **Current codebase reality:** what was located in source code, API endpoints, domain entities, UI screens, migrations, manifests and tests in each repository.
- **Target unified workflow:** recommended behaviour for the merged product. A target workflow is a design recommendation, not a claim that the feature already exists.

A model or endpoint proves that code exists, not that a complete production workflow is operational. Findings identify whether evidence is a domain model, API, UI, persistence/migration, test, sample/demo, or only a planned placeholder.

## Document map

| File | Purpose |
|---|---|
| [01 — Executive domain overview](01-executive-domain-overview.md) | Domain map, user personas, access boundaries and lifecycle overview |
| [02 — Information collection blueprints](02-information-collection-blueprints.md) | Field-level student, guardian, staff, school, campus and academic setup specifications |
| [03.1 — Foundation and tenancy](03-module-workflows/01-foundation-and-tenancy.md) | School/campus, tenant, RBAC, subscription, licensing, localization, offline/sync and governance |
| [03.2 — Admissions and students](03-module-workflows/02-admissions-and-students.md) | Enquiry, admission, student records, guardians, enrolment, transfers, withdrawal and alumni |
| [03.3 — Academics and classroom](03-module-workflows/03-academics-and-classroom.md) | Academic setup, timetable, attendance, assignments, exams, activities and calendar |
| [03.4 — Finance, fees and accounting](03-module-workflows/04-finance-fees-and-accounting.md) | Fee structures, challans, collections, invoices, general ledger and reconciliation |
| [03.5 — HR and staff](03-module-workflows/05-hr-and-staff-management.md) | Shared HR core, teaching and non-teaching employment, leave, attendance and payroll |
| [03.6 — Portals, notifications and analytics](03-module-workflows/06-portals-notifications-and-analytics.md) | Parent, teacher and student experience, notifications, dashboards, reviews and feedback |
| [03.7 — Campus services and extras](03-module-workflows/07-campus-services-and-extras.md) | Library, inventory, facilities and discovered/required campus services |
| [04 — End-to-end scenarios](04-end-to-end-business-scenarios.md) | Six joined-up journeys from enquiry to fee, academic rollover, payroll and offline operation |
| [05 — Audit matrix and unification roadmap](05-audit-matrix-and-unification-roadmap.md) | Updated 24-module comparison, additional discoveries, evidence register and delivery decisions |

## Repositories and inspected source boundaries

- **SchoolOS:** a-kabeer/SchoolOS, default branch main. Target repository. Operational modules live under src/Modules; platform modules under src/PlatformModules; shared building blocks under src/BuildingBlocks; web UI under frontend/schoolos-web.
- **eSchool:** a-kabeer/eSchool, default branch master. Modern .NET/React code lives under src; legacy-system reverse-engineering records live under docs/reverse-engineering.
- **Education-Portal:** ahmedshahjr/Education-Portal, default branch main. Contains a .NET Clean Architecture application under Education Portal Full Stack App, a separate Theme Angular application, and an independently packaged openeducat_erp-19.0 Odoo add-on collection.

**Important boundary:** the Education-Portal .NET application and its Odoo ERP folder are different applications/frameworks inside one repository. They must not be represented as one integrated runtime. In particular, the .NET application's Invoices domain bills school SaaS subscriptions; OpenEduCat openeducat_fees manages educational fees.

## Evidence labels

| Label | Meaning |
|---|---|
| **Implemented evidence** | Domain/model plus persistence/API evidence and, where applicable, UI or tests |
| **Partial** | A working slice exists, but important lifecycle steps, screens, persistence or integration are missing |
| **UI only** | A screen/component exists; a complete backend/domain workflow was not found |
| **Sample/demo** | Seeded examples, hard-coded values, simulated dispatch or fallback responses exist |
| **Designed/placeholder** | Documentation or empty folder indicates intent, but executable feature evidence was not found |
| **Not found in inspected source** | No direct feature evidence was identified. This does not prove the whole product can never support it |

## Business design principles

1. One canonical identity and student record; do not create duplicate student records for each screen or campus transfer.
2. Tenant isolation is mandatory at every read and write. Campus-scoped roles must not bypass tenant boundaries.
3. Separate student fee accounting from SaaS subscription billing.
4. Keep teaching and non-teaching staff as distinct employment profiles over a shared HR foundation.
5. Use controlled workflows for approvals, reversals, corrections and data locks. Do not overwrite posted financial or academic history.
6. Treat CNIC/B-Form, health, banking, payroll and guardian contact details as sensitive data. Collect the minimum necessary and restrict visibility.
7. All automated workflows must be idempotent, observable, retryable and auditable.
8. Offline mode must define ownership, conflict rules, sync checkpoints and safe handling of financial/assessment writes before being marketed as available.

## Status and limitations

This is an evidence-based business analysis of repository source as inspected for this task. It does not certify deployed environments, security posture, financial compliance, legal retention rules, or end-to-end production readiness. Country-specific tax, payroll, education-board, data-protection and retention policies require school/country configuration and qualified review before implementation.
