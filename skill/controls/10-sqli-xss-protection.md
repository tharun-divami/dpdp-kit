# Control 10: SQL Injection, XSS and CSRF Protection (keep user data from being run as instructions)

**DPDP:** s.8(4), s.8(5); r.6(1)(b), r.6(1)(g). A breach that results is notified under s.8(6) and r.7 (see 30).
**Also:** OWASP ASVS 5.0 V1 (encoding and sanitisation), V2 (validation), V3 (web frontend); OWASP Cheat Sheets (SQL Injection, XSS, DOM XSS, CSRF, CSP, CSV Injection)
**Type:** Feature
**Applies when:** Always
**Bindings:** `dataAccessLayer`, `inputValidator`, `htmlSanitizer`, `urlGuard`, `securityHeaders`, `csrfGuard`, `eventLogger`, `redactionFilter`
**Related controls:** 07 Role-based access (database account privileges), 09 Auto logout, 12 Rate limits, 13 CRUD logs, 15 Log retention, 19 Downloadable data, 22 SAST, 24 Security UAT, 25 TLS, 30 Breach notice

## Requirement

What the law asks: the fiduciary takes "appropriate technical and organisational measures" (s.8(4)) and "reasonable security safeguards to prevent personal data breach" (s.8(5)), including measures "to control access to the computer resources" (r.6(1)(b)) and technical and organisational measures to make the safeguards work (r.6(1)(g)). The law does not name injection, XSS or CSRF; this control is one such safeguard.
What the control means in the app: input from users, files and other systems is only ever data. It never becomes part of a query, a script, a template or a spreadsheet formula, and a third-party site cannot make a signed-in browser change state. An auditor sees the rules in code, the headers on responses, rejected attempts in the log, and passing tests.

## Decide before building

Ask the user; do not guess. Record the answers in `.dpdp-kit/project-bindings.md` under "Decisions".
- **D1 Sort and filter names from a request** — options: a fixed list per endpoint / any column of the entity / any column minus a deny list. Default: a fixed list per endpoint, because it is the OWASP primary defence and stops callers sorting or filtering on sensitive columns.
- **D2 Where rich text is sanitised** — options: at output / on save / both. Default: at output always, plus on save when content leaves the app (email, export), because output is the last step before the browser.
- **D3 CSP rollout** — options: enforce the strict policy now / report-only for one release, then enforce / report-only indefinitely. Default: report-only for one release with reports watched, then enforce, because an unaudited page can break. Report-only indefinitely is not allowed.
- **D4 CSRF defence for cookie sessions** — options: synchroniser token / signed double-submit token bound to the session / `Origin` (or `Sec-Fetch-Site`) check only. Default: synchroniser token plus the `Origin` check, because the token covers old browsers and the check costs nothing.
- **D5 Serving user uploads** — options: download only (`Content-Disposition: attachment`) / a separate sandbox origin for inline preview. Default: download only, because an inline SVG or HTML on the app origin runs script.
- **D6 Exceptions** — options: none / written, time-limited, approved by the security owner and kept in a register. Default: the register, because an auditor will ask how exceptions are controlled.
- **D7 Request body limits** — options: one global limit / per route class. Default: 1 MB for JSON and form bodies, 100 KB for sign-in, OTP and reset bodies, JSON nesting depth 32, uploads limited per route to the largest file the feature needs (policy), because a parser that reads first and checks later can be exhausted.

## Rules

**Queries**
- Every value in a SQL query MUST be a bound parameter of the driver or ORM, never concatenated or interpolated into the query text. Client-side parameterisation by the driver is acceptable. (OWASP)
- Raw-query and raw-fragment ORM APIs, dynamic SQL in stored procedures, and values read from storage, files or other services MUST follow the same rule. Database account privileges: see 07. (ASVS 5.0 V1)
- A table, column or sort name from a request MUST be mapped to a value from a fixed set, and sort direction to the literal `ASC` or `DESC`. (OWASP; see D1)
- A NoSQL or ORM filter MUST accept only scalar values of the expected type for user fields, so `{"$ne": null}`, `$where`, `$regex` and similar operator objects are rejected. (OWASP)

**Validation**
- Every input location (body, query, path, header, upload, import) MUST be validated on the server against a schema with types, lengths and allowed values; failure returns a client error and stops processing, and an exception inside the validator also denies (fail closed). Validation at a gateway alone does not count. (ASVS 5.0 V2)
- Body size, nesting depth and upload limits MUST follow D7 and be enforced before the body is parsed; an oversized body gets `413`. Rate limits: see 12. (policy; ASVS 5.0 V2)

**Output and the browser**
- Untrusted data MUST be encoded for its output context (HTML body, attribute, JavaScript, URL, CSS) by the template engine, and templates MUST NOT be built from untrusted input. (OWASP)
- Untrusted data MUST NOT reach an HTML sink or escape hatch unless sanitised by `htmlSanitizer`: `innerHTML`, `outerHTML`, `insertAdjacentHTML`, `document.write`, React `dangerouslySetInnerHTML`, Vue `v-html`, Angular `bypassSecurityTrust*`, Jinja/Django `|safe`, and raw HTML passed through a Markdown renderer. Sanitised HTML MUST NOT be modified, re-parsed or concatenated after sanitising. (OWASP)
- Untrusted data MUST NOT reach `eval`, `new Function`, string `setTimeout`/`setInterval` or string event handlers. (OWASP)
- DOM-XSS sources (`location.hash`, `location.search`, `document.referrer`, `window.name`, `postMessage` data) MUST be treated as untrusted, and a `message` handler MUST check `event.origin`. (OWASP)
- User-supplied links MUST be limited to `https:` and `mailto:`. (policy)
- Uploaded SVG, HTML and XML MUST NOT be served inline from the app origin; a preview of untrusted HTML runs only on the sandbox origin or in an `<iframe sandbox>` with no allowances. (OWASP; see D5)
- Every response MUST carry `X-Content-Type-Options: nosniff` and a correct `Content-Type`; JSON is sent as `application/json`, never `text/html`. (ASVS 5.0 V3)
- Spreadsheet and CSV exports MUST prefix a single quote to any cell that starts with `=`, `+`, `-`, `@`, tab (0x09) or carriage return (0x0D). (OWASP)

**Headers**
- Every HTML response MUST carry a strict CSP: `script-src` with a per-response nonce or hashes plus `'strict-dynamic'`, no `'unsafe-inline'` or `'unsafe-eval'`, `object-src 'none'`, `base-uri 'none'` (or `'self'`), and `frame-ancestors`, with reports sent to a monitored endpoint. HSTS: see 25. Cookie flags: see 09. (OWASP; see D3)

**CSRF (cookie-based sessions)**
- A state-changing request MUST NOT use `GET` or `HEAD`, and on a cookie session MUST pass a `SameSite` cookie (see 09) and also a synchroniser token, a session-bound double-submit token, or an `Origin` check against an allow list. (OWASP; see D4)
- CORS MUST NOT reflect an arbitrary `Origin` with `Access-Control-Allow-Credentials: true`. (ASVS 5.0 V3)

**Errors and logging**
- Error responses MUST be generic and MUST NOT contain stack traces, query text, driver messages, secrets or tokens. (ASVS 5.0 V16)
- Rejected input and CSRF failures MUST be logged through `eventLogger` with the canonical fields (see 13), without the raw input, and with untrusted text encoded to stop log injection. Retention: see 15. (ASVS 5.0 V16)

## Implementation steps

1. Inspect the project and report: frameworks, data access library, template engine, sanitiser, where headers are set, how sessions are carried (cookie or header), and every input entry point. Resolve bindings in `.dpdp-kit/project-bindings.md`, then ask D1–D7.
2. Route all database access through `dataAccessLayer`. Search for string-built queries, raw fragments and NoSQL filters built from request objects; fix each. Add a SAST rule (see 22).
3. Put `inputValidator` in front of every route for every input location, with size limits before parsing. Wrap the chosen sanitiser in `htmlSanitizer`; make every escape hatch listed in the Rules go through it. Add `urlGuard` wherever a URL is written to a page.
4. Set `securityHeaders` at the delivery point (strict CSP with a fresh nonce per response, `nosniff`, `Content-Type`, upload serving per D5), and add `csrfGuard` to every state-changing cookie-session route (D4).
5. Add a global error handler that returns a generic message and logs through `eventLogger` with `redactionFilter` applied. Escape formula characters in every export.

## Correct pattern

```typescript
// Illustrative TypeScript: adapt to the host stack using the bindings.
const SORTABLE = { name: "display_name", created: "created_at" } as const;
async function listCustomers(q: { sortBy?: string; dir?: string; term?: string }) {
  const column = SORTABLE[q.sortBy as keyof typeof SORTABLE] ?? SORTABLE.created; // fixed set
  const direction = q.dir === "desc" ? "DESC" : "ASC";                           // literal
  return dataAccessLayer.query(
    `SELECT id, display_name FROM customers WHERE display_name ILIKE $1 ORDER BY ${column} ${direction}`,
    [`%${q.term ?? ""}%`],                                                       // value is bound
  );
}
async function findByEmail(body: unknown) {
  const { email } = inputValidator.parse(body, { email: { type: "string", max: 254 } }); // rejects { $ne: null }
  return dataAccessLayer.findOne("users", { email });
}
function render(el: HTMLElement, link: HTMLAnchorElement, name: string, richText: string, url: string) {
  el.textContent = name;                                                // text as text
  el.insertAdjacentHTML("beforeend", htmlSanitizer.clean(richText));    // sanitised once
  link.href = urlGuard.allow(url, ["https:", "mailto:"]) ?? "#";
}
function csvCell(v: string): string {
  const safe = /^[=+\-@\t\r]/.test(v) ? `'${v}` : v;                    // formula injection
  return `"${safe.replace(/"/g, '""')}"`;
}
```

## Bad pattern

```typescript
// Illustrative TypeScript: adapt to the host stack using the bindings.
// BAD: the value and the sort name are concatenated into the query text.
const sql = "SELECT * FROM customers WHERE name LIKE '%" + term + "%' ORDER BY " + sortBy;
// BAD: the request body goes straight into a NoSQL filter; { "password": { "$ne": null } } logs anyone in.
const user = await db.collection("users").findOne({ email: req.body.email, password: req.body.password });
// BAD: a framework escape hatch with unsanitised user content.
const Bio = ({ bio }: { bio: string }) => <div dangerouslySetInnerHTML={{ __html: bio }} />;
// BAD: a CSP that allows inline script protects nothing against XSS.
res.setHeader("Content-Security-Policy", "script-src 'self' 'unsafe-inline'");
// BAD: the error shows the driver message and the query.
res.status(500).json({ error: err.message, query: sql });
```

## Verify

Run injection tests only in a non-production environment you own or have written permission to test (see 24).

- [ ] A search term with `' OR 1=1--` returns a normal or empty result, never a database error; a grep for `+` or `${` inside SQL text finds only fixed-map names. A sort field not in the fixed set, or an unknown direction, is rejected or falls back to the default.
- [ ] A login or lookup body with `{"$ne": null}`, `{"$regex": ".*"}` or `$where` is rejected with 400. A value stored earlier as `'; DROP TABLE x;--` causes no error when a report or job reads it.
- [ ] An unknown field, a wrong type and an over-long value in body, query, path and header are each rejected with 400; a body over the D7 limit, or nested deeper than D7, gets `413` or `400` before parsing. The same bad values sent straight to the service, bypassing the gateway, are rejected the same way; a validator forced to throw denies the request.
- [ ] A rich text field keeps bold text and removes `<script>`, `<img onerror>` and `<iframe>`; so does Markdown containing raw `<img src=x onerror=alert(1)>`. No code changes sanitiser output before it is inserted (code review).
- [ ] A name containing `<b>` and `{{7*7}}` shows as literal text in pages and emails. A grep for `dangerouslySetInnerHTML`, `v-html`, `bypassSecurityTrust`, `|safe`, `innerHTML`, `eval(` and `new Function` finds only calls fed by `htmlSanitizer` or none.
- [ ] A page opened with `#<img src=x onerror=alert(1)>` does not run script; a `postMessage` from another origin is ignored.
- [ ] Links set to `javascript:alert(1)`, `data:text/html,...` and `http://` are made inert. An uploaded SVG containing `<script>` does not run on the app origin; an API response has `Content-Type: application/json`, and every response (page, API, error, download) has `nosniff`. A preview of an uploaded HTML file with a script does not run it on the app origin.
- [ ] An export with a cell `=HYPERLINK("http://x")`, `+1`, `-1`, `@SUM`, a leading tab or CR opens as text in a spreadsheet.
- [ ] The CSP on the main page, an error page and a redirect has a nonce or hash, `'strict-dynamic'`, `object-src 'none'`, `base-uri` and `frame-ancestors`, and no `unsafe-inline` or `unsafe-eval`; a test inline script without the nonce is blocked and reported.
- [ ] A cross-site form POST to a state-changing route with the session cookie but without the token (or with a foreign `Origin`) gets 403.
- [ ] No `GET` route changes state (route list review), and `Origin: https://evil.example` is not reflected with credentials allowed.
- [ ] A query error shows a generic message with no SQL, driver text or stack trace. A rejected request appears in the log with canonical fields, without the raw input; an input containing a newline creates no fake log line.

## Evidence for audit

- The input entry-point inventory and the decisions D1–D7 from `.dpdp-kit/project-bindings.md`.
- SAST configuration (see 22) and a failing run on a string-built query and an unsanitised escape hatch.
- Header captures (page, API, error, redirect) and test output for every Verify item, with secrets removed.
- A sample of rejected-input log lines, a CSP report received during testing, and the exceptions register (D6).
