# Authoring guide for control files

Read this before you write or change a file in `skill/controls/`. Also read:
- `skill/controls/_TEMPLATE.md` for the structure;
- `skill/reference/dpdp-law.md` for the law;
- `skill/reference/conventions.md` for owners, shared binding names and default values.

Run `python3 tools/lint-controls.py` before you commit. It must pass with no errors.

## Purpose

The kit is installed into **any** project, on any stack and in any domain. A control file must be correct and usable
by Claude in a project it has never seen. So:

1. **Generic only.** No client, project, product, person or team names. Do not mention client files (CSVs, SOPs),
   build-process artefacts ("stage 2", "task 15", "research notes") or tools only one client uses. A domain example
   is fine if it is clearly an example ("for example an insurer").
2. **Self-contained.** Cite the Act and the Rules, plus named public standards. Never point at a file that is not in
   this kit. Never point at another kit or skill.
3. **Law vs policy is always visible.** Every Rule ends with a source tag (see conventions). Never present a policy
   value, a standard or CERT-In as DPDP. Legal values the law does not set (retention ceilings, response periods,
   purposes, lawful ground) are decisions with `TBD — owner`.
4. **One owner.** If conventions names another control as owner of a topic or a number, write "see NN" and do not
   restate it. Never contradict an owner.
5. **Shared names.** Use the shared binding names from conventions exactly. Every binding in the header is used in
   the steps or the pattern, and no step uses a binding that the header does not declare.

## Size and shape

- At most about 130 lines. Cut text about the research process, notes on which edition of a source was read, and
  decisions that are not real team choices.
- **Decisions:** at most 8. Each one is a real choice a team makes and has a default with a reason.
- **Rules:** each is testable and has a source tag. Group them under short bold labels if there are more than 12.
- **Verify:** every Rule has at least one checkbox. Checks are concrete (a request, an expected response, a grep, a
  query).
- **Patterns:** illustrative TypeScript, at most 30 lines each. They must be correct: no undefined variables, and
  they use the declared bindings. The bad pattern shows the real-world mistake, marked with a `BAD:` comment.
- **Applies when:** "Always", or a condition such that a project can honestly mark the control N/A in Assess mode.

## Legal points every author must get right

- **r.8(3)** keeps personal data, traffic data and processing logs for **at least one year from processing**, even
  after account deletion, and at processors too. Erasure (s.8(7), s.12(3)) waits for that minimum. During the wait,
  the data is restricted to the r.8(3) purposes. Owner: 17 for personal data, 15 for logs.
- **CERT-In 180 days in India** is not DPDP. Tag it `(CERT-In)`. Owner: 15.
- **DPDP has no general localisation duty** (s.16). Only a Significant Data Fiduciary may have one (r.13(4)).
- **r.3, r.9 and r.14 are in force from May 2027, r.4 from Nov 2026.** Build to them now. Do not call them "unread" or
  "to verify".
- **No statutory reply period** exists for access, correction or erasure requests. Only grievances have one (≤ 90
  days published, r.14(3)).
- **s.14 nomination** applies on death or incapacity, not as a general power to act on someone's behalf.
