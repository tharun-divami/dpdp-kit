# Control NN: <Control name> (<one-phrase plain meaning>)

**DPDP:** <Act s.N(x); Rules r.N(x). Official text only, see `../reference/dpdp-law.md`>
**Also:** <other law or standard, labelled, e.g. "CERT-In Directions 2022; OWASP ASVS 5.0 V3". Delete if none.>
**Type:** Feature | Infra | Process
**Applies when:** <"Always" or the condition, e.g. "the product can have users under 18">
**Bindings:** `<bindingName>`, ... (resolved in `.dpdp-kit/project-bindings.md`; shared names in `../reference/conventions.md`)
**Related controls:** <NN Name, NN Name>

## Requirement

What the law asks: <short quote or paraphrase of the official text, with section and rule numbers>
What the control means in the app: <2-3 lines; what must be true for a user or an auditor>

## Decide before building

Ask the user; do not guess. Record the answers in `.dpdp-kit/project-bindings.md` under "Decisions".
- **D1 <topic>** — options: <a> / <b>. Default: <a>, because <reason>. <Legal values: `TBD — <owner>`.>

## Rules

- <MUST / MUST NOT statement, one per line, testable.> (<source tag: s.N / r.N / CERT-In / standard / policy>)

## Implementation steps

1. <Ordered steps. Each names the binding it uses or the file it creates.>

<!-- Type = Feature: keep the two pattern sections, delete Deliverable. -->
## Correct pattern

```typescript
// Illustrative TypeScript: adapt to the host stack using the bindings.
```

## Bad pattern

```typescript
// The mistake people actually make, with a BAD: comment.
```

<!-- Type = Infra or Process: keep Deliverable, delete the two pattern sections. -->
## Deliverable

What to produce and where: <CI job / config snippet / document skeleton with headings>

```yaml
# minimal working skeleton
```

## Verify

- [ ] <check that proves a Rule; every Rule has at least one>

## Evidence for audit

- <artifact an auditor can be handed: screenshot, sample record, register row, CI run, signed doc>
