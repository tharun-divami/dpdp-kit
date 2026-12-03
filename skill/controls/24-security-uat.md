# Control 24: Perform Security UAT (security testing before every release)

**DPDP:** Act s.8(4), s.8(5); Rules r.6(1)(g). The law does not name security testing; this control is one way to meet the general duty.
**Also:** OWASP Web Security Testing Guide (WSTG) v4.2; OWASP ASVS 5.0 Level 2; OWASP API Security Top 10 2023; CVSS v4.0
**Type:** Process (QA + security)
**Applies when:** Always.
**Bindings:** `testEnvironment`, `testAccounts`, `securityTestPlan`, `pentestReports`, `findingTracker`, `releaseChecklist`
**Related controls:** 07 Access control, 19 Downloadable data, 21 Secure SDLC, 23 Vulnerability scans, 28 No real data outside production

## Requirement

What the law asks: "appropriate technical and organisational measures" (s.8(4)) and "reasonable security safeguards
to prevent personal data breach" (s.8(5)), made effective in practice (r.6(1)(g)).
What the control means in the app: before each release, the running app is tested against a written plan in a
production-like environment, for every role. At least once a year an independent tester runs a penetration test.
Release is blocked until critical and high findings are fixed or formally accepted.

## Decide before building

Ask the user; do not guess. Record the answers in `.dpdp-kit/project-bindings.md` under "Decisions".
- **D1 Who tests and signs off** — Default: QA runs the per-release cases; the tech lead or security owner signs off.
- **D2 Independent test** — options: yearly / yearly plus after major architecture changes. Default: yearly and after major changes, by a third party or a separate internal team. Some buyers in India ask for a CERT-In empanelled auditor; record it if a contract requires it.
- **D3 Release blocking** — Default: no open critical or high from this cycle; a medium needs a dated plan.
- **D4 Test basis** — options: ASVS Level 1 / Level 2. Default: ASVS Level 2, because the app holds personal data.

## Rules

- Testing runs in a production-like `testEnvironment` with masked or synthetic data only. (see 28)
- The plan covers every role plus an unauthenticated user, and maps each case to WSTG or ASVS. (OWASP)
- Every endpoint that takes an object id has an IDOR case: another user's id must return the same 404 as a missing one. (see 07)
- The plan covers at least: privilege escalation, session (logout, timeout, password change ends other sessions, token reuse), injection and XSS, CSRF, file upload, mass assignment, CORS, SSRF, rate limits and CAPTCHA, security headers and TLS, error messages and user enumeration, business-logic abuse. (OWASP)
- The plan covers the personal-data features: export only returns the caller's data (19), withdrawal stops processing (03), erasure restricts the data at once and removes it from every store when 17's minimum ends (17), correction is limited to the owner (18). (policy)
- Each test case records id, steps, expected, actual, pass or fail, tester, date and build. (policy)
- Findings go to `findingTracker` with a CVSS score, owner, due date and a recorded retest. (policy)
- `releaseChecklist` has the line "Security UAT passed / exceptions approved by <name>", and the deploy job requires it. (policy)
- Independent reports in `pentestReports` record scope, dates and tester, and their remediation table is kept current. (policy)

## Implementation steps

1. Collect existing evidence: pentest reports, QA security cases, open findings.
2. Settle D1–D4.
3. Write `securityTestPlan` from the Rules, per role, mapped to the app's modules and WSTG/ASVS ids.
4. Prepare `testAccounts` for every role and masked data in `testEnvironment`.
5. Run, record, raise findings in `findingTracker`, retest.
6. Add the sign-off line to `releaseChecklist`; schedule the next independent test.

## Deliverable

```markdown
# Security UAT: <app> <version> — <date>
Environment: <test URL> · Data: masked/synthetic · Build: <commit> · Basis: ASVS L2 / WSTG v4.2
| ID | WSTG/ASVS | Area | Role | Steps | Expected | Result | Tester |
|----|-----------|------|------|-------|----------|--------|--------|
| SEC-01 | WSTG-ATHZ-04 | IDOR | User | GET /api/orders/{otherUsersId} | 404, same as missing | | |
| SEC-02 | WSTG-ATHZ-03 | Escalation | User | POST /api/admin/users with user token | 403 | | |
| SEC-03 | WSTG-SESS-06 | Session | User | Log out, replay old cookie/token | 401 | | |
| SEC-04 | WSTG-BUSL-08 | Upload | User | Upload HTML renamed to .pdf | Rejected | | |
| SEC-05 | — | Export (19) | User | Export with ?userId=<other> | Caller's data only | | |
| SEC-06 | — | Erasure (17) | User | Request erasure, then search all stores | Restricted or erased per 17 | | |
**Findings:** <id, CVSS, ticket, status, retest date>
**Sign-off:** <name, role, date, accepted exceptions>
```

## Verify

- [ ] Sample 20 rows from the test environment: no real personal data.
- [ ] The plan has a column per role plus unauthenticated, and every case has a WSTG or ASVS id.
- [ ] Compare the route list (OpenAPI or router dump) with the plan: every id-taking endpoint has an IDOR case.
- [ ] The plan contains each class listed in the Rules.
- [ ] The plan contains the export, withdrawal, erasure and correction cases.
- [ ] The latest run sheet has all recorded fields filled for every case.
- [ ] Every finding from the last cycle has a CVSS score, owner, due date and retest result.
- [ ] Try a production deploy without the sign-off line: the pipeline refuses.
- [ ] The latest independent report is within D2's period and its remediation table was updated this quarter.

## Evidence for audit

- The test plan and the latest filled run sheet with sign-off.
- Independent reports and the remediation tracker with retest results.
- The release checklist and the deploy job showing the sign-off gate.
