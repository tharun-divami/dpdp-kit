# Control 02: Capture Consent (ask for a free, specific, purpose-level yes inside the product and keep proof that cannot be quietly changed)

**DPDP:** Act s.6(1)–(3), s.6(7)–(10); Rules r.4 and First Schedule (Consent Managers; r.4 in force Nov 2026, s.6(7)–(9) by separate notification). Parent and guardian checks (s.9, r.10, r.11): see 32.
**Also:** OWASP ASVS 5.0 (server-side decisions, business-logic flow); WCAG 2.2 AA.
**Type:** Feature
**Applies when:** Any processing relies on consent (s.6) rather than only on a legitimate use (s.7)
**Bindings:** `consentStore`, `noticeRegistry`, `purposeRegister`, `subjectProfile`, `authorizationGuard`, `contactSource`, `guardianVerifier`, `consentManagerGateway`, `auditRecorder`, `alertSink`, `clockSource` (resolved in `.dpdp-kit/project-bindings.md`; shared names in `../reference/conventions.md`)
**Related controls:** 01 Privacy Notice, 03 Consent Withdrawal, 04 Purpose Restriction, 05 Remove Unnecessary Fields, 07 Role-Based Access, 13 CRUD Logs, 15 Log Retention, 32 Children's Data

## Requirement

What the law asks: consent "shall be free, specific, informed, unconditional and unambiguous with a clear affirmative action", for the specified purpose, and "limited to such personal data as is necessary" (s.6(1)). Any part that infringes the law, such as waiving the right to complain, is invalid (s.6(2)). The request is in clear plain language, with the option to access it in English or any Eighth Schedule language, and gives the DPO or authorised contact (s.6(3)). A person may give, manage and withdraw consent through a Consent Manager registered with the Board (s.6(7), s.6(9), r.4); check the MeitY commencement notification for those sections. When consent is the basis, the fiduciary must prove that notice was given and consent obtained (s.6(10)). Consent from a parent (r.10) or a lawful guardian of a person with disability (r.11) is verified first; 32 owns that check.
What the control means in the app: each consent-based purpose has its own unticked item, shown after the notice (01). Every decision is an append-only `consentStore` row bound to the exact notice text, filled by the server. The server decides whether consent exists; no record means no consent.

## Decide before building

Ask the user; do not guess. Record the answers in `.dpdp-kit/project-bindings.md` under "Decisions".
- **D1 Grain of an item** — options: per purpose / per purpose and channel (email, SMS, push). Default: per purpose and channel, because people choose differently per channel and s.6(1) asks for "specific".
- **D2 Tamper evidence** — options: database rules that block update and delete / plus a hash chain / plus a daily copy to a separate store. Default: database rules plus a hash chain, because code-only protection leaves alteration undetectable.
- **D3 Retention of consent records** — options: while consent is the basis plus a legal limitation period / fixed years. Default: while the basis lasts plus a period counsel sets, `TBD — owner`, never shorter than one year (r.8(3), see 15 and 17).
- **D4 "Skip" or no answer** — options: store `denied` / store nothing and ask later. Default: store nothing and ask again after a set interval, because silence is not consent and a `denied` the person never gave misstates them.
- **D5 Expiry** — options: never / re-ask after an interval per purpose. Default: never, unless a purpose owner sets one; an expiry writes `state: expired`.
- **D6 Assisted capture** (staff, call centre, guardian) — options: not allowed / allowed with the actor recorded. Default: allowed only for a verified guardian or a recorded assisted channel, marked as proxy, because a silent proxy yes is not the person's act.
- **D7 Consent Manager intake** — options: none / accept grants and withdrawals from registered Consent Managers. Default: accept them where the product's users use one, recording the manager as the source, because r.4 is in force from Nov 2026; check the commencement notification for s.6(7)–(9) before treating intake as a legal duty.

## Rules

**Valid consent**
- A consent item MUST be shown only after the current notice version has been shown (see 01). (s.5(1))
- Consent MUST come from a clear affirmative action; a box MUST NOT be pre-ticked, and silence, scrolling or continued use MUST NOT count. (s.6(1))
- Each item MUST cover one purpose and only the data that purpose needs (see 05), at the grain in D1. (s.6(1))
- Refusing an optional purpose MUST NOT block the service or any purpose that does not need it. (s.6(1))
- The request MUST NOT contain a term that waives a right or otherwise infringes the law. (s.6(2))
- The request MUST be in clear plain language, with the option of English or any Eighth Schedule language as set in 01, defaulting to `subjectProfile.preferredLanguage`, and with the contact from `contactSource` (see 20). (s.6(3))
- The "no" choice MUST be as visible and as easy as "yes". (policy)
- "Skip" MUST be handled as in D4 and MUST NEVER be stored as `granted`. (s.6(1))
- A new purpose MUST get a new consent item; an existing grant MUST NOT be stretched to cover it. (s.6(1))

**Record and proof**
- Every decision MUST append a new `consentStore` row with `state` granted, denied, withdrawn or expired. (s.6(10))
- A row MUST hold `subjectId`, `purposeId`, `channel`, `state`, `noticeVersion` and text hash, `language`, `source` (`direct` / `consentManager`), a proxy marker, `actorId`, `actorType` and `at` from `clockSource`; a guardian consent also holds `guardianSubjectId`, `verificationMethod`, `verificationRef` and `verifiedBy`, filled from `guardianVerifier` (see 32). (s.6(10))
- The server MUST fill identity, time, notice version and language; values for them from the client MUST be ignored. (OWASP ASVS 5.0 V2)
- The application MUST NOT update or delete a consent row, and an alteration MUST be detected and raise an alert (D2). (s.6(10))
- Consent checks MUST read the newest row at the moment of use; no row means no consent. (policy)
- Saving several items MUST be all-or-nothing, and a failed save MUST keep the screen open with an error, never show success. (policy)
- A person MUST read and change only their own consent rows (see 07). (OWASP ASVS 5.0 V8)
- Consent rows MUST be kept as decided in D3. (s.6(10); r.8(3))

**Other people and channels**
- Consent given by a parent or lawful guardian MUST NOT be recorded until `guardianVerifier` passes (see 32). (r.10, r.11)
- Assisted or proxy capture MUST follow D6 and record the actor and the person. (policy)
- A grant or withdrawal from a Consent Manager MUST be accepted only from a manager registered with the Board, and stored with `source: consentManager` and the manager's id. (s.6(7), s.6(9), r.4)
- Every channel that captures consent MUST write the same row fields as the main screen. (s.6(10))
- Each item MUST have a label naming its purpose, work by keyboard, and expose its state to assistive technology. (WCAG 2.2)

## Implementation steps

1. Inspect the project and report: every consent screen and what it stores, whether rows are overwritten, how the server learns consent exists, proxy and guardian flows, other channels, any Consent Manager integration. Resolve bindings and ask D1–D7.
2. Read purposes and their ground from `purposeRegister` (owner 04); create one item per consent-based purpose and grain (D1).
3. Build `consentStore` append-only: the app's database role gets INSERT and SELECT only on the consent table, plus the D2 measure; wire alteration alerts to `alertSink`. With a single-user ORM (Django, Rails, Spring), run migrations under a separate migration role, or revoke UPDATE and DELETE on the consent table from the app role after migrating.
4. Build the capture endpoint: identity from the session, notice version from `noticeRegistry`, time from `clockSource`, scope checked by `authorizationGuard`; one transaction.
5. Build the screens: unticked items, equal yes/no, D4 handling, accessible labels.
6. Call `guardianVerifier` (owned by 32) before recording a parent or guardian consent, and add the proxy marking (D6).
7. Add `consentManagerGateway` (D7): verify the manager's registration, map its message to a row with the manager as source.
8. Expose one server-side `consentStore.hasConsent(subjectId, purposeId, channel?)` for 03 and 04; write `auditRecorder` events for each decision (no personal data in the event).
9. Turn each Verify line into a test; report each Rule as Met / Partly met / Not met with proof.

## Correct pattern

```typescript
// Illustrative TypeScript: adapt to the host stack using the bindings.
type Choice = { purposeId: string; channel: string; state: "granted" | "denied" };

async function captureConsent(session: Session, choices: Choice[]) {
  const subjectId = session.subjectId;                       // never from the request body
  await authorizationGuard.require(session.actorId, "consent:write", subjectId);
  const notice = await noticeRegistry.current(session.language);
  if (session.shownNoticeVersion !== notice.version) throw new Error("show current notice first");
  const allowed = await purposeRegister.list({ ground: "consent" });
  if (choices.some((c) => !allowed.has(`${c.purposeId}:${c.channel}`))) throw new Error("unknown item");

  for (const row of choices.map((c) => ({                    // one transaction in production, insert only
    subjectId, purposeId: c.purposeId, channel: c.channel, state: c.state,
    noticeVersion: notice.version, noticeHash: notice.hash, language: session.language,
    actorId: session.actorId, actorType: session.actorType, source: "direct", proxy: session.proxy,
    at: clockSource.now(),
  }))) await consentStore.append(row);
  for (const c of choices)
    await auditRecorder.write({ eventType: c.state === "granted" ? "consent.grant" : "consent.deny",
      actorId: session.actorId, actorType: session.actorType, subjectId, purposeId: c.purposeId,
      outcome: "success", resourceType: "consent" });
}

// consentStore.hasConsent(subjectId, purposeId, channel?), the one check 03 and 04 call:
async function hasConsent(subjectId: string, purposeId: string, channel?: string): Promise<boolean> {
  const latest = await consentStore.latest(subjectId, purposeId, channel);
  return latest?.state === "granted";                        // no row, denied, withdrawn, expired: no
}
```

## Bad pattern

```typescript
// BAD: the browser says consent was given, and one flag is overwritten with no proof.
if (req.body.consented) { user.marketingConsent = true; await user.save(); }
// BAD: pre-ticked, bundled with the terms and a waiver.
// <input type="checkbox" checked> I accept the terms, marketing, and waive complaints to the Board
```

## Verify

- [ ] Call the capture endpoint before the notice is shown: 409, nothing stored.
- [ ] Every box renders unticked; closing, scrolling or continuing stores no `granted` row.
- [ ] Each item names one purpose; its data list matches `purposeRegister` and 05's field list.
- [ ] Deny every optional item: the core service still works.
- [ ] Grep consent texts for "waive" or "not complain": none. The screen shows the `contactSource` contact and switches language.
- [ ] "No" takes no more clicks than "yes"; "skip" leaves no row (or follows D4), never `granted`.
- [ ] A flow added for a new purpose refuses to run on an older grant.
- [ ] Each decision adds a row; the earlier row is unchanged.
- [ ] A stored row has all fields in the Rule; send `at`, `subjectId` or `noticeVersion` in the body: ignored.
- [ ] `UPDATE`/`DELETE` as the app's database user fails; an edited row fails the D2 check and alerts.
- [ ] `hasConsent` is false for no row, `denied`, `withdrawn`, `expired`; two items with one invalid store neither; a forced save failure shows an error, not success.
- [ ] Change the subject id in the URL: 404 (see 07).
- [ ] The configured retention for consent rows matches D3.
- [ ] A parent or guardian consent is refused until `guardianVerifier` passes (see 32).
- [ ] A proxy capture stores actor, person and the proxy marker; a guardian consent stores `guardianSubjectId`, `verificationMethod`, `verificationRef` and `verifiedBy`; each extra channel writes the same fields.
- [ ] A message from an unregistered Consent Manager is refused; a registered one creates a row with that source.
- [ ] Keyboard-only and screen-reader runs read each label and on/off state.

## Evidence for audit

- Consent item list with purpose, grain and owner; recorded answers to D1–D7.
- Screenshots of each consent screen in every language, unticked, with the "no" path.
- `consentStore` schema, the database grant that blocks update and delete, and D2 check output on clean and altered samples.
- Sample rows for a test person (granted, denied, withdrawn, expired, proxy, Consent Manager), the `guardianVerifier` result and the registration check.
- Test output for every Verify item.
