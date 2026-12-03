# Control 13: Enable CRUD Logs (a trustworthy record of who created, read, changed or deleted personal data)

**DPDP:** Act s.8(4), s.8(5); Rules r.6(1)(b), r.6(1)(c), r.8(3). See `../reference/dpdp-law.md`
**Also:** OWASP Logging Cheat Sheet; OWASP ASVS 5.0 V16 (security logging)
**Type:** Feature
**Applies when:** Always
**Bindings:** `auditRecorder`, `auditContext`, `clientAddressResolver`, `dataInventory`, `redactionFilter`, `alertSink`, `clockSource` (resolved in `.dpdp-kit/project-bindings.md`; shared names in `../reference/conventions.md`)
**Related controls:** 08 Unique IDs, 12 Rate Limits, 14 Failed Attempts, 15 Log Retention, 16 SIEM Forwarding, 17 Delete Pipeline, 18 User Corrections

## Requirement

What the law asks: r.6(1)(c) requires "visibility on the accessing of such personal data, through appropriate logs, monitoring and review, for enabling detection of unauthorised access, its investigation and remediation". r.6(1)(b) requires access control to computer resources. r.8(3) requires "logs of the processing" to be kept (see 15). These sit under the s.8(5) duty of reasonable security safeguards; failing it can cost up to ₹250 crore (Schedule, item 1).
What the control means in the app: Every create, read, update, delete and export of personal data, on every path, leaves one record with the canonical fields. The actor comes from the server, never the client. Records carry no personal values, cannot be written by the client, and a lost record raises an alert.

## Decide before building

Ask the user; do not guess. Record the answers in `.dpdp-kit/project-bindings.md` under "Decisions".
- **D1 Read granularity** — options: one record per record viewed / one per screen or query with filter and row count / both. Default: one record per single-record view or field reveal, and one per list, search or export with the filter, row count and the returned subjectIds (inline or as an `exportManifestId` pointing to a stored list), because 30 needs an affected set and it answers "who saw this person's data" (r.6(1)(c)) without one row per refresh.
- **D2 When a record cannot be written** — options: refuse the action (fail closed) everywhere / allow and alert (fail open) / fail closed for writes, deletes and exports, fail open with a buffer and alert for single reads. Default: the third, because a silent change is the worst case and blocking every read on a log outage hurts availability (r.6(1)(d)).
- **D3 Where the record is written** — options: same database transaction as the change / transactional outbox shipped later / separate store after commit. Default: same transaction or outbox, so a committed change always has its record; refused or rolled-back attempts are written separately.
- **D4 Actor for staff and jobs** — options: staff as `actorId` with the person as `subjectId`, jobs as `actorType: service` under their own ID (see 08) / the triggering user as actor for jobs. Default: the first, plus the triggering `requestId` for jobs, so every action traces to its origin.
- **D5 Client-reported events** — options: never / allow-listed events kept outside the audit trail and marked client-reported. Default: never in the audit trail; if product analytics needs them, a separate store, because the facts of a change must come from the server.
- **D6 `purposeId` on records** — options: required on every record / only where known. Default: required; jobs use the purpose registered for the job, because r.8(3) data may be used only for its listed purposes and the log is how you show it.

## Rules

**Coverage**
- Every create, update, delete, soft delete and restore of personal data MUST produce an audit record. (r.6(1)(c))
- Every read, list, search and export of personal data MUST produce an audit record at the D1 granularity; exports, lists and bulk reads carry the filter, row count and the returned subjectIds or an `exportManifestId` pointing to them. (r.6(1)(c))
- Every write path MUST be covered: ordinary saves, bulk and raw queries, scheduled jobs, imports and hand-run scripts. (r.6(1)(c))
- A refused, failed or rolled-back attempt to change personal data MUST leave a record with `outcome` `failure` or `denied`. (r.6(1)(c))
- Each class of personal data in `dataInventory` MUST be mapped to the audit events that cover it, and a new data class or write path MUST NOT ship without that mapping. (policy)
- A change to audit settings, or switching audit writing off, MUST itself produce a record and an alert. (OWASP)

**Content**
- Every record MUST carry the canonical fields from `../reference/conventions.md`: `eventId`, `eventType`, `outcome`, `actorId`, `actorType`, `subjectId`, `resourceType`, `resourceId`, `purposeId`, `requestId`, `sourceAddress`, `at`. (policy)
- An update record MUST list the names of the changed fields and MUST NOT hold old or new values. (policy)
- Records MUST NOT hold names, emails, phone numbers, tokens, passwords, OTPs or field values. (r.6(1)(a))
- `eventType` MUST come from the closed list in `../reference/conventions.md`; a new type is added there first. Failures use the base type with `outcome: failure` and a `failureCategory` (see 14). (policy)
- Free text in a record MUST be encoded and size-limited so that it cannot forge or split records. (OWASP)

**Actor and source**
- `actorId` MUST come from the server-side session or service credential and MUST NOT come from any value the client sends. (r.6(1)(c))
- `sourceAddress` MUST come from `clientAddressResolver` (trusted proxy hops only). (OWASP)
- A write with no actor MUST be recorded with `actorType: system` and `actorId` `unattributed`, and MUST raise an alert; this is the only use of `system`. Jobs are `service` under their own ID. (policy)
- The client MUST NOT be able to create, change or delete audit records through any endpoint. (r.6(1)(b))

**Failure**
- When a record cannot be written, the system MUST follow D2 and MUST raise an alert; a failure MUST NOT be silent. (OWASP)

Retention, integrity, clock sync and who may read the trail: see 15. Shipping to a separate store and alerts on silent sources: see 16. Records about erased people: see 08.

## Implementation steps

1. Inspect the project and report: every write and read path for personal data (ORM, raw SQL, jobs, imports, scripts), existing audit tables, how the actor and address are found, and how request context reaches async work. Resolve the bindings, then ask D1–D6.
2. Map each class in `dataInventory` to the events that cover it, using only the closed `eventType` list in conventions.
3. Build `auditContext` from the server session, `clientAddressResolver` and the request ID; carry it into jobs and async steps.
4. Build `auditRecorder` with the canonical fields, filling `eventId` and `at` (from `clockSource`) itself, changed-field names only, and `redactionFilter` on any free text.
5. Hook every write path (D3) and every read, list and export path (D1). Remove client-supplied actor fields.
6. Wire write failures to `alertSink` following D2.
7. Turn each Verify line into a test, then produce a compliance table: rule, status, file and line.

## Correct pattern

```typescript
// Illustrative TypeScript: adapt to the host stack using the bindings.
async function updateContact(db: Db, req: Req, subjectId: string, patch: ContactPatch) {
  const ctx = auditContext.fromRequest(req); // actorId from session; sourceAddress via clientAddressResolver
  try {
    await db.transaction(async (tx) => {
      const changed = await tx.contacts.update(subjectId, patch); // returns changed field names
      await auditRecorder.write(tx, {
        ...ctx, eventType: "data.update", outcome: "success",
        subjectId, resourceType: "contact", resourceId: subjectId,
        purposeId: "account-management", changedFields: changed,
      }); // same transaction (D3); no values; eventId and at filled by auditRecorder
    });
  } catch (err) {
    await auditRecorder.write({                                   // outside the rolled-back transaction
      ...ctx, eventType: "data.update", outcome: "failure", failureCategory: "write_failed", subjectId,
      resourceType: "contact", resourceId: subjectId, purposeId: "account-management",
    });
    alertSink.raise("audit.write-or-change-failed", { requestId: ctx.requestId });
    throw err; // writes fail closed (D2)
  }
}
```

## Bad pattern

```typescript
// The mistake people actually make, with a BAD: comment.
const actor = req.headers["x-user-id"];                      // BAD: caller chooses who they are
await db.query("UPDATE contacts SET phone = $1", [p]);       // BAD: raw write, no audit record
audit.insert({ actor, field: "phone", old: before.phone, new: p }); // BAD: personal values copied into logs
try { await audit.insert(rec); } catch { /* ignore */ }      // BAD: lost record, nobody told
return db.contacts.find(id);                                 // BAD: a read of personal data leaves no trace
```

## Verify

- [ ] Create, update, delete, soft delete and restore a test record of each class; each produces one record with all canonical fields.
- [ ] View a test record, run a search and an export; each produces a record (export and search with filter, row count and the subjectIds or an `exportManifestId` that resolves to them).
- [ ] A bulk update, a raw-query change, a scheduled job and an import each produce records with the right `actorType`; a change made after a queue or async step still carries the originating `actorId` and `requestId`.
- [ ] Force a rollback and send a request the user is not allowed to make; records with `outcome` `failure` / `denied` exist.
- [ ] Every class in `dataInventory` has mapped events; a grep for write calls finds none outside the mapped paths.
- [ ] Change an audit setting and switch audit writing off in a test build; a record and an alert appear.
- [ ] An update record lists changed field names; a query over audit records finds no test email, phone, name, token or OTP.
- [ ] An event with an `eventType` outside the closed list is rejected in a unit test.
- [ ] A value with a line break and a 10 000-character value are encoded and cut; no extra record appears.
- [ ] A request carrying `x-user-id` or an `actorId` in the body does not change the recorded actor.
- [ ] A forged `X-Forwarded-For` does not change `sourceAddress`.
- [ ] A scheduled job's change is recorded as `actorType: service` with the job's own ID; a write with no actor at all is recorded as `system` / `unattributed` and raises an alert.
- [ ] No endpoint lets a client create, change or delete an audit record (try POST, PUT, DELETE on every audit route).
- [ ] With the audit store down, a write is refused (D2), a single read follows D2, and an alert fires.

## Evidence for audit

- The map of data classes to audit events and the closed `eventType` list.
- Sample records (test data) for a create, update, delete, read, search and export.
- Test output for every Verify item, including the forged-actor and store-down tests.
- The alert rule for failed audit writes and one fired test alert.
- The answers to D1–D6 in `.dpdp-kit/project-bindings.md`.
