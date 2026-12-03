# DPDP coverage: does the kit cover every application-level obligation?

Checked on 2026-12-02 against the official gazette text of the DPDP Act 2023 and the DPDP Rules 2025. The provision
summaries are in `skill/reference/dpdp-law.md`.

The original 29 controls followed the rows of a common DPDP application checklist. Whatever that checklist left
out, the kit left out too. This file maps each obligation to the control that now covers it.

## Scope

Controls 01–32 cover the **application and its delivery pipeline**. Database-side controls (TDE, encrypted backups,
restore tests and DR, DBA access, DB audit logs, network exposure, vendor DPDP clauses for DB vendors) are in
`skill/controls/db/` (DB-01 to DB-28). Infrastructure and organisational items stay outside the kit, and Assess mode
reports them as "Not verifiable":
- server and endpoint encryption;
- network segmentation and PAM;
- the 72-hour Board breach workflow;
- vendor contracts in general.

## Coverage map

| Obligation | Source | Control |
|---|---|---|
| Notice before or with consent, its contents | s.5, r.3 | 01 |
| Valid consent, proof of consent, Consent Managers | s.6(1)–(3), (7)–(10), r.4 | 02 |
| Withdrawal as easy as giving consent; stop processing, including at processors | s.6(4)–(6) | 03 |
| Purpose limitation; legitimate uses and objection to s.7(a) | s.4, s.7 | 04 |
| Data minimisation; field-level encryption of high-risk fields | s.6(1), r.3(b)(i), r.6(1)(a) | 05 |
| Access control to computer resources | r.6(1)(b) | 06, 07, 08, 09, 11 |
| Injection, XSS and CSRF safeguards | s.8(5) | 10 |
| Throttling and lockout | s.8(5), r.6(1)(b) | 12, 29 |
| Logs, monitoring and review of access | r.6(1)(c) | 13, 14, 16 |
| Keep logs, personal data and traffic data for at least 1 year | r.6(1)(e), r.8(3) | 15 (logs), 17 (personal data) |
| Erasure on withdrawal, at end of purpose or on request; processors erase too | s.8(7), s.12(3) | 17 |
| Inactivity erasure with a 48-hour warning (large e-commerce, gaming and social media only) | s.8(8), r.8(1)–(2), Third Schedule | 17 (conditional) |
| Correction, completion and updating; accuracy | s.12(1)–(2), s.8(3) | 18 |
| Right to access: summary of data and the list of parties it was shared with | s.11 | 19 |
| Published contact; the contact in every rights response | s.8(9), r.9 | 20 |
| Technical and organisational measures (SDLC, SAST, scans, UAT) | s.8(4), r.6(1)(g) | 21–24 |
| Encryption in transit | r.6(1)(a) | 25 |
| Secrets | r.6(1)(a)–(b) | 26 |
| Recipient and processor register; transfers outside India | s.8(1)–(2), s.16, r.15 | 27 |
| No real personal data outside production | r.6(1)(a) | 28 |
| **Breach notice to each affected user** | s.8(6), r.7(1) | **30 (new)** |
| **Grievance desk (period of at most 90 days published), how to make a request, nomination** | s.8(10), s.13, s.14, r.14 | **31 (new)** |
| **Children: verifiable parental consent; no tracking or targeted ads. Guardians of persons with disability** | s.9, r.10–r.12, Fourth Schedule | **32 (new; N/A if no users under 18)** |
| Duties of a Significant Data Fiduciary (DPIA, audit, algorithm checks, localisation) | s.10, r.13 | Out of scope until the government notifies the fiduciary |

## Owned by the DB and infrastructure checklists

These obligations are real, but they are met outside the application:
- encryption at rest (TDE, disk);
- backups and continuity (r.6(1)(d));
- processor contract clauses (s.8(2), r.6(1)(f));
- the Board's 72-hour breach report (r.7(2));
- the CERT-In 6-hour incident report.

The application controls refer to them where they depend on them. For example, 30 supplies the affected-user list
and a report of the notices sent for the Board report.
