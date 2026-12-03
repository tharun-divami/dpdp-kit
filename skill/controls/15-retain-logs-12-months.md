# Control 15: Retain Logs for 12 Months (keep processing and security logs for at least a year, protected, then erase them on schedule)

**DPDP:** Act s.8(5), s.8(7); Rules r.6(1)(b), r.6(1)(c), r.6(1)(e), r.6(1)(f), r.8(3), Seventh Schedule. See `../reference/dpdp-law.md`
**Also:** CERT-In Directions of 28 Apr 2022, directions (i) and (iv) (not DPDP); NIST SP 800-92; OWASP Logging Cheat Sheet
**Type:** Infra
**Applies when:** Always
**Bindings:** `logInventory`, `retentionSchedule`, `legalHoldRegister`, `recipientRegister`, `logExpiryJob`, `logIntegrity`, `auditRecorder`, `alertSink`, `clockSource` (resolved in `.dpdp-kit/project-bindings.md`; shared names in `../reference/conventions.md`)
**Related controls:** 13 CRUD Logs, 14 Failed Attempts, 16 SIEM Forwarding, 17 Delete Pipeline, 27 Data Flows

## Requirement

What the law asks: r.8(3) says the fiduciary "shall retain ... such personal data, associated traffic data and other logs of the processing for a minimum period of one year from the date of such processing", for the Seventh Schedule purposes, "after which" it shall "cause such personal data and logs to be erased" unless another law needs them longer. This holds even after the account is deleted (Illustration Case 1) and at processors (Case 2). r.6(1)(e) also keeps logs for one year to detect, investigate and remediate unauthorised access. Separately, the CERT-In Directions (not DPDP) keep ICT system logs for a rolling 180 days within Indian jurisdiction, with clocks synchronised to NIC or NPL time.
What the control means in the app: Every log store is listed with a period that is at least one year from the processing it records, a ceiling after which it is erased, and an owner. The period is enforced by configuration, not only written down. Logs cannot be changed or removed early, tampering is detectable, and only named roles can read them. A scheduled job erases expired logs everywhere, skips legal holds and records what it did. This control owns log periods. Personal data kept under r.8(3): see 17.

## Decide before building

Ask the user; do not guess. Record the answers in `.dpdp-kit/project-bindings.md` under "Decisions".
- **D1 Ceiling after the one-year minimum** — options: erase at the minimum plus the expiry job's interval / a longer period required by another law (for example RBI, IRDAI, SEBI), named with its basis. Default: the minimum plus the job interval, because r.8(3) says erase after the year "unless further retention is required" by law; any longer ceiling is `TBD — legal owner` and must cite that law.
- **D2 Does CERT-In apply?** — options: yes / no, with the reason recorded. Default: yes, because the Directions cover service providers, intermediaries, data centres, body corporates and government bodies, which includes most companies operating in India.
- **D3 Logs in scope** — options: audit and security logs only / every log that records processing of personal data (audit, security events, access and request logs, processor logs) / everything. Default: the second, because r.8(3) covers "logs of the processing"; pure metrics with no personal data may follow a shorter policy period.
- **D4 Storage tiers** — options: one searchable store for the full period / searchable for a window, then archive. Default: searchable for 90 days, then archive with a stated retrieval time (policy), because cost grows with search volume and investigations mostly look at recent data.
- **D5 Integrity method** — options: append-only permissions plus signed per-batch digests / write-once (object lock) storage / both. Default: append-only plus signed digests, because it works on any store; add object lock where the platform offers it.
- **D6 Disposal method** — options: drop whole time partitions or archive objects / delete rows / destroy per-period encryption keys. Default: drop partitions and use storage lifecycle rules, because row deletion leaves copies and misses archives. Key destruction counts as erasure only if no backup or escrow copy of the key exists.

## Rules

**Periods**
- Every store that holds logs (app, database audit tables, cloud log service, files, archives, backups, SIEM, processors) MUST be in `logInventory` with content, owner, location and period. (r.6(1)(c))
- Each log type MUST have a row in `retentionSchedule` with minimum, ceiling (D1), basis and owner. (r.8(3))
- Logs of processing MUST be kept for at least one year from the date of the processing they record, including after the person's account is deleted. (r.8(3))
- Processors that hold logs of processing done for the product MUST keep them for at least one year, under a contract clause, and erase them after. (r.8(3))
- After the ceiling, logs MUST be erased from every copy, including archives, backups and the SIEM, unless another law or a legal hold requires more. (r.8(3))
- While retained, logs MUST be used only for security investigation and the Seventh Schedule purposes, not for analytics or marketing. (r.8(3))
- Where D2 says CERT-In applies, ICT system logs MUST also be kept for a rolling 180 days with a copy within Indian jurisdiction. (CERT-In)
- The period configured in each store MUST equal the `retentionSchedule` value; a store with no setting counts as non-compliant. (policy)
- Local log files MUST rotate by time and size, and a rotated file MUST reach the central store before it is removed from the host. (NIST 800-92)
- `logInventory`, `retentionSchedule` and open holds MUST be reviewed at least yearly and whenever a log store is added. (policy)

**Protection**
- The application and ordinary users MUST NOT be able to update or delete retained logs; no cascade, reset or cleanup action may remove them. (r.6(1)(b))
- Alteration or removal of a log record MUST be detectable through `logIntegrity` (D5). (NIST 800-92)
- Only named roles MUST be able to read retained logs, and every read MUST itself be recorded through `auditRecorder`; nobody is the only reviewer of logs of their own actions. (r.6(1)(b))
- A change to a retention setting or a hold MUST be made by a named administrator and recorded. (policy)

**Clock and capacity**
- Log times MUST be UTC with milliseconds from `clockSource`, synchronised to NIC or NPL NTP servers where D2 says CERT-In applies. (CERT-In)
- Storage at 80 percent and failed log writes MUST raise an alert; logging MUST NOT stop silently. (policy; OWASP)

**Expiry**
- Expired logs MUST be erased only by `logExpiryJob` on a schedule, never by hand, and the job MUST skip anything in `legalHoldRegister`. (policy)
- Each run MUST write a disposal record: date, store, time range, count, method. (policy)

## Implementation steps

1. Inspect the project and its infrastructure; list every log store in `logInventory`, including processors from `recipientRegister`. Resolve the bindings, then ask D1–D6.
2. Fill `retentionSchedule` per log type (D1, D3), marking the ceiling `TBD — owner` if not decided.
3. Apply the period in each store (cloud retention setting, rotation, partitions, lifecycle rules) and record the applied value beside the documented one.
4. Set up tiers (D4) and integrity (D5) with `logIntegrity`; remove update and delete rights from the application account.
5. Restrict read access to named roles and record reads through `auditRecorder`.
6. Configure clock sync on every host from `clockSource` and alerts on drift, capacity and failed writes to `alertSink`.
7. Build `logExpiryJob` (D6) with the `legalHoldRegister` check and disposal records; test it on dated sample data.
8. Add the retention and erasure clause to each processor contract in `recipientRegister`; if D2 is yes, configure the 180-day India copy.

## Deliverable

A retention register, applied settings, an expiry job and its disposal records, in `.dpdp-kit/log-retention.yaml`:

```yaml
log_types:
  - type: audit            # from 13
    stores: [app-db.audit_events, siem]
    minimum: "1 year from processing"   # r.8(3)
    ceiling: "minimum + job interval"   # D1; longer only with a named law
    cert_in_india_copy: true            # D2
    searchable_days: 90                 # D4
    integrity: append-only + signed digest   # D5
    readers: [security-admin, auditor]
    owner: <role>
processors:
  - name: <processor>
    contract_clause: "keep logs ≥ 1 year, erase after, confirm"
disposal_records:
  - { date: <date>, store: <name>, range: <from–to>, count: <n>, method: partition-drop }
```

## Verify

- [ ] Every store found in code and infrastructure is in `logInventory`, and every processor in `recipientRegister` that holds logs is listed.
- [ ] Each log type has minimum, ceiling, basis and owner in `retentionSchedule`.
- [ ] The oldest entry in each store is at least one year old, or the store is younger than a year.
- [ ] Delete a test account; its processing logs are still present and readable by an auditor role.
- [ ] Each processor contract has the retention and erasure clause.
- [ ] Entries older than the ceiling are gone from the live store, archive, backups and SIEM after the job runs.
- [ ] Access to retained logs by an analytics or marketing role is refused.
- [ ] If D2 is yes, a log entry from 179 days ago is present in the India-region copy.
- [ ] Each store's applied setting equals the register value (export of the setting attached).
- [ ] The application database account gets "permission denied" on UPDATE and DELETE of a log row; a reset or cascade leaves log rows intact.
- [ ] Changing one archived log record or digest is detected by the integrity check.
- [ ] A user without a named role is refused when reading the logs; a permitted read creates a record; the review roster shows a second reviewer for each log reader's own actions.
- [ ] Changing a retention setting without the admin role is refused; with it, a record is written.
- [ ] Timestamps are UTC with milliseconds; host clocks agree within the documented drift.
- [ ] Replace a host after a rotation: its rotated files are already in the central store. The last yearly review is dated, and a store added since appears in `logInventory`.
- [ ] If D6 uses key destruction, the key management record shows no backup or escrow copy of destroyed keys.
- [ ] A storage-full test and a forced write failure each raise an alert, and logging continues.
- [ ] An entry just inside the period survives the job, one just outside is erased, one under hold is skipped, and a disposal record is written.

## Evidence for audit

- `logInventory` and `retentionSchedule`, with owners and review dates.
- Exports of the applied retention setting in each store.
- The oldest retained entry per store, and the deleted-account test result.
- Integrity configuration and the tamper-detection test result.
- Expiry job configuration, test output, disposal records and the hold register.
- Processor contract clauses; if CERT-In applies, the India-region copy configuration.
- The answers to D1–D6 in `.dpdp-kit/project-bindings.md`.
