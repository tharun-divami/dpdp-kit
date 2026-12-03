# Control 16: Forward Logs to a SIEM (ship security and audit logs to a separate store that raises alerts)

**DPDP:** Act s.8(5); Rules r.6(1)(c), r.6(1)(f), r.8(3) (Illustration Case 2). Official text: `../reference/dpdp-law.md`
**Also:** CERT-In Directions 2022 (location and 180 days, owned by 15); RFC 5425; NIST SP 800-92; OWASP Logging Cheat Sheet
**Type:** Infra
**Applies when:** Always
**Bindings:** `eventLogger`, `auditRecorder`, `redactionFilter`, `logShipper`, `siemStore`, `alertSink`, `clockSource`, `recipientRegister` (resolved in `.dpdp-kit/project-bindings.md`; shared names in `../reference/conventions.md`)
**Related controls:** 13 Enable CRUD logs, 14 Track failed attempts, 15 Retain logs, 25 Enforce TLS, 27 Document data flows, 30 Notify users of a breach

## Requirement

What the law asks: reasonable security safeguards (s.8(5)) that include "visibility on the accessing of such personal data, through appropriate logs, monitoring and review, for enabling detection of unauthorised access, its investigation and remediation" (r.6(1)(c)). A processor must be bound by contract to security safeguards (r.6(1)(f)) and must also keep the data and logs for at least one year (r.8(3), Case 2). Failing s.8(5): up to ₹250 crore (Schedule, item 1).
What the control means in the app: every security and audit record that 13 and 14 define leaves its source promptly, over an authenticated encrypted channel, into a separate store the source teams cannot change. Outages lose nothing silently, a silent source raises an alert, and named alert rules turn records into detections.

## Decide before building

Ask the user; do not guess. Record the answers in `.dpdp-kit/project-bindings.md` under "Decisions".
- **D1 What is forwarded** — options: security events only / security events, audit trail and access logs / everything. Default: security events, audit trail and access logs, because r.6(1)(c) needs reads and changes, and "everything" adds cost and personal data. The event lists themselves: see 13 and 14.
- **D2 Who runs the SIEM** — options: own team / separate security team / hosted provider. Default: a separate security team where one exists, else own team, for separation of duties. A hosted provider is a processor: list it in `recipientRegister` with a contract (r.6(1)(f)) and its own one-year minimum (r.8(3)).
- **D3 Where the SIEM stores data** — options: India region / any region. DPDP has no localisation duty (s.16). Default: India region when the CERT-In Directions apply to the organisation (see 15), otherwise the team's choice recorded in 27.
- **D4 Shipping path** — options: node or sidecar agent / library in each service / both. Default: agent where the platform allows, because delivery then survives an application crash; library for components with no agent.
- **D5 Transport** — options: syslog over TLS (RFC 5425) / HTTPS to a collector API / vendor agent protocol. Default: whichever the SIEM supports, with mutual TLS where the receiver supports it. TLS settings: see 25.
- **D6 Outage behaviour** — options: buffer and retry / drop and count / fail closed for listed actions. Default: bounded disk buffer sized for one day of peak volume with an alert at 80%, and fail closed only for a short list of admin actions the team names, because stopping logging is the attacker's goal.
- **D7 Alert rules and owners** — Default starter set: repeated sign-in failures, access-control denials, privileged and bulk-export actions, rights-request spikes, logging disabled, silent source, clock drift. Each rule has an owner and a response. Thresholds: the "Detection alerts" defaults in `../reference/conventions.md`, owned here.
- **D8 Silent-source threshold** — Default: alert when a source sends nothing for twice its normal maximum gap, or 5 minutes for always-busy sources (the conventions `log.pipeline.gap` default), because a stopped shipper looks exactly like a quiet night.

## Rules

**Scope and format**
- Every component that writes the events of 13 and 14 forwards them to `siemStore`, or has a recorded exception with owner, end date and compensating control. (r.6(1)(c))
- Local files, console output or one cloud log group are never the only copy of a security record. (NIST 800-92)
- Records carry the canonical log fields as JSON lines, and the collector maps them to the SIEM schema without dropping any. (see 13)
- `at` comes from `clockSource` on every sender; clock sync and drift limits are owned by 15. (see 15)
- A caller-supplied `requestId` is checked against a fixed pattern and length and replaced if it fails. (OWASP)
- Values are encoded so that a line break or control character cannot create, split or hide a record. (OWASP)

**Content protection**
- `redactionFilter` runs at the source before shipping and again at the collector; secrets, tokens, OTPs, names, emails, phone numbers and field values never reach the SIEM. (OWASP)

**Transport and delivery**
- Logs travel only over TLS with the receiver authenticated; plain TCP or UDP is not used outside an isolated management network. (RFC 5425)
- The collector accepts records only from listed senders. (policy)
- When the SIEM is unreachable, `logShipper` buffers in a bounded disk queue, retries with back-off, and keeps each record until delivery is acknowledged. (NIST 800-92)
- No record is dropped silently: every drop is counted and alerted through `alertSink`. (r.6(1)(c))

**The SIEM store**
- Source-team and application accounts cannot change or delete SIEM records, and every access to and admin action on the SIEM is itself logged. (r.6(1)(c))
- Retention, location, integrity and erasure of the forwarded copy at the end of the period follow 15. (see 15)
- A hosted SIEM is listed in `recipientRegister` with a contract that carries security safeguards. (r.6(1)(f))
- A hosted SIEM keeps the forwarded logs for at least the one-year minimum before erasure. (r.8(3))

**Detection**
- Each D7 alert rule has a named owner and response, and a confirmed personal data breach is handed to 30. (r.6(1)(c))
- The conventions "Detection alerts" defaults are all loaded: ≥ 20 `authz.denied` per actor in 10 min, any `token.reuse`, any `auth.lock` on a staff account, an export or bulk read over 3× the actor's 30-day daily average, any logging `config.change`, and `log.pipeline.gap` over 5 min. (policy)
- Credential-stuffing signals that 12 sends here alert: one address failing on ≥ 50 distinct identifiers in 15 min, and one `identifierHash` failing from ≥ 10 distinct addresses in 15 min. (policy; OWASP)
- A silent source, repeated delivery failure, logging disabled, a buffer over its threshold and clock drift each raise an alert. (r.6(1)(c))
- The forwarding path, including an outage and a forged record, is tested before release and at least every quarter. (policy)

## Implementation steps

1. Find every log source and existing forwarder. Resolve `eventLogger`, `auditRecorder`, `logShipper`, `siemStore` and `alertSink`. Ask D1–D8.
2. Make every service write canonical-field JSON through `eventLogger` and `auditRecorder`, with `at` from `clockSource` and `redactionFilter` applied before output.
3. Deploy `logShipper` per D4 with the buffer of D6 and the transport of D5; restrict senders at the collector.
4. Set up `siemStore` access: read for named roles, no write or delete for source teams, admin actions logged. If hosted, add it to `recipientRegister` with the contract (D2). Retention and location: apply 15.
5. Load the alert rules of D7 and D8, each routed to `alertSink` with an owner.
6. Run the Verify checks, then schedule the quarterly path test.

## Deliverable

Shipper and collector skeleton (map the keys to the shipper in use) and starter alert rules, in the repo under `ops/logging/`:

```yaml
# ops/logging/shipper.yaml
sources:  { app: { type: file, include: ["/var/log/app/*.jsonl"] } }  # canonical-field JSON lines
transforms:
  redact:   { type: redactionFilter, inputs: [app], drop_fields: [token, password, otp, email, phone] }
  validate: { type: remap, inputs: [redact], request_id_pattern: "^[A-Za-z0-9-]{8,64}$", on_fail: replace }
sinks:
  siem:
    type: syslog_tls            # or https; RFC 5425
    inputs: [validate]
    tls: { min_version: "1.2", ca_file: /etc/siem/ca.pem, crt_file: /etc/siem/client.pem, verify_peer: true }
    buffer: { type: disk, max_size_bytes: 10737418240, when_full: block }  # D6; never drop silently
    retry: { backoff: exponential, max_interval_secs: 300 }
health_alerts: { buffer_fill_pct: 80, drop_count_gt: 0 }
---
# ops/logging/alerts.yaml (owners from D7; thresholds: conventions "Detection alerts", D8)
- id: signin-failures-burst
  when: eventType == "auth.signin" and outcome == "failure"
  group_by: [identifierHash, sourceAddress]          # actorId is empty for unknown identifiers
  threshold: { count: 10, window: 15m }
  owner: "<role>"
- id: access-denials
  when: eventType == "authz.denied"
  group_by: [actorId]
  threshold: { count: 20, window: 10m }
  owner: "<role>"
- id: refresh-token-reuse
  when: eventType == "token.reuse"
  threshold: { count: 1 }
  owner: "<role>"
- { id: staff-lock, when: 'eventType == "auth.lock" and actorType == "staff"', threshold: { count: 1 }, owner: "<role>" }
- { id: bulk-export, when: 'eventType in ["data.export", "data.list"]', group_by: [actorId], threshold: { over_baseline: 3x, baseline: 30d-daily-avg }, owner: "<role>" }
- { id: stuffing-by-address, when: 'eventType == "auth.signin" and outcome == "failure"', group_by: [sourceAddress], threshold: { distinct: identifierHash, count: 50, window: 15m }, owner: "<role>" }
- { id: stuffing-by-identifier, when: 'eventType == "auth.signin" and outcome == "failure"', group_by: [identifierHash], threshold: { distinct: sourceAddress, count: 10, window: 15m }, owner: "<role>" }
- id: source-silent
  when: no_events_from(source) for "<D8>"
  owner: "<role>"
- id: logging-disabled
  when: (eventType == "config.change" and resourceType == "logging") or eventType == "log.pipeline.gap"
  owner: "<role>"
```

## Verify

- [ ] A sign-in failure, an access denial and an audit-trail change from each service appear in the SIEM within the agreed delay with every canonical field.
- [ ] Each source listed in the inventory of 15 shows records in the SIEM in the last 24 hours, or has an exception entry.
- [ ] `requestId` set to a value with a line break, quotes or 500 characters is replaced and creates no extra record.
- [ ] Records seeded with a test token, password, email and phone reach the SIEM with those values removed.
- [ ] A connection without a valid certificate, or over plain TCP or UDP, is refused; an unlisted host cannot send.
- [ ] With the SIEM down for one hour, records buffer and arrive after recovery with none missing; the 80% buffer alert fires.
- [ ] Forcing the buffer full raises a drop alert; no drop goes uncounted.
- [ ] A source-team account cannot change or delete a SIEM record, and its attempt appears in the SIEM access log.
- [ ] The forwarded copy's retention and region match the register of 15.
- [ ] A hosted SIEM appears in `recipientRegister` with a signed contract that covers safeguards and the one-year minimum.
- [ ] Simulated repeated sign-in failures fire the alert to its owner; stopping one shipper fires the silent-source alert within the D8 time.
- [ ] In a test environment, each conventions default fires once: 20 denials in 10 min, one `token.reuse`, a staff lock, an export 3× over baseline, a logging `config.change`; so do 50 identifiers failing from one address and one identifier failing from 10 addresses.
- [ ] The last quarterly path test (outage and forged record) has a dated result.

## Evidence for audit

- Shipper and collector configuration, and the sender allow-list.
- Alert rule list with owners, plus samples of fired alerts and their responses.
- Results of the outage, forgery, redaction and tamper tests, with dates.
- SIEM access roles and a sample of its access log.
- Processor contract and `recipientRegister` entry for a hosted SIEM.
- Pipeline-health report for a recent period: volume, lag, drops and silent sources.
