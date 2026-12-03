# Control 07: Implement Role-Based Access (people reach only the records and actions their job needs)

**DPDP:** Act s.8(4), s.8(5); Rules r.6(1)(b), r.6(1)(c). See `../reference/dpdp-law.md`.
**Also:** OWASP ASVS 5.0 V8 (authorisation); OWASP API Security Top 10 (API1, API3, API5); NIST SP 800-53 AC-2, AC-5, AC-6.
**Type:** Feature
**Applies when:** Always (any product where more than one person or service can reach personal data).
**Bindings:** `authorizationGuard`, `permissionCatalogue`, `roleStore`, `scopeResolver`, `sessionStore`, `auditRecorder`, `eventLogger`, `alertSink` (resolved in `.dpdp-kit/project-bindings.md`; shared names in `../reference/conventions.md`)
**Related controls:** 05 Remove Unnecessary Fields, 06 SSO/MFA, 08 Unique IDs Only, 09 Auto Logout, 10 SQLi/XSS, 13 CRUD Logs, 16 SIEM, 19 Downloadable Data

## Requirement

What the law asks: "reasonable security safeguards to prevent personal data breach" (s.8(5)), including "appropriate measures to control access to the computer resources" (r.6(1)(b)) and "visibility on the accessing of such personal data, through appropriate logs, monitoring and review" (r.6(1)(c)).
What the control means in the app: every request is checked on the server against an explicit permission and a scope (whose records). No rule means refuse. Lists, searches and exports are scoped inside the query, not filtered afterwards. A record outside the caller's scope looks exactly like a missing one (`404`); a caller without the permission for the action gets `403`. Role changes are approved, logged, take effect quickly, and are reviewed on a schedule.

## Decide before building

Ask the user; do not guess. Record the answers in `.dpdp-kit/project-bindings.md` under "Decisions".
- **D1 Role model** — options: plain roles / roles plus scope (tenant, team, own records) / attribute-based rules. Default: roles plus scope, because most access to personal data depends on whose record it is.
- **D2 Super-user bypass** — options: none / named holders with every use logged / named break-glass accounts only (see 08). Default: no general bypass; break-glass accounts only, because a bypass silently skips every scope check.
- **D3 Routes without a check** — options: none / public routes in a reviewed list with owner and reason. Default: public routes in a reviewed list, because anything else should need a permission.
- **D4 How fast a role change takes effect** — options: live lookup on every request / end the person's sessions on change. Default: both: permissions read live from `roleStore`, and sessions ended through `sessionStore` when a role is removed (policy).
- **D5 Who may assign roles** — options: any admin / admin plus a second approver for sensitive roles. Default: a second approver for roles that reach personal data in bulk or administer others, because one compromised admin should not grant itself everything (NIST AC-5).
- **D6 Self-approval** — options: allowed / never / only with a logged exception. Default: never, because separation of duties is the point of an approval step.
- **D7 Access review period** — options: one period for all / shorter for privileged roles / event-driven only. Default: privileged roles every 3 months, other roles every 6 months (policy).
- **D8 Logging of allowed reads** — options: denials and privileged actions only / also reads of personal data / every decision. Default: denials, privileged actions, role changes and reads of other people's personal data, because r.6(1)(c) asks for visibility of access.

## Rules

**Policy**
- A permission catalogue (resource, action) and a role matrix MUST exist as versioned files that the tests read. (ASVS 5.0 V8)
- Every route that skips the check MUST be in the D3 list with an owner and reason. (r.6(1)(b))

**Enforcement**
- Every request MUST be checked on the server by `authorizationGuard`; a hidden button or client check MUST NOT be the control. (ASVS 5.0 V8)
- A request with no matching rule, or whose check fails or errors, MUST be refused. (ASVS 5.0 V8)
- Identity, roles and scope MUST come from the verified session, never from request input. (OWASP)
- Internal paths (jobs, other services, admin tools) reaching the same data MUST use the same check with their own service identity (see 08). (ASVS 5.0 V8)
- Access to a record MUST be decided on the original caller's permissions, not an intermediary service's. (ASVS 5.0 V8)
- Self access is `actorId == subjectId`, whatever the `actorType`. A staff member acting on another person's record MUST hold a role that permits it, and the action MUST be audited with both `actorId` and `subjectId`. (r.6(1)(c))

**Records, lists and fields**
- Every single-record request MUST check that the record is inside the caller's scope. (OWASP)
- List, search, count and export queries MUST apply the caller's scope inside the query, so that filters cannot widen it. (OWASP)
- Object-level denial: a missing record and a record outside scope MUST both return the same `404` with the same body. (ASVS 5.0 V8)
- Function-level denial: a caller without the permission for the action MUST get `403`, whatever record it names. (ASVS 5.0 V8)
- Which fields an update may bind, and unknown fields: see 05. Role, owner, tenant and permission fields MUST change only through the role-assignment path. (ASVS 5.0 V8)
- The app's database account MUST have only the rights it needs and no admin rights. (NIST 800-53 AC-6)

**Roles**
- Roles MUST be assigned only through `roleStore` by defined admin roles, with the D5 approval and no self-approval (D6); the D6 rule also binds every other approval step in the product. (NIST 800-53 AC-5)
- Admins MUST use a separate non-privileged role or account for everyday work. (NIST 800-53 AC-6)
- Roles MUST be removed when a person leaves or changes job, and a removed role MUST stop working within the D4 rule. (NIST 800-53 AC-2; ASVS 5.0 V8)
- Role holders MUST be reviewed at the D7 period, with outcome and removals recorded. MFA for privileged roles: see 06; shared and inactive accounts: see 08. (r.6(1)(c))

**Logging**
- Every denial, role change (actor, person, old and new roles), privileged action and D8 read MUST be recorded with the canonical fields (see 13). (r.6(1)(c))
- Repeated denials for one actor (threshold: see 16) and any change to a privileged role MUST raise an alert to `alertSink`. (r.6(1)(c))

## Implementation steps

1. Find where roles are stored, where checks run and how scope is computed. Ask D1–D8 and record the answers.
2. Write `permissionCatalogue` and the role matrix as files; load roles from `roleStore`.
3. Put one `authorizationGuard` in front of every route and internal path, deny by default; record the D3 list.
4. Build `scopeResolver` to return a query filter per resource, and apply it in every single-record, list, search and export query.
5. Apply the write allow-lists from 05; remove role, owner and tenant fields from normal update paths.
6. Route role assignment through `roleStore` with D5/D6 approvals; on removal, end sessions through `sessionStore`.
7. Record denials, role changes and D8 reads with `auditRecorder`; send security events to `eventLogger` and alerts to `alertSink`.
8. Schedule the D7 review. Turn Verify into tests per role; failing tests block release.

## Correct pattern

```typescript
// Illustrative TypeScript: adapt to the host stack using the bindings.
type Actor = { id: string; type: "user" | "staff" | "service" };
type Query = Record<string, unknown>;
declare const orders: { findOne(q: Query): Promise<object | null>; find(q: Query): Promise<object[]> };

async function getOrder(actor: Actor, orderId: string, requestId: string) {
  const denied = { eventType: "authz.denied", outcome: "denied", actorId: actor.id, actorType: actor.type,
                   resourceType: "order", resourceId: orderId, requestId };
  if (!(await authorizationGuard.allows(actor.id, "order", "read"))) {
    await auditRecorder.write(denied);
    return { status: 403, body: { error: "forbidden" } };                  // function-level denial
  }
  const scope: Query = await scopeResolver.filterFor(actor.id, "order");  // e.g. { tenantId: "t7" }
  const record = await orders.findOne({ ...scope, id: orderId });          // scope inside the query
  if (!record) {
    if (await orders.findOne({ id: orderId })) await auditRecorder.write(denied); // log real out-of-scope hits only
    return { status: 404, body: { error: "not_found" } };                  // object-level: same as missing
  }
  return { status: 200, body: record };
}

async function searchOrders(actor: Actor, filters: Query) {
  if (!(await authorizationGuard.allows(actor.id, "order", "list"))) return { status: 403, body: {} };
  const scope = await scopeResolver.filterFor(actor.id, "order");
  return { status: 200, body: await orders.find({ ...filters, ...scope }) }; // scope spread last wins
}
```

## Bad pattern

```typescript
// BAD: role taken from the request.
if (req.body.role === "admin") return next();

// BAD: only checks the user may "read orders", then reads any order by id.
const order = await orders.findOne({ id: req.params.id });

// BAD: the list is filtered after the query, and the caller's filter can name another tenant.
const rows = await orders.find(req.query);          // BAD: count and paging leak other records
return rows.filter((r) => r.tenantId === user.tenantId);

// BAD: whole body bound, so a caller can send { "roles": ["admin"] }.
Object.assign(user, req.body);
```

## Verify

- [ ] The catalogue and matrix files exist under version control and the role tests read them.
- [ ] Every route that skips the guard appears in the D3 list; a route scan finds no others.
- [ ] Calling a protected route directly (button hidden, other HTTP method), a route missing from the catalogue, and a forced error inside the guard all return a refusal.
- [ ] Sending `role`, `userId` or `tenantId` in the body or a header does not change the decision.
- [ ] A job using its own identity cannot reach data outside its permission, and a service acting for a user cannot reach a record that user could not reach.
- [ ] Changing the ID to another person's record returns `404` for read, update, delete and export, identical in status and body to a missing ID; a caller lacking the action's permission gets `403`.
- [ ] A staff action on another person's record without a permitting role is refused; a permitted one is audited with both `actorId` and `subjectId`; a staff member reading their own record is treated as self.
- [ ] A search or export with a filter naming another tenant returns only in-scope rows, and the total count matches.
- [ ] An update body with `roles`, `ownerId` or `tenantId` leaves them unchanged (unknown-field handling: see 05).
- [ ] The app's database account cannot create users, drop tables or read other schemas.
- [ ] A non-admin cannot assign a role; a sensitive role needs a second approver; self-approval fails, here and in any other approval step; admins have a separate everyday role or account.
- [ ] After a role is removed, or a test leaver is processed, the next request from that person's existing session is refused; the last D7 review is recorded with outcome and removals.
- [ ] Denials, role changes, privileged actions and D8 reads appear with canonical fields and no tokens or personal data.
- [ ] Denials for one actor above the alert threshold (see 16), and a privileged role change, each raise an alert.

## Evidence for audit

- Permission catalogue and role matrix with version history; the D3 list; the D1–D8 answers.
- Role assignment records with approvals, and the latest access review with removals.
- Sample audit records for a denial, a role change and a privileged action.
- Test run showing allow, deny, escalation, out-of-scope and list-scoping cases passing.
