# Control 17: Enable Delete Pipeline (erase personal data when the law says, after the one-year minimum, everywhere)

**DPDP:** Act s.8(7), s.8(8), s.12(3); Rules r.8(1)–(3), Third Schedule, Seventh Schedule. Official text: `../reference/dpdp-law.md`
**Type:** Feature
**Applies when:** Always (s.8(7) is not limited to a ground). Erasure on request (s.12(3)) covers data given with consent or under s.7(a). The inactivity section applies only to the Third Schedule classes.
**Bindings:** `erasureQueue`, `dataInventory`, `retentionSchedule`, `legalHoldRegister`, `processorNotifier`, `requestRegister`, `notifier`, `auditRecorder`, `alertSink`, `clockSource` (resolved in `.dpdp-kit/project-bindings.md`; shared names in `../reference/conventions.md`)
**Related controls:** 02 Capture consent, 03 Consent withdrawal, 04 Purpose restriction, 05 Remove unnecessary fields, 13 Enable CRUD logs, 15 Retain logs, 27 Document data flows, 31 Run a rights and grievance desk

## Requirement

What the law asks: unless a law requires retention, erase personal data when consent is withdrawn or when "it is reasonable to assume that the specified purpose is no longer being served", and cause processors to erase it (s.8(7)). On request, erase "unless retention of the same is necessary for the specified purpose or for compliance with any law" (s.12(3)). But keep personal data, traffic data and processing logs "for a minimum period of one year from the date of such processing" for the Seventh Schedule purposes, then erase them, even after account deletion (r.8(3), Case 1), and at the processor (Case 2). Large e-commerce, gaming and social media platforms also erase after three years of no contact, with 48 hours' warning (r.8(1)–(2)). Penalty: up to ₹50 crore (Schedule, item 7).
What the control means in the app: every trigger runs one pipeline. Per data class it stops use at once, keeps the data restricted while the minimum or a hold runs, then erases it everywhere, leaving a record with no personal data.

## Decide before building

Ask the user; do not guess. Record the answers in `.dpdp-kit/project-bindings.md` under "Decisions".
- **D1 Erasure method** — options: hard delete / irreversible anonymisation / per-subject key destruction. Default: hard delete; anonymisation only for named classes with a written re-identification test, because a reversible pseudonym is still personal data. Key destruction counts only if no backup or escrow copy of the key exists.
- **D2 Restricted state** — options: move to a restricted store / flag in place. Default: a restricted store readable only by a named role, because an in-place flag leaks through every query that forgets the filter.
- **D3 Retention ceilings and other laws** — the end-of-purpose point per class and any sector law (tax, RBI, IRDAI) that needs longer retention. Default: none assumed; each is `TBD — owner`, recorded per class in `retentionSchedule` with its legal basis.
- **D4 Backups** — options: let backups expire and replay erasures after restore / edit backups. Default: expire on a documented schedule no longer than the ceiling, and replay the erasure list after any restore.
- **D5 Processor instruction** — options: one instruction carrying the erase-after date / two instructions (restrict now, erase later). Default: two instructions through `processorNotifier`, each confirmed, because a processor cannot be trusted to keep a date for a year.
- **D6 Purge safety limit** — the count above which a scheduled run stops. Default: twice the trailing 30-day daily average, or 1,000, whichever is higher (policy).
- **D7 Inactivity erasure** — options: applies (name the class and user count) / does not apply. Default: does not apply unless the entity meets a Third Schedule threshold; recheck every year.
- **D8 Start of the one-year minimum** — options: last processing other than the r.8(3) retention itself / first collection / account deletion. Default: the first, because storage is processing (s.2(x)) and the year runs "from the date of such processing"; this is the kit's reading, `TBD — legal owner`.

## Rules

**Triggers**
- Personal data is erased when consent is withdrawn or the purpose is no longer served, unless a law requires retention; each trigger arrives as an `erasureQueue` job `{ subjectId, classIds, trigger, requestId? }` (from 03, 04, 05, 31) and never ends in a review queue or a flag alone. (s.8(7)(a))
- On a verified request for data given with consent or under s.7(a), the data is erased, except a class still needed for the specified purpose or by law, and each kept class has its reason recorded. (s.12(3))
- A request for data held only on another ground (for example s.7(i)) is refused through 31 with the reason and ground, unless the team chose to honour it; s.8(7) erasure at the purpose's end still applies. (s.12(3); see 31)
- Requests arrive from 31 with a `requestId`; 17 only calls `requestRegister.update` and `.close`, with a conventions outcome (`fulfilled`, or `partly_fulfilled` when a class is kept for the purpose, a hold or another law). (see 31)

**The one-year minimum**
- Before erasing a class, the pipeline computes its minimum as one year from the last processing of that class other than the r.8(3) retention itself (kit reading, D8), even after account deletion; processing logs: see 15. (r.8(3))
- Inside the minimum, all use stops at once and the class moves to the restricted state, used only for the Seventh Schedule purposes. (r.8(3))
- When the minimum and every hold have passed, the class is erased unless another law needs more; nothing is kept with no end date. (r.8(3))
- Consent records keep the period set in 02 (never under one year); this pipeline never shortens it. (see 02)

**Holds and processors**
- A hold in `legalHoldRegister` names one data class, a reason and an end date, and never blocks erasure of other classes. (s.8(7); policy)
- Each processor that received the class is told to restrict it now and to erase it only when the minimum ends (never sooner, Case 2), and each confirmation is recorded. (s.8(7)(b); r.8(3))

**Carrying it out**
- A soft-delete flag never counts as erasure; erasure covers every store `dataInventory` lists: databases, files with all versions, caches, search indexes, analytics and exports. (s.8(7))
- Backups expire per D4, and a restore replays the erasure list before the data is used. (policy)
- Each step writes an `auditRecorder` event with the canonical fields and no personal data. (see 13)
- A scheduled run stops and alerts when its count exceeds the D6 limit, supports a dry run, and is idempotent so it can resume. (policy)
- After erasing, the pipeline searches every `dataInventory` store for the subject; a failed store step or a leftover is retried, alerts to `alertSink`, and the job is not marked done. Files are removed only after the database commit. (s.8(7); policy)
- Database cascades, support tools and hand-run delete scripts MUST NOT erase personal data outside this pipeline; a one-off script needs a dry run, a second person's approval and an audit event. (policy)

**Inactivity erasure (Third Schedule classes only)**
- After three years without contact or use of rights (or from Rules commencement, whichever is later), the data is erased through the same pipeline, except what the person needs to access the account or stored virtual tokens. (r.8(1))
- The person is warned through `notifier` at least 48 hours before, and a login, contact or use of rights cancels the erasure. (r.8(2))

## Implementation steps

1. Fill `dataInventory` per data class (stores, copies, processors) and list soft deletes, cascades and delete scripts.
2. Fill `retentionSchedule` per class (purpose end, ceiling, other laws) and `legalHoldRegister` (class, reason, end date).
3. Consume `erasureQueue` jobs (03 withdrawal, 04 end of purpose, 05, 31 requests, inactivity) with `erase()`. Build the restricted state (D2), the `purgeDue()` job (time from `clockSource`, alerts to `alertSink`) and backups (D4).
4. Wire `processorNotifier` restrict and erase instructions with confirmations (D5). If D7 applies: track last contact, send the 48-hour warning through `notifier`, cancel on login.

## Correct pattern

```typescript
// Illustrative TypeScript: adapt to the host stack using the bindings.
async function erase({ subjectId, classIds, trigger, requestId }: ErasureJob) {   // one erasureQueue job
  const now = clockSource.now();
  if (requestId) await requestRegister.update(requestId, { status: "in_progress" });
  let keptForPurposeOrLaw = false;
  for (const cls of await dataInventory.classes(classIds)) {
    const minimumEnds = new Date(await cls.lastProcessedAt(subjectId));     // excludes r.8(3) storage (D8)
    minimumEnds.setUTCFullYear(minimumEnds.getUTCFullYear() + 1);            // r.8(3), from processing
    const hold = (await legalHoldRegister.activeFor(subjectId, cls.id, now))?.endsAt; // per class
    const needed = await retentionSchedule.neededUntil(subjectId, cls.id, trigger);  // purpose or other law
    if (hold || needed) keptForPurposeOrLaw = true;
    const keepUntil = [minimumEnds, hold, needed]
      .filter((d): d is Date => !!d).reduce((a, b) => (a > b ? a : b));
    if (keepUntil > now) {
      await cls.restrict(subjectId);                                         // stop all other use now
      await retentionSchedule.scheduleErasure(subjectId, cls.id, keepUntil);
      await processorNotifier.restrict(subjectId, cls.id, { eraseAfter: keepUntil });
    } else {
      await cls.eraseEverywhere(subjectId);                                  // all stores, versions, caches
      await processorNotifier.erase(subjectId, cls.id);                      // confirmation recorded
    }
    await auditRecorder.write({ eventType: keepUntil > now ? "data.restrict" : "data.erase",
      outcome: "success", actorId: "svc-erasure", actorType: "service", subjectId,
      resourceType: cls.id, requestId });                                    // no personal data
  }
  if (requestId) await requestRegister.close(requestId, keptForPurposeOrLaw ? "partly_fulfilled" : "fulfilled");
}
```

```typescript
async function purgeDue(dryRun: boolean) {
  const due = await retentionSchedule.dueErasures(clockSource.now());        // minimum and holds passed
  const limit = await retentionSchedule.safetyLimit();                       // D6
  if (due.length > limit) return alertSink.raise("erasure-abnormal-count", { count: due.length, limit }) // stop
    .then(() => ({ stopped: true, count: due.length }));                     // a person decides
  if (!dryRun) for (const d of due) await erase(d);   // d is an ErasureJob; idempotent
  return { stopped: false, count: due.length };
}
```

## Bad pattern

```typescript
async function erase(subjectId: string) {
  if (await legalHoldRegister.anyFor(subjectId)) return;      // BAD: one hold blocks every class
  for (const cls of await dataInventory.classesFor(subjectId)) {
    await cls.eraseEverywhere(subjectId);                     // BAD: inside the r.8(3) one-year minimum
    await processorNotifier.erase(subjectId, cls.id);         // BAD: processor must also keep one year
  }
}
```

## Verify

- [ ] Withdraw consent, and separately end a test purpose: use stops at once and each class is restricted or erased, never only flagged or queued for review.
- [ ] Submit an erasure request: data still needed for the purpose or by law is kept with a reason per class; the rest follows the pipeline; the `requestId` row from 31 closes as `fulfilled` or `partly_fulfilled`. A request for data held only under s.7(i) is refused through 31 with a reason.
- [ ] Delete a test account with data processed 30 days ago: it is restricted, not erased, erasure is scheduled one year from processing (Case 1), and normal app routes return none of it.
- [ ] Move the clock past the minimum: the class is erased from every store in `dataInventory`, including file versions, caches and the search index, and stays erased after a test backup restore and replay.
- [ ] Put a hold on one class: that class is kept to the hold's end date and the other classes are erased.
- [ ] The processor receives a restrict instruction now and an erase instruction only when the minimum ends; both confirmations are stored.
- [ ] Grep the audit events for the test person's name, email and phone: none are found.
- [ ] Erase a test person: consent records stay for the period set in 02.
- [ ] Make one store fail during erasure: the job retries, alerts and stays open; a forced database rollback leaves the files in place. A grep for `ON DELETE CASCADE` and `DELETE FROM` on personal-data tables finds only pipeline code.
- [ ] Seed a run above the D6 limit: it stops, erases nothing and alerts; an interrupted run resumes without errors.
- [ ] If D7 applies: a person inactive for three years is erased, except account-access and stored-token data; the warning goes out at least 48 hours before, and a login in that window cancels the erasure.

## Evidence for audit

- `dataInventory`, `retentionSchedule` per class, and `legalHoldRegister` entries with reasons and end dates.
- Sample audit events for restrict and erase (no personal data), and processor instructions with confirmations.
- Purge job configuration, a dry-run output, a safety-limit test alert, the backup expiry and replay procedure, and (if D7 applies) a sample 48-hour warning and a cancellation record.
