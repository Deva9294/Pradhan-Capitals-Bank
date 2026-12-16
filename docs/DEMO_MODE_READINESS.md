# Demo Banking Readiness Guide

## Product boundary

Pradhan Capitals Bank currently runs as a **fictional banking software prototype**. The Demo Mode ledger is not a bank account, deposit, payment, credit facility, or money-transfer service. Never enter real customer identity data, Aadhaar/PAN details, OTPs, card details, bank credentials, or real payment instructions. Do not advertise the prototype as an RBI-licensed bank or NBFC.

The application is suitable for product demonstrations and workflow testing only. Real banking, lending, deposits, KYC, payment rails, and custody of customer funds require the relevant regulatory permissions and/or an appropriately authorised partner, legal review, security audit, and production-grade financial controls.

## Demo customer journey

1. A customer registers from the customer portal. Registration creates a customer login and a pending account-opening application; it does not create an active account.
2. Branch Staff opens the account-opening queue and records a review note.
3. The Branch Manager for that branch, or Headquarters, approves or rejects the reviewed application.
4. Approval creates a fictional 12-digit numeric-only demo account and enables the customer's demo banking pages. The displayed IFSC is fictional.
5. The customer can inspect the demo balance and passbook, save another demo customer's beneficiary account, and make an internal demo transfer.
6. Customer can open simulated FD/RD products. Rates, maturity values, balances and receipts are illustrative only.
7. Customer submits a demo loan application. Branch Manager or Headquarters reviews it. Approval credits a simulated loan amount to the demo ledger and creates an illustrative EMI schedule. The customer can submit simulated EMI repayments.
8. Cashier submits a pending branch cash deposit/withdrawal request. A Branch Manager, Branch or Headquarters user must approve it before the demo ledger changes.

## Roles

| Role | Demo responsibility |
| --- | --- |
| Website Admin | Public homepage content only; cannot access banking administration |
| Headquarters | Create branches, managers, staff and cashiers; cross-branch review and audit |
| Branch | Branch-scoped customers, requests and cash operations |
| Branch Manager | Branch staff provisioning and reviewed account/loan decisions |
| Staff | Customer/account application review and branch request handling |
| Cashier | Submit cash desk entries; cannot approve their own entries |
| Customer | Own demo account, passbook, transfers, savings and loan tools |

## Demo transaction guardrails

- Internal transfers: ₹1–₹50,000 per operation.
- Branch cash entries: ₹1–₹1,00,000; manager/branch/HQ approval required.
- Demo FD: ₹100–₹10,00,000; 3–36 months in 3-month steps.
- Demo RD: ₹100–₹50,000 monthly; 6–36 months in 6-month steps.
- Demo loans: ₹1,000–₹5,00,000; approval required; illustrative 12% p.a. EMI schedule.
- All amounts are fictional INR ledger entries stored in the project's MongoDB database. No payment gateway or external bank is connected.

## Local validation

```bash
npm install
npm test
npm start
```

In a separate terminal, run the full MongoDB-backed workflow smoke test after setting the same bootstrap account variables used by the server:

```bash
BOOTSTRAP_SITE_ADMIN_EMAIL=site-admin@example.com \
BOOTSTRAP_SITE_ADMIN_PASSWORD='use-a-unique-16-character-secret' \
BOOTSTRAP_ADMIN_EMAIL=hq@example.com \
BOOTSTRAP_ADMIN_PASSWORD='use-another-unique-16-character-secret' \
BASE_URL=http://127.0.0.1:3000 bash scripts/e2e-smoke.sh
```

The smoke test creates disposable test users and checks account-opening approval, account access gates, internal transfers, passbook entries, FD/RD, loan application/approval/disbursement/EMI repayment, cash-operation approval, branch scoping and inactive-session rejection. Run it only against a disposable test database; it is not a production certification or penetration test.

## Render deployment checklist

1. Use a dedicated MongoDB Atlas database for this demo deployment.
2. Set `MONGODB_URI`, `MONGODB_DB=pradhan_capitals`, a unique `SESSION_SECRET` of at least 32 characters, and separate Website Admin/HQ bootstrap email and password variables in Render's private Environment settings.
3. Never put secrets in Git, screenshots, chat, or public issue comments. Rotate any credential that was previously exposed.
4. Deploy the reviewed branch through a pull request; confirm the Render build/start command and health-check path match the existing service.
5. Confirm `/api/health` reports MongoDB connected, then run the workflow smoke test against a disposable database before inviting demo users.
6. Do not load real customer data or enable real payment/deposit/loan functions.

## Not production-ready

The current demo uses application-level compensating writes for some multi-document operations and has not had an independent financial systems or security audit. Before any regulated integration, design and test database transactions/idempotency, immutable double-entry ledger controls, reconciliation, fraud monitoring, maker-checker approvals, regulatory disclosures, privacy/retention controls, incident response, backups and disaster recovery with qualified specialists.


## Ledger hardening update (demo scope)
- Internal customer-to-customer demo transfers now run in a MongoDB multi-document transaction. Account debit, beneficiary credit, both ledger legs and the idempotency result commit or roll back together.
- Transfer requests accept an `Idempotency-Key` header. The customer portal creates one key per submission; replaying the same key and same details returns the original result, while reusing it with different details is rejected. Keys expire after 30 days.
- A HQ-only `GET /api/banking/reconciliation` report compares each account balance with its recorded opening balance plus ledger credits less ledger debits. Accounts created before opening-balance tracking was introduced are explicitly marked `opening_balance_missing`; do not treat them as reconciled.
- MongoDB transactions require a replica set or sharded cluster (for example, MongoDB Atlas). A standalone MongoDB deployment will reject the transfer transaction; no fallback to non-atomic balance updates is performed.
- Cash, FD/RD, loan disbursement and EMI workflows still need conversion to the same transactional/idempotent pattern and require separate integration tests. This update does not make the platform production-ready or suitable for real funds.

- Manager/HQ cash-operation approval now uses a MongoDB transaction for pending-state claim, balance change and ledger entry; repeated approvals cannot apply a second balance delta. The E2E suite verifies this duplicate-approval rejection.
