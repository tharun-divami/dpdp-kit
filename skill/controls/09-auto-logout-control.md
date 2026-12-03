# Control 09: Auto Logout (end the session when it is no longer safe to keep open)

**DPDP:** Act s.8(4), s.8(5); Rules r.6(1)(b), r.6(1)(c). See `../reference/dpdp-law.md`.
**Also:** OWASP ASVS 5.0 V7 (session management); NIST SP 800-63B-4 (reauthentication); WCAG 2.2 SC 2.2.1.
**Type:** Feature
**Applies when:** The product has signed-in sessions (browser, mobile or API).
**Bindings:** `sessionStore`, `sessionGuard`, `timeoutConfig`, `tokenIssuer`, `eventLogger`, `alertSink`, `clockSource` (resolved in `.dpdp-kit/project-bindings.md`; shared names in `../reference/conventions.md`)
**Related controls:** 06 SSO/MFA, 07 Role-Based Access, 10 SQLi/XSS (CSRF), 11 OAuth2 and Tokens, 13 CRUD Logs, 15 Log Retention

## Requirement

What the law asks: "reasonable security safeguards to prevent personal data breach" (s.8(5)), including "appropriate measures to control access to the computer resources" (r.6(1)(b)) and visibility of access through logs (r.6(1)(c)). The law does not mention logout or timeouts; the values below are policy backed by ASVS and NIST.
What the control means in the app: a session ends after idle time and after a maximum lifetime, decided by the server through `sessionStore`. Browsers hold only an opaque session ID in a hardened cookie; APIs and mobile apps hold short access tokens whose refresh checks the same session. After logout or timeout nothing from the session works and nothing readable stays on the device.

## Decide before building

Ask the user; do not guess. Record the answers in `.dpdp-kit/project-bindings.md` under "Decisions".
- **D1 Timeout values** — options: the defaults / stricter / looser within ASVS and NIST limits. Default: end users idle 15 min, absolute 8 h; staff and admins idle 5 min, absolute 4 h (policy).
- **D2 What the warning can extend** — options: idle only / idle and absolute. Default: idle only, because the absolute limit is the security backstop.
- **D3 Session store unavailable** — options: deny (fail closed) / allow with an alert. Default: deny and alert, because an outage must not switch the control off.
- **D4 Concurrent sessions** — options: unlimited, listed to the user / one per staff account / a cap per user. Default: unlimited for end users with a "your sessions" list; one active session per staff and admin account (policy).
- **D5 SSO logout** — options: local logout only / also end the identity-provider session / back-channel logout from the provider. Default: local logout plus back-channel logout where the provider supports it, so a disabled workforce account loses access everywhere.

## Rules

**Server-side enforcement**
- The server MUST check idle and absolute timeouts and the terminated flag in `sessionStore` on every authenticated request, using `clockSource` time. (ASVS 5.0 V7)
- Timeouts MUST follow D1, come from `timeoutConfig`, and be validated at start-up (zero, negative, blank and non-numeric values rejected). (policy)
- The absolute timeout MUST NOT be extended by activity, refresh or the warning. (ASVS 5.0 V7)
- Only user-initiated requests MUST reset the idle timer; polling, keep-alive and token refresh MUST NOT. (policy)
- When the store cannot be reached, the request MUST be handled per D3 and an alert raised to `alertSink`. (policy)

**Browser sessions**
- Browsers MUST hold only an opaque session ID in a cookie named with the `__Host-` prefix and flags `HttpOnly; Secure; SameSite=Lax; Path=/`; tokens stay on the server. (ASVS 5.0 V3.3)
- Session IDs and tokens MUST NOT be stored in `localStorage`, `sessionStorage` or readable cookies, or sent in URLs. (ASVS 5.0 V7)
- The session cookie MUST have no `Max-Age` or `Expires`; cookie expiry MUST NOT be the timeout. (policy)
- Session IDs MUST be at least 128 bits from a secure random generator; renewal at sign-in: see 06; CSRF: see 10. (ASVS 5.0 V7)

**APIs and mobile**
- Access tokens MUST follow the lifetime and storage set in 11; every refresh MUST re-check idle, absolute and terminated state in `sessionStore` and MUST NOT issue a token that outlives the absolute timeout. (see 11)

**Logout and termination**
- Logout MUST terminate the session in `sessionStore` (and its refresh state), identified only by the presented credential, and MUST NOT depend on client-side code; the post-logout redirect MUST be a fixed or allow-listed URL, never one taken from the request. (ASVS 5.0 V7; OWASP)
- Logout and timeout responses MUST clear the cookie and send `Clear-Site-Data: "cache", "cookies", "storage"`; responses with personal data MUST send `Cache-Control: no-store`. (ASVS 5.0 V14)
- Every authenticated page MUST show a logout control. (policy)
- Disabling an account, changing its password or factors, or removing a role MUST terminate all its sessions. (ASVS 5.0 V7)
- Users MUST be able to see their active sessions and end any of them; D4 limits apply. (ASVS 5.0 V7)
- Sign-out at the identity provider MUST end local sessions per D5. (ASVS 5.0 V7)

**Warning and logging**
- A warning MUST appear before idle timeout, allowing at least 20 seconds to extend with a simple action, and the extension MUST be confirmed by the server. (WCAG 2.2)
- Session ends MUST be logged through `eventLogger` with canonical fields (see 13) and no raw session IDs: `auth.signout` for logout, `session.expire` for idle or absolute timeout, `session.terminate` for an end by the user, an admin or an account change. Sign-in events: see 14; refresh events: see 11. Retention: see 15. (r.6(1)(c))

## Implementation steps

1. Find how sessions are created, stored and checked, and where tokens or IDs sit on the client. Ask D1–D5 and record the answers.
2. Add `timeoutConfig` per tier with start-up validation; give the client its values from the server.
3. Store `createdAt`, `absoluteExpiresAt`, `lastActivityAt` and `terminated` in `sessionStore` at sign-in.
4. Put `sessionGuard` on every authenticated route: both timers, terminated flag, D3 behaviour, `clockSource` time.
5. Issue the `__Host-` cookie; remove any script-readable token storage (browser apps use a backend-for-frontend, see 11).
6. Make `tokenIssuer` refresh call `sessionStore` before issuing, capped at `absoluteExpiresAt`.
7. Build logout, "end all sessions", termination hooks for account changes, and D5 SSO logout.
8. Build the client warning (accessible, server-confirmed extend). Log session ends through `eventLogger`. Turn Verify into tests.

## Correct pattern

```typescript
// Illustrative TypeScript: adapt to the host stack using the bindings.
async function checkSession(sessionId: string, userInitiated: boolean) {
  let s;
  try { s = await sessionStore.get(sessionId); }
  catch { alertSink.raise("session-store-unavailable"); throw new Error("SESSION_CHECK_FAILED"); } // D3
  const now = clockSource.now();
  if (!s || s.terminated) throw new Error("SESSION_ENDED");
  if (now >= s.absoluteExpiresAt) throw new Error("ABSOLUTE_EXPIRED");
  if (now - s.lastActivityAt >= timeoutConfig.idleMs(s.tier)) throw new Error("IDLE_EXPIRED");
  if (userInitiated) await sessionStore.touch(s.id, now);           // polling passes false
  return s;
}
const sessionGuard = { checkSession };

function sessionCookie(id: string): string {
  return `__Host-sid=${id}; Path=/; Secure; HttpOnly; SameSite=Lax`; // no Max-Age: server decides
}

async function logout(sessionId: string) {
  const s = await sessionStore.terminate(sessionId);                // refresh state ends too
  eventLogger.write({ eventType: "auth.signout", outcome: "success", actorId: s.actorId,
                       actorType: s.actorType, at: clockSource.now() });
  return { headers: { "Set-Cookie": "__Host-sid=; Path=/; Secure; HttpOnly; SameSite=Lax; Max-Age=0",
                      "Clear-Site-Data": '"cache", "cookies", "storage"' } };
}
```

## Bad pattern

```typescript
// BAD: client-only timer; the server session lives on and a saved cookie still works.
setTimeout(() => { localStorage.clear(); location.href = "/"; }, idleMs);
// BAD: token in script-readable storage, and a 30-day cookie used as the "timeout".
localStorage.setItem("accessToken", token);
res.cookie("sid", id, { maxAge: 30 * 24 * 3600 * 1000 });
// BAD: background polling counts as activity, so the idle timeout never fires.
setInterval(() => fetch("/api/ping?activity=1"), 10_000);
// BAD: a store error lets the request through.
try { await sessionStore.get(id); } catch { return next(); }
```

## Verify

- [ ] A direct API call after the idle timeout returns `401`, with no browser involved.
- [ ] Config values 0, -1, blank and "abc" stop the service at start-up; effective values match D1.
- [ ] Continuous activity still ends the session at the absolute timeout; the warning cannot extend it.
- [ ] Polling every 10 s for longer than the idle timeout does not keep the session alive.
- [ ] With the session store stopped, requests are refused (or follow D3) and an alert fires.
- [ ] The `Set-Cookie` header shows `__Host-` prefix, `HttpOnly`, `Secure`, `SameSite=Lax`, `Path=/` and no `Max-Age`.
- [ ] The storage inspector shows no token or session ID in `localStorage` or `sessionStorage`; no URL carries one.
- [ ] Session IDs from 1,000 sign-ins are unique and 128 bits or longer.
- [ ] A refresh after idle, absolute or logout is refused; no issued token expires after `absoluteExpiresAt`.
- [ ] A saved cookie and a saved refresh token are refused after logout; logout with another user's ID in a header affects no other session; a `?next=https://evil.example` on logout is ignored.
- [ ] Logout responses carry `Clear-Site-Data`; personal-data responses carry `Cache-Control: no-store`; the back button shows no data.
- [ ] Every authenticated page has a visible logout control.
- [ ] Disabling the account, changing the password or removing a role ends the next request from every existing session.
- [ ] The "your sessions" page lists sessions and ending one makes it fail; a second staff sign-in follows D4.
- [ ] A back-channel logout from the provider ends the local session (where D5 applies).
- [ ] The warning is keyboard- and screen-reader-accessible, gives at least 20 s, and "continue" after server expiry is refused.
- [ ] Logout, timeout and termination produce `auth.signout`, `session.expire` and `session.terminate` events with canonical fields and no raw session IDs.

## Evidence for audit

- D1–D5 answers and the effective `timeoutConfig` values.
- Test run for idle, absolute, replay-after-logout and refresh-after-timeout, with captured headers.
- Screenshot of the warning and of the sessions page; sample session event records.
