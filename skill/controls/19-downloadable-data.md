# Control 19: Provide Downloadable Data (right to access a summary of my data)

**DPDP:** Act s.11(1)(a)–(c), s.11(2), s.8(5); Rules r.9, r.14(1), r.23(2)
**Also:** OWASP ASVS 5.0 (V8 authorisation, V1 output encoding for CSV/formula injection)
**Type:** Feature (backend + frontend)
**Applies when:** The product holds personal data given with consent or under s.7(a) (s.11). For data held only on other s.7 grounds (for example s.7(i)), the control is recommended practice: build it by choice and its rules are then (policy).
**Bindings:** `identityVerifier`, `dataInventory`, `purposeRegister`, `recipientRegister`, `disclosureLog`, `exportBuilder`, `requestRegister`, `contactSource`, `rateLimiter`
**Related controls:** 06 SSO and MFA, 07 Access control, 10 Injection and XSS, 12 Rate limits, 20 DPO details, 27 Data-flow map, 31 Rights and grievance desk

## Requirement

What the law asks: on request, the fiduciary gives the person (a) "a summary of personal data which is being
processed" and "the processing activities undertaken" on it; (b) "the identities of all other Data Fiduciaries and
Data Processors with whom the personal data has been shared", with a description of what was shared; and (c) any
other prescribed information (none prescribed yet) (s.11(1)). (b) and (c) do not cover sharing with another "Data
Fiduciary authorised by law" that asked in writing to prevent, detect or investigate offences or cyber incidents,
or for prosecution or punishment of offences (s.11(2)). The right covers
data given with consent, including under s.7(a). How to make the request is published (r.14(1), see 31), and every
reply carries the business contact (r.9, see 20).
What the control means in the app: a signed-in person downloads one file with three parts: their data, what is done
with it and why, and who it was shared with. Each download is a rights request, recorded in the register (see 31).
People who cannot sign in use the desk in 31.

## Decide before building

Ask the user; do not guess. Record the answers in `.dpdp-kit/project-bindings.md` under "Decisions".
- **D1 Scope by ground** — options: only data processed on consent or s.7(a) / everything the person can be linked to. Default: everything, labelled with its ground from `purposeRegister`, because one export is simpler and over-disclosure of a person's own data carries little risk. Data held only on other s.7 grounds (for example s.7(i)) is outside s.11; including it is policy.
- **D2 Data about others** — options: include data the person supplied about others (dependants, nominees) / exclude. Default: include what this person supplied, because it is "their" submission; never include data others supplied about them unless counsel agrees.
- **D3 File format** — options: xlsx / csv in a zip / pdf / json. Default: xlsx with one sheet per part, readable by non-technical people; add json if the team wants machine-readable output.
- **D4 Delivery** — options: synchronous download / async job with a link. Default: synchronous unless the build takes over about 10 s; async links are single-use and expire within 24 h (policy).
- **D5 Reply period for the offline route** — not set by law. Default: the grievance period from 31, `TBD — owner`.
- **D6 Register unavailable** — options: refuse the download and point to the desk (31) / build the file, log an error and back-fill the row. Default: refuse, because an access request with no register row cannot be proved or tracked; teams that put availability first pick back-fill and alert on every gap (policy).

## Rules

**Who may download**
- The subject comes only from the verified session or token; the endpoint takes no user id in path, query or body. (see 07)
- Self-service is allowed when `actorId == subjectId`, whatever the `actorType`; staff acting for someone else go through 31 with a role that permits it. (see 07)
- A fresh re-authentication or step-up (`identityVerifier`) is required before the file is built. (see 06)
- The endpoint is rate-limited with the rights-request limit from 12. (see 12)

**What the file contains**
- Part 1 lists the person's personal data from `dataInventory`, read through an explicit field allow-list; secrets, hashes, OTPs, tokens and internal flags are never exported. (s.11(1)(a))
- Part 2 lists the processing activities: for each data class, the purposes and ground from `purposeRegister`, the operations (collect, store, share, profile) and the retention. (s.11(1)(a))
- Part 3 lists every fiduciary and processor that received this person's data, from `disclosureLog.forSubject`, with identity and role from `recipientRegister` and the data classes shared. (s.11(1)(b))
- Rows with `lawfulRequest` (a written request from a fiduciary authorised by law) are left out of Part 3. (s.11(2))
- Rows with `suppressed` (a government direction not to tell the person) are left out of Part 3 and of every screen. (r.23(2))
- Data still held but restricted (soft-deleted, held under r.8(3) or a legal hold) is included and labelled with its status. (s.11(1)(a))
- Encrypted fields are decrypted through the normal data layer; the file never contains ciphertext. (s.11(1)(a))
- Every cell that starts with `=`, `+`, `-`, `@`, tab or CR is neutralised before writing. (see 10)
- Date-only fields are written without a timezone shift. (policy)
- The file and the download screen show the contact from `contactSource`. (r.9)

**Handling**
- The response sends `Cache-Control: no-store`; async files sit in private storage and are deleted after the link expires. (s.8(5))
- Self-service opens exactly one `requestRegister` row (19 is an intake point); a request routed from 31 uses its `requestId`. It closes as `fulfilled`, or a failed build sets `on_hold` for the desk. (see 31)
- If the register cannot be written, the endpoint follows D6; it never silently serves an unrecorded request. (policy)
- Logs and audit events carry ids and counts only, never field values. (see 13)

## Implementation steps

1. Settle D1–D6. Confirm `dataInventory`, `purposeRegister` and `recipientRegister` exist (27 builds them).
2. Implement `exportBuilder` with one sheet per part and the cell neutralising from 10.
3. Add the endpoint: verified session → `identityVerifier` step-up → `requestRegister.open` → build from `dataInventory`, `purposeRegister` and `disclosureLog` → close → send.
4. Add a "Download my data" entry on the person's privacy or profile page; show `contactSource` beside it.
5. Make sure 31 publishes this route among the means to exercise rights (r.14(1)).
6. Write the tests under Verify.

## Correct pattern

```typescript
// Illustrative TypeScript: adapt to the host stack using the bindings.
async function downloadMyData(req: AuthedRequest, res: HttpResponse): Promise<void> {
  const subjectId = req.session.actorId;                    // self: actorId == subjectId, any actorType (07)
  await rateLimiter.consume("rights-request", subjectId);   // limit from control 12
  await identityVerifier.requireRecent(req);                // step-up, see control 06
  const requestId = await requestRegister.open({ type: "access", subjectId, channel: "self-service" });
  try {
    const stores = dataInventory.storesHoldingSubjectData(); // register lookup: store, fields, purposeIds
    const file = await exportBuilder.build({
      personalData: await Promise.all(stores.map((st) => st.readAllowListed(subjectId))), // decrypted
      processing: stores.flatMap((st) => st.purposeIds.map((id) => purposeRegister.get(id))),
      sharedWith: (await disclosureLog.forSubject(subjectId))
        .filter((row) => !row.lawfulRequest && !row.suppressed)            // s.11(2), r.23(2)
        .map((row) => ({ ...row, recipient: recipientRegister.get(row.recipientId) })),
      contact: await contactSource.current(),
    });                                                      // neutralises formula cells
    await requestRegister.close(requestId, "fulfilled");
    res.setHeader("Cache-Control", "no-store");
    res.download(file.name, file.bytes);
  } catch (err) {
    await requestRegister.update(requestId, { status: "on_hold" }); // the desk (31) follows up
    throw err;
  }
}
```

## Bad pattern

```typescript
// BAD: id from the URL (IDOR), SELECT * (secrets and ciphertext), no processing or recipients, no register entry
app.get("/data-export/:userId", async (req, res) => {
  const rows = await db.query("SELECT * FROM users WHERE id = $1", [req.params.userId]);
  res.send(toCsv(rows));                                    // BAD: "=HYPERLINK(...)" in a name runs in Excel
});
```

## Verify

- [ ] Request with another user's id in path, query or body → the file still contains only the caller's data.
- [ ] A staff token downloads only the staff member's own data; reaching another person's data needs the 31 route and a role. Request without a fresh step-up → challenge, no file.
- [ ] More requests than the limit set in control 12 → 429.
- [ ] File has three parts; Part 2 shows purpose, ground and retention for each data class in the inventory.
- [ ] Grep the file for password, hash, otp, token, and for base64 ciphertext: no hits.
- [ ] Part 3 lists only recipients linked to this test user, and omits a seeded `lawfulRequest` row and a seeded `suppressed` row.
- [ ] A restricted (soft-deleted or r.8(3)-held) record appears with its status label.
- [ ] A name stored as `=1+1` appears as text when the xlsx/csv is opened.
- [ ] Date of birth `2000-01-01` exports as `2000-01-01` with the server in UTC and the user in IST.
- [ ] Contact from `contactSource` appears in the file and on the download screen.
- [ ] Response has `Cache-Control: no-store`; an expired async link returns 404 and the file is gone from storage.
- [ ] One register row per attempt, closed as `fulfilled`, or `on_hold` after a forced build failure.
- [ ] With the register down, the download behaves as D6 says (refused with the desk route, or built with an error logged and the row back-filled).
- [ ] Log lines for a download contain no field values.

## Evidence for audit

- Screenshot of the entry point and the contact beside it; a sample file for a test user.
- The register rows for that download.
- A passing test run for the cases above.
