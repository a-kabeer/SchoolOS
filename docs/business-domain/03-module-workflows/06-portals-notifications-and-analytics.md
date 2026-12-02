
# 03.6 — Portals, Notifications and Analytics

## A. Parent / guardian portal
**Purpose:** give verified guardians self-service access to only the children they are authorized to represent.

**Target workflow:** guardian verifies contact → school verifies relationship/custody → portal account invitation/MFA → parent selects linked child → views timetable, attendance, notices, homework, published results, challans/receipts and library loans → submits leave/consent/meeting request → receives status updates. Access is re-evaluated when a relationship is removed or custody changes.

**Repo audit**
- SchoolOS: guardian/household APIs and Student UI exist, but a dedicated parent portal was not found.
- eSchool: frontend src/eSchool.Client/src/portals/parent; guardian models in src/Modules/Students/StudentEntities.cs. Full portal route-to-API authorization coverage was not established.
- Education-Portal .NET: Domain/Entities/ParentStudent.cs; Application/Parents; Web/Endpoints/Parents.cs; ClientApp feature my-children/my-children.page.ts. This is the clearest .NET parent self-service slice.
- OpenEduCat: openeducat_parent/models/parent.py and parent_relationship.py; openeducat_core/models/student_portal.py and views. Separate Odoo portal.

## B. Teacher portal
**Purpose:** provide teaching staff a dedicated workspace for timetable, assigned classes, roster, attendance, homework, marks, leave and communication.

**Target workflow:** teacher signs in → system resolves campus and timetable → opens assigned class → records roll call/homework → enters marks only for assigned subject → submits for approval → corrects returned work → views approved results → requests leave/substitute cover.

**Repo audit:** SchoolOS has teacher assignment/attendance functionality but no dedicated Teacher Portal; eSchool has src/eSchool.Client/src/portals/teacher, but every route/backend permission must be independently tested; Education-Portal .NET has Teacher roles and Course.TeacherUserDetailsId but no dedicated teacher portal page identified; OpenEduCat has faculty/timetable functions but no separate verified teacher self-service portal.

## C. Student portal
**Purpose:** let students access their own learning records without granting adult/guardian permissions.

**Target workflow:** student authenticates → views own timetable/homework → submits permitted work → views own attendance/notices → sees only published marks/report cards → checks own library loans. Age-appropriate access is school policy.

**Repo audit:** OpenEduCat Core includes student_portal.py; eSchool Student360 is an administrative view, not proof of a student portal; SchoolOS dedicated student portal not found; Education-Portal student records exist but the discovered my-children portal is parent-focused.

## D. Notifications and communications
**Purpose:** deliver relevant, auditable messages by in-app, email, SMS, WhatsApp or push.

**Target workflow**
1. Business event emits notification request (absence, fee due, result published, event, leave decision).
2. Audience resolver selects tenant/campus/class/role/guardian links.
3. Consent and channel preference are checked.
4. Localized template is rendered using campus timezone; message contains minimal PII.
5. Durable worker sends through provider with rate limit, idempotency and retry.
6. Attempts, provider response and delivery state are recorded.
7. User views inbox and marks read; failures enter retry/dead-letter queue.

**Repo audit**
- SchoolOS: no dedicated notification domain/provider pipeline found.
- eSchool: AttendanceController queues NotificationJob; src/BackgroundWorkers/WorkerServices.cs NotificationDispatchWorker logs a dispatch and delays 50 ms to simulate rate limiting. Not proof of real SMS/WhatsApp delivery.
- Education-Portal .NET: Domain/Entities/Notification.cs; Application/Calendar notification query/mark-read handlers; Web/Endpoints/Notifications.cs; Angular shared notification-bell component. Provider delivery integration was not established from these sources.
- OpenEduCat: no unified multi-channel delivery provider established in inspected add-ons.

## E. Analytics and dashboards
**Purpose:** deliver explainable and role-limited metrics from operational records, not static KPI artwork.

**Target dashboards:** Owner—enrolment, retention, collection, arrears, campus comparison; Principal—attendance, admissions pipeline, capacity, incidents and approvals; Accountant—billing, collection, ageing, cashier reconciliation; Academic Coordinator—timetable conflicts, marks completion and results; Teacher—assigned class attendance/work pending; Parent/Student—own/linked child information only.

**Validation:** every metric needs definition, source record, date basis, timezone, tenant/campus filter, refresh cadence and permission.

**Repo audit**
- SchoolOS: generic dashboards and analytics pages under frontend/schoolos-web/src/pages/dashboards and pages/analytics exist, but full educational KPI query services were not confirmed. Classify as partial/template.
- eSchool: dashboards and ReportsAnalyticsPage.tsx exist; audit README describes legacy chart metrics. Data provenance must be checked because other pages/controllers seed demo content.
- Education-Portal .NET: Application/Overview/Queries/GetSchoolCampusOverview, Web/Endpoints/Overview.cs and Angular features/overview/master-overview.component provide an overview slice, not all advanced finance/academic metrics.

## F. Public school profile, reviews and feedback — discovered modules
**Target workflow:** Owner prepares public school profile, curricula, photos, facilities and contact → publishes → visitor submits review → school moderates/approves/rejects → approved review is public → response may be added. A survey campaign is a separate feature with audience, consent, questions and response access.

**Repo evidence:** Education-Portal .NET Domain/Entities/SchoolProfile.cs, SchoolPhoto.cs, SchoolCurriculum.cs, SchoolFacility.cs and SchoolReview.cs; SchoolPublicPage/Branding commands/queries and Angular school-page features. SchoolReview is a moderated 1–5 public review, not a general survey engine. SchoolOS has SchoolBrandingPage/OrganizationDetails. A survey builder was not found.

## G. Portal and communication safety
- Resolve audiences from server-side relationships, never from arbitrary client phone/email lists.
- Parents view approved/published records only; marks corrections are private until republished.
- Minimize PII in push/lock-screen notifications.
- Delivery failure must not be labelled delivered.
- Audit exports, parent-link changes, support access and portal permission changes.
