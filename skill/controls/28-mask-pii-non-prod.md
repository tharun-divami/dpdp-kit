# Control 28: Mask PII Outside Production (no real personal data in dev, test, UAT or demo)

**DPDP:** Act s.8(5); Rules r.6(1)(a) "obfuscation, masking", r.6(1)(b), r.6(1)(g)
**Also:** NIST SP 800-188 (de-identification); ISO/IEC 20889; OWASP ASVS 5.0 V14 (data protection)
**Type:** Process (data handling for non-production environments)
**Applies when:** Always.
**Bindings:** `nonProdEnvironments`, `dataInventory`, `maskingTool`, `seedDataSource`, `refreshProcedure`, `piiScanner`, `secretStore`
**Related controls:** 23 Vulnerability scans, 24 Security UAT, 26 Secrets, 27 Data-flow map. On-screen masking for users is not this control (see 05).

## Requirement

What the law asks: "reasonable security safeguards to prevent personal data breach" (s.8(5)), including "securing of
personal data through encryption, obfuscation, masking" (r.6(1)(a)), access control (r.6(1)(b)) and effective
organisational measures (r.6(1)(g)).
What the control means in the app: dev, QA, UAT, demo and pre-prod hold no real personal data. They use synthetic
data, or a copy of production that was irreversibly masked inside the production boundary before it moved. An
environment that must hold real data is treated as production for every control.

## Decide before building

Ask the user; do not guess. Record the answers in `.dpdp-kit/project-bindings.md` under "Decisions".
- **D1 Synthetic or masked copy** — Default: synthetic seed data (`seedDataSource`) for dev and QA; a masked copy only for pre-prod performance or migration tests, because synthetic data cannot leak anyone.
- **D2 Who approves a masked refresh** — Default: the data owner, per refresh; pre-prod only.
- **D3 Real data in a non-prod environment** — options: never / allowed as a recorded exception. Default: never; if the business insists (for example client acceptance on live data), that environment gets production access control, logging and retention, and the exception is recorded with an owner and end date.
- **D4 Sample size for checks** — Default: 20 random rows per personal-data table per refresh (policy).

## Rules

- A raw production dump or snapshot is never restored into a non-production environment. (r.6(1)(a))
- Masking runs inside the production boundary; only the masked output leaves it. (r.6(1)(a))
- The unmasked working copy inside production is deleted as soon as masking finishes. (s.8(5))
- Every personal-data field listed in `dataInventory` (27) is masked: names, emails, phones, dates of birth, government IDs, addresses, bank details, health data, free text, uploaded files. (r.6(1)(a))
- Masking is irreversible: deterministic values use a keyed HMAC whose key is generated per run and thrown away; never a plain hash, base64 or reversible encryption. (NIST SP 800-188)
- Masked values keep format and referential integrity (same input → same output across tables, valid email and phone formats). (policy)
- Quasi-identifiers are generalised (birth date to year, pin code to district) so rows cannot be re-linked. (NIST SP 800-188)
- Free text and uploaded files are replaced with placeholders, not partly masked. (r.6(1)(a))
- Non-production uses its own encryption keys and secrets; production keys never leave production. (see 26)
- Non-production integrations point at vendor sandboxes; mail and SMS go to a sink or an allow-list of test addresses. (s.8(5))
- Non-production logs, backups, analytics and test fixtures follow the same rules; no real data in fixtures, screenshots or bug reports. (r.6(1)(g))
- `piiScanner` runs after every refresh and weekly, looking for real-looking IDs, phone numbers and email domains. (policy)
- Each refresh is recorded: date, source, masking version, approver, row counts, sample check result. (policy)

## Implementation steps

1. List `nonProdEnvironments` and how each was filled; check DB names, refresh scripts, buckets and backups.
2. Take the field list from `dataInventory` (27); mark fields needing format-preserving masking.
3. Settle D1–D4. Build `seedDataSource` (factories) for dev and QA.
4. Configure `maskingTool` (SQL job, PostgreSQL Anonymizer, a commercial tool) to run inside production.
5. Write `refreshProcedure`: snapshot → mask → delete unmasked copy → move → re-encrypt with non-prod keys from `secretStore` → scan → record.
6. Point integrations at sandboxes; set the mail and SMS sink; schedule `piiScanner`.

## Deliverable

```sql
-- PostgreSQL (shape): runs on a restored snapshot INSIDE production. :mask_key is random per run, never stored.
CREATE EXTENSION IF NOT EXISTS pgcrypto;
UPDATE users SET
  full_name = 'User ' || id,
  email     = 'u' || left(encode(hmac(lower(email), :'mask_key', 'sha256'), 'hex'), 16) || '@example.test',
  phone     = '9' || lpad((id % 1000000000)::text, 9, '0'),
  dob       = make_date(extract(year FROM dob)::int, 1, 1),        -- generalise to year
  gov_id    = NULL,
  pincode   = left(pincode, 3) || '000';
UPDATE tickets SET body = '[masked text]';
UPDATE documents SET storage_key = 'placeholders/sample.pdf';        -- files replaced, not copied
```

```markdown
# Non-production data refresh record
| Date | Source snapshot | Masking version | Approver | Tables / rows | Unmasked copy deleted at | Scan result | Sample check (20 rows) | Done by |
```

## Verify

- [ ] Refresh scripts contain no restore of a raw production snapshot into a non-prod account.
- [ ] The masking job's run location is the production account; the refresh record shows the unmasked copy deleted.
- [ ] Sample 20 rows per personal-data table in each environment: no real-looking values.
- [ ] Every field marked personal in `dataInventory` is covered by the masking config.
- [ ] Grep the masking script: no `md5(`, `sha256(` without key, `encode(...,'base64')` or reversible encryption.
- [ ] Join tests and form validators pass on masked data.
- [ ] Birth dates are year-only and pin codes are truncated in masked data.
- [ ] Open 5 random uploaded files in non-prod: all are placeholders.
- [ ] Non-prod key ids and secret hashes differ from production.
- [ ] Trigger a password-reset email in non-prod: it lands in the sink.
- [ ] Grep test fixtures for real email domains, 10-digit mobiles and 12-digit ID numbers: none.
- [ ] The latest `piiScanner` run is within a week with zero hits, or each hit has a ticket.
- [ ] Every refresh in the last year has a complete record with an approver.

## Evidence for audit

- Masking config with version; the list of environments and whether each holds synthetic or masked data.
- Refresh records with scan and sample results.
- `piiScanner` reports.
