
# 03.7 — Campus Services and Additional Discovered Modules

This file covers baseline services outside the core academic/finance domains and extra workflows discovered during the source scan. A proposed workflow is not evidence of an existing feature.

## A. Library management
**Purpose:** catalogue books/media, track physical copies, issue/return/reserve to students/staff, and calculate approved overdue fines.

**Target workflow:** create title/copy → print unique barcode → check borrower eligibility → scan issue and due date → reminder → scan return and condition → calculate fine → send approved fine to fee/accounting ledger. Lost/damaged copy follows an exception workflow.

**Inputs/outputs:** ISBN, title, author, publisher, edition, category, copy barcode, borrower ID/type, dates, condition, fine/status. Validate unique barcode, availability, borrower limit and valid borrower identity.

**Repo audit**
- SchoolOS: no Library module/entity/page found.
- eSchool: src/Shared/eSchool.Infrastructure/OperationsEntities.cs defines LibraryBook, LibraryBookCopy and LibraryCirculation; src/eSchool.WebAPI/Controllers/OperationsController.cs exposes list/issue/return/circulation; UI src/eSchool.Client/src/pages/operations/LibraryPage.tsx. API seeds sample books when empty; borrowing limit/fine policy is hard-coded.
- Education-Portal .NET: no library domain found.
- OpenEduCat: openeducat_library/models/library.py, media.py, media_unit.py, media_movement.py, media_queue.py, media_purchase.py plus author/publisher/tag; issue/return/reserve wizards and barcode/library card reports. Installable Odoo package, separate stack.

## B. Inventory, asset custody and stores
**Purpose:** track purchased assets/consumables from receipt to issue, transfer, maintenance and disposal.

**Target workflow:** approve purchase/request → receive and tag → record location, value and warranty → issue to custodian with signed log → transfer/maintenance/return → annual stocktake → approved scrap/disposal with accounting impact. Model consumables separately from serialized fixed assets.

**Repo audit:** eSchool OperationsEntities.cs includes InventoryUnit and AssetCustodyLog; OperationsController.cs has inventory and custody endpoints; InventoryPage.tsx calls them. Empty inventory is seeded with samples and UI form has sample initial employee values. This is a real code slice, not a complete procurement/stores/stock-valuation system. SchoolOS has no inventory domain found. Education-Portal .NET has no inventory domain. OpenEduCat classroom Asset/Facility models provide classroom resource references, not a full stock ledger.

## C. Facilities and classroom resources
**Purpose:** manage rooms, labs, halls, capacity, availability, equipment, safety and maintenance.

**Target workflow:** register facility/resource → record location/capacity/equipment → request booking/maintenance → check timetable and access rules → approve booking → record inspection/use → close maintenance with cost and audit.

**Repo evidence:** SchoolOS organization has campus data but no facility module. eSchool inventory location fields are not facility booking. Education-Portal Domain/Entities/SchoolFacility.cs and public school-page facilities APIs/UI provide facility listing, not full maintenance/booking. OpenEduCat openeducat_facility/models/facility.py and facility_line.py; openeducat_classroom/models/classroom.py and asset.py.

## D. Transport — target, not found
**Purpose:** routes, stops, vehicles, drivers, permits, inspection, student assignments, pickup/drop records and transport fees.

**Target workflow:** configure route/stops/vehicle → verify capacity and licence/insurance/fitness → assign qualified driver/conductor → parent opts in and assigns student → add transport fee → record pickup/drop event → notify delay/change → handle incident and retain evidence.

**Inputs:** registration, capacity, inspection dates, licence, route, stop, student assignment, roster, device event and incident. Protect child movement/location data; prevent over-capacity and expired credentials.

**Repo finding:** no dedicated Transport module, model, API or operations page found in SchoolOS, eSchool or Education-Portal/OpenEduCat inspected module list. Inventory/location is not transport.

## E. Hostel/boarding — target, not found
**Purpose:** dormitories, rooms/beds, occupancy, wardens, meal plan, hostel fee, leave-outs, visitors and safety.

**Target workflow:** configure building/room/bed → verify eligibility and guardian consent → assign bed/dates → charge deposit/fee → record in/out and approved leave-out → warden roll-call/incident → checkout and clearance.

**Controls:** restricted medical/safeguarding data, guardian emergency contact, capacity, configured age/gender policy and warden scope.

**Repo finding:** no Hostel module/domain/API/UI found in inspected source.

## F. Visitor register and gate pass — additional target
**Purpose:** account for visitors, contractors, vendors and authorized pickups.

**Target workflow:** pre-register/walk-in → capture minimal ID/contact, host and purpose → verify ID → issue time-limited pass/badge → record entry/exit → alert host → incident/escalation → expire badge and retain required audit. Authorized pickup must be linked to guardian/pickup records, not treated as a generic visitor.

**Repo evidence:** SchoolOS Admissions has CampusVisit; Education-Portal has CampusVisit tied to AdmissionEnquiry. These are admissions appointments, not general visitor management. No general gate-pass/security visitor log found.

## G. Student discipline and safeguarding — additional
**Purpose:** record incidents, behaviour and interventions with due process and privacy.

**Target workflow:** authorized staff records incident/date/category/location/witness/evidence → designated officer triages → student response and parent notification if policy requires → serious case escalated to Principal/safeguarding lead → action/follow-up → close and retain under restricted access.

**Repo evidence:** eSchool src/Modules/Students/StudentEntities.cs has StudentDisciplineComment and Student360Controller includes comments in 360 view. A role-separated investigation/safeguarding workflow was not verified. SchoolOS/Education-Portal have no dedicated discipline module found.

## H. Health/clinic — target, not found
**Purpose:** restricted first-aid, emergency, allergy and medicine records.

**Target workflow:** collect consent/emergency contact → authorized nurse records visit/action/medicine/referral → emergency escalation → guardian notification under policy → restrict health data and audit all access.

**Repo finding:** some student models have blood-group/medical-style fields but no clinic workflow. Education-Portal StudentProfile explicitly omits medical notes pending privacy/encryption decision. No dedicated clinic module found.

## I. Certificates, ID cards and document vault
**Target workflow:** authorized user selects template → validate source record → allocate serial → preview → approve → generate PDF/print → log issue/reprint/cancellation → secure download/retention. Vault additionally needs classification, malware scan, encryption, expiry and access audit.

**Repo evidence:** OpenEduCat Core has report/report_student_bonafide.xml and report/report_student_idcard.xml. SchoolOS/eSchool have identity/photo fields, but secure versioned vault not verified. Education-Portal StudentProfile omits sensitive identifiers pending encryption. Certificate reports do not prove a central document vault.

## J. Alumni
**Purpose:** retain graduated learner history and support optional alumni relations without leaving a student active.

**Target workflow:** approve graduation → close enrolment → issue transcript/certificate → create alumni profile → capture consented contact updates → optional alumni event/donation/verification request. Alumni account is separate from student portal.

**Repo evidence:** SchoolOS StudentStatus includes Graduated; eSchool Student status includes Graduated; Education-Portal has student lifecycle. No dedicated alumni module/CRM found.

## K. Audit, data locks and background jobs
- **Audit:** SchoolOS src/BuildingBlocks/Persistence/Audit/AuditEntities.cs and ChangeAuditInterceptor.cs; Education-Portal Domain/Entities/ChangeAuditEntry.cs and SecurityAuditEvent.cs plus Application/Audit and Web/Endpoints/ChangeAudit.cs; eSchool src/Shared/eSchool.SharedKernel/AuditLog.cs.
- **Data locks:** eSchool src/Shared/eSchool.Infrastructure/Services/DataLockGuard.cs, src/eSchool.WebAPI/Controllers/LocksController.cs and src/eSchool.Client/src/pages/management/DataLocksPage.tsx. The UI/API defines 41 section locks. SchoolOS needs centralized enforced locks across exam, fees, HR and student records.
- **Background jobs:** eSchool src/BackgroundWorkers/WorkerServices.cs contains invoice batch and notification workers, but invoice amounts are fixed and notification dispatch simulated. Education-Portal Web/Jobs/SubscriptionLifecycleJob.cs. SchoolOS subscription module has worker registration, but not every envisioned workflow is proven.

## L. Additional catalog of discoveries

| Capability | Verified evidence | Decision |
|---|---|---|
| Admission campus visits | SchoolOS Admissions; Education-Portal CampusVisit; OpenEduCat admission | Keep as admission visit; separate general visitor log |
| School calendar/events/holidays/shifts | Education-Portal CalendarEvent, SchoolEvent, Holiday, Shift and endpoints | Shared calendar service |
| Public profile/photos/curricula | Education-Portal SchoolProfile, SchoolPhoto, SchoolCurriculum | Reuse concept |
| Public reviews | Education-Portal SchoolReview with moderation | Optional reviews, not surveys |
| Facility listing | Education-Portal SchoolFacility; OpenEduCat Facility | Enhance with maintenance/booking |
| Library | eSchool Operations and OpenEduCat Library | Adopt after removing sample behaviour |
| Inventory custody | eSchool Operations | Adopt asset custody; build procurement separately |
| Module/add-on requests | Education-Portal AddOnRequest, ModuleCatalog, ModuleDependency | Align with SchoolOS entitlements |
| Location reference data | Education-Portal Country/State/City | Central versioned reference service |
| Development data generator | Education-Portal DevelopmentData command | Disable in production; isolate synthetic fixtures |
| General visitor/gate pass | Not found | Build if required |
| Hostel, transport, clinic | Not found | Build as optional modules |
| Survey engine | No general engine; public SchoolReview only | Build separately if needed |
