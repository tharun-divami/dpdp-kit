# Control 11: OAuth2 and Token Protection (tokens that open personal data cannot be stolen, forged or reused)

**DPDP:** s.8(4), s.8(5); r.6(1)(b), r.6(1)(g). A breach that results is notified under s.8(6) and r.7 (see 30).
**Also:** RFC 9700 (OAuth 2.0 Security BCP), RFC 7636 (PKCE), RFC 8252 (native apps), RFC 9068 (JWT access tokens), RFC 8725 (JWT BCP), RFC 7518; OWASP ASVS 5.0 V9, V10
**Type:** Feature
**Applies when:** the product issues or accepts OAuth2 or OIDC tokens, or any signed token for API or mobile clients
**Bindings:** `authFlowClient`, `tokenIssuer`, `tokenValidator`, `sessionStore`, `secretStore`, `eventLogger`, `clockSource`
**Related controls:** 06 SSO and MFA, 08 Unique IDs, 09 Auto logout, 10 Injection, XSS and CSRF, 12 Rate limits, 13 CRUD logs, 15 Log retention, 25 TLS, 26 Secrets

## Requirement

What the law asks: "appropriate technical and organisational measures" (s.8(4)) and "reasonable security safeguards to prevent personal data breach" (s.8(5)), including measures "to control access to the computer resources" (r.6(1)(b)) and technical and organisational measures to make them work (r.6(1)(g)). The law does not name tokens; this control is one such safeguard.
What the control means in the app: browsers never hold tokens; a backend-for-frontend keeps them and the browser holds only the session cookie (cookie and server-side session: see 09). API and mobile clients get short access tokens and rotating refresh tokens tracked in `sessionStore`, so idle timeout, logout and theft detection still work. A token is accepted only by the service, for the type and for the time it was made for.

## Decide before building

Ask the user; do not guess. Record the answers in `.dpdp-kit/project-bindings.md` under "Decisions".
- **D1 Access token format** — options: signed JWT (RFC 9068) / opaque token with introspection. Default: signed JWT, because a 5-minute life makes a per-request lookup unnecessary while `sessionStore` handles revocation at refresh.
- **D2 Signing algorithm** — options: asymmetric (ES256 or EdDSA) / HS256 with one key per issuer–audience pair. Default: asymmetric, because a verifying service then holds only public keys and cannot mint tokens.
- **D3 Sender-constrained tokens** — options: none (rotation and reuse detection) / DPoP or mutual TLS for high-risk APIs. Default: none, because rotation with reuse detection is accepted by RFC 9700 and needs no client key support.
- **D4 Signing-key rotation** — options: every 90 days / every 12 months / on compromise only. Default: every 90 days and at once on compromise, with overlap through the JWKS, because routine rotation proves the procedure works. (policy)
- **D5 Service-to-service calls** — options: workload identity / short-lived client-credentials tokens per audience / mutual TLS. Default: workload identity where the platform offers it, otherwise client-credentials tokens, because no long-lived secret is stored.

## Rules

**Clients and storage**
- A browser client MUST use a backend-for-frontend: tokens stay on the server and the browser holds only the session cookie (see 09). (policy; RFC 9700)
- API and mobile clients MUST send access tokens only in the `Authorization` header, never in a URL or query string. (RFC 6750; RFC 9700)
- Mobile apps MUST keep refresh tokens only in the iOS Keychain or Android Keystore-backed storage, and delete them on logout. (OWASP MASVS)
- Native apps MUST sign in through the system browser, not an embedded web view, and are public clients: no client secret is shipped in the app. Token responses MUST send `Cache-Control: no-store`. (RFC 8252; RFC 6749)

**Sign-in flows and redirects**
- Every flow MUST use the authorization code grant with PKCE `S256`; the implicit and password grants MUST NOT be used. A token request carrying a `code_verifier` for a code issued without a challenge MUST be refused (PKCE downgrade). (RFC 9700)
- `state`, `nonce` and the PKCE verifier MUST be random, bound to the session that started the flow, and single-use. With more than one provider, the callback MUST check that the response `iss` is the provider the request went to. (RFC 9700; RFC 9207)
- ID-token validation and account linking by issuer plus subject: see 06. External ID tokens are consumed at sign-in and never forwarded to other services. (policy)
- Redirect URIs MUST match a registered value exactly and use `https`, except loopback (`http://127.0.0.1:{port}`) or a claimed scheme for native apps. Post-sign-in targets MUST NOT come from user input. The callback page MUST load no third-party resources and send `Referrer-Policy: no-referrer`. (RFC 8252; RFC 9700)
- Authorisation codes MUST be single-use and expire within 10 minutes; a second use MUST revoke tokens already issued from that code. (RFC 6749)

**Issuing tokens (`tokenIssuer`)**
- Access tokens MUST live 5 minutes or less (policy), and MUST carry `iss`, `sub` (opaque, see 08), `aud`, `exp`, `iat`, `jti`, `client_id` and only the scopes the audience needs, with header `typ: at+jwt`. (RFC 9068)
- Tokens the product issues MUST NOT contain email, name, phone or other direct identifiers. (policy; see 08)
- The algorithm MUST come from an allow list and `none` MUST NOT be accepted; an HS256 key MUST be random and at least 256 bits; each key is used with exactly one algorithm. (RFC 7518 §3.2; RFC 8725)

**Validating tokens (`tokenValidator`)**
- Every service MUST verify the signature with an algorithm from its own configuration, never from the token header. Keys MUST come only from the configured JWKS URI, cached, with one rate-limited refresh on an unknown `kid`; `jku`, `x5u` and embedded `jwk` headers MUST be ignored. (RFC 8725)
- A token MUST be rejected unless `iss`, `aud` and `typ` (`at+jwt` or `application/at+jwt`) match and `exp`, `nbf` and `iat` pass with at most 60 seconds of leeway on `clockSource` time. (RFC 9068)
- ID, refresh and internal tokens MUST NOT be accepted as access tokens. A failure MUST return a generic `401` without saying which check failed. (RFC 8725)

**Refresh tokens and sessions**
- Refresh tokens MUST be opaque, stored hashed in `sessionStore`, and bound to the client and session. A refresh token MUST be rotated on every use, and a reused one MUST revoke its whole family. Before rotating, refresh MUST pass the idle and absolute re-check in `sessionStore`, which 09 owns. (RFC 9700; see 09)
- Logout, password change and account disable MUST revoke every refresh family of the session or user at once (see 09). (policy)

**Keys, internal tokens and logging**
- Signing keys MUST come from `secretStore` (see 26), never from code or a default; a service without its key MUST refuse to start. A service that only verifies MUST hold only public keys. (RFC 8725; see D2)
- Internal tokens MUST be short-lived, name one service audience, carry a distinct `typ`, and be rejected by user-facing endpoints. (ASVS 5.0 V9; see D5)
- Tokens, codes and secrets MUST NOT be logged. Every refresh MUST be logged as `token.refresh` (a refusal with `outcome: failure` and a `failureCategory`, see 14), and a reused refresh token as `token.reuse`, through `eventLogger` with the canonical fields (see 13). Sign-in: see 14; logout and session ends: see 09. Retention: see 15. Rate limits on token endpoints: see 12. TLS: see 25. (ASVS 5.0 V16)

## Implementation steps

1. Inspect the project and report: client types (browser, mobile, API, service), providers and flows, token libraries, format and algorithm, key source, where each token is stored. Resolve bindings in `.dpdp-kit/project-bindings.md`, then ask D1–D5.
2. Build a token inventory: one row per kind (access, refresh, ID, internal, one-time code) with issuer, audience, lifetime, key, storage. Move browser clients to the backend-for-frontend pattern; delete any token from browser storage.
3. Configure `authFlowClient` for PKCE, bound `state` and `nonce`, `iss` check and exact redirect matching.
4. Make `tokenIssuer` and `tokenValidator` the only places that create and check tokens; load keys from `secretStore` with a start-up check and a JWKS for verifiers.
5. Store refresh families in `sessionStore` with rotation and reuse detection, calling the 09 idle and absolute re-check before each rotation; hook logout, password change and disable. Add SAST rules (see 22) for tokens in URLs or logs, `decode` without verify, and secret fallbacks.

## Correct pattern

```typescript
// Illustrative TypeScript: adapt to the host stack using the bindings.
const POLICY = { algs: ["ES256"], iss: "https://auth.example.org", aud: "orders-api",
                 typs: ["at+jwt", "application/at+jwt"], leeway: 60 };
const reject = () => new Error("invalid_token"); // caller maps to a generic 401
async function validateAccessToken(raw: string) {
  const { header, payload } = tokenValidator.parseUnverified(raw);          // nothing trusted yet
  if (!POLICY.algs.includes(header.alg)) throw reject();                   // config decides, not the token
  if (!POLICY.typs.includes(String(header.typ).toLowerCase())) throw reject();
  const key = (await tokenValidator.jwksKey(header.kid))                   // cached JWKS
    ?? (await tokenValidator.refreshJwksOnce(header.kid));                 // unknown kid: one rate-limited refresh
  if (!key || !tokenValidator.verifySignature(raw, key, header.alg)) throw reject();
  const now = clockSource.nowSeconds();
  if (payload.iss !== POLICY.iss || ![payload.aud].flat().includes(POLICY.aud)) throw reject();
  if (typeof payload.exp !== "number" || payload.exp <= now - POLICY.leeway) throw reject();
  if (payload.nbf !== undefined && payload.nbf > now + POLICY.leeway) throw reject();
  if (typeof payload.iat !== "number" || payload.iat > now + POLICY.leeway) throw reject();
  return payload;                                                          // claims usable only now
}
async function rotateRefresh(presented: string, clientId: string) {
  const rec = await sessionStore.findRefresh(presented);                  // looked up by hash
  if (!rec || rec.clientId !== clientId) throw reject();
  if (rec.usedAt) {                                                        // reuse: assume theft
    await sessionStore.revokeFamily(rec.familyId);
    eventLogger.write({ eventType: "token.reuse", outcome: "denied", actorId: rec.actorId, actorType: rec.actorType });
    throw reject();
  }
  if (!(await sessionStore.isActive(rec.sessionId))) throw reject();      // 09's idle and absolute re-check
  return sessionStore.rotate(rec);                                         // marks old used, returns new pair
}
```

## Bad pattern

```typescript
// Illustrative TypeScript: adapt to the host stack using the bindings.
// BAD: decoding is not verifying; anyone can edit the claims.
const user = decodeJwt(token);
// BAD: the token picks its own algorithm, and a missing secret falls back to a guessable one.
verify(token, process.env.SIGNING_SECRET || "secret", { algorithms: [header.alg] });
// BAD: tokens in the redirect URL end up in history, logs and referrers.
res.redirect(`${appUrl}/callback?access_token=${access}&refresh_token=${refresh}`);
// BAD: a browser app keeps tokens where any injected script can read them.
localStorage.setItem("tokens", JSON.stringify({ access, refresh }));
// BAD: a 30-day refresh token that is never rotated and never checked against the session.
const refreshToken = sign({ sub: user.email }, SECRET, { expiresIn: "30d" });
```

## Verify

- [ ] In a browser session, the storage inspector and JavaScript show no access or refresh token; only the session cookie exists. An API call with the token in `?access_token=` is refused; a token response has `Cache-Control: no-store`.
- [ ] On a test mobile build, the refresh token is found only in the Keychain or Keystore and is gone after logout; sign-in opens the system browser; the app binary contains no client secret.
- [ ] An authorisation request without PKCE, or with `plain`, is refused; implicit and password grants return `unsupported_grant_type`; a token request with a `code_verifier` for a code issued without a challenge is refused.
- [ ] A callback with a missing, reused or foreign-session `state`, or a mismatched `iss`, is refused.
- [ ] A redirect URI differing by one character is refused; a loopback URI is accepted only for a registered native client. The callback page's network log shows no third-party request and the response has `Referrer-Policy: no-referrer`.
- [ ] A code used twice fails and the tokens from its first use stop working. A decoded access token has `exp − iat ≤ 300`, `typ: at+jwt`, all required claims, and no email, name or phone.
- [ ] Tokens with `alg: none`, an edited payload, an HS256 signature made with the public key, or a `jku` header are refused.
- [ ] Tokens with a wrong `iss`, `aud` or `typ`, an expired `exp`, a future `nbf` or a future `iat` are refused with the same `401` body. After key rotation, a token with the new `kid` validates on the first request; a random `kid` triggers at most one JWKS fetch.
- [ ] A refresh token used twice fails and revokes the family; a `token.reuse` event is logged; a normal refresh logs `token.refresh`.
- [ ] Refresh fails after the 09 idle or absolute timeout, and after logout, password change or account disable.
- [ ] A service started without its signing key exits; a verifier's configuration has no private key. ID, refresh and internal tokens sent as access tokens are refused.
- [ ] A log search after sign-in and refresh finds no token, code or secret; token events carry the canonical fields.

## Evidence for audit

- The token inventory and the decisions D1–D5 from `.dpdp-kit/project-bindings.md`.
- Test output for every Verify item (tokens and secrets removed), browser storage captures after sign-in, and the mobile secure-storage check.
- The key inventory from `secretStore`, the rotation schedule, the last rotation record, and a sample of token event log lines (no token values).
