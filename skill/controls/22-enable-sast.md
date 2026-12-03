# Control 22: Enable SAST (static code and config scanning on every change)

**DPDP:** Act s.8(4), s.8(5); Rules r.6(1)(g). The law does not name SAST; this control is one way to meet the general duty.
**Also:** NIST SP 800-218 (SSDF) PW.7, RV.3; OWASP ASVS 5.0; OWASP Source Code Analysis Tools list
**Type:** Process (CI)
**Applies when:** Always.
**Bindings:** `ciSystem`, `securityGate`, `sastTool`, `iacScanTool`, `sastConfig`, `findingTracker`
**Related controls:** 21 Secure SDLC, 23 Vulnerability scans, 24 Security UAT, 26 Secrets

## Requirement

What the law asks: "appropriate technical and organisational measures" (s.8(4)) and "reasonable security safeguards
to prevent personal data breach" (s.8(5)), made effective in practice (r.6(1)(g)).
What the control means in the app: every pull request and release build scans the source code and the
infrastructure-as-code for insecure patterns with a pinned rule set. New high and critical findings block the merge.
Every open finding has an owner and a decision.

## Decide before building

Ask the user; do not guess. Record the answers in `.dpdp-kit/project-bindings.md` under "Decisions".
- **D1 Tool** — options: what the organisation already licenses (SonarQube, Checkmarx, Fortify) / Semgrep / CodeQL. Default: Semgrep or CodeQL if nothing exists, because both run in CI without a server.
- **D2 Rule set** — options: named packs plus local rules / rules vendored into the repo / the tool's "auto" mode. Default: named packs (for example `p/default` and `p/owasp-top-ten`, or CodeQL `security-extended`) plus local rules, because "auto" picks rules from the repo's languages and changes silently. Registry packs are not versioned; vendor the rules if results must be exactly reproducible.
- **D3 Gate** — Default: block on new high or critical findings against the default-branch baseline; report medium and low.
- **D4 Infrastructure-as-code** — options: scan Terraform, Kubernetes, Dockerfiles and CI files / skip. Default: scan with Checkov, Trivy config or similar if the repo has any IaC.
- **D5 Where findings live** — Default: SARIF uploaded to the code host plus tickets in `findingTracker` for every open high or critical.

## Rules

- SAST runs automatically in CI on every PR and on the release branch, as a step of `securityGate`. (see 21)
- The step is live in every pipeline that builds deployable code; a commented-out step counts as absent. (policy)
- The scanner version is pinned and the rule set is named explicitly (D2); no "auto" config and no `latest` tag. (policy)
- New high or critical findings fail the build; the full repo is scanned nightly against the baseline. (NIST SSDF PW.7)
- IaC, Dockerfiles and CI files are scanned when present (D4). (NIST SSDF PW.7)
- A suppression needs an inline rule id and reason, and a reviewer approval in the PR. (policy)
- A suppression that hides a real issue, such as a committed secret marked "ignore", is itself a finding. (policy)
- Scanner tokens come from the CI secret store, never the pipeline file. (see 26)
- Results are kept per run (SARIF or dashboard), and every open high or critical has a ticket with an owner. (NIST SSDF RV.2)
- Recurring findings get a local rule so the class of bug is blocked for good. (NIST SSDF RV.3)

## Implementation steps

1. Find existing SAST: CI stages (including commented-out ones), tool configs, old reports.
2. Settle D1–D5; write `sastConfig` (packs, versions, severity map, suppression format).
3. Add the SAST and IaC steps (`sastTool`, `iacScanTool`) to `securityGate` in `ciSystem`; call the gate from every pipeline.
4. Add a nightly full scan that refreshes the baseline.
5. Triage the current baseline into `findingTracker`.

## Deliverable

```yaml
# GitHub Actions steps (shape; adapt to the project's CI and tool)
# checkout needs fetch-depth: 0 so the baseline commit exists
- name: SAST (Semgrep OSS, named packs, new findings only)
  run: >
    semgrep scan --config p/default --config p/owasp-top-ten --severity ERROR --error
    --baseline-commit "${{ github.event.pull_request.base.sha }}" --sarif --output semgrep.sarif
- name: IaC scan
  run: trivy config --exit-code 1 --severity HIGH,CRITICAL .
- if: always()                                    # upload even when the scan failed the job
  uses: github/codeql-action/upload-sarif@<full-commit-sha>
  with: { sarif_file: semgrep.sarif }
```

```groovy
// Jenkins: the stage is live in every deployable pipeline and waits for the quality gate
stage('SAST') { steps { withSonarQubeEnv('<server>') { sh '<scanner> -Dsonar.qualitygate.wait=true' } } }
```

## Verify

- [ ] A PR adding a known high pattern (for example `eval(req.query.x)` or a SQL string built from input) fails CI.
- [ ] Grep every pipeline file (including Jenkinsfiles): each deployable pipeline has a live SAST step.
- [ ] Grep CI config: no `--config auto`, no `:latest` scanner image.
- [ ] A PR touching a file with a pre-existing finding passes; a PR adding a new high fails.
- [ ] A PR adding a public S3 bucket or a root container in IaC fails.
- [ ] Every suppression in the repo has a rule id and a reason; each was approved in its PR.
- [ ] Search suppressions near secrets or credentials: none hides a real secret.
- [ ] No scanner token is literal in any CI file.
- [ ] The last 30 days have a stored result per run; every open high or critical has a ticket and owner.
- [ ] The top 3 recurring finding types have a local rule or a closed root-cause ticket.

## Evidence for audit

- The latest SAST and IaC run with date and commit, and the nightly baseline run.
- `findingTracker` export: open and closed counts, owners, ages.
- The suppression list with reasons.
