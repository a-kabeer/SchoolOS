
# 03.1 — Foundation, School Setup and Tenancy

## Scope
This domain creates and governs the school workspace in which every other workflow operates: tenant onboarding, school/campus hierarchy, identity/RBAC, subscriptions/licensing, module entitlements, localization, offline operation and governance.

## A. School and campus management
**Purpose:** define the customer organization, schools, campuses, contacts, local timezone and operating profile.

**Actors:** Super Admin approves tenant onboarding; School Owner creates schools/campuses; Campus Principal maintains local details; authorized staff view their campus only.

**Target workflow**
1. Owner submits legal school name, contact, country, billing region, requested modules and campus count.
2. Platform verifies the request and approves/rejects with recorded reason.
3. Approval creates tenant, initial school, owner identity, trial/subscription and setup tasks.
4. Owner adds campus records and assigns campus principals.
5. Each campus confirms address, timezone, contact details, operating hours and academic calendar.
6. Owner activates academic and fee masters before admissions opens.
7. Campus closure/suspension requires student, staff, finance, records and access transfer/archival planning.

**Inputs/outputs/validation:** tenant, school, campus, code, address, timezone, contact, active status. Codes unique in correct scope; campus must belong to its parent school and tenant. Outputs: identifiers, profiles, user assignments and audit history.

**Cross-module triggers:** school approval → tenant/subscription/licence; campus creation → identity campus assignment, academic year, admission intake, fee schedule and local-node configuration.

~~~mermaid
flowchart TD
  Request["Submit school request"] --> Review{"Platform review"}
  Review -->|Reject| Rejected["Notify requester with reason"]
  Review -->|Approve| Tenant["Create tenant and trial"]
  Tenant --> School["Create school and owner"]
  School --> Campus["Configure campuses"]
  Campus --> Masters["Configure calendar, classes and fees"]
  Masters --> Ready["Activate school operations"]
~~~

**Repo audit**
- **SchoolOS — implemented:** src/PlatformModules/Tenants/Domain/Tenant.cs; SchoolRequest.cs; Endpoints/TenantsAndGeoEndpoints.cs; src/Modules/Organization/Domain/School.cs; Campus.cs; OrganizationDetailsEntities.cs; OrganizationDetailsEndpoints.cs; UI frontend/schoolos-web/src/pages/schoolos/SchoolsManagementPage.tsx.
- **eSchool — partial:** src/Modules/Identity/IdentityEntities.cs includes School and UserSchoolAccess. Full campus provisioning lifecycle not verified in this modern backend slice.
- **Education-Portal — implemented:** Education Portal Full Stack App/src/Domain/Entities/School.cs, Campus.cs, CampusVisit.cs; Application/Schools and Campuses command/query folders; Web/Endpoints/Schools.cs and Campuses.cs; Angular features/campuses and features/schools. Theme Angular is a separate UI.

## B. Multi-tenancy and campus scoping
**Purpose:** isolate every school's learner, finance and staff records while allowing authorized cross-campus management.

**Target workflow:** authenticate → resolve tenant from trusted claims/session → load permitted schools/campuses → enforce tenant and campus ownership on every query/write → require explicit cross-campus permission → audit denied access. Never trust an arbitrary SchoolId supplied by a browser request.

**Repo audit**
- **SchoolOS — strong foundation:** src/BuildingBlocks/SharedKernel/ITenantScopedEntity.cs and ICampusScopedEntity.cs; src/BuildingBlocks/Security/ITenantContext.cs; Persistence/Interceptors/PostgresTenantSessionInterceptor.cs, PostgresTenantTransactionInterceptor.cs and PostgresRlsHelper.cs. Operational entities include TenantId/CampusId. Tests include tests/UnitTests/ApiEndpointSecurityTests.cs.
- **eSchool — present with material hardening risk:** tenant-scoped entities/context in src/Modules/Students/StudentEntities.cs and src/Shared/eSchool.SharedKernel/AuditLog.cs. Controllers such as StudentsController.cs, AccountingController.cs and AttendanceController.cs accept request/query SchoolId or use a fixed demo default when omitted. Replace client-controlled scope before reuse.
- **Education-Portal — implemented tenant-aware design:** Domain/Common/ITenantOwned.cs; Domain/Entities/ParentStudent.cs and UserCampus.cs; Application/Common/Models/SchoolScope.cs; ClientApp/src/app/core/campus/campus-scope.service.ts; tenant query filters in Infrastructure.

## C. Identity, roles and permissions
**Target journey:** invite user → verify contact → assign user category → assign tenant/school/campus → assign role → enable subscribed modules → review effective rights → activate → periodically certify access → revoke on exit. Permissions must separately cover view/create/edit/delete/approve/export/post/reverse/publish/unlock.

**Repo audit:** SchoolOS src/Modules/Identity/Domain/User.cs, ScopedRbacEntities.cs, IdentityEndpoints.cs and frontend pages/account/PermissionsPage.tsx. eSchool src/Modules/Identity/IdentityEntities.cs has UserType, UserTypePermission, per-user override and dashboard/tab access; frontend pages/account/PermissionsPage.tsx. Education-Portal Domain/Entities/SchoolRole.cs, RolePermission.cs, AccountRole.cs and UserCampus.cs; Application/SchoolRoles and Users; Web/Endpoints/SchoolRoles.cs and Users.cs; Angular features/roles. User permissions remain scope-bound even when CRUD permission exists.

## D. Subscription, module entitlements and licensing
**Purpose:** sell a plan, grant module access and issue/renew local-node licence leases. This is SaaS billing, not student tuition.

**Target workflow:** select plan → create trial/paid subscription → calculate period/currency/price/tax → grant allowed module entitlements and dependencies → issue signed lease → renew/suspend/cancel → apply grace/restricted mode → reinstate entitlements after approval/payment.

**Inputs/outputs:** plan, price book, billing cycle, currency, amount, tax, module catalog, tenant, lease validity/key ID and status. Check module dependency graph and prohibit entitlement outside plan.

**Repo audit**
- SchoolOS: src/PlatformModules/Subscriptions/Domain/TenantSubscriptionEntities.cs and CatalogEntities.cs; Endpoints/SubscriptionsEndpoints.cs; src/PlatformModules/Licensing/LicensingEndpoints.cs and licence persistence. Commercial payment provider deployment is not established by module code alone.
- Education-Portal: Domain/Entities/Subscription.cs, Plan.cs, PriceBook.cs, ModuleCatalog.cs, ModuleDependency.cs, TenantModule.cs, Invoice.cs and Payment.cs; Application/Subscriptions, Plans, PriceBooks, Modules and Invoices; Web/Endpoints/Subscriptions.cs and Invoices.cs; Web/Jobs/SubscriptionLifecycleJob.cs. Its Invoice is school SaaS subscription billing.
- eSchool: PricingPage.tsx exists, but a full backend subscription/licensing system was not verified.

## E. Localization and regional settings
**Target workflow:** tenant selects country/locale/currency → campus confirms timezone and working week → user sets preferred language → UI, validations and notifications format using locale/timezone → date/time is stored canonically.

**Repo audit:** SchoolOS src/BuildingBlocks/Localization/SupportedLanguage.cs, RequestLanguageContext.cs and LocalizedValidationMessages.cs; Education-Portal Application/Countries and Localization, Domain/Entities/Country.cs and Angular core/i18n services. eSchool localization was not verified. A translated theme alone does not prove end-to-end localized business content.

## F. Offline and sync
**Target workflow:** local node receives signed tenant/campus lease and limited snapshot → authorized user works locally → durable outbox records device ID, sequence and idempotency key → sync validates tenant/version/lock → conflict enters review queue → checkpoint acknowledged. Never resolve financial postings, marks, admission numbers or permissions with blind last-write-wins.

**Repo audit:** SchoolOS has separate Cloud and Local API hosts and offline licensing, but src/PlatformModules/SyncHub contains only .gitkeep. Dexie is listed in frontend package dependencies, but a complete sync pipeline was not verified. eSchool deployment has no verified offline replication; Education-Portal has no verified offline/sync module. Offline is a target with partial foundations, not a production-certified feature.

## G. Additional foundation and governance workflows
- **Audit:** SchoolOS src/BuildingBlocks/Persistence/Audit/AuditEntities.cs and ChangeAuditInterceptor.cs; Education-Portal Domain/Entities/ChangeAuditEntry.cs and SecurityAuditEvent.cs plus Application/Audit and Web/Endpoints/ChangeAudit.cs; eSchool src/Shared/eSchool.SharedKernel/AuditLog.cs.
- **Data locks:** eSchool src/Shared/eSchool.Infrastructure/Services/DataLockGuard.cs, src/eSchool.WebAPI/Controllers/LocksController.cs and src/eSchool.Client/src/pages/management/DataLocksPage.tsx. It catalogues 41 sections and enforces date locks. SchoolOS has no unified lock manager verified; target design centralizes locks for academics, fees, HR and records.
- **Branding/public profile:** SchoolOS OrganizationDetails and SchoolBrandingPage; Education-Portal Domain/Entities/SchoolProfile.cs, BrandingImage.cs, SchoolPhoto.cs, SchoolFacility.cs, SchoolReview.cs and SchoolPublicPage/Branding endpoints/UI.
- **Module catalog/dependency graph:** Education-Portal Domain/Entities/ModuleCatalog.cs, ModuleDependency.cs and ModuleDependencyGraph.cs; Application/Modules. SchoolOS module permission/subscription records are not automatically equivalent to a complete dependency editor.
- **Background lifecycle jobs:** Education-Portal Web/Jobs/SubscriptionLifecycleJob.cs; SchoolOS subscription worker registration; eSchool src/BackgroundWorkers/WorkerServices.cs has invoice and notification workers, but sample pricing and simulated dispatch are documented in finance/notifications workflows.
