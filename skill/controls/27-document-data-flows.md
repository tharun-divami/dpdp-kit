# Control 27: Document Data Flows (data-flow map, recipient register, transfers outside India)

**DPDP:** Act s.8(1), s.8(2), s.8(4), s.11(1)(b), s.16; Rules r.6(1)(f), r.6(1)(g), r.13(4), r.15
**Also:** ISO/IEC 27701 (records of processing); sectoral localisation rules where they apply (for example RBI payment data)
**Type:** Process (documentation kept in the repo)
**Applies when:** Always.
**Bindings:** `dataInventory`, `recipientRegister`, `purposeRegister`, `flowMapLocation`, `prTemplate` (resolved in `.dpdp-kit/project-bindings.md`; shared names in `../reference/conventions.md`)
**Related controls:** 04 Purpose restriction, 05 Data minimisation, 17 Erasure, 19 Downloadable data, 21 Secure SDLC, 28 No real data outside production, 29 CAPTCHA, 32 Children's data

## Requirement

What the law asks: the fiduciary is responsible for processing done by its processors (s.8(1)), engages them "only
under a valid contract" (s.8(2)) with security clauses (r.6(1)(f)), and takes "appropriate technical and
organisational measures" (s.8(4), r.6(1)(g)). People can ask who their data was shared with (s.11(1)(b), see 19).
The government may restrict, by notification, transfer to a country or territory outside India (s.16(1)); a law
giving a higher degree of protection or restriction, for example RBI rules, still applies (s.16(2)); and a fiduciary
that transfers data must meet any government order on making that data available to a foreign State or an entity it
controls (r.15). Only a Significant Data Fiduciary may have to keep notified data in India (r.13(4)). DPDP has no
general localisation duty.
What the control means in the app: one maintained map shows, for every data class, where it is collected, which
services process it, where (which country and region) it is stored, who receives it and in which country, on what
ground, why, and for how long. The recipient register lists every processor and fiduciary with its contract.
This control owns the format and location of the registers `dataInventory` and `recipientRegister`: versioned YAML
under `docs/dpdp/`, changed only by reviewed PRs, and loaded by the app as read-only lookups. `purposeRegister` is
owned by 04; this control links rows to it and does not build it.

## Decide before building

Ask the user; do not guess. Record the answers in `.dpdp-kit/project-bindings.md` under "Decisions".
- **D1 Location and format** — Default: registers as `docs/dpdp/data-inventory.yaml` and `docs/dpdp/recipient-register.yaml`; the readable map at `docs/dpdp/data-flow-map.md` (`flowMapLocation`) with a Mermaid diagram generated or checked from them, because YAML diffs in PRs and the app can load it.
- **D2 Granularity** — Default: one row per data class per store or recipient, not per column (`dataInventory` holds the columns).
- **D3 Purposes, grounds and retention** — options: filled by the organisation now / filled progressively. Default: link to `purposeRegister` (see 04) and `retentionSchedule` (see 17); never invent them; mark unknowns `TBD — owner`.
- **D4 Review period** — Default: re-verify against code every 6 months and on every flow change, because integrations drift (policy).
- **D5 Transfer check owner** — who checks each foreign store and recipient against s.16(1) notifications, s.16(2) stricter laws and r.15 orders. Default: the privacy owner, `TBD — owner`.

## Rules

- The map is built from code, not memory: entities and migrations, request DTOs and forms, outbound HTTP clients and SDKs, queues, mail, SMS, AI, storage, analytics and logs. (r.6(1)(g))
- `dataInventory` and `recipientRegister` are versioned YAML files under `docs/dpdp/` (D1), changed only by reviewed PRs and loaded by the app read-only. (policy)
- Every `dataInventory` row names: data class, principal type, child data yes/no, collection point, services, store, store country and region, encrypted yes/no, purpose id, retention, deletion method, code reference. (s.8(4))
- Indirect copies are included: logs, backups, caches, search indexes, exports, email copies, analytics, non-production environments. (r.6(1)(g))
- Every `recipientRegister` row names: recipient, role (processor or fiduciary), data classes, purpose id, ground (consent or the s.7 clause), country and region, contract and date, security clauses yes/no, erasure on instruction yes/no. (s.8(2))
- Every processor has a valid contract with security clauses before data flows to it. (r.6(1)(f))
- Each store and recipient outside India is checked against the current s.16(1) notifications, and the check date is recorded. (s.16(1))
- A store or recipient in a notified restricted country blocks the flow until the owner decides. (s.16(1))
- Stricter laws that restrict transfer (for example RBI payment data) are recorded per data class and followed. (s.16(2))
- Any government order on making data available to a foreign State, or an entity it controls, is recorded and met for the affected recipients. (r.15)
- If the organisation is a Significant Data Fiduciary, data classes notified under r.13(4) are marked and stay in India. (r.13(4))
- Third-party scripts and widgets (CAPTCHA, analytics, chat, error tracking) are recipients too. (see 29)
- The register is detailed enough for 19 to list this person's actual recipients. (s.11(1)(b))
- A PR that adds a field, store or recipient updates the map in the same PR. (see 21)
- The map shows a "last verified against code" date within D4. (policy)

## Implementation steps

1. Collect existing architecture docs as hints; verify each against code.
2. Enumerate stores and personal-data fields into `dataInventory` (entities, migrations, encrypted-field markers).
3. Enumerate outbound flows and third-party scripts into `recipientRegister`; get contract details from the owner.
4. Link each row to a `purposeRegister` id (see 04); mark unknown purposes, grounds and retention `TBD — owner`.
5. Run the transfer check for every foreign store and recipient; record the date.
6. Draw the diagram at `flowMapLocation`; add the flow question to `prTemplate`.

## Deliverable

````markdown
# Personal data flow map: <app>
Last verified against code: <date> · Owner: <role> · Transfer check: <date>

```mermaid
flowchart LR
  U[User browser] -->|HTTPS| GW[API gateway] --> S1[Profile service] --> DB[(Postgres, India region, encrypted)]
  U -->|IP, device signals| CAP[CAPTCHA provider: processor, US]
  S1 -->|ticket text| AI[AI provider: processor, region?]
  S1 -->|order details| P[Delivery partner: fiduciary, India]
```

Registers: `docs/dpdp/data-inventory.yaml`, `docs/dpdp/recipient-register.yaml`. Purposes: see 04.
````

```yaml
# docs/dpdp/data-inventory.yaml (one entry per data class per store)
- class: contact.email
  principal: customer
  child: false
  collectedAt: signup form
  services: [profile-service]
  store: { name: postgres-main, country: IN, region: <region>, encrypted: true }
  purposeIds: [account-service]          # ids from purposeRegister (04)
  retentionClass: account                # from retentionSchedule (17)
  deletion: hard delete by 17
  codeRef: src/profile/entity.ts
# docs/dpdp/recipient-register.yaml
- recipient: captcha-provider
  role: processor
  dataClasses: [network.ip, device.signals]
  purposeIds: [abuse-prevention]
  ground: "TBD — owner"                  # consent, or the exact s.7 clause
  country: US
  contract: { date: <date>, securityClauses: true, eraseOnInstruction: true }
  transferCheck: { date: <date>, s16_1: clear, s16_2: none, r15: none }
  codeRef: src/auth/captcha.ts
```

## Verify

- [ ] Grep entities, migrations and DTOs: every personal-data field maps to an inventory row.
- [ ] Every inventory row has all the listed columns filled or marked `TBD — owner`.
- [ ] Logs, backups, caches, search, analytics and non-prod copies have rows.
- [ ] Grep outbound HTTP clients, SDK imports and `<script src>`: each one that sends personal data is a recipient.
- [ ] Every processor row has a contract date with security clauses = yes; none is blank.
- [ ] Every foreign store or recipient has a transfer-check date and a result.
- [ ] `docs/dpdp/` holds both registers as YAML; the app loads them read-only (no runtime write path).
- [ ] No active flow goes to a country on the current s.16(1) list.
- [ ] Data classes under a stricter law and recipients under an r.15 order are marked, with the rule followed.
- [ ] If an SDF, notified data classes show an India-only store and no foreign recipient.
- [ ] The CAPTCHA, analytics and error-tracking providers appear as recipients.
- [ ] For a test user, 19's "shared with" part matches the register rows linked to that user.
- [ ] A recent PR that added a field or integration also changed the map.
- [ ] "Last verified" date is within D4.

## Evidence for audit

- The map and registers with version history.
- Processor contracts list with dates; the transfer-check record.
- A recent PR showing the map updated alongside a data change.
