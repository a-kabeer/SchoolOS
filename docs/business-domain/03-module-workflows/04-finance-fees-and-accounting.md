
# 03.4 — Finance, Fees, Billing and Accounting

## Financial domain separation
There are three distinct money flows:
1. **School-family fees:** tuition/admission/lab/transport charges, challans, receipts, concessions, arrears and refunds.
2. **School accounting:** cash/bank, income, receivables, expenses, journals, ledgers and reconciliation.
3. **SaaS billing:** plans, subscriptions, platform invoices and tenant payments.

Education-Portal .NET Invoice/Payment bill a school tenant for its SaaS subscription. They are not student tuition challans.

## A. Fee heads and schedules
**Purpose:** define school-family charges consistently by academic year, campus and grade.

**Target workflow:** create fee heads with code/frequency/active dates → configure amount/currency and schedule by campus/year/grade → define scholarship/sibling/staff concession with evidence/caps/approval → preview affected students and total → activate version → lock old schedule version after challans exist. Amendments create a new version or controlled adjustment; never rewrite historical challans.

**Actors:** Accountant creates, Principal/Owner approves, Admissions maps student category, Parent views approved charges.

**Validations/outputs:** code uniqueness, effective dates, allowed frequencies, amount/currency, grade/campus eligibility, discount cap, no duplicate active schedule. Outputs: approved master and fee forecast.

**Repo audit**
- SchoolOS: src/Modules/Fees/Domain/FeeEntities.cs defines FeeHead/FeeSchedule and payment/challan enums; src/Modules/Fees/Endpoints/FeesEndpoints.cs exposes heads, schedules, challans, receipts, reversal and defaulter ageing; UI frontend/schoolos-web/src/pages/schoolos/FeesPage.tsx.
- eSchool: src/Modules/Billing/BillingEntities.cs models FeeCategory/FeeStructureItem with Monthly/Once/Yearly frequency, FeeInvoice, FeePayment, barcode, concessions, arrears and installments; BillingController.cs exposes invoice/payment actions; UI FeeCounterPage.tsx.
- Education-Portal .NET has no student-fee schedule domain identified; its invoices are subscription charges. OpenEduCat has separate educational fees.
- OpenEduCat: openeducat_fees/models/fees_terms.py, fees_element.py and student.py; views, reports and wizards; manifest depends on Odoo account.

## B. Challan generation and payment collection
**Target workflow**
1. Select campus, year, grade, schedule version and billing period.
2. Preview roster, lines, arrears, approved discount, fine and exceptions.
3. Validate active enrolment and unique student/period challan.
4. Accountant submits batch; approver authorizes configured exceptions.
5. Generate unique challan numbers/barcodes and publish to parent portal or payment channel.
6. Cashier scans/searches the challan, confirms balance and receives full/partial payment.
7. System allocates payment, issues receipt, updates outstanding balance and sends confirmation.
8. Failed cheque/gateway payment is marked failed/reversed with reason; no receipt is silently deleted.
9. Refund/write-off/waiver requires separate authorization and linked accounting entry.

**Inputs/outputs:** student/enrolment, period, fee lines, arrears, concession, fine, due date, payment method/reference, cashier and receipt. Validate amount against balance unless advance credit is explicitly supported; use gateway idempotency keys.

**Cross-module triggers:** challan → receivable; payment → cash/bank debit and receivable credit; reversal → linked reversal; balance → parent portal/ageing; due date → reminder.

~~~mermaid
flowchart TD
  Schedule["Approve fee schedule"] --> Preview["Preview batch and exceptions"]
  Preview --> Generate["Generate unique challans"]
  Generate --> Publish["Publish to parent / payment channel"]
  Publish --> Pay["Cashier or gateway records payment"]
  Pay --> Validate{"Amount and reference valid?"}
  Validate -->|No| Exception["Reject or send to exception queue"]
  Validate -->|Yes| Receipt["Post receipt and issue receipt number"]
  Receipt --> Ledger["Create accounting posting"]
  Ledger --> Reconcile["Reconcile cash/bank"]
  Reconcile --> Balance["Update student balance and ageing"]
~~~

**Repo audit and cautions**
- **SchoolOS — real API/persistence/UI slice:** FeesEndpoints exposes batch challan generation, void, receipt posting/reversal and ageing; module migrations exist under src/Modules/Fees/Persistence; FeesPage.tsx has challans/schedules/receipts/defaulters. Review FeesService/tests before asserting every waiver/refund case is complete.
- **eSchool — operational code with a demo worker:** BillingEntities.cs includes invoice, payment, installment, barcode and fine data; BillingController.cs includes barcode lookup and payment collection; FeeCounterPage.tsx is a dedicated screen. But src/BackgroundWorkers/WorkerServices.cs generates invoices using a fixed total 8,500 (7,500 tuition + 1,000 lab fund): batch pricing is hard-coded and not production policy.
- **Education-Portal .NET:** Domain/Entities/Invoice.cs and Payment.cs explicitly describe subscription invoices; Application/Invoices and Web/Endpoints/Invoices.cs are SaaS billing.
- **OpenEduCat:** fees model and views integrate with Odoo account dependency; this is not automatically connected to SchoolOS database or APIs.

## C. School accounting and general ledger
**Purpose:** maintain balanced and traceable books.

**Target workflow:** configure hierarchical Chart of Accounts → map fee/payroll/supplier transaction types to journals → create voucher → validate account, period and tenant → ensure total debit equals total credit → authorize/post atomically → update ledger → reconcile bank statement → produce trial balance/general ledger/cash book/statements → approve and close period.

**Voucher types:** cash payment/receipt, bank payment/receipt, journal voucher and fee/payroll generated journals. Posted entries are reversed, not deleted.

**Repo audit**
- **SchoolOS — missing dedicated accounting/GL:** src/Modules/Finance and src/Modules/Reconciliation contain only .gitkeep on inspected main branch. Fees records exist, but a standalone chart-of-accounts, GL and bank reconciliation domain was not verified.
- **eSchool — implemented slice, needs hardening:** src/Modules/Accounting/AccountingEntities.cs defines AccountHead, Voucher and VoucherEntry; src/eSchool.WebAPI/Controllers/AccountingController.cs checks debit equals credit and adjusts balances; UI finance/GeneralLedgerPage.tsx. The controller defaults to a fixed SchoolId when omitted and inspected code does not establish robust claim scoping, serializable posting, period enforcement or complete reporting.
- **Education-Portal .NET:** no school-wide GL identified; SaaS invoices are not a GL.
- **OpenEduCat:** Fees depends on Odoo account, but complete school Chart of Accounts/bank reconciliation setup was not proven by education add-ons alone.

## D. Bank reconciliation
**Target workflow:** securely import statement → normalize bank reference/date/amount → match unique receipt/payment candidate → show match reason/confidence → accountant reviews ambiguous/unmatched lines → approve match → post bank reconciliation → lock statement period. Equal amount alone is insufficient for auto-match.

**Repo evidence:** eSchool FeePayment has ReferenceNumber and VoucherId; SchoolOS Reconciliation placeholder only; Education-Portal payments hold manual/provider references for subscription invoices. A full bank statement importer and reconciliation engine were not found.

## E. SaaS subscription invoices
**Purpose:** bill the school customer for platform use, not the families attending the school.

**Target workflow:** plan/price book → subscription period → invoice → platform payment/reference → settlement → subscription renew/extend/suspend → new licence lease. Keep these records in the platform billing boundary.

**Evidence:** SchoolOS src/PlatformModules/Subscriptions/Domain/TenantSubscriptionEntities.cs and CatalogEntities.cs; Education-Portal Domain/Entities/Invoice.cs, Payment.cs and Subscription.cs; Application/Invoices and Subscriptions; Web/Endpoints/Invoices.cs and Subscriptions.cs. eSchool PricingPage is not proof of a subscription ledger.

## F. Finance controls
- Never delete posted receipts/vouchers; use linked reversals.
- No backdated posting into a closed period without controlled unlock.
- Separate cashier collection from waiver/refund approval and journal posting.
- Daily cashier close: opening cash + collections − refunds/payouts = counted closing cash.
- Store currency and exchange-rate basis where relevant.
- Use transactions and unique/idempotent keys for batch generation, receipt posting and gateway callbacks.
- Restrict bank reference, payer and receipt exports.
