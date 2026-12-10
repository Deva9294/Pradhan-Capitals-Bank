# Pradhan Capitals Bank — Full Role-Based Banking Prototype

> DEMONSTRATION ONLY. All identities, KYC records, account identifiers, balances, deposits, withdrawals, transfers, loans, interest, statements and approvals in this project are simulated. No real deposits, payment rails, RBI banking, Aadhaar/PAN verification, CKYC, credit bureau checks or cash movement are provided.

## Product objective
Deliver one coherent, mobile-first banking operations prototype. All roles work on the same customer, account, transaction, service-request and audit records. Preserve existing public pages and current MongoDB-backed features; extend rather than replace them.

## Role and responsibility matrix

### Customer
- Demo registration, profile, contact/address details and consent.
- Submit simulated KYC profile using clearly marked fictional/sample data only; upload non-sensitive sample documents or use seeded mock verification. Never request/store real Aadhaar, PAN, OTP, PIN or banking credentials.
- Track KYC status, account application, account number, branch, IFSC-like demo routing code and account status.
- View balances, mini statement, searchable passbook, downloadable demo statement and transaction receipts.
- Raise simulated cash deposit/withdrawal, internal transfer, cheque-book, debit-card, address/profile update, nominee and account closure requests.
- Open/track FD and RD, use EMI calculator, apply for demo loan, view schedule/repayments.
- Notifications, service requests, complaints, profile and session/security history.

### Cashier / Teller
- Branch-scoped customer lookup and account verification.
- Maker workflow for simulated cash deposit and cash withdrawal requests; validate account status, available demo balance, limits and duplicate references.
- Print/download demo vouchers and teller daybook; cash drawer opening/closing and denomination sheet as simulated records.
- Transactions above configurable threshold or flagged risk require supervisor approval; cashier cannot approve own maker transaction.
- Reconciliation, pending queue and shift handover.

### Staff / Relationship Officer
- Customer onboarding and assisted account-opening application.
- Capture mock KYC checklist, document metadata and face-match/eKYC simulation status (never real UIDAI/Aadhaar authentication).
- Application completeness checks, customer follow-up, service requests and profile update requests.
- Submit applications for manager review; cannot self-approve KYC/account activation or transactions.
- Lead/customer portfolio, pending-document queue and onboarding productivity.

### Bank Manager
- Branch dashboard: customers, accounts, KYC, pending applications, teller activity, deposits, withdrawals, loans, complaints and exceptions.
- Review/return/approve staff-submitted onboarding and mock KYC cases with reason and audit trail.
- Supervise cashier queues, approve eligible high-value/flagged simulated transactions, limits, reversals and day-end reconciliation.
- Assign staff/cashier roles within branch, manage shifts and branch service requests.
- View branch reports and staff performance; cannot alter HQ-wide settings or erase audit history.

### Branch
- Branch profile, demo IFSC-like code, address, operating hours and staff roster.
- Branch-scoped customer/account queues, teller operations, approvals and reports.

### Headquarters (HQ)
- Bank-wide executive dashboard with branches, customers, accounts, balances (simulated), deposits, loans, NPA-style demo ageing, KYC backlog, transaction volume and operational alerts.
- Create/manage branches, branch managers and staff; role assignment with least privilege and branch scope.
- Configure demo product catalogue, interest/rate tables, fees, transaction limits, approval thresholds, loan products and workflow policies.
- Central operations: pending escalations, suspicious-pattern simulation, reconciliation exceptions, reversals and audit review.
- Bank-wide MIS, exports, activity logs, announcements, system health and configuration history.
- Maker-checker approval for sensitive configuration changes; no user can approve their own change.

### Website Admin
- Public website content, homepage cards, announcements, FAQs, contact information and public rates display.
- Manage demo support tickets and website access settings.
- No access to customer financial operations, KYC document contents, teller cash operations or bank ledger unless separately granted an explicit audited permission.

## Shared workflows

1. Customer application → Staff assisted review → mock KYC checklist → Manager approval → account creation → customer notification.
2. Account identifiers: unique demo account serial/account number, product type, branch code, demo IFSC-like routing code, opening date, status, customer relationship number and masked display. Clearly label all routing/account identifiers as DEMO and prevent use on real payment networks.
3. Cash withdrawal: customer request or teller maker entry → account/identity simulation checks → balance/limit checks → manager approval when policy requires → simulated ledger debit → voucher/receipt → audit event.
4. Cash deposit: teller maker entry → account validation → approval policy → simulated ledger credit → receipt and daybook.
5. Internal transfer: validate active source/destination, balance and limits → idempotent transfer reference → balanced debit/credit ledger entries → receipt and alerts.
6. Loans: application → staff completeness check → manager credit assessment simulation → HQ policy/limit approval where required → demo sanction → simulated disbursement ledger entry → EMI schedule → repayment and overdue tracking.
7. FD/RD: product eligibility and rate snapshot → funding debit → deposit record → maturity/interest accrual simulation → maturity credit and statement.
8. Service request / complaint → assigned staff → branch manager escalation → resolution and customer feedback.
9. Every state transition records actor, role, branch, timestamp, reason, before/after status and correlation/reference ID.

## Account and banking data model
- Customer profile and customer relationship number (CIF-like demo ID).
- Account: unique 12-digit numeric-only demo account number, branch, product, demo IFSC-like code, currency INR, opening date, status, available/ledger balance in integer paise.
- KYC case: mock-only status, checklist, evidence metadata, reviewer, review reason and expiry.
- Ledger: immutable debit/credit entries, transaction reference, idempotency key, balance snapshot, actor and status.
- Teller session: branch, cashier, opening/closing float, denominations, vouchers and reconciliation.
- Loan: application, assessment, sanction, principal, rate, tenure, EMI schedule, repayments and overdue buckets.
- FD/RD: principal/contribution, rate snapshot, tenure, maturity, accrued interest and status.
- Approval task, service request, complaint, notification, audit event, branch, role assignment and product configuration.

## Non-negotiable controls
- Server-side RBAC on every API route; frontend hiding is not authorization.
- Enforce branch scoping for staff/cashier/manager; HQ has bank-wide scope.
- Maker-checker separation and no self-approval.
- Store money as integer paise; validate all amounts and statuses server-side.
- Idempotency keys and atomic MongoDB transactions where supported; prevent duplicate withdrawals/transfers.
- Immutable audit trail; append correction/reversal entries instead of editing historical ledger rows.
- Secure, hashed passwords; session rotation, expiry, CSRF protection, rate limits, login lockout and secure cookies.
- Never store real Aadhaar/PAN, OTP, PIN, CVV, passwords from other banks or real identity documents. Use synthetic test data only.
- Demo notices on every portal, receipt, statement, account identifier and transaction confirmation.
- No actual UPI/NEFT/RTGS/IMPS/card rails, UIDAI/CKYC, credit bureau, real cash, or real loan disbursement.
- No default public credentials. Provision initial HQ/site admin through one-time environment bootstrap; require password rotation.
- Retain existing records and routes; migrations must be backward-compatible and tested.

## Delivery and acceptance checklist
- [ ] Audit all existing routes, schemas, dashboards and role permissions before implementation.
- [ ] Build shared navigation and responsive dashboard shell per role.
- [ ] Implement missing APIs and UI against shared models; do not create disconnected role-specific copies.
- [ ] Add seeded synthetic demo branch/users/customers/accounts and clear login instructions without exposing production credentials.
- [ ] Add unit/integration tests for RBAC, branch isolation, approval separation, ledger balancing, idempotency, limits and rollback.
- [ ] Run end-to-end journeys for customer onboarding, KYC simulation, account activation, teller deposit/withdrawal, transfer, loan lifecycle, FD/RD, complaint and HQ reporting.
- [ ] Verify MongoDB/Render environment, health checks, migration safety and production logs.
- [ ] Deploy only after tests pass; verify the live URL and record commit/deploy SHA.

## Important naming
Use terms such as “Demo Account Number”, “Demo IFSC”, “Simulated KYC”, “Simulated Cash Withdrawal” and “Illustrative Interest”. Never present these as valid banking credentials, regulated KYC or actual financial services.


## Demo branch routing identifiers

- Headquarters (HQ): `PCBD0000001` (demo IFSC; branch code `01`).
- Rehti: `PCBD0000002` (demo IFSC; branch code `02`).
- Demo account numbers contain exactly 12 digits and no letters or prefixes.
- These identifiers are simulation-only and are not valid for real banking or payment networks.
