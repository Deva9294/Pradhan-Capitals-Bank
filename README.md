# Pradhan Capitals Bank — Banking Experience Prototype

A MongoDB-backed, multi-role banking experience demonstration. This project is **not a licensed bank, payment provider, deposit-taking institution or production core-banking system**. It must not be used to hold funds, process real payments, make credit decisions, or collect real KYC/identity information.

> **Demo Mode only:** all account numbers, balances, transfers, cash entries, savings products, loan disbursements and EMI repayments are fictional ledger events stored in the demo database. No real bank, payment gateway, UPI rail or credit bureau is connected. Never enter real identity documents, Aadhaar/PAN data, OTPs, PINs, card details or bank credentials.

## Roles and permissions

- **Website Admin** (`/login/admin`): edits public homepage name, tagline, announcement, headline, description, support contact and footer notice. Does not manage banking roles.
- **Headquarters** (`/login/headquarters`): creates branch, manager, staff and cashier demo accounts; sees all account-opening applications and can approve/reject reviewed applications; views organisation users and audit events.
- **Branch** (`/login/branch`): sees users and requests scoped to its assigned branch.
- **Manager** (`/login/manager`): creates staff accounts only within their own branch; approves/rejects reviewed account-opening and loan applications for that branch.
- **Staff** (`/login/staff`): reviews demo account-opening applications and updates branch requests.
- **Cashier** (`/login/cashier`): submits simulated branch cash entries; manager/branch/HQ approval is required before the demo ledger changes. Cashiers cannot approve their own entries.
- **Customer** (`/login/customer`): registers and submits a pending demo account-opening application. Branch Staff reviews it; Branch Manager or HQ makes the final decision. Only after approval is a demo account created and banking tools enabled.

## Demo banking features

- Account opening with staff review and manager/HQ decision.
- Fictional 12-digit numeric-only account number, demo IFSC-like routing code, demo balance and passbook.
- Internal demo transfers and saved beneficiaries.
- Simulated branch cash deposit/withdrawal requests with maker-checker approval.
- Simulated fixed and recurring deposits.
- Loan application, branch/manager/HQ decision, simulated disbursement, EMI schedule and customer EMI repayment.
- Branch-scoped access, session controls and audit events.

All rates and amounts are illustrative. Internal transfers are limited to ₹50,000 per operation; branch cash entries to ₹1,00,000; demo FD amounts to ₹100–₹10,00,000 with 3–36 month tenures; demo RD monthly amounts to ₹100–₹50,000 with 6–36 month tenures; demo loan requests to ₹1,000–₹5,00,000. These are product simulation limits, not offers or credit decisions.

## MongoDB collections

- `users`: role accounts, bcrypt password hashes and account active state.
- `sessions`: expiring server-side login sessions.
- `audit_logs`: authentication, account and request status activity.
- `demo_requests`: customer sample enquiries and branch workflow statuses.
- `account_opening_applications`: customer demo account applications, branch staff review and manager/HQ decisions.
- `site_settings`: public homepage content configured by Website Admin.
- `bank_accounts`, `bank_transactions`: simulated account balances and ledger entries.
- `cash_operations`: pending branch cash desk entries and approvals.
- `demo_beneficiaries`: customer-saved internal demo beneficiaries.
- `demo_fixed_deposits`, `demo_recurring_deposits`: simulated savings products.
- `demo_loan_applications`: sample loan requests and HQ/branch/manager decisions.

Indexes for unique email, request references, role/branch lookups and audit history are created at startup.

## Local setup

1. Install Node.js 20+ and MongoDB.
2. Copy `.env.example` to `.env`.
3. Set `MONGODB_URI`, `MONGODB_DB` and a random `SESSION_SECRET` (at least 32 characters).
4. Set distinct `BOOTSTRAP_SITE_ADMIN_EMAIL` / `BOOTSTRAP_SITE_ADMIN_PASSWORD` and `BOOTSTRAP_ADMIN_EMAIL` / `BOOTSTRAP_ADMIN_PASSWORD`. Bootstrap passwords must be at least 16 characters.
5. Run `npm install`, then `npm test`, then `npm start`.
6. Open `/api/health`; it must report `database: "connected"`.

## Render deployment

1. Configure a dedicated MongoDB Atlas database and network access for the Render service.
2. Set these Render environment variables privately: `MONGODB_URI`, `MONGODB_DB=pradhan_capitals`, `SESSION_SECRET` (at least 32 random characters), `BOOTSTRAP_SITE_ADMIN_EMAIL`, `BOOTSTRAP_SITE_ADMIN_PASSWORD`, `BOOTSTRAP_ADMIN_EMAIL` and `BOOTSTRAP_ADMIN_PASSWORD`.
3. Use different email addresses for Website Admin and Headquarters. Never commit credentials or the MongoDB URI; rotate any secret previously exposed.
4. Deploy the reviewed `main` commit and wait for the Render health check.
5. Verify `/api/health` returns `status: "ok"`, `database: "connected"` and `databaseType: "MongoDB"`.
6. Sign in through the relevant role portal. HQ provisions branch/manager/staff/cashier accounts; managers provision staff within their branch.

Render Blueprint variables marked `sync: false` must still be entered in the existing service's Environment page if the Blueprint has not been applied to that service. The Blueprint does not create or pay for a MongoDB cluster.

## Validation

- `npm test` runs Node.js syntax checks for the server and browser scripts.
- GitHub Actions additionally runs a MongoDB-backed workflow smoke test covering customer account application, staff review, manager approval, internal transfer, passbook, FD/RD, loan approval/disbursement/EMI, cash approval, branch scope and inactive-session rejection.
- Run the full smoke test only against a disposable test database; it creates test users and transactions.
- This validation is not an independent security audit, penetration test or production certification.

See [Demo Mode Readiness Guide](docs/DEMO_MODE_READINESS.md) for the end-to-end customer journey, role matrix, test instructions and deployment checklist.

## Security and regulatory boundary

The app uses bcrypt password hashing, MongoDB-backed sessions, HttpOnly/SameSite cookies, session ID regeneration at login, server-side active-account checks, role/branch-scoped routes, authentication rate limiting, input validation and audit events. It is not independently security-audited. It does not provide real KYC, OTP verification, deposits, withdrawals, UPI/Razorpay payments, real account opening, lending or regulated banking services.

Real banking, deposit-taking, payment processing, lending, custody of customer funds and identity verification require applicable regulatory permissions and/or an appropriately authorised partner, legal review, security audit and production-grade financial controls. Do not present this prototype as an RBI-licensed bank or NBFC. The current demo uses application-level compensating writes for some multi-document operations and is not a production core-banking ledger.
