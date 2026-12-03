# Control 25: Enforce TLS 1.2+ (encryption in transit on every hop)

**DPDP:** Act s.8(5); Rules r.6(1)(a). The law names encryption but sets no protocol version; the values below are standards.
**Also:** NIST SP 800-52 Rev. 2; Mozilla Server Side TLS ("Intermediate"); RFC 6797 (HSTS); RFC 8996 (TLS 1.0/1.1 deprecated)
**Type:** Infra (edge, services, database, outbound calls)
**Applies when:** Always.
**Bindings:** `edgeTls`, `hstsSource`, `serviceTls`, `dbTls`, `outboundClients`, `certManager`, `alertSink`
**Related controls:** 11 Tokens, 23 Vulnerability scans, 26 Secrets, 27 Data-flow map

## Requirement

What the law asks: "reasonable security safeguards to prevent personal data breach" (s.8(5)), including "securing of
personal data through encryption" (r.6(1)(a)).
What the control means in the app: every hop that carries personal data uses TLS 1.2 or 1.3 with forward-secret
AEAD cipher suites and verified certificates: browser → edge, edge → app, app → app, app → database and cache, app →
third parties (HTTP, SMTP, SFTP). Plain HTTP and TLS 1.0/1.1 are refused, not just discouraged.

## Decide before building

Ask the user; do not guess. Record the answers in `.dpdp-kit/project-bindings.md` under "Decisions".
- **D1 Where TLS terminates** — discover from infra code first (CDN, load balancer, ingress, app); ask only if infra is outside the repo. Default: terminate at the edge and re-encrypt to the app, because a hop inside a private network is still a hop.
- **D2 Internal hops** — options: TLS or mTLS on every hop / plaintext inside one private subnet as a written, expiring exception. Default: TLS on every hop (a service mesh or internal CA makes this cheap), because zero-trust guidance (NIST SP 800-207) does not trust the network.
- **D3 1.3 only or 1.2+** — Default: 1.2+ with the Mozilla Intermediate suites, because some enterprise and partner clients lack 1.3; move to 1.3-only when the client list allows.
- **D4 HSTS scope** — options: host only / `includeSubDomains` / plus preload. Default: `max-age=63072000; includeSubDomains`, rolled out with a short max-age first, because one HTTP-only subdomain breaks under includeSubDomains.

## Rules

- Public endpoints accept only TLS 1.2 and 1.3. (NIST SP 800-52)
- TLS 1.2 uses only ECDHE key exchange with AEAD ciphers (AES-GCM, ChaCha20-Poly1305); no RSA key exchange, CBC, 3DES or RC4. (Mozilla TLS)
- HTTP is redirected to HTTPS at the edge (or port 80 is closed for APIs). (Mozilla TLS)
- HTTPS responses carry `Strict-Transport-Security` per D4, sent only over HTTPS. (RFC 6797)
- Internal hops use TLS per D2; any plaintext exception is written down with an owner and an expiry. (r.6(1)(a))
- Database and cache connections use TLS with full verification (Postgres `sslmode=verify-full`, MySQL `VERIFY_IDENTITY`, Redis `tls` with CA). (r.6(1)(a))
- No client disables certificate checks (`rejectUnauthorized: false`, `verify=False`, `InsecureSkipVerify`), in any environment; self-signed internal endpoints use a pinned internal CA. (OWASP)
- Outbound HTTP clients set a minimum of TLS 1.2 where the runtime default is lower. (NIST SP 800-52)
- Outbound mail uses SMTP with STARTTLS required (or implicit TLS); file transfers use SFTP or HTTPS, never FTP. (r.6(1)(a))
- The frontend loads APIs, assets and websockets only over `https://` and `wss://` (no mixed content). (OWASP)
- Certificates use RSA ≥ 2048 or ECDSA P-256 keys, renew automatically via `certManager`, and alert `alertSink` 21 days before expiry. (Mozilla TLS; policy)

## Implementation steps

1. Map every hop and its owner: `edgeTls`, `serviceTls`, `dbTls`, `outboundClients`. Cross-check against the data-flow map (27).
2. Read the config of each; where infra is outside the repo, record "check in console" and ask the owner.
3. Set protocols, ciphers and the redirect at `edgeTls`; add HSTS at `hstsSource`.
4. Enable TLS on internal hops per D2 and verified TLS for DB, cache, mail and file transfer; remove bypasses.
5. Set up `certManager` renewal and expiry alerts to `alertSink`.
6. Run the external checks under Verify.

## Deliverable

```nginx
# nginx, Mozilla Intermediate (generate exact lines with ssl-config.mozilla.org for your version)
ssl_protocols TLSv1.2 TLSv1.3;
ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305;
ssl_prefer_server_ciphers off;
add_header Strict-Transport-Security "max-age=63072000; includeSubDomains" always;
```

```hcl
# AWS (shape): CloudFront TLSv1.2_2021 and the ALB TLS13-1-2-Res policy allow only ECDHE + AEAD suites
# (the non-Res ALB TLS13-1-2 policies still allow CBC)
viewer_certificate { minimum_protocol_version = "TLSv1.2_2021"  ssl_support_method = "sni-only"  acm_certificate_arn = var.cert_arn }
resource "aws_lb_listener" "https" { ssl_policy = "ELBSecurityPolicy-TLS13-1-2-Res-2021-06" }
```

```typescript
// outbound and DB clients: verified, TLS 1.2 minimum, internal CA instead of a bypass
const agent = new https.Agent({ minVersion: "TLSv1.2", ca: internalCa, rejectUnauthorized: true });
// node-postgres: put TLS in `ssl`, not in the URL; an sslmode in the URL replaces this object and drops `ca`
const db = new Pool({ connectionString: dbUrl, ssl: { ca: rdsCa, rejectUnauthorized: true } }); // hostname checked
```

## Verify

- [ ] `testssl.sh <host>` (or SSL Labs) on every public host, API hosts included: only TLS 1.2/1.3 offered.
- [ ] The same scan lists no non-forward-secret, CBC, 3DES or RC4 suite.
- [ ] `curl -sI http://<host>` returns 301/308 to `https://`.
- [ ] `curl -sI https://<host>` shows HSTS with the D4 value.
- [ ] Every hop in the step-1 map is TLS, or has a written exception with an owner and an unexpired date.
- [ ] DB, cache config in every environment uses full verification (`sslmode=verify-full`, or a driver `ssl` object with a CA and verification on).
- [ ] `grep -rnE "rejectUnauthorized: ?false|verify=False|InsecureSkipVerify: ?true"` finds nothing outside tests.
- [ ] Outbound client setup sets `minVersion` where the runtime default is lower.
- [ ] Mail config requires STARTTLS; no `ftp://` in code or config.
- [ ] Browser devtools on main pages: no mixed-content warnings; no `http://` or `ws://` URLs in the frontend build.
- [ ] The scan shows key type and size as required; the expiry alert rule exists and fired in a test.

## Evidence for audit

- TLS scan output per public host, dated.
- Edge and load balancer policy config (IaC or console export); the hop map with TLS status.
- DB TLS setting per environment; certificate renewal and alert config.
