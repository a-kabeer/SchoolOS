
# 05 — Audit Matrix and Unification Roadmap

## 1. How to read this matrix

The matrix reports source evidence, not live deployment certification. Education-Portal is split into its .NET app and its separately packaged OpenEduCat Odoo modules. eSchool's legacy audit documentation is not counted as an implemented modern backend. A UI page alone is not an implemented module.

Status keys: **Implemented** = domain/API/persistence evidence; **Partial** = real slice with significant workflow gaps; **UI/Docs** = UI or reverse-engineering record without complete backend proof; **Designed** = architecture intent/foundation only; **Not found** = no direct feature evidence in inspected source.

## 2. Updated 24-module audit matrix

| # | Functional module | SchoolOS | eSchool | Education-Portal |
|---:|---|---|---|---|
| 1 | Student Information | **Implemented** — student lifecycle, guardian, household, enrolment APIs/UI | **Implemented with risks** — Student/Guardian models and APIs; 360 has sample fallback and controller scope issues | **Implemented** — StudentProfile, Enrolment, ParentStudent, admissions UI; Odoo Core student |
| 2 | Admissions | **Implemented slice** — Enquiry/follow-up/visit/convert | **Partial/sample** — controller and funnel UI; empty list seeds sample inquiries | **Implemented** — AdmissionEnquiry/StudentAdmissions; Odoo Admission package |
| 3 | Academic Management | **Partial** — Organization academic structure; Academics folder placeholder | **Implemented basic** — sessions, class, section, subject models | **Implemented** — years, terms, courses, class offerings, enrolments; Odoo Core |
| 4 | Attendance | **Implemented** — register, summaries, corrections and staff slice | **Implemented slice** — attendance API/model/SignalR; notification and tenant hardening needed | **Odoo only** — Attendance package; no .NET attendance domain found |
| 5 | Examination | **Implemented** — exam terms, papers, marksheets, review, report cards | **UI/Docs only** — examination UI and legacy audit; no modern exam backend verified | **Implemented** — .NET assessments/scores/grading/report cards; Odoo Exam |
| 6 | Fees | **Implemented slice** — fee heads/schedules/challans/receipts/ageing | **Implemented slice** — FeeInvoice/FeePayment/barcode/partials | **Odoo only** — OpenEduCat Fees; .NET fee domain not found |
| 7 | Accounting | **Not found** — Finance folder placeholder; fees only | **Implemented slice with hardening** — AccountHead/Voucher/VoucherEntry and balance check | **Not found for school GL** — .NET subscription invoices; Odoo Fees depends on Account |
| 8 | Billing / Invoices | **Partial** — Fees challans/receipts, no separate Billing domain | **Implemented slice** — invoices/payments/counter; background price hard-coded | **Subscription billing only** — invoices are tenant SaaS billing, not student fees |
| 9 | HR / Staff | **Partial foundation** — StaffMember/teacher assignment under Attendance; no HR/payroll | **Partial/sample** — staff attendance/leave; Payroll UI hard-coded; leave auto-approves | **Partial** — Odoo Core HR/faculty integration; .NET teacher-user model, no HR lifecycle |
| 10 | Parent Portal | **Not found** — guardian data/API but no portal | **UI/API coverage unverified** — parent portal folder and guardian models | **Implemented slice** — parent-child links, my-children UI/API; Odoo Parent |
| 11 | Teacher Portal | **Not found** — teacher assignment only | **UI/API coverage unverified** — teacher portal folder | **Not established** — teacher role/course ownership, no dedicated portal identified |
| 12 | Library | **Not found** | **Implemented slice** — Operations library APIs/UI, seeded samples | **Odoo only** — OpenEduCat Library models/wizards/barcodes |
| 13 | Timetable | **Not found** | **Not found** in modern module backend | **Implemented slice** — .NET slots/conflict check; Odoo Timetable generator |
| 14 | Assignments / Homework | **Not found** | **Not found** in modern backend | **Odoo only** — OpenEduCat Assignment models/views |
| 15 | Activities | **Not found** | **Not found** in modern backend | **Odoo only** — OpenEduCat Activity; .NET events are separate |
| 16 | Transport | **Not found** | **Not found** | **Not found** |
| 17 | Hostel | **Not found** | **Not found** | **Not found** |
| 18 | School/Campus Management | **Implemented** — Tenant, School, Campus, details and UI | **Partial** — School/UserSchoolAccess model; full campus lifecycle not verified | **Implemented** — School/Campus entities/endpoints/pages |
| 19 | Multi-tenancy | **Implemented foundation** — tenant context, scoped entities, PostgreSQL RLS interceptors/tests | **Partial/design with risks** — SchoolId and tenant context, but controllers accept caller scope/default demo ID | **Implemented design** — ITenantOwned/query filters, user-campus and parent scoping |
| 20 | Analytics / Dashboard | **Partial/template** — generic dashboard/analytics UI; education KPI services not confirmed | **UI present** — dashboards/reports; source data requires validation | **Implemented overview slice** — campus overview query/UI; advanced metric coverage partial |
| 21 | Notifications | **Not found** — no provider pipeline identified | **Simulated** — notification queue/worker logs and delays; no real provider verified | **In-app slice** — Notification entity, list/mark-read; external provider not verified |
| 22 | Localization | **Implemented foundation** — request language context/validation/locales | **Not verified** | **Implemented** — locale service, country/regional settings, language UI |
| 23 | Licensing / Subscription | **Implemented platform modules** — subscriptions and signed licence leases | **Not verified** — pricing UI only | **Implemented subscription** — plans, price books, modules, lifecycle and SaaS invoice |
| 24 | Offline / Sync | **Designed/partial foundation** — Local/Cloud hosts, offline licence; SyncHub empty placeholder | **Not found** | **Not found** |

## 3. Additional modules and hidden workflows discovered

| Additional capability | Source evidence | Current status | Unified decision |
|---|---|---|---|
| Admissions follow-ups and campus visits | SchoolOS AdmissionsEntities; Education-Portal AdmissionEnquiry/EnquiryFollowUp/CampusVisit | Implemented slices in both | Keep in Admissions; do not confuse with security visitor log |
| Parent/guardian household links | SchoolOS StudentLifecycleEntities; eSchool StudentGuardianLink; Education-Portal ParentStudent | Partial/implemented across projects | Standardize guardian relationship and purpose permissions |
| Student 360 dashboard | eSchool Student360Controller and page | Sample fallback values are present | Rebuild as real projection from canonical data |
| Fee counter/barcode scanning | eSchool BillingController and FeeCounterPage; Odoo library barcode reports | Implemented slices | Port after payment/idempotency/audit hardening |
| General ledger and vouchers | eSchool AccountingEntities/AccountingController | Implemented slice with scope/period/transaction risks | Port domain rules; implement proper SchoolOS Finance module |
| Staff leave and sandwich rules | eSchool OperationsEntities/OperationsController | Real logic but auto-approval and request-supplied salary | Port only policy calculations after configurable policy + approval rewrite |
| Payroll UI | eSchool PayrollPage | Seeded/static examples; no backend verified | Build from scratch |
| Library circulation | eSchool Operations; OpenEduCat Library | Working slices / full Odoo module | Port business model and circulation rules |
| Inventory asset custody | eSchool InventoryUnit/AssetCustodyLog and OperationsController | Working slice with sample seeding | Enhance as asset register; procurement/store separate |
| Data locks | eSchool DataLockGuard/LocksController/DataLocksPage (41 sections) | API + UI, test coverage present in repo | Port concept into centralized SchoolOS PeriodControl |
| Audit/security audit | All three stacks have audit entities/logging | Varying completeness | Standardize append-only business/security audit |
| Background workers | eSchool WorkerServices; Education-Portal SubscriptionLifecycleJob | Worker framework present; sample/simulated behaviours in eSchool | Use durable idempotent job system |
| School calendar/events/holidays/shifts | Education-Portal CalendarEvent, SchoolEvent, Holiday, Shift | .NET entity/API/UI | Port |
| Public school profile/photos/curricula/facilities | Education-Portal SchoolPublicPage and entities | .NET entity/API/UI | Port as optional public profile |
| Public reviews | Education-Portal SchoolReview | Moderated 1–5 reviews | Optional; distinct from survey engine |
| Module catalog and add-on requests | Education-Portal ModuleCatalog/Dependency/AddOnRequest | .NET entity/application/UI | Align with SchoolOS entitlement system |
| Location reference data | Education-Portal Country/State/City | Entity/API/UI | Centralize regional reference data |
| Certificates and ID cards | OpenEduCat Core report_student_bonafide.xml and report_student_idcard.xml | Odoo report definitions | Rebuild templates in SchoolOS document service |
| Discipline comments | eSchool StudentDisciplineComment | Entity/link to 360; no full case workflow verified | Build restricted behaviour/safeguarding module |
| Development data generator | Education-Portal DevelopmentData command/page | Dev utility | Never expose to production tenant users |
| General visitor/gate passes | No direct evidence; admission CampusVisit only | Not found | Build if demanded |
| Transport, hostel, clinic, survey engine, alumni CRM, document vault | No direct complete module evidence | Not found | Design/build selectively |

## 4. Unification decision table

| Module | Keep/enhance SchoolOS | Port/reuse eSchool | Port/reuse Education-Portal / OpenEduCat | Build from scratch / major new work |
|---|---|---|---|---|
| Students | Canonical Student, lifecycle, guardian/household, enrolment and campus scope | Pakistani student fields only after privacy review; Student360 ideas | StudentProfile and parent-link rules; Odoo Core forms/report patterns | Secure document vault, full alumni |
| Admissions | Keep enquiry/follow-up/visit/conversion | Inquiry funnel and legacy workflow requirements | Consent, enquiry/visit lifecycle; Odoo admission forms | Document verification/checklist and configurable test/interview |
| Academics | Keep Organization academic structure; clarify module boundary | Session/class/section model patterns | Course/class offering/year/term/grading | Unified Academic domain facade and curriculum tools |
| Attendance | Keep register, correction, staff assignment and campus scope | Staff attendance and parent-alert trigger patterns | Odoo attendance register/sheet/report patterns | Real notification provider and biometric connector |
| Exams | Keep marksheet, review, report card and status model | Legacy exam business requirements only | Assessment/score/report-card access; Odoo exam/grade setup | Promotion committee and year rollover |
| Fees | Keep fee head/schedule/challan/receipt API | Barcode counter, instalment, arrears, fee heads after hardening | Odoo Fees workflow concepts only | Fee-to-GL integration and robust bank reconciliation |
| Accounting | Create SchoolOS Finance/Accounting bounded module | AccountHead/Voucher/entry rules after hardening | Odoo account dependency as reference only | Chart of Accounts, GL, journals, reporting, reconciliation |
| HR / Staff | Reuse Attendance StaffMember as integration point, not entire HR | Leave policy/attendance patterns with approval rewrite | Odoo Faculty/HR employee linking | Shared HR core, teaching/non-teaching profiles, contracts and payroll |
| Parent Portal | Reuse guardian/household APIs | Portal navigation ideas after authorization audit | ParentStudent + my-children workflows | Complete SchoolOS parent portal |
| Teacher Portal | Reuse assignment and role scope | Existing portal UI as design reference only | Course teacher rights as reference | Dedicated teacher portal |
| Student Portal | Reuse canonical student scope | Not a verified eSchool self-service portal | Odoo student portal patterns | Dedicated student portal |
| Library | — | Library circulation endpoints/entities | Full Odoo Library model and workflows | Port/rebuild in SchoolOS; remove sample data |
| Timetable | — | — | Timetable slots/conflicts + Odoo generator | SchoolOS timetable bounded module |
| Assignments | — | — | Odoo Assignment model/view patterns | SchoolOS homework/submission service |
| Activities/calendar | — | Legacy requirements only | Calendar/SchoolEvent + Odoo Activity | SchoolOS event/activity module |
| Transport/Hostel | — | — | — | Build as optional domains |
| Facilities/Inventory | Campus base | Asset custody/inventory unit | SchoolFacility and Odoo Facility/Classroom | Facilities booking/maintenance + procurement |
| Analytics | Use SchoolOS shell/tenant scope | KPI/report requirements after data verification | School overview query pattern | Domain-owned metrics and dashboards |
| Notifications | — | Trigger patterns only; worker simulation not reusable | In-app notification model/API | Provider-backed delivery, preferences, retries |
| Localization | Keep current building block | — | Locale/country/timezone patterns | Country-specific business rules |
| Licensing/Subscription | Keep Cloud platform modules/licence lease | — | Module catalog/pricebook/dependency/subscription lifecycle | Payment integrations and operational billing |
| Offline/Sync | Keep host/licence boundary | — | — | Full durable sync/outbox/conflict engine |
| Governance/data locks | Use existing audit/security foundation | Port 41-lock concept after redesign | Audit entity/query patterns | SchoolOS PeriodControl service |
| Public page/reviews | Keep branding foundation | — | Port profile/photos/curricula/review concepts | Public moderation and privacy policy |
| Visitor/Clinic/Alumni/Vault/Surveys | — | — | Report templates only | Build selectively as independent modules |

## 5. Recommended delivery order

### Phase 1 — MVP completion and control hardening
1. Lock down tenant/campus scoping in all SchoolOS endpoints, jobs, exports and tests.
2. Finalize the boundary between Organization, Academics, Exams and Staff; avoid duplicate ownership.
3. Complete admissions-to-student conversion, guardian verification, required documents and enrolment capacity rules.
4. Complete SchoolOS Fees; design and implement its Finance/GL posting contract before using it for official ledgers.
5. Add common PeriodControl/DataLocks for attendance, exams, fees and records.
6. Build audited notifications inbox/provider abstraction; do not rely on simulated dispatch.
7. Deliver a verified parent portal for linked guardians.
8. Replace all production sample/mock/fallback data paths in reused ideas; prohibit development seed data in production.
9. Add operational tests for fee reversals, tenant boundaries, marks approval, guardian scoping and period locks.

**Phase 1 exit:** school can onboard, admit/enrol students, record attendance/exams, issue/collect challans, view linked parent records and close the first fee/academic period with auditable controls.

### Phase 2 — Core school operations expansion
1. Full Academic Management and Course/Subject assignment.
2. Timetable generation, room conflict checks and substitute assignment.
3. Homework/assignments/submissions.
4. Teaching and non-teaching HR core, leave and attendance.
5. Payroll calculation/approval/bank posting after country-specific rules are agreed.
6. Library catalogue/circulation and fee integration.
7. Inventory asset custody, facilities and maintenance.
8. Teacher and student portals.
9. School calendar, activities, notifications and role-specific analytics.

**Phase 2 exit:** routine teaching, staff administration and physical resource workflows run end-to-end without external spreadsheets for the agreed scope.

### Phase 3 — Advanced campus and platform capabilities
1. Durable offline/sync, conflict queue and restricted mode validation.
2. Transport and hostel as optional modules.
3. Visitor/gate pass and authorized pickup operations.
4. Clinic/health and safeguarding with restricted access.
5. Secure document vault, certificate/ID-card template service and alumni management.
6. Surveys/feedback, public profile/reviews and advanced BI.
7. Platform payment integrations, plan/catalog dependency automation and advanced tenant lifecycle.

**Phase 3 exit:** optional services meet their own security, privacy, operational and support readiness criteria.

## 6. Technical/business gate before porting

No source should be copied solely because a screen or model exists. Before adopting a feature, confirm:
- Domain entities and invariants are understood.
- API actions validate current tenant/campus and referenced record ownership.
- Persistence schema/migrations and transaction boundaries exist.
- UI is connected to the intended API and has no demo fallback.
- Approval, reversal, lock, audit and export permissions are present.
- Tests cover happy path, negative path, duplicate/retry, multi-tenant isolation and period closure.
- External providers, secrets and retention policies are configured safely.
- Ownership of each entity and cross-module event is explicit in SchoolOS.

## 7. Known audit limitations and follow-up checks

This source audit did not execute the applications, database migrations, production deployments or all automated tests. Odoo is not the same runtime as the Education-Portal .NET application. Some UI directories and API endpoints exist without proof that every workflow is wired end-to-end. eSchool contains sample-seeding, fixed fee values, fallback Student360 metrics, simulated notification dispatch and an auto-approved leave path. The next engineering gate should run targeted tests and trace every UI action through endpoint, service, persistence, authorization and audit before porting.
