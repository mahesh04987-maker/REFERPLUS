# First 100 learners
Draft for owner approval • 24 December 2026 • All dates in India Standard Time

## Goal to set
Prepare a private, invitation-only English course for up to 100 learners. Target a release decision on 31 December 2026 and start onboarding on 1 January 2027. Prove that learners can sign in, learn, get help and see accurate payment and earnings records on mobile. Make a separate decision about broader access after measuring learning outcomes, reliability and contribution per learner. The brand is open.

## What we are testing
- **Product** — A learner can preview the syllabus, register, receive access, take an assessment, complete real lessons, resume on a different device and see progress. No placeholder lessons sold as a finished course.
- **Commercial terms** — ₹300 for 60 days. Withdrawals from available earnings start at ₹300 with no referral count requirement. Course refunds use a separate process, independent of earnings or recruitment. Owner to approve refund terms and service times before checkout.
- **Pilot boundary** — Proposed India-based adults only, one invitation per verified learner, hard limit of 100 enforced on the server. Reusable or forwarded links must not bypass the cap. Begin with 10 learners, add 30, then 60 after reviewing errors, support and reconciliation after each batch.
- **Payment boundary** — Sandbox first. Test the proposed ₹100/₹50/₹25/₹15/₹10 allocation only with simulated balances. No live collections or incentives without appropriate provider acceptance, legal review and owner approval. No provider outreach by the team. If clearance slips, ask the owner to approve a free learning-only pilot or delay. Free results cannot establish paid demand.

## Proposed work plan
| Date | Deliverable | Evidence for the owner |
|---|---|---|
| Dec 24–25 | Agree on scope, content, pricing, owners and access | This file, content inventory, outstanding decisions and branch ownership |
| Dec 26–27 | Implement the approved enrolment and learning flow locally | Mobile walkthrough, progress persistence, expired access and invitation tests |
| Dec 28–29 | Test payment, referral and withdrawal handling in an isolated environment once approved | Test report, reconciliation ledger, access-control results and cost estimate |
| Dec 30 | Dress rehearsal with test accounts after staging approval | Load results, data restore, rollback drill, support scripts, open defects |
| Dec 31 | Owner reviews readiness and separately authorises hosting and release | Signed decision, selected pilot mode, support contact, version and rollback owner |
| Jan 1 onward | Open invitations in batches, only after approval | Daily onboarding, learning, finance and incident report. Day 7 and day 60 cohort reviews |

## Release checklist
- [ ] Working course material, rights to publish, clear learning promises, contact and refund channel. Owner names a person to handle support and refund requests.
- [ ] Test sign-in, recovery, logout, lesson access and expiry on Android Chrome and iPhone Safari. Test 100 synthetic concurrent learner sessions against an approved test environment, excluding real OTPs and transactions. No seat 101, duplicate invite redemption or cross-user access.
- [ ] Review database rules and roles with negative tests. Keep secrets off the website, restrict admin accounts, separate test data, minimise personal data and test backups and recovery.
- [ ] For paid mode, prove ₹300 success, failed and expired orders, late or repeated notifications, wrong amount, refund and reversal. Exactly one entitlement and at most one eligible commission per level per qualifying sale. No credits for failed payments. Reconcile statements, ledger, dashboard and outstanding liabilities every day.
- [ ] Test ₹299 rejection, ₹300 withdrawal with zero referrals, insufficient funds, concurrent requests, admin-only decisions, rejected request restoration, paid request and repeat withdrawal.
- [ ] Resolve critical defects. Stop onboarding for unauthorised access, incorrect financial entries or inability to deliver the course. Document a rollback that preserves existing orders and user records.
- [ ] Paid release requires approved policies, truthful merchant classification, legal and tax review, payout eligibility, cash reserves and explicit owner sign-off. Keep real transactions off until ready.

## Proposed success criteria
1. At least 90% of people starting registration complete onboarding. Record all failures and reasons.
2. At least 80% of enrolled learners complete lesson one within seven days. At least 60% finish by day 60. At least half improve by ten percentage points on comparable assessments, counting missing results as no demonstrated improvement.
3. No unresolved critical incidents, duplicate credits, unaccounted balances or unauthorised access. Reconcile 100% of transactions. For paid mode, target refunds at or below 5% without restricting legitimate requests.
4. Positive contribution after commissions, fees, refunds, applicable taxes and variable delivery costs. At 100 paid seats gross receipts are ₹30,000. Maximum proposed commissions are ₹20,000, leaving ₹10,000 before other costs. Keep a separate cash forecast for refund exposure and outstanding payouts.
5. Publish raw counts alongside percentages. The owner decides whether to expand, repeat or stop. No automatic public launch.

## Working agreement
Use branch pilot/first-100 from main. Keep this goal in its own commit. Coordinate with the collaborator before editing shared files, especially index.html. Use small reviewed pull requests and never merge directly to main. Routine local development, documentation and tests are authorised. Obtain explicit approval before staging, hosting, deploying or making substantial architecture or workflow changes. Do not spend money, contact providers, enable live transactions or publish invitations without separate approval.

## Decisions outstanding
- Paid pilot subject to clearance, free pilot if delayed, or postpone?
- Who provides the lessons, assessments and rights confirmation, and by when?
- Is the first cohort adults only? Who owns recruitment, daily support, refunds and release approval?
- What is the pilot budget including infrastructure, OTP, support and refund reserves?
