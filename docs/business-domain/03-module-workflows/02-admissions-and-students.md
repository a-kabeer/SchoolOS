
# 03.2 — Admissions and Student Information

## A. Admissions and enquiry management
**Purpose:** turn prospective-family interest into a verified admission and canonical student record.

**Actors:** Front Desk/Admissions Officer captures/follows up; Principal or Admissions Lead approves exceptions and final decisions; Academic Coordinator confirms seat availability; Finance maps fee category; Parent supplies information/documents.

**Target user journey**
1. Choose campus and intake year; create enquiry with child/guardian/contact, grade and contact consent.
2. System assigns enquiry number/owner and shows a possible duplicate match only to authorized staff.
3. Record phone/WhatsApp/email/in-person follow-up and next action date.
4. Schedule campus visit; confirm appointment, visitor list and attendance/no-show/cancelled outcome.
5. Parent completes application; save a draft and resume securely.
6. Verify required documents: B-Form/birth certificate, photo, previous-school TC/results and any policy-required documents.
7. If required, schedule entrance test/interview and retain score/rubric.
8. Officer recommends Admit/Waitlist/Reject; authorized approver decides with reason.
9. Acceptance creates/links one canonical student and guardians; assigns admission number and enrolment.
10. Verify parent contact, invite parent portal and start fee-category/challan setup.

**Inputs/outputs:** enquiry, follow-ups, visit, application, document checklist, test/interview, decision, student, guardian links, enrolment and invitation. Validate tenant/campus/year, phone/email, duplicate applications, document status, grade capacity and approver rights.

**Cross-module triggers:** approved admission → SIS → enrolment → fee schedule/challan → portal → notification → attendance roster/timetable.

~~~mermaid
stateDiagram-v2
  [*] --> Enquiry
  Enquiry --> Contacted
  Contacted --> VisitScheduled
  VisitScheduled --> Applied
  Contacted --> Applied
  Applied --> Verification
  Verification --> TestInterview
  Verification --> Decision
  TestInterview --> Decision
  Decision --> Waitlisted
  Decision --> Rejected
  Decision --> Offered
  Offered --> Admitted
  Admitted --> Enrolled
  Enquiry --> Closed
~~~

**Repo audit**
- **SchoolOS — implemented slice:** src/Modules/Admissions/Domain/AdmissionsEntities.cs has AdmissionEnquiry, follow-ups and CampusVisit; src/Modules/Admissions/Endpoints/AdmissionsEndpoints.cs exposes enquiry, follow-up, visit and convert operations; persistence/migrations under src/Modules/Admissions/Persistence; UI frontend/schoolos-web/src/pages/schoolos/AdmissionsPage.tsx. Conversion integrates with Students. Complete attachment storage and entrance-test workflows were not verified.
- **eSchool — partial/sample:** src/eSchool.WebAPI/Controllers/AdmissionsController.cs contains inquiry endpoints and seeds sample inquiries when no results exist; UI src/eSchool.Client/src/pages/sis/AdmissionsFunnelPage.tsx. No distinct Admissions backend project exists under src/Modules.
- **Education-Portal .NET — implemented slices:** Domain/Entities/AdmissionEnquiry.cs, EnquiryFollowUp.cs and CampusVisit.cs; Application/StudentAdmissions plus enquiry command/query folders; Web/Endpoints/StudentAdmissions.cs and admission-related endpoints; Angular features/academics/student-admission.page.ts.
- **OpenEduCat — separate Odoo package:** openeducat_erp-19.0/openeducat_admission/models/admission.py and admission_register.py, views/admission_view.xml and admission_register_view.xml, reports and security. It is an installable Odoo add-on, not an integrated .NET module.

## B. Student Information System and 360 profile
**Purpose:** maintain one canonical learner record from admission through transfer, graduation and alumni transition.

**Target workflow**
1. Create/match the student at admission conversion; never create duplicate student for a campus move.
2. Complete legal/preferred name, birth date and identifiers under age/privacy policy.
3. Link guardians, emergency contacts, payer and authorized pickup with separate purpose flags.
4. Create household and suggest siblings from verified relationships.
5. Enrol into school/campus/year/grade/section; assign roll number, house and class teacher.
6. Map fee category, approved scholarship/concession and billing contact.
7. Student 360 shows permission-filtered identity, enrolments, attendance, fees, marks, discipline and service history.
8. Transfer/status corrections preserve old/new values, actor, date and reason.

**Inputs/outputs/validation:** admission number unique within policy scope, date-of-birth policy, legal name, guardian-link integrity, active tenant/campus, grade capacity, enrolment uniqueness and allowed status transitions. Outputs: student profile, household, guardian links, enrolment history and portal links.

**Cross-module triggers:** student activation → attendance roster, timetable allocation, fee eligibility, parent invitation and library borrower profile.

~~~mermaid
flowchart TD
  Admission["Accepted application"] --> Profile["Create or match canonical student"]
  Profile --> Guardian["Verify guardian links and household"]
  Guardian --> Enrollment["Enrol in campus/year/class/section"]
  Enrollment --> Fee["Assign fee category"]
  Enrollment --> Learning["Enable timetable and attendance"]
  Profile --> Portal["Invite verified parent"]
  Learning --> History["Maintain lifecycle history"]
  Fee --> History
  History --> Transition{"Student status event"}
  Transition -->|Transfer| Transfer["Close old placement and create receiving placement"]
  Transition -->|Withdraw| Exit["Clearance and transfer certificate"]
  Transition -->|Graduate| Alumni["Archive record and alumni transition"]
~~~

**Repo audit**
- **SchoolOS — implemented:** src/Modules/Students/Domain/StudentLifecycleEntities.cs; src/Modules/Students/Endpoints/StudentsEndpoints.cs includes register, update/status, enrolment, transfer, guardian and household routes; StudentsDbContext/migrations under src/Modules/Students/Persistence; UI frontend/schoolos-web/src/pages/schoolos/StudentsPage.tsx.
- **eSchool — partial with mock fallback:** src/Modules/Students/StudentEntities.cs defines Student, Guardian, StudentGuardianLink, StudentEnrollment and discipline/leave links; src/eSchool.WebAPI/Controllers/StudentsController.cs exposes create/list/detail endpoints, but default scope uses a fixed demo SchoolId and detail lookup lacks a school predicate in inspected code. Student360Controller.cs generates a sample bundle for unknown student IDs and uses fallback attendance numbers. UI Student360Page.tsx and StudentsPage.tsx. Treat fallback metrics as sample data.
- **Education-Portal .NET — implemented core:** Domain/Entities/StudentProfile.cs, Enrolment.cs, ParentStudent.cs and UserDetails.cs; Application/StudentAdmissions; Web/Endpoints/StudentAdmissions.cs, Parents.cs, Enrolments.cs and Users.cs; Angular features/my-children, academics/student-admission and people.
- **OpenEduCat:** openeducat_core/models/student.py, faculty.py, op_academic_year.py, op_academic_term.py and student_portal.py; openeducat_parent/models/parent.py and parent_relationship.py.

## C. Parent/guardian and household
**Target workflow:** create guardian identity → verify contact/relationship → assign legal, emergency, payer and pickup permissions separately → approve custody/pickup changes → invite portal → link children → expire/revoke access when needed. Handle multiple children per guardian, multiple guardians per child, payer who is not legal custodian, custody orders and phone changes.

**Evidence:** SchoolOS student lifecycle/guardian/household types and StudentsEndpoints; eSchool normalized guardian links in StudentEntities.cs; Education-Portal ParentStudent.cs, Application/Parents and Web/Endpoints/Parents.cs, Angular my-children page; OpenEduCat parent/relationship model and views.

## D. Transfer, withdrawal, certificates and alumni
**Target workflow:** request transfer/withdrawal → verify guardian authority → clear fees, library and assets → Principal approves → close old enrolment → issue serialized TC/School Leaving Certificate → provide approved transcript → mark withdrawn/transferred/graduated → retain historical profile under restricted policy → optionally create alumni record.

**Validations:** no duplicate active enrolment; valid effective date; settlement or approved plan; unique certificate serial; historical marks/attendance/receipts remain immutable.

**Repo reality:** SchoolOS supports StudentStatus and transfer endpoints but full TC document generation/alumni network was not found. eSchool has Withdrawn/Graduated statuses but no alumni CRM. OpenEduCat Core defines bonafide and ID-card report files (report/report_student_bonafide.xml and report/report_student_idcard.xml), not a full alumni solution. Education-Portal has student lifecycle but no alumni module found.

## E. Documents, ID cards and privacy
Target design: secure document metadata, scanning, verification status, expiry, retention and access audit. Evidence is not proof of a central vault:
- SchoolOS has student/admission lifecycle, but no dedicated document-vault module found.
- Education-Portal StudentProfile explicitly omits CNIC/B-Form, blood group, religion and medical notes pending privacy/encryption decisions.
- OpenEduCat Core has student bonafide and ID-card report definitions.
- eSchool Student contains photo/B-Form fields, but a secure versioned document store was not verified.
