# Control 26: Store Secrets Securely (no static secrets in code; vault or workload identity)

**DPDP:** Act s.8(5); Rules r.6(1)(a), r.6(1)(b). The law does not name secrets management; this control is one way to meet the duty.
**Also:** OWASP Secrets Management Cheat Sheet; OWASP ASVS 5.0 V13; NIST SP 800-57 Part 1 (key management)
**Type:** Infra (runtime config, CI, repo hygiene)
**Applies when:** Always.
**Bindings:** `secretStore`, `secretLoader`, `ciSecretStore`, `workloadIdentity`, `secretScanner`, `secretInventory`, `redactionFilter`
**Related controls:** 11 Tokens, 21 Secure SDLC, 22 SAST, 25 TLS, 28 No real data outside production

## Requirement

What the law asks: "reasonable security safeguards to prevent personal data breach" (s.8(5)), including encryption
(r.6(1)(a)) and "appropriate measures to control access to the computer resources" (r.6(1)(b)).
What the control means in the app: every credential that can unlock personal data (DB passwords, signing and
encryption keys, API keys for mail, SMS, payment, AI and partner services) either does not exist because a workload
identity replaces it, or lives in `secretStore`, is readable only by the service that needs it, is rotated, and
never appears in source, CI files, logs, frontend bundles or images.

## Decide before building

Ask the user; do not guess. Record the answers in `.dpdp-kit/project-bindings.md` under "Decisions".
- **D1 Static secret or identity** — options: workload identity / short-lived dynamic credentials / stored secret. Default: workload identity (cloud IAM roles, Kubernetes service-account federation, CI OIDC to the cloud, IAM database auth) wherever the target supports it, because a secret that does not exist cannot leak; a stored secret only where it does not.
- **D2 Secret store** — Default: the cloud provider's native store (AWS Secrets Manager, Azure Key Vault, GCP Secret Manager) or HashiCorp Vault; Kubernetes secrets only with KMS envelope encryption.
- **D3 Delivery to the app** — options: mounted file / runtime fetch / environment variable. Default: runtime fetch or a mounted file; env vars only where the platform offers nothing else, because env vars leak into crash dumps, `/proc` and child processes.
- **D4 Rotation** — Default: static API keys and DB passwords every 90 days and on staff exit; encryption keys yearly with re-wrap; immediately after any exposure (policy).

## Rules

- No secret literal anywhere in the repository or its history: source, config, pipeline files, Dockerfiles, docs, tests. (OWASP)
- A scanner "ignore" comment does not make a committed secret acceptable; the secret is rotated. (OWASP)
- `.env` files are gitignored and never copied into images; images get secrets at runtime. (OWASP)
- Frontend build variables (`VITE_*`, `NEXT_PUBLIC_*`, `REACT_APP_*`) never hold a secret; they are public in the bundle. (OWASP)
- CI reaches the cloud through OIDC federation (`workloadIdentity`) where supported; other CI credentials live in `ciSecretStore`. (see 21)
- Each service can read only its own secrets (per-service role or policy on `secretStore`). (r.6(1)(b))
- Secrets are never logged, echoed in CI output or returned in errors; `redactionFilter` strips them. (OWASP)
- `secretScanner` runs in the security gate and blocks on any finding. (see 21)
- A leaked secret is revoked and rotated first, then removed from code; rewriting history alone fixes nothing. (OWASP)
- Rotation needs no code change: `secretLoader` caches with a short TTL and refetches on an auth failure. (NIST SP 800-57)
- Field-encryption keys come from a KMS or `secretStore`, with the key id stored next to the ciphertext so keys can rotate. (r.6(1)(a))
- Token signing keys are stored here; their algorithm, size and missing-key behaviour are owned by 11. (see 11)
- Non-production never holds production secrets or keys; each environment has its own. (OWASP)
- A service MUST refuse to start when a required secret or signing key is missing; there is no hard-coded or default fallback. (OWASP)
- `secretInventory` lists every secret: name, store, owner, consumer, rotation period, last rotated. (NIST SP 800-57)

## Implementation steps

1. Build `secretInventory`: grep code, CI, Docker and env templates; list every secret and where it lives today.
2. Settle D1–D4. Replace what you can with `workloadIdentity`.
3. Move the rest into `secretStore`; wire `secretLoader` per D3; scope access per service.
4. Move CI credentials to OIDC or `ciSecretStore`.
5. Rotate every secret that was ever committed; add `secretScanner` to the gate.
6. Add secret patterns to `redactionFilter`.

## Deliverable

```yaml
# GitHub Actions: cloud access by OIDC, no stored cloud keys; secret scan in the gate
permissions: { id-token: write, contents: read }
steps:
  - uses: actions/checkout@<full-commit-sha>
    with: { fetch-depth: 0 }                             # full history, or `gitleaks git` sees one commit
  - uses: aws-actions/configure-aws-credentials@<full-commit-sha>
    with: { role-to-assume: arn:aws:iam::<account>:role/ci-deploy, aws-region: <region> }
  - run: gitleaks git --redact --exit-code 1 .          # gitleaks v8.19+; scans history
  - run: gitleaks dir --redact --exit-code 1 dist/      # built frontend bundle
```

```typescript
// Illustrative TypeScript: runtime loader, cached briefly, refetch on auth failure, value never logged
const cache = new Map<string, { value: string; at: number }>();
async function getSecret(name: string, ttlMs = 5 * 60_000): Promise<string> {
  const hit = cache.get(name);
  if (hit && Date.now() - hit.at < ttlMs) return hit.value;
  const value = await secretStore.read(name);           // name comes from config, value from the store
  cache.set(name, { value, at: Date.now() });
  return value;
}
const invalidateSecret = (name: string) => cache.delete(name);   // call on 401/auth error, then retry
```

## Verify

- [ ] `gitleaks git` over the full history finds nothing live (each historic hit has a rotation record).
- [ ] A PR that comments "ignore" on a planted secret still fails the gate.
- [ ] `.env` is in `.gitignore`; `docker history` / image scan of each image shows no `.env` or secret.
- [ ] `gitleaks dir dist/` on the frontend build finds nothing; no secret in `VITE_*`/`NEXT_PUBLIC_*`/`REACT_APP_*`.
- [ ] CI cloud access uses OIDC (no long-lived cloud keys in CI settings); other CI credentials are store references.
- [ ] Each service role can read only its own secrets (policy export or a denied cross-read test).
- [ ] Force an auth error in a test: logs and the API error contain no secret value.
- [ ] A planted secret in a PR fails the gate.
- [ ] Rotate one DB password in the store: the app keeps working without a deploy.
- [ ] Encrypted fields store a key id; decrypting with the previous key version still works.
- [ ] Signing keys in use are in `secretStore` (cross-check with 11).
- [ ] Non-production secret values differ from production (compare hashes, not values).
- [ ] Start a service with one required secret removed: it exits with an error naming the secret (not its value).
- [ ] `secretInventory` is complete against the step-1 grep and shows a last-rotated date within D4.

## Evidence for audit

- `secretInventory` export.
- Secret-scan CI runs (history and bundle) and the OIDC configuration.
- Store access-policy export per service.
