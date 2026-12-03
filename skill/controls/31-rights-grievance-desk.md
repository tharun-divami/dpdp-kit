# Control 31: Run a Rights and Grievance Desk (one place to receive, check, track and answer rights requests, grievances and nominations on time)

**DPDP:** Act s.8(10), s.11–s.14; Rules r.9, r.14(1)–(4). See `../reference/dpdp-law.md`
**Type:** Feature
**Applies when:** Always for grievances (s.13) and nomination (s.14). Access, correction and erasure requests (s.11–s.12) cover data given with consent or under s.7(a); for data held only on another s.7 ground the desk still records and answers the request (policy).
**Bindings:** `requestRegister`, `identityVerifier`, `nominationStore`, `purposeRegister`, `erasureQueue`, `contactSource`, `notifier`, `alertSink`, `rateLimiter`, `auditRecorder`, `clockSource` (resolved in `.dpdp-kit/project-bindings.md`; shared names in `../reference/conventions.md`)
**Related controls:** 03 Consent withdrawal, 12 Rate limits, 17 Erasure, 18 Correction, 19 Access, 20 Contact details

## Requirement

What the law asks: an "effective mechanism to redress the grievances" (s.8(10)) and "readily available means of
grievance redressal" (s.13(1)), which the person must use before going to the Board (s.13(3)). Publish "the details
of the means" for rights requests and "the username or other identifier" needed (r.14(1)), and a grievance response
period "not exceeding ninety days" (r.14(3)). Give the contact in every rights response (r.9). The person may
nominate one or more individuals to exercise her rights "in the event of death or incapacity" (s.14, r.14(4)).
No law sets a reply period for access, correction or erasure requests.
What the control means in the app: this control owns `requestRegister`. Every request, from any channel, gets one
register row, a reference number and a
due date; a handler is alerted before it is late; the reply carries the contact and, for a refusal, the reason. The
reference number is the person's proof that she used the desk before approaching the Board.

## Decide before building

Ask the user; do not guess. Record the answers in `.dpdp-kit/project-bindings.md` under "Decisions".
- **D1 Grievance response period** — options: any value up to 90 days. Default: none; the owner sets it (`TBD — owner`), and the kit only enforces ≤ 90 days (r.14(3)).
- **D2 Period for access, correction and erasure** — options: same as D1 / shorter. Default: the same as D1 (`TBD — owner`), because one period is simpler to publish and track (policy).
- **D3 Intake channels** — options: in-app form only / in-app and public web form / plus the role mailbox from 20. Default: all three into one register, because people who cannot sign in still need a way in.
- **D4 Identity check strength** — options: session only / session plus step-up / OTP to a registered channel. Default: session for low-risk requests, step-up via `identityVerifier` for access, erasure and nomination, OTP to a registered channel for signed-out requests, because the check should match the harm of acting for the wrong person.
- **D5 Escalation points** — options: on due date only / at fixed shares of the period. Default: alert the handler at 50% and the DPO at 80% and on the due date (policy).
- **D6 Nominee proof** — options: document upload with manual review / an official registry check where one exists. Default: manual review of the nominee's identity plus a death certificate, or a medical certificate or court order for incapacity (s.14(2)), with the outcome recorded.
- **D7 Number of nominees** — options: one / more than one. Default: more than one allowed, any one may act, because r.14(4) says "one or more individuals".

## Rules

**Intake**
- Every channel in D3 opens exactly one row with `requestRegister.open({ type, subjectId, channel })`; no request lives only in a mailbox. (s.8(10))
- Types, statuses and outcomes use only the conventions values (types `access` … `nominee_action`; status `received` … `closed`; outcome `fulfilled`, `partly_fulfilled`, `refused`, `withdrawn_by_requester`). (policy)
- The app and website prominently publish the means to make a request and the identifier needed. (r.14(1))
- The grievance period (D1) is published, is at most 90 days and is the value the register uses. (r.14(3))
- A person who cannot sign in can still file a request or grievance. (s.13(1))
- Requests made through a registered Consent Manager enter the same intake, tagged with the Consent Manager (see 02). (policy)
- Intake is rate-limited with the numbers from 12. (see 12)

**Check and track**
- Before acting, the requester's identity is checked through `identityVerifier` at the D4 strength, and no new data is collected beyond what the check needs. (policy)
- Each row records type, received date, due date, status, outcome and handler, with times from `clockSource`. (r.14(3))
- On receipt the person gets an acknowledgement with a reference number. (s.13(3); policy)
- Open rows raise alerts through `alertSink` at the D5 points. (r.14(3))
- Requests route to the owning control with the `requestId`: access to 19, correction to 18, withdrawal to 03, erasure to 17 through `erasureQueue.request({ subjectId, classIds, trigger, requestId })`. Those controls update and close the same row; the desk does not reimplement them. (policy)
- Every state change is an audit event (`request.open`, `request.update`, `request.close`) with the canonical fields. (see 13)

**Respond**
- Every response, including a refusal, carries the contact from `contactSource` (see 20). (r.9)
- A refusal or partial answer states the reason and its legal basis, for example erasure delayed by the r.8(3) floor or by another law (see 17). (s.12(3))
- A grievance reply says the person may approach the Board if not satisfied. (s.13(3); policy)
- An access, correction or erasure request about data held only on another s.7 ground (for example employment, s.7(i)) is closed `refused` with that reason, unless the team chose to serve it. (s.11(1), s.12(1); policy)

**Nomination**
- The person can add, change and revoke nominees at any time, and each change is recorded in `nominationStore`. (r.14(4))
- A nominee can act only after proof of death or incapacity and a check of the nominee's identity; a nomination is not a general power to act on her behalf. (s.14(1)–(2))
- Actions taken by a nominee are recorded in the register with the nominee as actor and the person as subject. (policy)

## Implementation steps

1. Create `requestRegister` with the fields above, a reference-number generator and a due-date calculation from D1/D2.
2. Build the intake form (signed-in and public), connect the D3 mailbox, apply `rateLimiter`, and publish the means,
   identifier and period on the privacy page and in the app (see 20 for the contact block).
3. Wire `identityVerifier` at the D4 strength; route verified requests to 19, 18 or 03 with the `requestId`; for erasure, resolve `classIds` with `purposeRegister.classesOnlyFor` and call `erasureQueue.request` (17).
4. Schedule the escalation job that reads open rows and calls `alertSink`.
5. Build the reply step with `notifier`: contact from `contactSource`, reason codes for refusals, Board line for grievances.
6. Build the nomination screens and `nominationStore`, and the nominee claim flow with D6 review.

## Correct pattern

```typescript
// Illustrative TypeScript: adapt to the host stack using the bindings.
type RequestType = "access" | "correction" | "erasure" | "withdrawal" | "objection" | "grievance"
  | "nomination" | "nominee_action";
async function receive(req: { type: RequestType; subjectId: string; channel: string }, actorId: string) {
  await rateLimiter.consume("rights-request", req.subjectId);     // numbers from 12
  const requestId = await requestRegister.open({ type: req.type, subjectId: req.subjectId, channel: req.channel });
  // the register sets status "received", receivedAt from clockSource and dueAt from D1/D2 (≤ 90 for grievances)
  await notifier.send(req.subjectId, "request-ack",
    { requestId, contact: await contactSource.current() });       // reference number + contact (r.9)
  await auditRecorder.write({ eventType: "request.open", actorId, actorType: "user",
    subjectId: req.subjectId, resourceType: "request", resourceId: requestId, requestId, outcome: "success" });
  return requestId;
}

async function actAsNominee(nomineeId: string, subjectId: string, proofId: string) {
  if (!(await nominationStore.isActiveNominee(subjectId, nomineeId))) throw new Error("not a nominee");
  if (!(await nominationStore.proofApproved(proofId))) throw new Error("death or incapacity not verified");
  await identityVerifier.require(nomineeId, "step-up");
  return requestRegister.open({ type: "nominee_action", subjectId, channel: "nominee" });  // actor: nominee
}
```

## Bad pattern

```typescript
// BAD: no register row, no reference number, no due date; the request is lost when the mailbox is cleaned
await mailbox.forward("privacy@", req.body);
// BAD: refusal with no reason and no contact
return res.status(400).send("Request rejected");
// BAD: nominee treated as a general proxy while the person is alive and able
if (user.nominees.includes(callerId)) return exportData(user.id);
```

## Verify

- [ ] A request from each D3 channel produces exactly one register row.
- [ ] The privacy page and app show the means, the identifier needed and the period; the period is ≤ 90.
- [ ] A signed-out test person can file a grievance and receives a reference number.
- [ ] A Consent Manager request is stored with its Consent Manager tag.
- [ ] A request over the 12 limit for one person (`rights-request`) is refused with the response 12 defines.
- [ ] Rows use only the conventions types, statuses and outcomes; an erasure job in `erasureQueue` carries the row's `requestId`, and 17 closes that same row.
- [ ] An access request about data held only under s.7(i) is closed `refused` with that reason, unless the team chose to serve it.
- [ ] Erasure with no step-up is refused; with step-up it proceeds; no extra fields are asked.
- [ ] A register row has type, received, due, status, outcome and handler; due = received + D1/D2.
- [ ] The acknowledgement contains the reference number.
- [ ] With the clock moved to 50% and 80% of the period, `alertSink` receives alerts.
- [ ] Access, correction, erasure and withdrawal requests reach 19, 18, 17 and 03.
- [ ] Each status change writes an audit event with canonical fields.
- [ ] A sample reply of each type, including a refusal, shows the current contact.
- [ ] A refusal for an erasure inside the r.8(3) year names the reason and basis.
- [ ] A grievance reply contains the Board line.
- [ ] Add, change and revoke a nominee; each change is in `nominationStore`.
- [ ] A nominee without approved proof is refused; with proof and step-up the request proceeds.
- [ ] A nominee's request is logged with the nominee as actor and the person as subject.

## Evidence for audit

- Screenshots of the published means, identifier and period, and a register export with sample rows of each type, including one escalated and one refused.
- A sample acknowledgement and reply; a nomination record and a reviewed nominee claim.
