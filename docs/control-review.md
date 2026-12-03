# Control review: all 29 controls

> **Status (2026-12-03):** every finding below was fixed in the full rewrite (controls 01–32, shared conventions,
> law digest, lint). This file is kept as the record of the review that started it. Line numbers refer to the old
> files.

Date: 2026-12-03. Read-only review of `skill/controls/01–29`, checked against the official gazette text of the DPDP
Act 2023 and DPDP Rules 2025. Line numbers refer to the files as they stand on branch `dpdp-controls`.

Known issues that are left out of this review because they are tracked elsewhere: the dangling `R-`/`J-`/`AL-`
research IDs, the references to security-kit and the IIRM CSVs, and the missing controls for breach notice,
grievance desk, nomination and children (see `coverage-gaps.md`).

## Verdicts

| # | Control | Verdict | Most important fix |
|---|---|---|---|
| 01 | Privacy notice | Needs fixes | Rebuild the Content rules from Rule 3(a)/(b)/(c). Add Rule 9 (contact) and Rule 14(1) (how to make a request). |
| 02 | Capture consent | Needs fixes | Line 92 states 180 days as DPDP law; it is CERT-In. Rule 4 is already in force, so D16 is out of date. |
| 03 | Consent withdrawal | Needs fixes | Erasure after withdrawal must respect the Rule 8(3) one-year floor. D9 wrongly cites s.8(8). |
| 04 | Purpose restriction | Needs fixes | Line 14 gives the Third Schedule's "deemed ended" period to everyone; it only covers e-commerce, gaming and social media. Remove the rules duplicated from 01–03. |
| 05 | Remove unnecessary fields | **Major gaps** | Anchored on security (s.8(5)) instead of necessity: s.6(1), s.4, Rule 3(b)(i), s.8(7). Snapshot and column drops ignore the Rule 8(3) one-year floor. |
| 06 | SSO / MFA | Needs fixes | The account-linking default contradicts 11 (issuer+subject vs email). No session regeneration after MFA. |
| 07 | Role-based access | Good (minor) | Add a rule that list, search and export queries are scoped too. Shared accounts contradict 08. |
| 08 | Unique IDs only | **Major gaps** | D19 and line 100 delete personal data on erasure inside the Rule 8(3) one-year window. Line 82 bans email in any token, which breaks external OIDC ID tokens. |
| 09 | Auto logout | Needs fixes | Conflicts with 11: a server-side idle check vs self-contained tokens. HttpOnly is SHOULD, not MUST. No CSRF rule. |
| 10 | SQLi / XSS | Needs fixes | Line 46 is technically wrong (client-side parameterisation is fine). The CSP rule lets `unsafe-inline` through. The CSV-injection characters are wrong. |
| 11 | OAuth2 / tokens | Needs fixes | Decide the D3 token format jointly with 09. Line 102 (Authorization header only) contradicts D5 (cookies). |
| 12 | Rate limits | Needs fixes | **Bug:** a 429 only for known accounts reveals which accounts exist (lines 68, 138). `secondsLeft` is undefined (162). Hard-coded "five" disagrees with 06 and 29. |
| 13 | CRUD logs | Needs fixes | The Verify item at 239 is inverted. D18 offers 180 days, below the DPDP minimum. Rule 6(1)(c) wants reads logged; D1 makes this optional. |
| 14 | Failed attempts | Needs fixes | The 180-day option goes below the one-year floor. Line 65 contradicts D9. Field lists differ from 13 and 16. |
| 15 | Log retention | Needs fixes | Line 39 makes India-only storage an unconditional DPDP MUST; that requirement is CERT-In. Nobody owns the one-year floor for personal and traffic data. |
| 16 | Forward to SIEM | Needs fixes | Furthest from the template (Type should be Infra with a Deliverable). The erasure owner should be 15, not 17. A hosted SIEM as processor must also keep data for one year. |
| 17 | Delete pipeline | **Major gaps** | `erase()` (111–132) deletes immediately; there is no Rule 8(3) one-year floor and processors erase at once. The inactivity erasure with its 48-hour notice is missing. It still says the law was "unread". |
| 18 | User corrections | Needs fixes | "Not correctable" fields refuse s.12(2) requests. Rule 9 contact is missing from replies. The reviewer-ownership bug at 102. |
| 19 | Downloadable data | Needs fixes | No "processing activities" sheet (s.11(1)(a)). No s.11(2) exclusion for requests from authorities. 90 days is applied to access as if it were law. Re-authentication and CSV-injection guards are missing. |
| 20 | DPO details | Needs fixes | Add s.8(10). Rule 9 means **every** reply, including refusals. Rule 14(1) means-and-identifier block. |
| 21 | Secure SDLC | Needs fixes | Admin bypass of the gate is a weak default. Missing: workflow `permissions:`, threat modelling for PII changes, SBOM. |
| 22 | SAST | Needs fixes | `semgrep --config auto` is not reproducible; pin a ruleset or use `semgrep ci`. Block new findings vs all findings is inconsistent. Add IaC scanning. |
| 23 | Vulnerability scans | Needs fixes | ZAP baseline is passive, so it does not test injection. Volume mount and `runs-on` are missing. SBOM is promised but never produced. |
| 24 | Security UAT | Good (minor) | Cite OWASP WSTG/ASVS. Add test cases for the DPDP features (export IDOR, withdrawal, deletion). |
| 25 | TLS 1.2+ | Needs fixes | There is no cipher rule, and the nginx default allows non-forward-secret suites. Plaintext internal hops are the default. Use `sslmode=verify-full`. |
| 26 | Secrets | Needs fixes | Prefer OIDC or workload identity over stored secrets. `gitleaks detect` is deprecated. The binding name differs from 11 (`keyStore` vs `secretStore`). |
| 27 | Data flows | Needs fixes | Cross-border is not tied to s.16 / r.15, and there is no region column for stores. Add columns for legal ground, contract and child data. |
| 28 | Mask PII non-prod | Good (minor) | Deterministic masking needs a keyed HMAC whose key is thrown away. Files and the prod snapshot are not handled. Add an automated PII scan. |
| 29 | CAPTCHA | Needs fixes | The CAPTCHA provider is a processor/recipient, so it belongs in 27 and the notice. `action` is not checked. Binding name differs from 12. |

Totals: Good 3, Needs fixes 23, Major gaps 3 (05, 08, 17).

## Cross-cutting problems, in order of importance

1. **Rule 8(3) one-year floor ignored by erasure (legal).** Rule 8(3) says to keep personal data, traffic data and
   processing logs for at least one year from processing, even after account deletion (Illustration Case 1). The
   processor must do the same (Case 2). Controls 03, 05, 08 and 17 erase sooner. Nobody owns this floor for personal
   data. **Fix:** 17 owns it, and 03, 05 and 08 point to 17.
2. **CERT-In presented as DPDP law (legal).** "180 days within India" is a MUST in 02, 03, 04, 09, 10, 11, 12, 13
   and 14, and India-only storage is a MUST in 15. Both come from the CERT-In Directions of 28 Apr 2022, not DPDP.
   DPDP has no localisation duty for ordinary fiduciaries. **Fix:** label these as CERT-In and make them conditional
   in one place (15).
3. **Stale "law not read / TO VERIFY" banners.** 01–05, 13, 15, 17 and 18 still say Rules 3, 8, 9 and 14 and Act
   s.4–s.14 were not read. The official text now settles nearly all of them. Also note that Rule 4 has been in force
   since about 13 Nov 2026, and Rules 3 and 5–16 come into force on about 14 May 2027.
4. **Sibling controls contradict each other.** Build mode can't follow both sides of these:
   - Token format and revocation: 09 vs 11.
   - Account linking: 06 vs 11.
   - Token claims: 08 vs 11.
   - Shared accounts, and the same answer for missing vs forbidden: 07 vs 08.
   - Lockout and attempt numbers: 06 vs 12 vs 29.
   - Log retention owner: 13 vs 15 vs 16 vs 17 (they point at each other in a circle).
   - Binding names differ for the same thing:
     - `noticeStore` vs `noticeRegistry`;
     - `purposeCatalog` vs `purposeRegister`;
     - `captchaGuard` vs `captchaVerifier`;
     - `keyStore` vs `secretStore`;
     - the consent field is `answer`, `state` or `outcome` depending on the file.

   **Fix:** add one "owner" table to SKILL.md that names one owner per number and per rule, and rename the bindings
   to one name each.
5. **Kit-wide technical gaps (no control covers them).** CSRF; session-ID regeneration and fixation; password policy
   and breached-password check (NIST 800-63B); strict CSP; IPv6 /64 bucketing for rate limits.
6. **Length and two styles.** Controls 01–18 run 150–260 lines with about 20 decisions each, many of them research
   metadata (editions, which pages were read). Controls 19–29 run 65–95 lines. Cutting the R-tags, metadata decisions
   and duplicated rules would shrink 01–18 by 30–40% with no loss for Build mode.
7. **Verify does not cover every Rule.** This is common in 06, 07, 09, 20, 21, 24, 25, 26 and 28. Each Rule should
   have at least one Verify line.

## Suggested order of work

1. Legal fixes first, because they affect what teams build. These are items 1–3 above: the Rule 8(3) floor, the
   CERT-In labels, and the stale banners with the correct citations.
2. Real bugs in the example code: 12 (account enumeration, undefined variable), 13:239, 17 purge logic, 18:102,
   10:46/73/76.
3. Contradictions between siblings, plus the owner table in SKILL.md and the binding renames.
4. Major gaps 05, 08 and 17.
5. Add the kit-wide technical gaps (CSRF, session fixation, password policy) as rules inside 06, 09 and 10.
6. Trim 01–18 down to the 19–29 style, including the research-reference cleanup that is still waiting.
