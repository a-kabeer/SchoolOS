
# 02 — Information Collection Blueprints

## 1. Collection rules

Collect data progressively. Ask for only what is needed at the current step, explain why a sensitive field is required, and allow incomplete drafts until the relevant workflow requires completion.

**Sensitivity levels:** Public (published campus details); Internal (class, section, attendance, internal IDs); Confidential (guardian contacts, address, employment, fee balance); Restricted (CNIC/B-Form, bank/payroll, health, safeguarding/discipline, identity documents, credentials).

**Universal audit fields:** record ID, tenant ID, school ID where applicable, campus ID where applicable, created/updated timestamps, actor IDs, source channel, record status and change reason for controlled edits. Do not expose internal tenant/security metadata to ordinary users.

## 2. Student full-lifecycle blueprint

### 2.1 Inquiry and lead capture

| Field | Type | Req. | Validation / notes | Sensitivity |
|---|---|---:|---|---|
| Applicant/child display name | Text 100 | Yes | Trim; reject blank/control characters | Confidential |
| Parent/guardian name | Text 100 | Yes | Trim | Confidential |
| Primary phone | E.164/string | Yes | Normalize country prefix; verify before portal activation | Confidential |
| Email | Email 254 | No | Normalize lower-case; valid syntax | Confidential |
| Preferred contact language | Enum | No | Enabled locale only | Internal |
| Enquiry source | Enum | Yes | Walk-in, phone, website, referral, campaign, event | Internal |
| Campus of interest | Campus ID | Yes | Must belong to active tenant | Internal |
| Grade/class applied for | Grade ID | Yes | Must be offered in target session | Internal |
| Target academic year | AcademicYear ID | Yes | Accept applications only for open intake | Internal |
| Visit request | Date/time | No | Future campus-local time; avoid conflicting visit slots | Internal |
| Consent to contact | Boolean + timestamp | Online form | Store consent version/source; support withdrawal | Restricted |
| Notes | Text 1,000 | No | No health/identity data in free text | Confidential |

**Outputs:** enquiry number, assigned admissions owner, follow-up task and optional campus visit. Duplicate detection should suggest a possible family/student match without exposing records to unauthorized staff.

### 2.2 Admission application and learner identity

| Field | Type | Req. | Validation / attachments | Sensitivity |
|---|---|---:|---|---|
| Admission number | Generated code | On acceptance | Unique within school and defined period | Internal |
| Legal first/middle/last name | Text | Yes | Verify against supporting document where required | Confidential |
| Preferred/display name | Text | No | Does not replace legal name | Confidential |
| Date of birth | Date | Yes | Configurable age policy by grade/jurisdiction | Restricted |
| Gender | Configurable enum | Policy-dependent | Respect local policy and privacy | Restricted |
| Nationality/language | Enum/text | No | Country/locale catalog | Confidential |
| B-Form/birth certificate reference | Encrypted text + document | Policy-required | Issuer review; masked display | Restricted |
| Previous school | Text/school lookup | No | Leaving certificate/TC upload where required | Confidential |
| Previous grade/results | Structured marks/grade | No | Validate scale/source; transcript attachment | Restricted |
| Photo | Image/file metadata | Policy-required | Allowed format/size, malware scan, consent | Restricted |
| Immunization/medical record | Structured optional + attachment | Only where lawful/necessary | Health-role access; separate consent/retention | Highly restricted |
| Address | Structured address | Before enrolment | Country/state/city/postcode rules | Confidential |
| Application status | Enum | Yes | Submitted, verification, test, interview, offered, waitlisted, rejected, withdrawn, admitted | Internal |
| Decision notes | Text | Conditional | Reason code, actor and timestamp | Restricted |
| Attachments | Document collection | Conditional | Type, checksum, uploader, upload time, verified flag, expiry | Restricted |

**Validation controls:** scan attachments, verify a required-document checklist by grade/campus/country, record who checked each document and outcome, distinguish missing/invalid/expired, and never mark an application verified just because a file was uploaded.

### 2.3 Parent, guardian, household and pickup links

| Field | Type | Req. | Validation / controls | Sensitivity |
|---|---|---:|---|---|
| Guardian legal name | Text 150 | Yes | Validate and deduplicate cautiously | Confidential |
| Relationship | Enum | Yes | Father, mother, legal guardian, emergency contact, authorized pickup, payer, other | Confidential |
| CNIC/National ID | Encrypted string | Policy-required | Country format; masked display; restricted access | Restricted |
| Phone/email | String | One verified contact | Verification status and preferred channel | Confidential |
| Occupation/employer | Text | No | Avoid unnecessary collection | Confidential |
| Address | Structured | No | May differ from student address | Confidential |
| Is primary contact | Boolean | Yes | Define primary contact per purpose | Confidential |
| Is emergency contact | Boolean | Yes/No | Emergency escalation order | Restricted |
| Is fee payer | Boolean | No | Drives billing contact, not legal custody | Confidential |
| Authorized pickup | Boolean + dates | No | Expiry, identity check and revocation | Restricted |
| Portal invitation | State | Conditional | Invite only after relationship/contact verification | Restricted |
| Sibling/household link | Household ID | No | Suggest by verified guardian; never auto-link solely by name | Confidential |

Support multiple guardians and children per guardian, and distinguish fee payer from legal guardian. Changes to custody or pickup permissions require evidence and second-person review.

### 2.4 Academic enrolment and continuing lifecycle

| Field | Type | Req. | Validation / controls | Sensitivity |
|---|---|---:|---|---|
| School/campus | IDs | Yes | Tenant boundary; campus active | Internal |
| Academic year/term | IDs | Yes | Open for enrolment | Internal |
| Grade/class | ID | Yes | Offered by campus/year | Internal |
| Section | ID | Policy-dependent | Capacity and applicable policy | Internal |
| Roll number | Text/code | Before register | Unique in campus/year/class policy | Internal |
| House/group | ID | No | Active group | Internal |
| Class teacher | Staff assignment | Conditional | Active, eligible and assigned | Internal |
| Fee category | ID | Before challan | Effective dates and campus/grade eligibility | Confidential |
| Scholarship/concession | Rule + approval | No | Effective dates, evidence, cap and approver | Restricted |
| Student status | Enum | Yes | Active, inactive, transferred, withdrawn, graduated | Internal |
| Promotion decision | Enum + reason | Year close | Promoted, retained, conditional, transferred, graduated | Restricted |
| Transfer destination | School/campus | Conditional | Consent, settlement and receiving confirmation | Confidential |
| Withdrawal/TC | Date/reason/document | Conditional | Approval, settlement and certificate number | Restricted |
| Alumni transition | State/date | Conditional | Preserve historical record; restrict active access | Internal |

Attendance, marks, behaviour, health and achievements are separate linked records with their own privacy, validation and correction rules; they are not unrestricted free-text fields on the student profile.

## 3. Staff information collection — shared HR core

### 3.1 Shared record

| Field | Type | Req. | Validation / attachments | Sensitivity |
|---|---|---:|---|---|
| Employee number | Generated code | Yes | Unique within tenant | Internal |
| Legal name | Text | Yes | Supporting evidence where required | Confidential |
| CNIC/National ID | Encrypted string | Policy-required | Country format; masked display | Restricted |
| Date of birth | Date | Policy-required | Employment-policy validation | Restricted |
| Phone/email/address | Contact fields | Yes | Verify contact channels | Confidential |
| Emergency contact | Name, relationship, phone | Yes | Separate from portal contact | Restricted |
| Staff category | Teaching / Non-teaching | Yes | Determines role-specific form | Internal |
| Department/function | Enum + ID | Yes | Approved department catalog | Internal |
| Campus/work location | Campus ID | Yes | Must be tenant-owned | Internal |
| Contract type | Enum | Yes | Permanent, contractual, visiting, probationary, temporary | Restricted |
| Start/end dates | Dates | Yes/conditional | End date after start; expiry alert | Restricted |
| Recruitment decision | Workflow state | Yes | Applied, interviewed, offered, accepted, rejected | Restricted |
| Qualifications/certificates | Documents | Role-dependent | Issuer, award date, expiry and verification state | Restricted |
| Bank account/IBAN | Encrypted fields | Before payroll | Account-name check; hidden from general directory | Highly restricted |
| Salary structure | Effective-dated components | Before payroll | Approval, version, currency, tax/social deductions | Highly restricted |
| Attendance/device identity | Identifier | Optional | Device ownership, consent and security | Restricted |
| Leave balance | Ledger | After onboarding | Accrual and approved adjustment only | Confidential |
| Appraisal/discipline | Restricted record | Optional | Role-limited; evidence and review | Highly restricted |
| Exit/clearance | Workflow | At exit | Asset, access, library, finance and handover | Restricted |

### 3.2 Teaching staff-specific profile

| Field | Type | Req. | Validation / outputs |
|---|---|---:|---|
| Highest qualification | Enum/text | Yes | Certificate verified |
| Teaching qualification/certification | Document list | Policy-dependent | Issuer, expiry, subject/grade eligibility |
| Subject specializations | Subject IDs | Yes | Match school subject catalog |
| Eligible grade levels | Grade IDs | Yes | Policy and qualification rules |
| Class-teacher assignment | Class/section/year | No | One primary class teacher unless policy permits more |
| Weekly workload/period cap | Integer/decimal | Yes | Contract policy; warn on overload |
| Timetable slots | Generated assignment | Derived | Conflict check and availability |
| Substitute eligibility | Boolean + subjects/grades | No | Active and suitably qualified |
| Homework permission | Permission | Derived | Assigned course only |
| Marks entry/approval | Permission | Derived | Teacher enters own course; coordinator approves/publishes |

### 3.3 Non-teaching staff-specific profile

Functions include administration, accounts, front desk, library, laboratory, IT, transport driver/conductor, hostel warden, security, maintenance and janitorial.

| Field | Type | Req. | Validation / outputs |
|---|---|---:|---|
| Function/job title | Controlled catalog | Yes | Approved role/department |
| Shift/duty roster | Schedule | Conditional | No overlapping shifts; rest rules |
| Work zone/room | Campus location | Conditional | Access by assigned area |
| Asset/equipment custody | Asset links | Conditional | Issue/return and condition sign-off |
| Required licence | Document + expiry | For drivers/operators | Validity and renewal reminders |
| Police/character verification | Restricted status/document | Where lawful/applicable | HR/safeguarding review |
| Operational permissions | RBAC assignment | Yes | Least privilege by job function |
| Safety training | Course/date/expiry | Role-dependent | Required training verified before duty |

**Teaching and non-teaching are not interchangeable.** Both share identity, employment, attendance, leave, payroll and appraisal records, but qualifications, work assignment, permissions and compliance checklists differ.

## 4. School, campus and academic master setup

### 4.1 Tenant and school onboarding

Collect legal/registered school name, display name, country, billing currency, timezone, contact person, verified email/phone, data region, requested campuses, plan, requested modules and owner identity. Approval creates a tenant, initial school, owner account, subscription/trial and audit event. Duplicate legal identities/domain/email require review.

### 4.2 Campus setup

Collect campus name/code, address, optional coordinates, timezone, phone/email, operating hours, applicable gender/admission policy, academic calendar, logo/branding, campus administrator and local data/offline node identifier. Campus codes are unique within school. Campus timezone controls timetables, attendance dates and notifications.

### 4.3 Academic master data

| Master | Required fields | Validation |
|---|---|---|
| Academic year | Code, name, start/end, current flag, status | End ≥ start; one current year per school |
| Term/semester | Year, name/code, dates, order | Within academic year; valid non-overlap |
| Grade/class | Code, title, level/order, campus availability | Unique per school/curriculum |
| Section | Grade, code/name, capacity, campus/year | Positive capacity; no scoped duplicates |
| Subject/course | Code, title, grade/course offering, credits/periods | Active catalog and teacher eligibility |
| Grading scale | Scale name, percentage/mark bands, pass rule | No overlapping bands; ordered thresholds |
| Timetable | Day, period, start/end, room, teacher, class, subject | No teacher/room/section overlap |
| School calendar | Holiday, event, exam, closure, audience | Campus timezone; conflict and publication state |

### 4.4 Financial master data

Fee heads need code/name, frequency, optional/mandatory flag, tax treatment where applicable and active dates. Fee schedules require campus, academic year, grade, fee head, amount/currency, due cycle, concession/sibling rule, late fee and approval. The Chart of Accounts requires code, type, parent, posting permission and opening balance. Challan templates require branding, student identifiers, line items, due date, payment instructions and unique barcode/reference.

### 4.5 Period locks and audit rules

- Lock academic marks only after approval/publication; corrections use a reasoned unlock/correction workflow.
- Lock fee challan/receipt periods after reconciliation; never delete posted receipts—reverse with a linked entry.
- Lock payroll after authorization and bank-file finalization.
- Lock old student/admission records against routine edits while still allowing authorized data-subject corrections.
- A lock change records scope, through-date, actor, approver, timestamp, reason and affected period.
- Enforce locks in API/domain services, not only by hiding an edit button.

## 5. Document and privacy controls

A document record contains owner type/ID, category, original filename, safe stored filename, media type, size, checksum, uploader/time, scan status, verification state, expiry, retention class, access policy and deletion/legal-hold status. Use private storage, malware scanning, short-lived download URLs, encryption at rest and download audit. Never expose file bytes in broadly queryable student/staff list responses.

## 6. Implementation evidence notes

- SchoolOS Student currently validates age 3–30 at admission; the unified design makes age policy configurable rather than assuming the same range for every country/school.
- SchoolOS guardian types include Father, Mother, LegalGuardian, EmergencyContact, AuthorizedPickup, Payer and Other.
- eSchool Student includes B-Form/CNIC, blood group and guardian fields; these are useful evidence of Pakistani data needs but require restricted storage and masking.
- Education-Portal StudentProfile explicitly omits B-Form/CNIC, blood group, religion and medical notes pending a column-encryption/privacy decision. Its AdmissionEnquiry design records online contact consent.
- Do not copy seeded payroll examples, sample phone numbers or example bank values from eSchool UI into production records.
