# Project Bindings: IIRM (new-insurance-wellness-hub)

Reference implementation for each generic control in `dpdp-controls`. Write "none — build it" where missing.
Control numbers = row order in `DPDP_Application.csv`. Verified against code on branch `develop-ibp`, 2026-11-26,
unless marked "not verified". Environment state (flags, cloud console settings) is not visible from the repo.

## 19 Provide downloadable data

| Binding | Use in this repo |
|---|---|
| `callerIdentity` | `readEmployeeClaims(req)` in `apps/services/ibp-service/src/app/consent/consent-caller.util.ts` (gateway AuthGuard verifies signature; refuses HR scope) |
| `personalDataSources` | `PolicyEnrollmentEmployee`, `PolicyEnrollmentDependent` (withDeleted), `policy_enrollment_employee_policy_map` |
| `sharedWithSources` | insurer, tpa, `claim_form_extraction`, `company_portal_configuration.cc_email_addresses`, `company.mail_service_type` |
| `requestRegister` | none — build it. Today only an audit row is written: `AuditHistoryService.createAuditLog`, `REVEALED`, type `TRACE` |
| `privacyNotice` | Strapi `manage-consent/notice` component; no "download your data" line found |
| `fileBuilder` | ExcelJS + `styleReportHeaderRow` from `service-lib/.../file-management.utils.ts` |
| `selfServicePage` | `apps/ui/ibp/src/app/components/DownloadMyDataSection` on `ProfilePage`, behind `FF_IBP_DATA_EXPORT` (default off) |

Reference code: `apps/services/ibp-service/src/app/data-export/`. Service tests 4/4 pass (2026-11-26); no controller tests.
Decisions: scope = profile, dependants (incl. removed), enrolments, recipients · xlsx, two sheets · synchronous base64 · audit failure logged, not blocking.
Gaps: no request register; no `Cache-Control: no-store` (pattern in `policy-service/.../secure-download.controller.ts`); rate limit only if a `RateLimitRule` exists (not verified); privacy notice line missing; DPO contact not in the file; flag value per environment unknown.

## 20 Show DPO details

| Binding | Use in this repo |
|---|---|
| `contactSource` | Strapi `company-template/contact-matrix.json` → `dpoContacts` (per company) |
| `contactDisplayPages` | IBP `pages/ContactMatrix` renders "DPO Contacts" (signed-in only); `ManageConsent` says "contact our Grievance Officer" without contact details |
| `rightsResponseTemplates` | none — contact not included in rights responses (e.g. data export) |
| `grievanceChannel` | not found as a tracked channel |

Gaps: no public (pre-login) display; empty unless each company fills it in; no grievance response period shown.

## 21 Secure SDLC

| Binding | Use in this repo |
|---|---|
| `ciSystem` | Jenkins: `devops/Jenkinsfiles/` (12 environment pipelines + `Jenkinsfile-Security-Scan` + `Jenkinsfile-db`); GitHub Actions: `.github/workflows/pr-validation.yml` |
| `prTemplate` / PR checks | `pr-validation.yml` checks PR title, description, labels, and runs `scripts/check-pii-sql.mjs` (PII-column SQL guard) |
| `preCommitHooks` | `.husky/pre-commit` has `npx lint-staged` commented out; `commit-msg` hook present |
| `branchProtection` | not visible in repo — verify in GitHub settings |
| `securityGate` | none — no required test/SAST/SCA/secret-scan job on PRs |

## 22 Enable SAST

| Binding | Use in this repo |
|---|---|
| `sastTool` | SonarQube (stage live only in `Jenkinsfile-Frontend-dev`; commented out in the other 11) and FlyingDuck (`Jenkinsfile-Security-Scan`, image `flyingduckio/duckdefender:latest`) |
| `findingTracker` | none — 9-Sep-2026 report: SAST 63 findings, all "No ticket created" |

Reports: `docs/IIRM-4990_Flyingduck/` (12, 15, 19, 24 June and 9 Sep 2026). Scan trigger/schedule not visible in the Jenkinsfile.

## 23 App vulnerability scans

| Binding | Use in this repo |
|---|---|
| `scaTool` | FlyingDuck SBOM/SCA (9-Sep-2026: 3,402 packages, 47 vulnerable, 94 SCA findings, 1 critical) |
| `containerScanTool` | none found |
| `dastTool` | none automated; see control 24 for manual testing |
| `scanSchedule` | none found; no Dependabot/Renovate config |

## 24 Security UAT

| Binding | Use in this repo |
|---|---|
| `pentestReports` | Kalkin VAPT L1 gray-box, 9-Jul to 16-Sep-2026, 16 findings (3 high), all open at report time: `docs/IIRM-4990_Flyingduck/Report_9-Sep-2026/` |
| internal live test | `Report_19-June-2026/Live-App-Security-Validation-2026-06-22.md` (black-box; found a critical IDOR) |
| `securityTestPlan` / `releaseChecklist` | none found — no per-release security test plan or sign-off |

Remediation status of VAPT findings: not verified.

## 25 Enforce TLS 1.2+

| Binding | Use in this repo |
|---|---|
| `edgeTls` | CloudFront; minimum protocol / security policy NOT in repo — verify in AWS console |
| `hstsSource` | `infra/cloudfront/security-headers-function.js` (HSTS max-age=31536000; includeSubDomains) |
| `dbTls` | `service-lib/src/lib/database/typeorm.config.ts`, `config-service/.../config-typeorm.config.ts`, `strapi-cms-service/config/database.ts`, `migration-datasource.service.ts`: `rejectUnauthorized: true` when SSL flag on |
| `outboundHttpClient` | `document-service/.../external-app.service.ts`: `rejectUnauthorized: isProduction` (verification off outside production) |

## 26 Store secrets securely

| Binding | Use in this repo |
|---|---|
| `secretStore` / `secretLoader` | AWS Secrets Manager via `service-lib/src/lib/utils/secret-resolver.util.ts` (5-min cache); used for TPA / external-app credentials only |
| runtime env | most secrets (DB, JWT, API keys) in `.env` files (gitignored via `.gitignore:150`) |
| `ciSecretStore` | not used for: FlyingDuck API key (literal in `Jenkinsfile-Security-Scan`) and Google Chat webhook URLs (literal in 12 Jenkinsfiles), all marked `fd_secret_ignore` to hide them from the scanner |
| `secretScanner` | FlyingDuck secrets scan (12-Jun-2026: 13 findings; 9-Sep-2026: 0, with ignore markers in place) |

Action: move these to Jenkins credentials and rotate them.

## 27 Document flows

| Binding | Use in this repo |
|---|---|
| `flowMapLocation` | none — no app-wide personal-data flow map |
| partial sources | `docs/Micro_Services_Architecture/00-IIRM-Micro-Services.md`, `docs/implementation/ibp-service/hr-analytics/hr-analytics-dashboard-data-flow.md`; data-export "Shared with" logic lists insurer, TPA, employer HR/CC, Azure OpenAI, SendGrid |

## 28 Mask PII (no prod data in UAT)

| Binding | Use in this repo |
|---|---|
| `nonProdEnvironments` | dev, UAT, pre-prod (Jenkins pipelines per environment) |
| `maskingTool` / `refreshProcedure` | none found |
| hint | `DPDP-CHECKLIST.md` notes the dev DB is named `iirm_cust_ref_anon` — suggests anonymisation; not verified |

Note: `DPDP-APP-CONTROLS-CHECK.md` row 25 assessed runtime response masking (`FF_FIELD_MASKING_EXPERIMENTAL`), which is a different concern from this control.

## 29 Add CAPTCHA

| Binding | Use in this repo |
|---|---|
| `captchaVerifier` | `service-lib/src/lib/captcha/method-captcha.guard.ts` on `@divami-labs/nestjs-captcha`; used in auth-service email-otp, phone-otp, simple-auth; ibp company-employee; org-service employee |
| `captchaPolicy` | `service-lib/src/lib/captcha/captcha-policy.ts`: per-company, per-login-method, opt-out, fails closed; SSO methods excluded |
| kill switch | `ENABLE_CAPTCHA` / `VITE_ENABLE_CAPTCHA` env switches (TRD section 8) |
| design doc | `docs/implementation/ibp-service/captcha-per-login-method/trd.md` |

Gaps: production switch values not verified; the Kalkin VAPT (Sep 2026) reported "No CAPTCHA" on login/profile/support, so the support form and post-VAPT coverage need retesting.
