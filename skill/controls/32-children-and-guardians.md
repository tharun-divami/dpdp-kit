# Control 32: Protect Children's Data (verifiable parent or guardian consent, and no tracking, profiling or targeted ads for under-18s)

**DPDP:** Act s.9(1)–(4); Rules r.10, r.11, r.12 with Fourth Schedule Parts A and B. See `../reference/dpdp-law.md`
**Type:** Feature
**Applies when:** The product can collect data about anyone under 18 (including dependants an adult adds) or about a person with disability who has a lawful guardian. Otherwise N/A, with the reason recorded.
**Bindings:** `guardianVerifier`, `subjectProfile`, `consentStore`, `purposeRegister`, `dataInventory`, `recipientRegister`, `auditRecorder` (resolved in `.dpdp-kit/project-bindings.md`; shared names in `../reference/conventions.md`)
**Related controls:** 01 Privacy notice, 02 Capture consent, 04 Purpose restriction, 05 Minimisation, 17 Erasure, 27 Data-flow map, 30 Breach notice

## Requirement

What the law asks: before processing a child's data (anyone under 18) or that of a person with disability who has a
lawful guardian, obtain "verifiable consent of the parent of such child or the lawful guardian" (s.9(1)). Check that
the person claiming to be the parent is an identifiable adult, using reliable identity and age details already held
(r.10(1)(a)) or details provided voluntarily, by the individual or through a virtual token from an authorised entity
such as a DigiLocker service provider (r.10(1)(b)); Illustration Cases 1–4 cover a child or a parent starting the
signup, with or without the parent already registered. Check that a guardian was appointed by a court, a designated
authority or a local level committee (r.11). Do no processing "likely to cause any detrimental effect on the
well-being of a child" (s.9(2)), and no "tracking or behavioural monitoring of children or targeted advertising
directed at children" (s.9(3)). s.9(1) and s.9(3) do not apply to the classes in Fourth Schedule Part A or the
purposes in Part B, within their conditions (r.12); Part B item 6 allows processing to confirm that a user is not a
child and to carry out the r.10 checks. Penalty: up to ₹200 crore (Schedule item 3).
What the control means in the app: every account and dependant record knows whether it belongs to a child or a
guarded person, no data is processed for it before a verified parent or guardian consents, and child records never
reach tracking, profiling, ad or analytics code unless a recorded exemption covers that exact use.

## Decide before building

Ask the user; do not guess. Record the answers in `.dpdp-kit/project-bindings.md` under "Decisions".
- **D1 How age is established** — r.10(1) asks for measures that "ensure" verifiable parent consent before any child's data is processed, so this is a risk-based age-assurance choice: neutral self-declaration plus signals (for example a stated school or a parent-added profile) for products unlikely to reach children / age estimation / verified age (for example a DigiLocker age token) for products directed at or likely used by children. Default: `TBD — legal owner`; the kit picks no level.
- **D2 Parent verification method** — options: details already held (r.10(1)(a)) / details the parent provides (r.10(1)(b)(i)) / virtual token from an authorised entity (r.10(1)(b)(ii)). Default: (a) if the parent is a registered user with verified age, else (b)(ii), because self-provided details are the weakest evidence.
- **D3 Guardian proof** — options: upload of the appointment order with manual review / check with the issuing authority. Default: upload plus manual review, recording the order reference and issuer (r.11).
- **D4 Fourth Schedule exemption** (s.9(1) and s.9(3) do not apply, within the condition). First question: ask legal whether a Part A class applies. Part A classes, each only within its condition: (1) a clinical establishment, mental health establishment or healthcare professional: provision of health services to the child, to the extent necessary for the protection of her health; (2) an allied healthcare professional: supporting a healthcare treatment and referral plan recommended by such professional for the child, to the extent necessary for the protection of her health; (3) an educational institution: tracking and behavioural monitoring for its educational activities, or in the interests of safety of children enrolled with it; (4) an individual to whose care infants and children in a crèche or child day-care centre are entrusted: tracking and behavioural monitoring in the interests of safety of those children; (5) one engaged by an educational institution, crèche or child care centre to transport its enrolled children: tracking their location, in the interests of their safety, during travel to and from it. Part B purposes, each only to the extent necessary: (1) exercising a power, function or duty in the interests of a child under any law in force in India; (2) providing or issuing a subsidy, benefit, service, certificate, licence or permit, under law or policy or using public funds, in the interests of a child, under s.7(b); (3) creating a user account whose use is limited to communication by email; (4) determining a child's real-time location, restricted to tracking it in the interest of her safety and protection or security; (5) ensuring that information, a service or an advertisement likely to harm a child's well-being is not accessible to her; (6) confirming that the user is not a child, and observing due diligence under r.10. Default: a health or education product claims the matching Part A item for its core service and does not block it; others claim none. Claims are recorded as `purpose.exemption` in `purposeRegister` (see 04), with the condition; `TBD — legal owner`.
- **D5 Child declares and no parent consents** — options: no account / limited account. Default: no account, and only the declaration event is kept (policy).
- **D6 Turning 18** — options: keep the parent's consent / ask the person. Default: on the 18th birthday clear the child flag and ask the person for her own consent (see 02), because the parent's consent was given for a child.
- **D7 Dependants added by a parent** (an employee or account holder adds a child) — options: rely on reliable identity and age details already held for that adult (r.10(1)(a)) / a fresh D2 check. Default: details already held, if they show an identifiable adult, plus the adult's declaration of being the parent, recorded as `verificationMethod: "held_details"`. s.9(1) is not tied to the ground, so when the main processing runs on another ground (for example a benefit under s.7(i)), the parent's verified consent for the child's data is still recorded unless a D4 item applies (kit reading, `TBD — legal owner`).

## Rules

**Age and consent**
- Signup asks for age neutrally: no pre-filled date, no pre-ticked "I am 18+" and no wording that nudges a false answer. (s.9(1))
- Processing for the age check is limited to what is needed to confirm the user is not a child. (r.12)
- No personal data of a child is processed, beyond the declaration and the parent's details, before verified parent consent is recorded. (s.9(1))
- The parent is checked as an identifiable adult by a D2 method before consent is accepted. (r.10(1))
- A guardian of a person with disability is accepted only with proof of appointment by a court, designated authority or local level committee. (r.11(1))
- An adult who adds a dependant under 18 passes the parent or guardian check by a D2 method or held details per D7. (r.10(1))
- The consent row holds `guardianSubjectId`, `verificationMethod`, `verificationRef` and `verifiedBy`, never a copy of the identity document (see 02). (s.6(10))
- Each parent or guardian check writes `guardian.verify` (failures with `outcome: failure` and a `failureCategory`). (see 13)
- Children already on the platform when r.10 commences (May 2027) get verified parent consent by then, or processing of their data stops, apart from retention 17 requires. (s.9(1))

**No tracking or targeting**
- Child flags live in `subjectProfile`: `isChild`, `guardedAdult` and `guardianSubjectId`, set for accounts and dependants alike. (s.9(1), s.9(3))
- For a child, tracking, behavioural monitoring, profiling and targeted ads are blocked server-side by 04's purpose check, which reads these flags with `purpose.kind` and `purpose.exemption`; this control does not re-implement it. (see 04)
- Third-party ad and analytics SDKs are not loaded for child sessions, and `recipientRegister` marks which recipients may receive child data. (s.9(3); policy)
- A use that would otherwise be blocked runs only if its `purpose.exemption` records a D4 item and condition, and processing stays inside that condition. (r.12)

**Well-being**
- Product review asks, for every feature that reaches children, whether it is likely to harm their well-being, and records the answer. (s.9(2))
- Blocks are `purpose.denied` events written by 04's check; consent events follow 02. (see 04)

## Implementation steps

1. Add `isChild`, `guardedAdult` and `guardianSubjectId` to `subjectProfile` for accounts and dependants; add the D1 age step to signup.
2. Build the parent flow (both Illustration paths: child starts, parent starts) on `guardianVerifier`; build the guardian flow with D3 review.
3. Write consent with verification evidence to `consentStore`; write `guardian.verify` for every check.
4. Record D4 claims as `purpose.exemption` (04 owns the register and the check); gate SDK loading on `isChild`.
5. Run the r.10 back-fill: list existing child profiles, request verified parent consent, stop processing those not verified by May 2027.
6. Mark child-data columns in `recipientRegister` and `dataInventory` (see 27).
7. Add the s.9(2) question to the product review checklist; add the D6 birthday job.

## Correct pattern

```typescript
// Illustrative TypeScript: adapt to the host stack using the bindings.
// Records verified parent or guardian consent. The per-use child limit is 04's purpose check (see 04).
type Method = "held_details" | "provided_details" | "virtual_token" | "guardian_order";
async function recordGuardianConsent(childId: string, guardianId: string, purposeId: string,
    method: Method, notice: { version: string; language: string }): Promise<boolean> {
  const profile = await subjectProfile.get(childId);
  if (profile.guardianSubjectId !== guardianId) return false;          // link set during the D2/D7 flow
  const check = await guardianVerifier.verify(guardianId, childId, method);  // r.10 adult, or r.11 appointment
  await auditRecorder.write({ eventType: "guardian.verify", actorId: guardianId, actorType: "user",
    subjectId: childId, resourceType: "guardian", resourceId: guardianId,
    outcome: check.ok ? "success" : "failure", ...(check.ok ? {} : { failureCategory: check.reason }) });
  if (!check.ok) return false;
  await consentStore.append({ subjectId: childId, purposeId, channel: "web", state: "granted",
    noticeVersion: notice.version, language: notice.language, source: "direct",
    guardianSubjectId: guardianId, verificationMethod: method,
    verificationRef: check.ref, verifiedBy: check.verifiedBy });      // no ID document copy (see 02)
  return true;
}
```

## Bad pattern

```typescript
// BAD: a pre-ticked box, and the "child" answer is just ignored afterwards
<Checkbox checked label="I am over 18" />
// BAD: analytics and ad SDKs load for everyone, children included
analytics.init({ userId, trackScreens: true }); ads.enablePersonalised(userId);
// BAD: a parent's typed name accepted as "verifiable consent"
await consentStore.append({ subjectId: childId, state: "granted", parentName: form.name });
```

## Verify

- [ ] The signup age field is empty by default and no age box is pre-ticked; copy reviewed for nudges.
- [ ] The age-check step stores only the declaration outcome, not extra profile data.
- [ ] A child signup without parent consent creates no profile data beyond the declaration.
- [ ] A parent with no held or token-verified age details is refused; with them, consent is recorded.
- [ ] A guardian without an appointment order is refused; with a reviewed order, consent records the order reference.
- [ ] Adding a dependant under 18 triggers the parent check.
- [ ] A child consent row has `guardianSubjectId`, `verificationMethod`, `verificationRef`, `verifiedBy`, and no ID image; each check wrote `guardian.verify`.
- [ ] `subjectProfile` has `isChild`/`guardedAdult`/`guardianSubjectId` on accounts and dependants; 04's check refuses a tracking purpose for a test child.
- [ ] Back-fill: every pre-existing child profile has verified parent consent or is marked stopped.
- [ ] A child session triggers no request to ad or analytics domains (network log check).
- [ ] `recipientRegister` shows which recipients may receive child data.
- [ ] A blocked purpose with a recorded `purpose.exemption` runs; without it, 04 denies it with `purpose.denied`.
- [ ] D4 shows legal's answer on Part A; a health or education core service is not blocked by default.
- [ ] The product review checklist has the s.9(2) question with recorded answers.
- [ ] A dependant added by an adult with held identity and age details records `held_details`; otherwise the D2 check runs.

## Evidence for audit

- Screenshots of the age step and the parent and guardian flows; a sample consent record with verification reference.
- A network capture of a child session showing no ad or analytics calls.
- The exemption entries in `purposeRegister`, if any, and the product review records for s.9(2).
