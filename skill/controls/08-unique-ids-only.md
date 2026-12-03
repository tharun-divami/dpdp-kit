# Control 08: Unique IDs Only (every actor has its own ID, and people are referred to by an opaque ID, not by personal data)

**DPDP:** Act s.8(4), s.8(5); Rules r.6(1)(a), r.6(1)(b), r.6(1)(c), r.8(3). See `../reference/dpdp-law.md`.
**Also:** NIST SP 800-53 IA-2, IA-4, AC-2; OWASP ASVS 5.0 V8; RFC 9562 (UUIDs).
**Type:** Feature
**Applies when:** Always.
**Bindings:** `actorRegistry`, `identifierIssuer`, `identityMappingStore`, `sessionStore`, `redactionFilter`, `auditRecorder`, `identifierHasher` (resolved in `.dpdp-kit/project-bindings.md`; shared names in `../reference/conventions.md`)
**Related controls:** 05 Remove Unnecessary Fields, 06 SSO/MFA, 07 Role-Based Access, 11 OAuth2 and Tokens, 13 CRUD Logs, 14 Failed Attempts, 17 Delete Pipeline

## Requirement

What the law asks: safeguards include "securing of personal data through encryption, obfuscation, masking or the use of virtual tokens mapped to that personal data" (r.6(1)(a)), access control (r.6(1)(b)) and "visibility on the accessing of such personal data, through appropriate logs" (r.6(1)(c)). Visibility needs every action tied to one actor. Personal data and logs are kept for at least one year from processing (r.8(3)).
What the control means in the app: every person, service, job and integration has its own ID, issued in one place and never reused. No human login is shared. Outside the service that owns it, a person appears only as an opaque, random ID: in URLs, logs, file names, cache keys, queue messages and calls between services. The mapping from ID to person sits in one restricted store.

## Decide before building

Ask the user; do not guess. Record the answers in `.dpdp-kit/project-bindings.md` under "Decisions".
- **D1 ID format outside the service** — options: random everywhere / sequential key inside, random ID outside / sequential everywhere. Default: sequential keys allowed inside one service, a random UUIDv4 (122 random bits) outside it, because sequential IDs invite enumeration and leak volumes.
- **D2 Reuse of login names and contact details** — options: never / after the r.8(3) minimum and any longer retention end / immediately. Default: never reuse an actor ID; block reuse of login names and contact details until every record that refers to them is erased (see 17), because old records must not point to a new person.
- **D3 Machine identities** — options: one per service / one per service and per scheduled job / one per job run. Default: one per service and per job, with a run ID in each record, because it keeps actions separable.
- **D4 Break-glass accounts** — options: none / named accounts, each checked out by one person. Default: named accounts, checked out by one person at a time, every use alerted and reviewed, because a shared emergency login breaks accountability.
- **D5 Typed identifier in security logs** — options: keyed hash in general logs, raw value only in a restricted auth store / always keyed hash / raw. Default: keyed hash from `identifierHasher` (see 14) in general logs, because investigators can still match values without spreading personal data.
- **D6 Different IDs per external recipient** — options: same ID for all / different per recipient where they do not need to correlate. Default: different per recipient, because it stops recipients joining records about one person.
- **D7 Who may look up the person behind an ID** — options: a named role with each lookup recorded / any support user / the owning service only. Default: a named role, each lookup recorded.
- **D8 Inactive account period** — options: disable after N days without use / flag for review only. Default: staff and service accounts disabled after 90 days unused (policy); end-user accounts follow 17.

## Rules

**Actors and accounts**
- Every kind of actor (user, staff, admin, service, job, integration) MUST be listed in `actorRegistry` with its ID format, owner and `actorType` from 13; jobs and integrations are `service`, each under its own ID. (NIST 800-53 IA-4)
- Every actor MUST have its own ID, and one credential MUST NOT be used by more than one actor. (NIST 800-53 IA-2)
- Shared, group or generic accounts used by people MUST NOT exist; break-glass accounts follow D4. (r.6(1)(c))
- Default, vendor, seeded and test accounts MUST NOT exist in production. (OWASP)
- Each service, job and integration MUST have its own identity with least privilege, and that identity MUST be refused at interactive sign-in. (NIST 800-53 IA-2)
- A special value (0, -1, "system") MUST NOT stand for an actor or carry privilege; a request with no verified actor MUST be refused. `actorType: system` is only the alertable unattributed-write case (see 13). (policy)
- Accounts no longer tied to a person, or inactive past D8, MUST be disabled, and `actorRegistry` MUST be reviewed with the access review (see 07). (NIST 800-53 AC-2)
- Account creation, disabling and deletion MUST be recorded through `auditRecorder` as `data.create`, `data.update` or `data.delete` with `resourceType: account`; role changes: see 07. (r.6(1)(c))

**Issuing and reuse**
- IDs MUST be issued only by `identifierIssuer`; a caller MUST NOT choose or supply one. (NIST 800-53 IA-4)
- An ID MUST NOT be reassigned, and login names, contact details and business codes (employee or customer numbers) MUST NOT be reissued within the D2 period, counting soft-deleted rows. (NIST 800-53 IA-4)
- Email, phone and login name MUST be attributes, never the key of the account; changing them MUST NOT move the account to another person. (policy)

**Attribution**
- The actor in every audit record MUST come from the verified session in `sessionStore`, never from a header or body field. (r.6(1)(c))
- An automated action MUST be recorded with `actorType: service` and the job's or service's own ID, plus the person's ID as `subjectId` when it acts for someone. (r.6(1)(c))

**Opaque IDs, no personal data**
- IDs shown outside the owning service MUST be random, from a secure generator, with at least 122 random bits, and MUST NOT encode name, role, host or time. (RFC 9562)
- Names, emails, phone numbers, national IDs and login names MUST NOT appear in URL paths or query strings, file names, cache keys or queue messages. (r.6(1)(a))
- Logs MUST hold opaque IDs, not personal data, and every log writer MUST pass through `redactionFilter`; fields follow 13. (r.6(1)(a))
- Claims in tokens the product issues: see 11. Email or name from an external ID token MUST NOT be copied into logs, URLs or internal tokens. (see 11)
- Each external recipient MUST get the ID chosen in D6. (r.6(1)(a))
- The ID-to-person mapping MUST live in `identityMappingStore`, readable only by the D7 role, with every lookup recorded. (r.6(1)(c))
- An ID MUST NOT be treated as a secret or a permission; every record access is checked (see 07). (ASVS 5.0 V8)

**Erasure**
- Audit records about an erased person MUST keep only the opaque ID and MUST NOT be rewritten or deleted before their log period ends (see 15). (r.8(3))
- On erasure, the ID-to-person mapping MUST be restricted to the r.8(3) purposes and deleted when the minimum ends; personal data erasure: see 17. (r.8(3))

## Implementation steps

1. Find every place actors are defined, every shared, default or seeded account, every "system" value, and where personal data appears in URLs, logs, file names, cache keys and messages. Ask D1–D8 and record the answers.
2. Build `actorRegistry` and `identifierIssuer` (D1, D2); record retired login names and contact details.
3. Remove shared and seeded accounts; create per-service and per-job identities (D3) and break-glass accounts (D4).
4. Take the actor only from `sessionStore` at every entry point; refuse requests with none.
5. Move personal data behind `identityMappingStore` (D6, D7); replace it with opaque IDs in URLs, keys and messages.
6. Route every log writer through `redactionFilter`; apply D5 with `identifierHasher` (see 14).
7. Write actor ID and type into every record through `auditRecorder`.
8. Connect erasure to 17. Turn Verify into tests.

## Correct pattern

```typescript
// Illustrative TypeScript: adapt to the host stack using the bindings.
import { randomUUID } from "node:crypto";

async function createActor(type: "user" | "staff" | "service", attrs: { loginName: string }) { // jobs are "service"
  if (await identifierIssuer.isRetired(attrs.loginName)) throw new Error("NAME_UNAVAILABLE"); // no reuse
  const id = randomUUID();                                     // random, carries no meaning
  await actorRegistry.add({ id, type });
  await identityMappingStore.put(id, attrs);                   // personal data kept apart
  return id;
}

async function handle(sessionId: string, recordId: string) {
  const session = await sessionStore.get(sessionId);
  if (!session) throw new Error("UNAUTHENTICATED");            // no default "system" actor
  await auditRecorder.write({ eventType: "data.read", outcome: "success", actorId: session.actorId,
    actorType: session.actorType, subjectId: recordId, resourceType: "profile", resourceId: recordId });
}

// D5: typed identifier as a keyed hash (see 14), so logs can be matched without the raw value.
async function failedSignInRecord(typed: string) {
  const identifierHash = await identifierHasher.hash(typed);
  return redactionFilter.clean({ eventType: "auth.signin", outcome: "failure",
    failureCategory: "bad_credential", identifierHash });
}
```

## Bad pattern

```typescript
// BAD: caller-supplied actor, and a missing one defaults to "system" (0).
const actor = req.headers["x-user-id"] ?? 0;
// BAD: personal data in the URL and the log.
res.redirect(`/reset/${user.email}`);
logger.info(`login ok for ${user.email} phone ${user.phone}`);
// BAD: one login for a whole team.
await signIn("support-desk", sharedPassword);
// BAD: next number is another person's record, and a deleted user's login name is reissued.
// GET /users/1042 -> /users/1043 ; INSERT user(loginName = "user.one")
```

## Verify

- [ ] `actorRegistry` lists every actor type; a code search finds no other login path, job or integration.
- [ ] No two actors share an ID; logging in with one credential maps to one account only.
- [ ] A production user-store search finds no shared, generic, default, seeded or test account; break-glass use raises an alert.
- [ ] Each service and job uses its own identity; signing in interactively as one is refused, in any letter case.
- [ ] A request with no actor, or with `x-user-id: 0`, is refused; no audit record has actor 0 or -1, and `actorType: system` appears only as `unattributed` with an alert (see 13).
- [ ] An account unused past D8 is disabled; the last registry review is recorded; creating, disabling and deleting a test account each leave an audit record with actor and time.
- [ ] Creating an actor with a caller-supplied ID ignores or rejects it. After soft-deleting a test account, a new account with the same login name, email or business code is refused.
- [ ] After changing a test user's email, old audit records still point to the same ID and the old email gives no access.
- [ ] A forged actor in a header or body does not change the actor in the audit record; a job acting for a person records both IDs.
- [ ] A sample of 1,000 external IDs is random UUIDv4 (or equivalent) with no sequence.
- [ ] Access logs, URLs, file names, cache keys and queue messages from a test run contain no test email, phone or name.
- [ ] A log search after sign-in, profile edit and failed sign-in finds no raw test identifiers outside the D5 store, and no email copied from an external ID token.
- [ ] Two recipients receive different IDs for the same test person where D6 requires it.
- [ ] An ordinary user cannot read `identityMappingStore`; each lookup by the D7 role is recorded.
- [ ] Changing an ID in the URL to another person's record is refused (see 07).
- [ ] After a test erasure, audit records still exist and show only the opaque ID, and the mapping is restricted, then deleted when the r.8(3) minimum ends.

## Evidence for audit

- `actorRegistry` export, account review records, and the D1–D8 answers.
- Sample audit records for a person, a job and an on-behalf action.
- Log, URL and token samples (test data) showing opaque IDs only; the `redactionFilter` field list.
- The mapping-store access list and sample lookup records.
