# Control 21: Secure SDLC (no change ships without review and security gates)

**DPDP:** Act s.8(4), s.8(5); Rules r.6(1)(g). The law names no SDLC practice; this control is one way to meet the general duty.
**Also:** NIST SP 800-218 (SSDF) PO, PS, PW; SLSA v1.0; OWASP SAMM; GitHub Actions security hardening guide
**Type:** Process (repo + CI)
**Applies when:** Always.
**Bindings:** `ciSystem`, `branchProtection`, `prTemplate`, `codeOwners`, `securityGate`, `threatModelDoc`, `findingTracker`
**Related controls:** 22 SAST, 23 Vulnerability scans, 24 Security UAT, 26 Secrets, 27 Data-flow map

## Requirement

What the law asks: "appropriate technical and organisational measures" (s.8(4)) and "reasonable security safeguards
to prevent personal data breach" (s.8(5)), including "appropriate technical and organisational measures to ensure
effective observance of security safeguards" (r.6(1)(g)).
What the control means in the app: no change reaches production without a reviewed pull request, passing build,
test and security gates, and a recorded privacy and security check for changes that touch personal data. The
process is written down and enforced by tooling, with no silent bypass.

## Decide before building

Ask the user; do not guess. Record the answers in `.dpdp-kit/project-bindings.md` under "Decisions".
- **D1 Reviewers** — options: 1 approval / 2 approvals / 1 approval plus a code owner on sensitive paths. Default: 1 approval from someone other than the author, plus a code owner for auth, personal-data, CI and infra paths.
- **D2 Blocking gates** — Default: build, tests, lint, SAST (22), SCA (23) and secret scan (26) block on new high or critical findings; medium findings warn.
- **D3 Bypass** — options: nobody / break-glass with a record. Default: nobody bypasses on the default branch, admins included; an emergency fix uses a break-glass procedure that opens a `findingTracker` ticket and is reviewed within 2 working days (policy).
- **D4 Threat model trigger** — Default: a short threat model for any change that adds a personal-data field, store, recipient or auth flow; other changes use the PR checklist only.
- **D5 CI** — options: the existing CI / a new one. Default: the CI the project already has (`ciSystem`), because a second CI splits the gates.

## Rules

- The default and release branches are protected: no direct pushes, no force pushes, PR plus approval and passing required checks. (NIST SSDF PS.1)
- The protection applies to admins; any bypass follows D3 and leaves a ticket. (policy)
- Every PR runs `securityGate` in CI: build, tests, lint, SAST (see 22), SCA (see 23) and secret scan (see 26). (NIST SSDF PW.7)
- Local pre-commit hooks are a convenience and never the only gate. (policy)
- Every environment pipeline (dev, test, pre-prod, prod) uses or depends on the same gate. (policy)
- The PR template has a "Personal data and security impact" checklist: new fields, new store, new recipient, auth change, logging of personal data. (r.6(1)(g); policy)
- A ticked "new field, store or recipient" requires the data-flow map update in the same PR. (see 27)
- Changes that meet D4 link a threat model in `threatModelDoc` before merge. (NIST SSDF PW.1)
- `codeOwners` covers auth, session, crypto, personal-data handling, CI and infra paths. (policy)
- Third-party CI actions and images are pinned to a full commit SHA or digest, never a moving tag. (SLSA)
- Workflows declare least-privilege token permissions (`contents: read` by default). (OWASP)
- Untrusted PR code never runs with secrets: no `pull_request_target` that checks out the PR head. (OWASP)
- CI credentials come from the CI secret store or OIDC federation, never the pipeline file. (see 26)
- Release builds produce an SBOM and provenance attestation (see 23). (SLSA)
- `docs/secure-sdlc.md` states the gates, owners and break-glass path, with an owner and a review date. (r.6(1)(g); policy)

## Implementation steps

1. Inventory: branch protection, every pipeline per environment, hooks, PR template, CODEOWNERS.
2. Settle D1–D5.
3. Build `securityGate` as one reusable workflow or stage in `ciSystem`; call it from every pipeline.
4. Turn on `branchProtection` with the gate as a required check and admin enforcement.
5. Add the checklist to `prTemplate`, paths to `codeOwners`, and a template in `threatModelDoc`.
6. Write `docs/secure-sdlc.md`; route bypasses and gate failures to `findingTracker`.

## Deliverable

```yaml
# .github/workflows/security-gate.yml (shape; adapt to the project's CI)
name: security-gate
on: [pull_request]
permissions:
  contents: read
jobs:
  gate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@<full-commit-sha>
      - run: <install from lockfile, e.g. npm ci>
      - run: <lint> && <unit tests>
      - run: <SAST, fail on new high/critical>          # control 22
      - run: <SCA, fail on new high/critical>           # control 23
      - run: <secret scan, fail on any finding>         # control 26
```

```markdown
<!-- .github/pull_request_template.md excerpt -->
**Personal data and security impact**
- [ ] Adds or changes a personal-data field or store (update the data-flow map, control 27)
- [ ] Sends personal data to a new recipient (update the recipient register, control 27)
- [ ] Touches auth, session, crypto or logging (threat model link: ___ )
- [ ] None of the above
```

## Verify

- [ ] `git push origin main` and `git push --force` are rejected, also for an admin account.
- [ ] A test PR with a failing test, a planted SAST high and a planted secret cannot be merged.
- [ ] Grep every pipeline file: each environment pipeline calls the gate; no commented-out gate step.
- [ ] A commit made with `--no-verify` (local hook skipped) is still blocked by the CI gate.
- [ ] A test PR touching an auth path requests the code owner automatically.
- [ ] Sample of 5 recent PRs that ticked "new field/store/recipient": each updates the map and links a threat model where D4 applies.
- [ ] Grep workflows: no `uses:` without a 40-character SHA, no `:latest` image.
- [ ] Every workflow has a `permissions:` block; no `pull_request_target` with a PR-head checkout.
- [ ] Grep pipeline files for credential patterns: none.
- [ ] The latest release has an SBOM and provenance attached.
- [ ] `docs/secure-sdlc.md` exists with an owner and a review date within the last year.
- [ ] Every bypass in the last quarter has a `findingTracker` ticket.

## Evidence for audit

- Branch protection export showing admin enforcement and required checks.
- A CI run where the gate passes and one where it blocks.
- `docs/secure-sdlc.md`, the PR template, CODEOWNERS, and one threat model.
