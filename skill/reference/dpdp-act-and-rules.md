# DPDP Act 2023 & DPDP Rules 2025 — Complete Reference

Dec 3, 2026 · Tharun Pola

## Overview and status at a glance

The Digital Personal Data Protection Act, 2023 (Act No. 22 of 2023) is India's first comprehensive data protection law. With the DPDP Rules, 2025 it governs any processing of digital personal data in India, and offshore processing aimed at people in India. **As of 3 December 2026, Phases 1 and 2 are in force; nearly all obligations, rights and penalties start on 13 May 2027.**

- **What it regulates:** collection, storage, use, sharing and erasure of personal data by Data Fiduciaries (who decide purpose and means) and their Data Processors.
- **How processing is allowed:** consent (free, specific, informed, unambiguous, withdrawable) or a short list of legitimate uses.
- **Key hard numbers:** under-18 = child; breach report to the Board within 72 hours; logs kept at least 1 year; grievance replies within 90 days; penalties up to ₹250 crore per breach.
- **Who enforces:** the Data Protection Board of India, established 13 Nov 2025 but with no members appointed yet; appeals to TDSAT.
- **Live challenges:** Supreme Court petitions against the RTI amendment and State exemptions; no stay granted.

**Commencement — three phases (as of 3 Dec 2026):**

| Phase | Date | What starts |
| --- | --- | --- |
| 1 | 13 Nov 2025 | Definitions, the Board, the RTI amendment |
| 2 | 13 Nov 2026 | Consent Manager registration |
| 3 | 13 May 2027 | Sections 3–17 (except 6(9)), 27–34 (except 27(1)(d)), 36–37 and 44(2), plus Rules 3, 5–16, 22–23 |

## Definitions and scope (Sections 2–3)

The Act governs **digital personal data** of identifiable individuals, processed in India or offshore when offering goods or services to people in India. Definitions in Section 2 took effect on 13 November 2025. Source: [Act No. 22 of 2023, India Code](https://www.indiacode.nic.in/bitstream/123456789/22037/2/a2023-22.pdf).

### Core definitions (Section 2)

| Term | Clause | Meaning (paraphrased) | Engineering note |
| --- | --- | --- | --- |
| Personal data | 2(t) | Any data about an individual who is identifiable by or in relation to that data | No "sensitive" sub-category exists in the Act; treat all PII uniformly, then add sectoral rules |
| Digital personal data | 2(n) | Personal data in digital form | Paper records are covered once digitised |
| Processing | 2(x) | Any wholly or partly automated operation: collection, recording, storage, retrieval, use, combination, indexing, sharing, disclosure, restriction, erasure, destruction | Read access, analytics joins and log storage are all "processing" |
| Data Principal | 2(j) | The individual the data relates to; for a child includes parents/lawful guardian; for a person with disability includes the lawful guardian | Model guardian relationships explicitly |
| Data Fiduciary | 2(i) | Any person who alone or jointly determines the purpose and means of processing | Usually your client (the insurer, broker, platform owner) |
| Data Processor | 2(k) | Any person processing on behalf of a Data Fiduciary | Usually the SaaS vendor / dev agency hosting or operating the system |
| Significant Data Fiduciary (SDF) | 2(z) | A fiduciary or class notified by the Central Government under Section 10 | Extra DPO, audit, DPIA, localisation duties |
| Consent Manager | 2(g) | A Board-registered person acting as a single point of contact for Data Principals to give, manage, review and withdraw consent via an accessible, transparent, interoperable platform | Integration target for consent flows |
| Child | 2(f) | An individual under 18 years | Age gate at 18, not 13 or 16 as in GDPR/COPPA |
| Personal data breach | 2(u) | Any unauthorised processing, or accidental disclosure, acquisition, sharing, use, alteration, destruction or loss of access that compromises confidentiality, integrity or availability | Includes availability loss (ransomware, outage that loses access) |
| Specified purpose | 2(za) | The purpose stated in the notice given to the Data Principal | Every data field should map to a specified purpose |
| Person | 2(s) | Individual, HUF, company, firm, AOP/BOI, the State, any artificial juristic person | Government bodies are fiduciaries too |
| Automated | 2(b) | Any digital process capable of operating automatically |  |
| Appellate Tribunal | 2(a) | The Telecom Disputes Settlement and Appellate Tribunal (TDSAT) | Appeals forum |
| Gain / loss | 2(o), 2(p) | Gain or loss in property, services or earning opportunity | Used in penalty factors |
| Digital office | 2(m) | Office conducting proceedings online end to end | The Board and TDSAT are digital-first |
| State | 2(zb) | As defined in Article 12 of the Constitution |  |

Rules 2(c) adds **user account**: any online account, profile, page, handle, email address or mobile number through which the Data Principal accesses the service. Rule 2(d) defines **verifiable consent** as consent under Rule 10 (children) or Rule 11 (persons with disability).

### Where the Act applies (Section 3)

- **Territorial:** processing in India of personal data collected digitally, or collected offline and digitised later.
- **Extraterritorial:** processing outside India connected with offering goods or services to Data Principals in India.
- **Excluded:** data processed by an individual for personal or domestic purposes.
- **Excluded:** personal data made publicly available by the Data Principal herself, or by someone legally obliged to publish it (e.g., a statutory register). The Act's illustration: a person blogging her views on social media.

Not excluded by default: B2B contact data, employee data and pseudonymised data, since all relate to identifiable individuals. Anonymised data that no longer identifies anyone falls outside "personal data".

## Obligations of Data Fiduciaries (Sections 4–10)

From 13 May 2027, personal data may be processed only for a lawful purpose and only on one of two grounds: **consent** or a **legitimate use** listed in Section 7. There is no general "legitimate interests" or "contract necessity" ground as in GDPR.

### Section 4 — Grounds for processing

A "lawful purpose" is any purpose not expressly forbidden by law. Processing needs (a) the Data Principal's consent, or (b) a Section 7 legitimate use.

### Section 5 — Notice

- Every consent request must be accompanied or preceded by a notice stating: the personal data and the purpose; how to withdraw consent and use grievance redressal; and how to complain to the Board.
- **Legacy consent (5(2)):** for consent obtained before commencement, the fiduciary must send the notice "as soon as reasonably practicable" (email, in-app or other effective method). Processing may continue until the person withdraws.
- **Language (5(3)):** the notice must be available in English or any of the 22 Eighth Schedule languages, at the Data Principal's option.
- Rule 3 adds format requirements; see the Rules section.

### Section 6 — Consent

1. Consent must be **free, specific, informed, unconditional and unambiguous**, given by a **clear affirmative action**, and limited to data necessary for the specified purpose (6(1)). The Act's illustration: a telemedicine app's request for the contact list is invalid because contacts are not needed for telemedicine.
2. Any part of a consent that infringes the Act or other law is void to that extent (6(2)). Illustration: an insurer's consent clause waiving the right to complain to the Board is invalid.
3. Every consent request must be in clear, plain language, available in English or an Eighth Schedule language, and show contact details of the DPO or authorised person (6(3)).
4. **Withdrawal** must be possible at any time and as easy as giving consent (6(4)).
5. Consequences of withdrawal fall on the Data Principal; processing before withdrawal stays lawful (6(5)). Illustration: an e-commerce app may stop new orders but must still deliver goods already paid for.
6. On withdrawal, the fiduciary must, within a reasonable time, stop processing and make its processors stop, unless law requires or authorises continued processing (6(6)).
7. Consent may be given, managed, reviewed or withdrawn through a **Consent Manager** (6(7)–(9)); registration in force from 13 November 2026.
8. **Burden of proof (6(10)):** in any proceeding, the fiduciary must prove that notice was given and consent obtained per the Act and Rules. Consent records are evidence, so they must be durable and auditable.

### Section 7 — Certain legitimate uses (no consent needed)

| Clause | Legitimate use | Typical example |
| --- | --- | --- |
| 7(a) | Specified purpose for which the person **voluntarily provided** data and has not objected | Pharmacy texting a payment receipt; broker searching rentals until told to stop |
| 7(b) | State subsidy, benefit, service, certificate, licence or permit, where prior consent exists or data sits in a notified government database | Using maternity-scheme enrolment data to check eligibility for other benefits |
| 7(c) | State functions under law, or sovereignty, integrity, security of the State |  |
| 7(d) | Fulfilling a legal obligation to disclose information to the State | Statutory reporting |
| 7(e) | Complying with a judgment, decree or order in India, or a foreign contractual/civil judgment |  |
| 7(f) | Medical emergency threatening life or immediate health of anyone |  |
| 7(g) | Medical treatment or health services during an epidemic or public-health threat |  |
| 7(h) | Safety or assistance during a disaster or breakdown of public order |  |
| 7(i) | **Employment** purposes, or protecting the employer from loss or liability (espionage, trade secrets, IP), or services an employee requests | HR systems, access logging, DLP |

### Section 8 — General obligations

| Sub-section | Obligation |
| --- | --- |
| 8(1) | The fiduciary is responsible for compliance for all processing by it **or its processors**, regardless of contract terms or the Data Principal's own failures |
| 8(2) | Processors may be engaged only under a **valid contract** |
| 8(3) | Ensure completeness, accuracy and consistency where data is used for a decision affecting the person, or disclosed to another fiduciary |
| 8(4) | Implement appropriate technical and organisational measures |
| 8(5) | Take **reasonable security safeguards** to prevent breach (Rule 6 sets the minimum) |
| 8(6) | Notify the Board **and each affected Data Principal** of any breach (Rule 7) |
| 8(7) | **Erase** data when consent is withdrawn or the purpose is no longer served, whichever is earlier, unless law requires retention; make processors erase too |
| 8(8) | Purpose deemed no longer served after a prescribed inactivity period (Rule 8, Third Schedule) |
| 8(9) | Publish business contact info of the DPO or a person who can answer data questions (Rule 9) |
| 8(10) | Establish an effective grievance redressal mechanism |
| 8(11) | "Not approached" means no contact initiated by the person, in person or by electronic or physical communication |

The Act's bank illustration: banking law requires keeping customer identity records 10 years after closure, so legal retention overrides the erasure duty.

### Section 9 — Children and persons with disability

- Obtain **verifiable parental consent** before processing any child's data (under 18), and verifiable guardian consent for a person with disability who has a lawful guardian (9(1); Rules 10–11).
- No processing likely to cause a **detrimental effect on a child's well-being** (9(2)).
- No **tracking, behavioural monitoring or targeted advertising** directed at children (9(3)).
- Exemptions by class or purpose under 9(4) are in the Fourth Schedule; Section 9(5) lets the government lower the age threshold for a fiduciary whose processing is "verifiably safe".

### Section 10 — Significant Data Fiduciaries

The government may notify any fiduciary or class as an SDF based on: volume and sensitivity of data; risk to Data Principals' rights; impact on sovereignty and integrity; risk to electoral democracy; security of the State; public order. An SDF must:

- Appoint a **Data Protection Officer** based in India, answerable to the board of directors, and the grievance point of contact.
- Appoint an **independent data auditor**.
- Conduct periodic **Data Protection Impact Assessments** and periodic audits, plus measures in Rule 13 (annual DPIA and audit, algorithmic due diligence, localisation of specified data).

As of this document's date, no fiduciary has been publicly notified as an SDF in the sources reviewed; check MeitY notifications before assuming status.

## Rights and duties of Data Principals (Sections 11–15)

Data Principals get five rights — access, correction/erasure, grievance redressal, nomination, and consent withdrawal (from Section 6) — and owe five duties. Rights run against fiduciaries to whom they gave consent, including 7(a) voluntary provision. There is **no right to data portability** and no right to object to automated decisions, unlike GDPR.

| Right | Section | What the fiduciary must provide | Limits |
| --- | --- | --- | --- |
| Access | 11 | A summary of personal data processed and processing activities; identities of all other fiduciaries and processors it was shared with, with a description of what was shared; other prescribed info | Sharing with law-enforcement fiduciaries on written request (offence or cyber-incident investigation) need not be disclosed |
| Correction, completion, updating | 12(1)–(2) | Correct inaccurate or misleading data, complete incomplete data, update data | Per any procedure under other law |
| Erasure | 12(3) | Erase on request | Unless retention is necessary for the specified purpose or legal compliance |
| Grievance redressal | 13 | Readily available means to complain about any act or omission; respond within the prescribed period | **90 days maximum** (Rule 14(3)); the person must exhaust this before going to the Board |
| Nomination | 14 | Let the person nominate one or more individuals to exercise rights on death or incapacity (unsound mind or bodily infirmity) | Per terms of service and Rule 14(4) |
| Withdraw consent | 6(4) | As easy as giving it | Consequences borne by the person |

**Rule 14 mechanics:** the fiduciary (and Consent Manager) must prominently publish on its website/app the means for making rights requests and the identifiers needed (username, customer ID, application number, email, mobile number, licence number). The person uses those means and identifiers to make the request.

### Duties of Data Principals (Section 15)

- Comply with applicable laws while exercising rights.
- Not impersonate another person when providing data.
- Not suppress material information for any State-issued document, unique identifier, proof of identity or address.
- Not register false or frivolous grievances or complaints.
- Furnish only verifiably authentic information when seeking correction or erasure.

Breach of these duties carries a penalty of up to ₹10,000, and the Board may warn or impose costs on frivolous complainants (Section 28(12)).

## Cross-border transfer and exemptions (Sections 16–17)

India uses a **negative-list** model for transfers: data may go abroad unless the government blacklists a destination, while sectoral laws with stricter localisation still apply.

### Section 16 and Rule 15 — Transfers outside India

- The Central Government may, by notification, **restrict** transfers to specified countries or territories (16(1)). No such blacklist had been notified in the sources reviewed.
- Any Indian law giving higher protection or stricter transfer restrictions continues to apply (16(2)): e.g., RBI payment-data localisation, IRDAI record-keeping, SEBI and telecom licence conditions.
- **Rule 15:** transfers must meet any requirements the government sets by general or special order about making data available to a **foreign State** or entities it controls.
- **Rule 13(4):** SDFs must keep government-specified categories of personal data, and the traffic data about its flow, inside India.

### Section 17 — Exemptions

**17(1): partial exemption** — Chapter II (except 8(1) accountability and 8(5) security), Chapter III (rights) and Section 16 do not apply where processing is:

- (a) necessary to enforce a legal right or claim;
- (b) by courts, tribunals or regulatory/supervisory bodies performing judicial, quasi-judicial or regulatory functions;
- (c) for prevention, detection, investigation or prosecution of offences;
- (d) of **non-residents' data** under a contract with a foreign person, by a person in India (the outsourcing / BPO / GCC carve-out);
- (e) necessary for court-approved mergers, demergers, amalgamations or transfers of undertakings;
- (f) to ascertain financial information, assets and liabilities of a **loan defaulter** (IBC definitions).

Security safeguards still apply in all these cases.

**17(2): full exemption** — the Act does not apply to processing (a) by State instrumentalities the government notifies, for sovereignty, security, foreign relations or public order; or (b) for **research, archiving or statistics** not used to make decisions about an individual, if done per the Second Schedule standards (Rule 16).

**17(3): startups and notified classes** — the government may exempt fiduciaries (including recognised startups) from Section 5 notice, 8(3) accuracy, 8(7) erasure, Section 10 SDF duties and Section 11 access, based on volume and nature of data. No such exemption notification was found in the sources reviewed.

**17(4): State processing** — the State is exempt from 8(7) erasure and 12(3) erasure requests, and from 12(2) correction where no decision about the person is made.

**17(5): sunset power** — within five years of commencement, the government may exempt any fiduciary or class from any provision for a specified period.

## DPDP Rules, 2025 — rule by rule

The Rules (G.S.R. 846(E), dated 13 November 2025, published 14 November 2025) turn the Act's "as may be prescribed" into concrete duties: notice format, minimum security controls, a 72-hour breach report, one-year log retention, parental-consent verification and 90-day grievance handling. Source: [official Gazette text](https://dpdpa.com/DPDP_Rules_2025_English_only.pdf).

| Rule | Subject | Act section | In force | Key requirement |
| --- | --- | --- | --- | --- |
| 1 | Title, commencement | — | 13 Nov 2025 | Rules 1, 2, 17–21 now; Rule 4 after 1 year; Rules 3, 5–16, 22, 23 after 18 months |
| 2 | Definitions | 2 | 13 Nov 2025 | "User account", "verifiable consent", "techno-legal measures" |
| 3 | Notice | 5 | 13 May 2027 | Standalone, plain-language notice; itemised data list; specific purposes and services; link and means to withdraw, exercise rights, complain to Board |
| 4 | Consent Managers | 6(7)–(9) | 13 Nov 2026 | Registration with Board; First Schedule conditions and obligations |
| 5 | State benefits processing | 7(b) | 13 May 2027 | Second Schedule standards |
| 6 | Reasonable security safeguards | 8(5) | 13 May 2027 | Minimum controls (below) |
| 7 | Breach intimation | 8(6) | 13 May 2027 | Notify each affected person without delay; Board without delay plus detailed report within 72 hours |
| 8 | Erasure timelines and log retention | 8(7)–(8) | 13 May 2027 | Third Schedule 3-year inactivity erasure; 48-hour warning; 1-year minimum log retention |
| 9 | Contact information | 8(9) | 13 May 2027 | Publish DPO / contact on site or app and in every rights response |
| 10 | Verifiable parental consent | 9(1) | 13 May 2027 | Verify the parent is an identifiable adult |
| 11 | Guardian consent (disability) | 9(1) | 13 May 2027 | Verify guardian appointed by court or designated authority |
| 12 | Child-data exemptions | 9(4) | 13 May 2027 | Fourth Schedule classes and purposes |
| 13 | SDF obligations | 10 | 13 May 2027 | Annual DPIA + audit; report to Board; algorithmic due diligence; localisation of specified data |
| 14 | Data Principal rights | 11–14 | 13 May 2027 | Publish request means and identifiers; grievance response ≤ 90 days; nomination |
| 15 | Cross-border transfer | 16 | 13 May 2027 | Comply with government orders on making data available to foreign States |
| 16 | Research/archiving/statistics | 17(2)(b) | 13 May 2027 | Second Schedule standards |
| 17–21 | Board appointments, salary, meetings, digital office, staff | 18–26 | 13 Nov 2025 | Search-cum-selection committees; quorum one-third; inquiries within 6 months (+3-month extensions) |
| 22 | Appeal to TDSAT | 29 | 13 May 2027 | Digital filing; TRAI-Act-equivalent fee payable via UPI |
| 23 | Government calls for information | 36 | 13 May 2027 | Seventh Schedule purposes; may gag disclosure to the Data Principal |

### Rule 3 — Notice format

The notice must (a) stand alone, understandable independently of terms of service or other information; (b) in clear, plain language, give at least an **itemised description of the personal data** and the **specified purposes** with a **specific description of the goods, services or uses** enabled; and (c) give the link to the website/app and other means to withdraw consent (as easily as it was given), exercise rights and complain to the Board.

### Rule 6 — Minimum security safeguards

1. Data security measures such as **encryption, obfuscation, masking or virtual tokens** mapped to personal data.
2. **Access controls** on computer resources used by the fiduciary or processor.
3. **Visibility of access** through logs, monitoring and review, to detect, investigate and remediate unauthorised access.
4. **Continuity** measures for compromise of confidentiality, integrity or availability, such as **backups**.
5. **Retain logs and personal data for one year** to support detection, investigation and continuity, unless other law requires otherwise.
6. **Contract clauses** with processors requiring reasonable security safeguards.
7. Appropriate technical and organisational measures to ensure the safeguards are observed.

### Rule 7 — Breach notification

**To each affected Data Principal, without delay**, via user account or registered contact: nature, extent and timing of the breach; likely consequences for her; mitigation measures taken; safety steps she can take; contact for queries.

**To the Board:** (a) **without delay**, a description including nature, extent, timing, location and likely impact; (b) **within 72 hours** of becoming aware (or longer if the Board allows in writing): updated details, facts and causes, mitigation, findings on who caused it, remedial measures, and a report on intimations sent to affected people. There is no materiality threshold: every breach is reportable.

### Rule 8 — Erasure and retention

- **Third Schedule classes** must erase data after **three years** from the person's last approach or rights exercise (or from commencement, whichever is latest), except data needed to access the user account or stored virtual tokens (wallet balances, vouchers):
  - e-commerce entities with ≥ 2 crore (20 million) registered users in India;
  - online gaming intermediaries with ≥ 50 lakh (5 million) registered users;
  - social media intermediaries with ≥ 2 crore registered users.
- **48-hour warning:** at least 48 hours before erasure, tell the person data will be erased unless she logs in or makes contact.
- **Rule 8(3) — one-year floor for all fiduciaries:** retain personal data, associated **traffic data and processing logs** for at least one year from processing, for Seventh Schedule purposes, then erase unless other law requires more. Applies to processors too; even if the user deletes the account, order and payment logs stay a year (Rule's e-book illustration).

### Rules 10–12 — Children and guardians

- Verify that the self-declared parent is an **identifiable adult (18+)** using either reliable identity/age details the fiduciary already holds, or details or a **virtual token** from an authorised entity, including via **DigiLocker**. The Rule's four illustrations cover child-initiated and parent-initiated signups, with the parent either an existing user or not.
- For a person with disability, verify the guardian was appointed by a court, a designated authority under the RPwD Act 2016, or a local level committee under the National Trust Act 1999.
- **Fourth Schedule Part A (class exemptions from 9(1) and 9(3)):** clinical and mental-health establishments and healthcare professionals (health services only); allied healthcare professionals; educational institutions (tracking/monitoring for education or safety); crèches and day-care; school transport operators (location tracking during travel).
- **Fourth Schedule Part B (purpose exemptions):** State functions in the child's interest; State benefits; **email-only user accounts**; real-time location for safety; blocking harmful content or ads; and **age verification itself** (confirming the user is not a child).

### Rule 13 — Significant Data Fiduciaries

Annual DPIA and audit, with a report of significant observations to the Board; due diligence that technical measures **including algorithmic software** do not risk Data Principals' rights; and keeping government-specified data and its traffic data inside India.

### Rule 4 and First Schedule — Consent Managers

Applicant must be an Indian company with **net worth ≥ ₹2 crore**, sound management, conflict-of-interest safeguards in its articles, and independent certification of an interoperable platform. Obligations: share data so contents are **not readable by the Consent Manager**; record consents given, denied or withdrawn, notices and sharing; give users access and machine-readable exports; **keep records at least seven years**; no subcontracting; act in a fiduciary capacity; publish ownership above 2%; periodic audits; no change of control without Board approval.

### Other schedules

- **Second Schedule:** standards for State benefit processing and research — lawfulness, purpose limitation, data minimisation, accuracy, retention limits, security, intimation with contact and rights info, accountability.
- **Fifth and Sixth Schedules:** Board members' pay (Chairperson ₹4.5 lakh/month, Members ₹4 lakh/month) and staff terms.
- **Seventh Schedule:** purposes and authorised persons for government information requests — State use for sovereignty or security; State functions or legal disclosures; MeitY assessment for SDF designation.

## Data Protection Board, procedure and appeals (Sections 18–32)

The Data Protection Board of India was **established in law on 13 November 2025** (G.S.R. 844(E), headquartered in the NCR, four members under G.S.R. 845(E)), but **no Chairperson or Member had been appointed as of 3 December 2026**. Its complaint, inquiry and penalty powers start on 13 May 2027. Sources: [dpdpr.in Board status](https://dpdpr.in/board/), [dpdpr.in enforcement tracker](https://dpdpr.in/enforcement/).

### Status (as of 3 Dec 2026)

| Item | Status |
| --- | --- |
| Legal establishment | Done, 13 Nov 2025 (G.S.R. 844(E)) |
| Size | Four members per G.S.R. 845(E); MeitY advertised one Chairperson + four Members |
| Recruitment | MeitY circular 6 May 2026; Employment News advertisement 6 June 2026; Lok Sabha answer 12 Aug 2026 said posts "are to be appointed" |
| Appointments | None notified. Kerala High Court (7 Oct 2026, Digi Yatra PIL) recorded the Board as constituted but not functional and expected it functional within eight weeks |
| Portal | [dpbi.gov.in](https://dpbi.gov.in/) launched 14 Nov 2026 for Consent Manager registration only — not a general complaint channel |
| Orders / penalties | None |

### Composition and independence (Sections 18–26, Rules 17–21)

- Chairperson and Members appointed by the Central Government; at least one must be a legal expert. Term **two years**, re-appointable.
- Search-cum-selection committees: for the Chairperson, chaired by the **Cabinet Secretary**; for Members, chaired by the **MeitY Secretary** (Rule 17). Petitioners in the Supreme Court challenge this as executive dominance.
- One-year cooling-off before joining a fiduciary they proceeded against without government approval.
- Quorum one-third; decisions by majority; Chairperson may act alone in emergencies and seek ratification (Rule 19).

### Powers and functions (Section 27)

1. On a **breach intimation**: direct urgent remedial or mitigation measures, inquire and penalise.
2. On a **Data Principal complaint**, a government reference or court direction: inquire into breaches of fiduciary obligations or rights.
3. Complaints against **Consent Managers**, and breaches of their registration conditions (in force since 13 Nov 2026).
4. References about **intermediaries** ignoring blocking directions under Section 37(2).
5. Issue binding directions after hearing; modify, suspend or cancel them on representation.

### Procedure (Section 28, Rules 19–20)

- Independent body; a **digital office** — complaints, hearings and decisions online by design.
- Decide whether there are sufficient grounds; close with written reasons or inquire.
- Civil-court powers: summon and examine on oath, require documents, **inspect any data, books or registers**.
- Must not seize equipment or block premises in a way that disrupts day-to-day operations (28(8)).
- Interim orders allowed after hearing.
- **Inquiry to finish within six months**, extendable by three months at a time with reasons (Rule 19(9)).
- False or frivolous complaints: warning or costs (28(12)).
- Complainants must first exhaust the fiduciary's grievance mechanism (13(3)).

### Appeals and alternatives (Sections 29–32, Rule 22)

- **Appeal to TDSAT within 60 days** of the order (late appeals allowed for sufficient cause). TDSAT aims to decide within six months; digital filing; fee as under the TRAI Act, payable via UPI. Further appeal to the Supreme Court under Section 18 of the TRAI Act.
- TDSAT orders are executable as civil-court decrees.
- **Mediation (31):** the Board may direct parties to mediation.
- **Voluntary undertaking (32):** at any stage, a person may offer to take or refrain from actions, possibly publicise it. Acceptance bars proceedings on those contents; breaching the undertaking is itself a breach.
- **Bar on civil courts (39):** no civil suit or injunction on matters within the Board's powers. Writ jurisdiction of High Courts and the Supreme Court remains.

### Government powers (Sections 36–37, Rule 23)

- The government may require the Board, any fiduciary or intermediary to **furnish information** (36), and may order the fiduciary **not to tell the affected person** where disclosure would harm sovereignty or security (Rule 23(2)).
- **Blocking (37):** after the Board has penalised a fiduciary in **two or more instances** and advises blocking in the public interest, the government may, after hearing, direct blocking of public access to the fiduciary's platform or content.

## Penalties and enforcement (Section 33 and the Schedule)

Penalties are **civil, per-breach caps** of up to ₹250 crore, imposed only when the Board finds a breach "significant" after an inquiry and hearing. There are no criminal offences in the Act and no compensation to individuals.

| # | Breach | Provision | Maximum penalty |
| --- | --- | --- | --- |
| 1 | Failure to take reasonable security safeguards to prevent a personal data breach | 8(5) | ₹250 crore |
| 2 | Failure to notify the Board or affected Data Principals of a breach | 8(6) | ₹200 crore |
| 3 | Breach of children's obligations | 9 | ₹200 crore |
| 4 | Breach of SDF obligations | 10 | ₹150 crore |
| 5 | Breach of Data Principal duties | 15 | ₹10,000 |
| 6 | Breach of a voluntary undertaking | 32 | Up to the cap for the original breach |
| 7 | Any other breach of the Act or Rules (e.g. notice, consent, erasure, grievance, processor contracts) | Residual | ₹50 crore |

**Penalty factors (33(2)):** nature, gravity and duration; type of personal data affected; repetition; gain realised or loss avoided; mitigation and its timeliness; proportionality and deterrence; likely impact on the person penalised.

**Other levers:** penalties go to the Consolidated Fund of India (34); the government can raise Schedule amounts by notification, but never above **twice** the original (42); two or more penalties can lead to **blocking** under Section 37. A single incident can breach several rows (e.g., weak security *and* late notification), so exposure can stack.

**Transition note:** until 13 May 2027, Section 43A of the IT Act (compensation for negligent handling of sensitive personal data) and the SPDI Rules 2011 remain in force, because Section 44(2), which omits 43A, commences with the main obligations. Sectoral regulators also penalise independently: IRDAI fined Star Health ₹3.39 crore in July 2025 under its cyber-security guidelines after a 2024 data leak ([tracker](https://dpdpr.in/enforcement/)).

## Amendments to other laws and sectoral overlap

The DPDP Act adds to, rather than replaces, other laws (Section 38(1)); where they truly conflict, DPDP prevails (38(2)). In practice a system must satisfy the **strictest** applicable timeline — usually CERT-In's or a sector regulator's.

### Amendments made by Section 44

| Law amended | Change | In force |
| --- | --- | --- |
| TRAI Act 1997, s.14 | TDSAT becomes the appellate tribunal under the DPDP Act | 13 Nov 2025 |
| RTI Act 2005, s.8(1)(j) | Replaced with a blanket exemption for "information which relates to personal information", removing the public-interest override | 13 Nov 2025 (challenged in the Supreme Court) |
| IT Act 2000, s.43A | **Omitted** — ends compensation claims for negligent handling of sensitive personal data; SPDI Rules 2011 lapse with it | 13 May 2027 |
| IT Act 2000, s.81 and s.87(2)(ob) | DPDP Act added to the overriding-effect proviso; SPDI rule-making power removed | 13 May 2027 |

Until 13 May 2027, **IT Act s.43A and the SPDI Rules 2011 still apply** (privacy policy, consent for sensitive data such as passwords, financial, health and biometric data, reasonable security practices such as ISO 27001).

### Overlapping regimes engineers must design for

| Regime | Requirement | How it interacts with DPDP |
| --- | --- | --- |
| [CERT-In Directions, 28 April 2022](https://www.cert-in.org.in/PDF/CERT-In_Directions_70B_28.04.2022.pdf) (IT Act s.70B) | Report specified cyber incidents (including data breaches and leaks) to CERT-In **within 6 hours**; keep ICT system logs for a **rolling 180 days within India**; sync clocks to NIC/NPL NTP; designate a point of contact | Runs in parallel. DPDP adds notice to the Board (without delay + 72-hour report) and to every affected person. Log retention: plan for the longer of 180 days (CERT-In) and 1 year (Rule 6/8) |
| [IRDAI Information and Cyber Security Guidelines 2023](https://www.deloitte.com/in/en/services/consulting/services/risk-regulatory-forensic/irdai-tightens-cyber-net.html), March 2025 additions | Insurers and intermediaries report cyber incidents to IRDAI and CERT-In **within 6 hours**; 180-day rolling ICT/application log retention; NTP sync; cyber crisis management plan; pre-empanelled forensic experts; board reporting | Insurance record-keeping duties override DPDP erasure ("retention required by law"). IRDAI penalises independently (Star Health ₹3.39 crore, July 2025) |
| RBI (banks, NBFCs, payments) | Payment-data storage in India; KYC record retention (at least 5 years after the relationship ends under PMLA s.12 and RBI KYC directions); outsourcing and IT governance directions | Legal retention trumps erasure requests; localisation stricter than Section 16 survives under 16(2) |
| SEBI, telecom licences, health (ABDM) | Sector-specific retention, localisation and consent artefacts | Section 16(2) and 38(1) preserve stricter rules |
| Aadhaar Act 2016 | Limits on collecting, storing and displaying Aadhaar numbers; masking | Applies alongside DPDP for any Aadhaar-linked flows |

For insurance and BFSI systems, design breach runbooks around the **6-hour** regulator window, then the DPDP 72-hour Board report and "without delay" user notices.

## Case law and litigation

There is **no Board decision yet** and no court has ruled on the validity of any DPDP provision. The live action is a batch of Supreme Court constitutional challenges (next listed 9 December 2026) and several High Court orders that apply DPDP principles or push the government to seat the Board. Sources: [Supreme Court Observer](https://www.scobserver.in/cases/constitutionality-of-the-digital-personal-data-protection-act-2023/), [dpdpr.in enforcement tracker](https://dpdpr.in/enforcement/).

### Foundational jurisprudence (pre-Act)

| Case | Court, year | Holding | Why it matters for DPDP |
| --- | --- | --- | --- |
| Justice K.S. Puttaswamy (Retd.) v. Union of India, (2017) 10 SCC 1 | Supreme Court, 9 judges, 2017 | Privacy, including informational privacy, is a fundamental right under Article 21; restrictions must pass legality, legitimate aim, proportionality | Constitutional basis for the Act; every challenge to DPDP is argued on this proportionality test |
| Justice K.S. Puttaswamy v. Union of India (Aadhaar), (2019) 1 SCC 1 | Supreme Court, 5 judges, 2018 | Upheld Aadhaar for welfare, but struck down private-entity use of Aadhaar authentication (s.57) and stressed data minimisation and purpose limitation | Shapes purpose limitation, consent and State-processing debates |
| CPIO, Supreme Court v. Subhash Chandra Agarwal, (2020) 5 SCC 481 | Supreme Court, 5 judges, 2019 | RTI disclosure of personal information requires balancing privacy against public interest | The balancing test that Section 44(3)'s RTI amendment removed; central to current petitions |

### DPDP-era litigation and orders (newest first)

| Date | Case | Forum | What happened | DPDP relevance |
| --- | --- | --- | --- | --- |
| 27 Nov 2026 | Dhananjay Bhole v. Reserve Bank of India, W.P.(C) 17468/2026 | Delhi High Court | Interim order restraining Bajaj Finance group entities from using facial-recognition camera data beyond KYC or sharing it with group entities; listed before a Division Bench on 4 Dec 2026 | Purpose limitation and no intra-group sharing; order does not cite DPDP (Articles 19, 21) |
| 27 Oct 2026 | Digital News Publishers Association v. Union of India | Supreme Court | Notice issued on challenge to lack of a journalism exemption; no interim stay; tagged with the RTI batch, adjourned to 9 Dec 2026 | Challenges Sections 7, 17(2), 18, 19, 27, 29, 36, 37, 44(3), Rules 16, 17, 23 |
| 26 Oct 2026 | Student v. Google India | Punjab & Haryana High Court | Notice on plea that losing access to accounts is a "personal data breach" and that a two-year inactive-account deletion policy conflicts with the Act | Tests 2(u) availability breaches and Rule 8 retention |
| 12 Oct 2026 | Instagram photo misuse (IT Act prosecution) | Karnataka High Court | Posting a photo publicly is not consent to its misuse; IT Act charges not quashed | Commentators note Section 3(c)(ii) may exclude self-published data from DPDP; the court did not apply DPDP |
| 7 Oct 2026 | C.R. Neelakandan v. Union of India (Digi Yatra PIL) | Kerala High Court | Recorded the Centre's admission that the Board is constituted but not functional; expected it functional within eight weeks | First judicial pressure to seat the Board |
| 20 Jul 2026 | Abhishek Baxi v. Union of India, W.P.(C) 832/2026 (APAAR student ID) | Supreme Court | Directed pan-India amendment of the APAAR consent form so parents can refuse; collection, processing and sharing must be strictly governed by the DPDP Act; no transfer to private parties except as law permits | First apex-court direction tying a State scheme to DPDP compliance; children's data |
| 13 Apr 2026 | Petition against Section 44(3) (Gautam Bhatia and others as counsel) | Supreme Court | Notice issued; interim relief sought against masking or deletion of public data | RTI amendment |
| 16 Feb 2026 | Venkatesh Nayak v. Union of India, W.P.(C) 177/2026; The Reporters' Collective Trust v. UoI, W.P.(C) 211/2026; NCPRI v. UoI, W.P.(C) 212/2026 | Supreme Court (CJI Surya Kant, Bagchi J, Pancholi J) | Notice issued; **no stay**; referred to a larger bench | Challenges Sections 17(1)(c), 17(2), 33(1), 36, 44(3) and Rules 17, 23(2) |

### Issues the Supreme Court will decide

1. Whether Section 44(3)'s RTI amendment unconstitutionally restricts the right to know under Article 19(1)(a).
2. Whether the State exemptions in 17(1)(c) and 17(2), with Section 36 and Rule 23(2) gag orders, enable unchecked surveillance.
3. Whether executive-led selection of Board members (Rule 17) undermines independence.
4. Whether "significant" in Section 33(1) is too vague to guide penalties.
5. Whether the absence of a journalism exemption is unconstitutional.

Until these are decided, all provisions remain in force as notified.

## Developments log, 2017 – December 2026

The law took eight years from the privacy judgment to operation. The most recent official change is the **Removal of Difficulties Order, 2026** (S.O. 5458(E), 5 October 2026), a wording fix to Sections 9(1) and 10(2)(c)(ii) that adds no new duties; the Rules were also corrected for typos by G.S.R. 892(E) (10 Dec 2025, English) and G.S.R. 113(E) (5 Feb 2026, Hindi) ([Conventus Law summary](https://conventuslaw.com/report/india-meity-clarifies-consent-and-audit-requirements-under-the-dpdp-act-through-the-removal-of-difficulties-order-2026/); [Gazette](https://egazette.gov.in/WriteReadData/2026/276885.pdf)).

| Date | Event |
| --- | --- |
| 1 Dec 2026 | Reported extortion claim against Hyderabad hospital-software vendor Shivam Medisoft (13.6M records alleged, unverified) — illustrates processor-side breach risk |
| 27 Nov 2026 | Delhi High Court interim order restricting Bajaj Finance entities' use of facial-recognition data to KYC |
| 14 Nov 2026 | MeitY Secretary launches [dpbi.gov.in](https://dpbi.gov.in/) for Consent Manager applications ([PIB](https://www.pib.gov.in/PressReleasePage.aspx?PRID=2336151&lang=1&reg=3)) |
| 13 Nov 2026 | **Phase 2 in force:** Section 6(9), Section 27(1)(d), Rule 4 and First Schedule (Consent Managers) |
| 27 Oct 2026 | Supreme Court issues notice on Digital News Publishers Association petition; no stay |
| 7 Oct 2026 | Kerala High Court expects the Board functional within eight weeks (Digi Yatra PIL) |
| 5–6 Oct 2026 | DPDP (Removal of Difficulties) Order, 2026: inserts "of" in 9(1) ("child or **of** a person with disability") and changes "periodic audit" to "periodic **data** audit" in 10(2)(c)(ii) |
| 12 Aug 2026 | Lok Sabha answer: Chairperson and four Members "are to be appointed" |
| 20 Jul 2026 | Supreme Court (APAAR) directs DPDP-governed processing and an opt-out consent form |
| 6 Jun 2026 | Board recruitment advertisement in Employment News |
| 6 May 2026 | MeitY circular invites applications for Chairperson and four Members |
| 16 Feb 2026 | Supreme Court issues notice in Venkatesh Nayak and connected petitions; refuses stay; refers to larger bench |
| 13 Nov 2025 | **Phase 1:** G.S.R. 843(E) commencement schedule; 844(E) Board established (NCR); 845(E) Board of four members; 846(E) DPDP Rules 2025; RTI amendment in force |
| 3 Jan 2025 | Draft DPDP Rules published (G.S.R. 02(E)); 6,915 public inputs received |
| 11 Aug 2023 | Presidential assent: Act No. 22 of 2023 |
| 9 Aug 2023 | Passed by Rajya Sabha |
| 7 Aug 2023 | Passed by Lok Sabha |
| 3 Aug 2023 | DPDP Bill 2023 introduced by Minister Ashwini Vaishnaw |
| 5 Jul 2023 | Cabinet approves DPDP Bill 2023 |
| 18 Nov 2022 | Draft DPDP Bill 2022 released for consultation |
| Aug 2022 | Personal Data Protection Bill 2019 withdrawn after Joint Parliamentary Committee report (Dec 2021) |
| Dec 2019 | Personal Data Protection Bill 2019 introduced, referred to JPC |
| Jul 2018 | Justice B.N. Srikrishna Committee report and draft PDP Bill 2018 |
| 24 Aug 2017 | Supreme Court declares privacy a fundamental right (Puttaswamy) |

**Upcoming:** Supreme Court hearing on 9 December 2026; Board appointments (pending); **13 May 2027 — Phase 3**, when nearly all obligations, rights, the Board's general powers and penalties begin, and IT Act s.43A/SPDI Rules fall away.

## Engineering and product requirements

These are the legal duties translated into build rules, each tagged with an ID and its legal source so a future skill can cite them. They target 13 May 2027 readiness. "MUST" means a direct legal requirement; "SHOULD" means the practical way to prove compliance (the fiduciary carries the burden of proof under 6(10)).

### A. Data inventory and purpose

| ID | Rule | Source |
| --- | --- | --- |
| DATA-01 | MUST maintain a data map: every personal-data field, its specified purpose, lawful ground (consent or a 7(x) use), retention rule, storage location and processors | 4, 5, 8(7) |
| DATA-02 | MUST collect only fields necessary for the specified purpose; no "nice to have" fields behind a consent | 6(1) |
| DATA-03 | SHOULD tag schemas (DB columns, API DTOs, events) with purpose and PII classification so code can enforce access, masking and deletion | 6(1), 8(4) |
| DATA-04 | MUST flag data of children and of persons with disability with lawful guardians; route through verifiable-consent flow | 9, Rules 10–11 |
| DATA-05 | MUST keep data accurate, complete and consistent where it drives decisions about the person or is shared with another fiduciary | 8(3) |

### B. Notice and consent

| ID | Rule | Source |
| --- | --- | --- |
| CONS-01 | MUST show a standalone notice (not buried in T&C) before or with every consent request: itemised data, specific purposes, specific goods/services, link and means to withdraw, exercise rights and complain to the Board | 5(1), Rule 3 |
| CONS-02 | MUST offer the notice and consent request in English or any of the 22 Eighth Schedule languages; build i18n for consent text | 5(3), 6(3) |
| CONS-03 | MUST obtain consent by clear affirmative action: no pre-ticked boxes, no implied consent from scrolling, no bundling | 6(1) |
| CONS-04 | MUST make consent granular per purpose; unrelated purposes (e.g., marketing vs. policy issuance) need separate toggles | 6(1) |
| CONS-05 | MUST NOT include clauses waiving rights (e.g., right to complain) — they are void | 6(2) |
| CONS-06 | MUST let users withdraw consent at any time with effort comparable to giving it (one-click if consent was one-click) | 6(4), Rule 3(c) |
| CONS-07 | MUST, on withdrawal, stop processing within a reasonable time and propagate the stop to every processor (event or webhook) | 6(6), 8(7)(b) |
| CONS-08 | MUST store an immutable consent ledger: user/identifier, notice version shown (hash), purposes, language, timestamp, channel, IP/device, action (grant/deny/withdraw) | 6(10) |
| CONS-09 | MUST send legacy notices to users whose consent predates 13 May 2027 "as soon as reasonably practicable" | 5(2) |
| CONS-10 | SHOULD design consent APIs to interoperate with registered Consent Managers (receive and honour consent artefacts) | 6(7)–(9), Rule 4 |
| CONS-11 | SHOULD record the 7(x) legitimate-use basis for non-consent processing (e.g., 7(a) voluntary provision, 7(i) employment) | 4, 7 |

### C. Children and guardians

| ID | Rule | Source |
| --- | --- | --- |
| CHILD-01 | MUST determine whether a user is under 18 before processing (age-gate or declaration); age verification itself is an exempt purpose | 9, Fourth Sched. Part B(6) |
| CHILD-02 | MUST obtain verifiable parental consent: confirm the parent is an identifiable adult using existing reliable records, or identity/age details or a virtual token from an authorised entity (e.g., DigiLocker) | 9(1), Rule 10 |
| CHILD-03 | MUST NOT track, behaviourally monitor or target ads at children; disable analytics profiling and ad SDKs for child accounts | 9(3) |
| CHILD-04 | MUST verify guardians of persons with disability are court- or authority-appointed | Rule 11 |
| CHILD-05 | MAY apply Fourth Schedule exemptions only within their stated conditions (health, education, crèche, transport, email-only accounts, safety location) | Rule 12 |

### D. Security safeguards

| ID | Rule | Source |
| --- | --- | --- |
| SEC-01 | MUST encrypt, mask, obfuscate or tokenise personal data (at rest and in transit) | Rule 6(1)(a) |
| SEC-02 | MUST enforce access control (least privilege, RBAC/ABAC) on systems handling personal data | Rule 6(1)(b) |
| SEC-03 | MUST log access to personal data and monitor/review logs to detect unauthorised access | Rule 6(1)(c) |
| SEC-04 | MUST maintain backups and continuity measures for availability and integrity | Rule 6(1)(d) |
| SEC-05 | MUST retain security logs and related personal data for at least 1 year (and 180 days in India for CERT-In) | Rule 6(1)(e), CERT-In |
| SEC-06 | MUST put security clauses in every processor contract (sub-processors included) | 8(2), Rule 6(1)(f) |
| SEC-07 | SHOULD mask PII in non-production environments, logs, error traces and analytics; never log raw identifiers or secrets | 8(5), Rule 6 |
| SEC-08 | SHOULD sync clocks to NTP (NIC/NPL) so log timestamps hold up in investigations | CERT-In, IRDAI |

### E. Breach response

| ID | Rule | Source |
| --- | --- | --- |
| BRCH-01 | MUST notify every affected person without delay via their account or registered contact: what happened, when, likely consequences, mitigation, steps they can take, contact | 8(6), Rule 7(1) |
| BRCH-02 | MUST notify the Board without delay, then file a detailed report within 72 hours (facts, cause, mitigation, who caused it, remediation, user-notice report) | Rule 7(2) |
| BRCH-03 | MUST also meet sector clocks: CERT-In 6 hours; IRDAI 6 hours for insurers/intermediaries | CERT-In, IRDAI |
| BRCH-04 | SHOULD build tooling to query "which users were affected" fast, and templated notices in all supported languages | Rule 7 |
| BRCH-05 | MUST treat loss of availability (ransomware, data loss) as a breach, not just leaks | 2(u) |

### F. Retention and erasure

| ID | Rule | Source |
| --- | --- | --- |
| RET-01 | MUST erase data when consent is withdrawn or the purpose ends, whichever is earlier, unless law requires retention; erase at processors too | 8(7) |
| RET-02 | MUST keep processing logs, traffic data and associated personal data for at least 1 year, then erase unless another law requires longer | Rule 8(3) |
| RET-03 | MUST, for Third Schedule platforms (e-commerce/social ≥ 2 crore users, gaming ≥ 50 lakh), erase after 3 years of inactivity, with a 48-hour warning | Rule 8(1)–(2) |
| RET-04 | SHOULD implement retention as policy-driven jobs (per-purpose TTLs, legal-hold flags), with deletion audit records | 8(7) |
| RET-05 | MUST apply sectoral retention (e.g., IRDAI record-keeping, PMLA KYC records for at least 5 years) as "retention required by law" and document it | 8(7), 38 |

### G. Data Principal rights

| ID | Rule | Source |
| --- | --- | --- |
| RGT-01 | MUST publish how to make rights requests and what identifiers are needed, on the website/app | Rule 14(1) |
| RGT-02 | MUST support access requests: summary of data, processing activities, all fiduciaries and processors it was shared with | 11 |
| RGT-03 | MUST support correction, completion, updating and erasure requests | 12 |
| RGT-04 | MUST run a grievance system and respond within the published period, max 90 days | 13, Rule 14(3) |
| RGT-05 | MUST let users nominate one or more people to act on death or incapacity | 14, Rule 14(4) |
| RGT-06 | MUST publish DPO or contact details prominently and include them in every rights response | 8(9), Rule 9 |
| RGT-07 | SHOULD track every request with SLA timers and an audit trail | 13 |

### H. Processors, transfers and governance

| ID | Rule | Source |
| --- | --- | --- |
| GOV-01 | MUST engage processors only under a valid contract covering purpose, security, deletion, breach reporting, sub-processing | 8(1)–(2) |
| GOV-02 | MUST check transfer destinations against any government blacklist and sectoral localisation rules before deploying regions | 16, Rule 15 |
| GOV-03 | MUST, if an SDF: appoint India-based DPO, independent data auditor, annual DPIA and data audit with report to Board, algorithmic due diligence, localise specified data | 10, Rule 13 |
| GOV-04 | SHOULD run a DPIA-style review for new features touching personal data even if not an SDF | 8(4) |
| GOV-05 | SHOULD build features so the Board's inspection of "data, books, registers" can be answered from audit exports | 28(7) |

### Agency / processor view (e.g., a dev studio building for clients)

When you build or host a system for a client, the client is usually the **Data Fiduciary** and you are the **Data Processor**. The fiduciary stays legally liable (8(1)), so expect clients to push these duties to you by contract: security controls, deletion on instruction, breach notice within hours, sub-processor approval and audit cooperation. Build the controls above into reusable modules rather than per-project code.

## Comparison with GDPR and open questions

DPDP is narrower and more prescriptive than GDPR: fewer lawful grounds, fewer rights, no special-category data, but hard numbers (72 hours, 1-year logs, 90-day grievances, 18-year age of consent). A GDPR-compliant system is a good base, but not automatically DPDP-compliant.

| Topic | DPDP (India) | GDPR (EU) | Build impact |
| --- | --- | --- | --- |
| Scope | Digital personal data only; self-published data excluded | All personal data, incl. manual filing systems | Public-profile scraping is outside DPDP but may hit other laws |
| Lawful grounds | Consent or listed legitimate uses | Six bases, incl. contract and legitimate interests | No "legitimate interests" fallback — map every flow to consent or a 7(x) use |
| Sensitive data | No special categories | Article 9 special categories | Sectoral rules (health, finance) still apply |
| Children | Under 18; verifiable parental consent; no tracking or targeted ads | 13–16 depending on member state | Stricter age gate |
| Rights | Access, correction/erasure, grievance, nomination, withdrawal | Adds portability, objection, restriction, automated-decision rights | Fewer APIs, but nomination is unique to India |
| Breach notice | Every breach; users without delay; Board without delay + 72-hour report | Risk-based; authority within 72 hours; users only if high risk | No materiality threshold |
| Cross-border | Allowed unless blacklisted | Adequacy, SCCs, BCRs | Simpler, but watch sectoral localisation |
| Retention | Erase when purpose ends; 1-year minimum log retention; 3-year inactivity rule for large platforms | Storage limitation, no fixed minimums | Conflicting pulls: delete data, keep logs |
| Penalties | Fixed caps up to ₹250 crore per breach | Up to 4% of global turnover / €20M | Caps, not turnover-based |
| Individual compensation | None under the Act; s.43A repealed from May 2027 | Article 82 compensation |  |
| Regulator | Data Protection Board (adjudicator, not yet seated) | Independent DPAs |  |

### Open questions to watch

- **Board appointments:** no members seated; enforcement from May 2027 depends on this.
- **SDF notifications:** which fiduciaries or classes will be designated (insurers and large fintechs are plausible but unconfirmed).
- **Section 16 blacklist** and Rule 15 / Rule 13(4) orders on transfers and localisation.
- **Section 17(3) startup exemptions** — none notified yet.
- **Board guidance:** consent-manager standards, breach-intimation formats, complaint procedures.
- **Supreme Court outcome** on RTI amendment, State exemptions, Board independence and journalism exemption.
- **Meaning of "significant" breach** under Section 33(1) and how the Board will calibrate penalties.
- **Interaction of the 1-year log floor with erasure** requests and with minimisation in analytics.

## Official government references

Every government-issued instrument and release on the DPDP framework found as of 3 December 2026: **one Act, one set of Rules, five Gazette notifications, two corrigenda, one Removal of Difficulties Order**, plus consultation papers, parliamentary records and press releases. Where no official URL could be located, search the number on [egazette.gov.in](https://egazette.gov.in/). The two corrigenda fix typographical errors only and change no obligation.

### A. Statute and Rules

| Instrument | Number | Date | Official link |
| --- | --- | --- | --- |
| Digital Personal Data Protection Act, 2023 (Gazette text) | Act No. 22 of 2023 | 11 Aug 2023 | [MeitY PDF](https://www.meity.gov.in/static/uploads/2024/06/2bf1f0e9f04e6fb4f8fef35e82c42aa5.pdf) · [Gazette copy via TRAI](https://www.trai.gov.in/sites/default/files/2024-09/DPDT_11082024.pdf) |
| DPDP Act, consolidated text as on 19 Nov 2025 | India Code | 19 Nov 2025 | [India Code PDF](https://www.indiacode.nic.in/bitstream/123456789/22037/2/a2023-22.pdf) |
| Digital Personal Data Protection Rules, 2025 | G.S.R. 846(E) | 13 Nov 2025 | [eGazette 267650](https://egazette.gov.in/WriteReadData/2025/267650.pdf) |
| Draft DPDP Rules, 2025 (superseded, for history) | G.S.R. 02(E) | 3 Jan 2025 | [eGazette 259889](https://egazette.gov.in/WriteReadData/2025/259889.pdf) |

### B. Notifications, corrigenda and orders

| Instrument | Number | Date | Effect | Official link |
| --- | --- | --- | --- | --- |
| DPDP (Removal of Difficulties) Order, 2026 | S.O. 5458(E) | 5 Oct 2026 (in force 6 Oct) | Inserts "of" in s.9(1); "audit" → "data audit" in s.10(2)(c)(ii) | [eGazette 276885](https://egazette.gov.in/WriteReadData/2026/276885.pdf) |
| Corrigendum to DPDP Rules (Hindi text) | G.S.R. 113(E) | 5 Feb 2026 | Same typographical fixes as G.S.R. 892(E), in the Hindi version | [eGazette 269986](https://egazette.gov.in/WriteReadData/2026/269986.pdf) |
| Corrigenda to DPDP Rules (English text) | G.S.R. 892(E) | 10 Dec 2025 | Typo fixes: "of this Gazette" → "in the Official Gazette" (Rule 1); "given in such order" (Rule 23); "every body" (First Schedule); "(18 of 2013)"; Fourth Schedule note numbering (a)–(g) | Gazette Part II-3(i), No. 806 — URL not located |
| Commencement of provisions of the Act | G.S.R. 843(E) | 13 Nov 2025 | Three-phase commencement | [MeitY PDF](https://www.meity.gov.in/static/uploads/2025/11/c56ceae6c383460ca69577428d36828b.pdf) |
| Establishment of the Data Protection Board (HQ: NCR) | G.S.R. 844(E) | 13 Nov 2025 | Board established | [MeitY PDF](https://www.meity.gov.in/static/uploads/2025/11/cc217843dc3bcb37b2b05bcc3b4e031f.pdf) |
| Number of Members of the Board | G.S.R. 845(E) | 13 Nov 2025 | Board of four members | URL not located |

### C. Consultation and explanatory material (MeitY / MyGov / PIB)

| Document | Date | Official link |
| --- | --- | --- |
| PIB backgrounder: "DPDP Rules, 2025 Notified" | 17 Nov 2025 | [PIB PDF](https://static.pib.gov.in/WriteReadData/specificdocs/documents/2025/nov/doc20251117695301.pdf) |
| MeitY press release: Government notifies DPDP Rules | 14 Nov 2025 | [Digital India](https://www.digitalindia.gov.in/press_release/government-notifies-dpdp-rules-to-empower-citizens-and-protect-privacy/) |
| PIB release on simplified compliance for start-ups (NeGD copy) | Nov 2025 | [NeGD PDF](https://negd.gov.in/wp-content/uploads/2025/12/Press-Release_Press-Information-Bureau3-1.pdf) |
| MeitY: "DPDP Act Upholds Privacy While Preserving Transparency Under RTI" | 20 Aug 2025 | [Digital India](https://www.digitalindia.gov.in/press_release/dpdp-act-2023-upholds-privacy-while-preserving-transparency-under-rti/) |
| Explanatory note to the (draft) DPDP Rules | 3 Jan 2025 | [Digital India](https://www.digitalindia.gov.in/announcements/explanatory-note-to-digital-personal-data-protection-rules-2025/) |
| MyGov consultation page for draft Rules (closed 5 Mar 2025) | 3 Jan 2025 | [MyGov](https://innovateindia.mygov.in/dpdp-rules-2025/) |
| PIB explainer on draft Rules | 5 Jan 2025 | [PIB PDF](https://static.pib.gov.in/WriteReadData/specificdocs/documents/2025/jan/doc202515481101.pdf) |
| Summary of submissions on draft Rules (6,915 inputs) | 14 Jan 2026 | MeitY document repository — URL not located |

### D. Data Protection Board and Consent Managers

| Document | Date | Official link |
| --- | --- | --- |
| Data Protection Board portal (Consent Manager registration) | Live 14 Nov 2026 | [dpbi.gov.in](https://dpbi.gov.in/) |
| PIB: Consent Manager Registration Framework comes into effect | 14 Nov 2026 | [PIB](https://www.pib.gov.in/PressReleasePage.aspx?PRID=2336151&lang=1&reg=3) |
| MeitY circular inviting applications for Chairperson and four Members (F. No. 2(1)/2026-Pers.I) | 6 May 2026 | [MeitY PDF](https://www.meity.gov.in/static/uploads/2026/05/cd481c027470b420b4cb85fb40a91c53.pdf) |

### E. Parliamentary records

| Document | Date | Official link |
| --- | --- | --- |
| Lok Sabha Unstarred Question 3960 (Board appointments) | 12 Aug 2026 | [Sansad PDF](https://sansad.in/getFile/lsapps/loksabhaquestions/annex/188/AU3960_GyWSTk.pdf) |
| DPDP Bill, 2023 — Bill No. 113 (introduced), 113-C (passed by Lok Sabha), 113-F (as passed by both Houses) | 3, 7, 9 Aug 2023 | [sansad.in bills search](https://sansad.in/) |

### F. Pre-Act reports

| Document | Date | Official link |
| --- | --- | --- |
| Justice B.N. Srikrishna Committee report, "A Free and Fair Digital Economy" + draft PDP Bill 2018 | 27 Jul 2018 | [MeitY PDF](https://www.meity.gov.in/writereaddata/files/Data_Protection_Committee_Report.pdf) |

### G. Allied official instruments

| Document | Issuer | Date | Official link |
| --- | --- | --- | --- |
| CERT-In Directions under s.70B(6) IT Act | CERT-In | 28 Apr 2022 | [CERT-In PDF](https://www.cert-in.org.in/PDF/CERT-In_Directions_70B_28.04.2022.pdf) |
| CERT-In FAQs on the 2022 Directions | CERT-In | May 2022 | [CERT-In PDF](https://www.cert-in.org.in/PDF/FAQs_on_CyberSecurityDirections_May2022.pdf) |
| Aadhaar Act, 2016 (as amended) | UIDAI | — | [UIDAI PDF](https://uidai.gov.in/images/Aadhaar_Act_2016_as_amended.pdf) |
| Delhi Government IT Department circular on DPDP compliance | GNCTD | 2026 | [Delhi Govt PDF](https://dpgs.delhi.gov.in/sites/default/files/DPGS/circulars-orders/dpdp_circular.pdf) |
| Supreme Court order, Abhishek Baxi v. UoI (APAAR) | Supreme Court | 20 Jul 2026 | [SCI PDF](https://api.sci.gov.in/supremecourt/2026/28929/28929_2026_1_12_72179_Order_20-Jul-2026.pdf) |

### H. Official sources to monitor for new releases

- [eGazette of India](https://egazette.gov.in/) — all G.S.R./S.O. notifications (search "Digital Personal Data Protection").
- [MeitY](https://www.meity.gov.in/) — Acts and policies, gazettes, circulars.
- [PIB](https://www.pib.gov.in/) — MeitY press releases and backgrounders.
- [Data Protection Board portal](https://dpbi.gov.in/) — Consent Manager register, future Board guidance and orders.
- [sansad.in](https://sansad.in/) — Lok Sabha / Rajya Sabha questions and bills (several private member DPDP amendment bills are pending).
- [CERT-In](https://www.cert-in.org.in/) and [IRDAI](https://irdai.gov.in/) — sector cyber and data directions.

## Sources

Pages opened and read for this document, checked on 3 December 2026. Primary legal text comes from the first two; everything else is secondary.

**Primary (official text)**

- [The Digital Personal Data Protection Act, 2023 (Act No. 22 of 2023), India Code, as on 19 Nov 2025](https://www.indiacode.nic.in/bitstream/123456789/22037/2/a2023-22.pdf)
- [Digital Personal Data Protection Rules, 2025, G.S.R. 846(E), Gazette text (English)](https://dpdpa.com/DPDP_Rules_2025_English_only.pdf)
- [G.S.R. 843(E) enforcement timeline (reproduced on DPDPA.com)](https://dpdpa.com/dpdpa_enforcement_timeline.html)

**Secondary (trackers, analysis, reporting)**

- [DPDPA.com — section-by-section reference by Adv. Prashant Mali](https://www.dpdpa.com/index.html)
- [Supreme Court Observer — Constitutionality of the DPDP Act (Venkatesh Nayak v. UoI)](https://www.scobserver.in/cases/constitutionality-of-the-digital-personal-data-protection-act-2023/)
- [dpdpr.in — Data Protection Board status](https://dpdpr.in/board/)
- [dpdpr.in — DPDP enforcement tracker (23 entries)](https://dpdpr.in/enforcement/)
- [Conventus Law / LexOrbis — Removal of Difficulties Order, 2026](https://conventuslaw.com/report/india-meity-clarifies-consent-and-audit-requirements-under-the-dpdp-act-through-the-removal-of-difficulties-order-2026/)
- [Deloitte India — IRDAI cyber-security requirements (March 2025)](https://www.deloitte.com/in/en/services/consulting/services/risk-regulatory-forensic/irdai-tightens-cyber-net.html)

**Further official documents (linked from the sources above, for verification)**

- [G.S.R. 844(E) — establishment of the Board](https://www.meity.gov.in/static/uploads/2025/11/cc217843dc3bcb37b2b05bcc3b4e031f.pdf)
- [G.S.R. 843(E) — commencement notification](https://www.meity.gov.in/static/uploads/2025/11/c56ceae6c383460ca69577428d36828b.pdf)
- [Removal of Difficulties Order, 2026 — Gazette](https://egazette.gov.in/WriteReadData/2026/276885.pdf)
- [MeitY circular, 6 May 2026 — Board applications](https://www.meity.gov.in/static/uploads/2026/05/cd481c027470b420b4cb85fb40a91c53.pdf)
- [Lok Sabha Unstarred Question 3960, 12 Aug 2026](https://sansad.in/getFile/lsapps/loksabhaquestions/annex/188/AU3960_GyWSTk.pdf)
- [PIB, 14 Nov 2026 — Consent Manager portal launch](https://www.pib.gov.in/PressReleasePage.aspx?PRID=2336151&lang=1&reg=3)
- [Supreme Court order, 20 Jul 2026 — Abhishek Baxi v. UoI (APAAR)](https://api.sci.gov.in/supremecourt/2026/28929/28929_2026_1_12_72179_Order_20-Jul-2026.pdf)
- [Delhi High Court order, 27 Nov 2026 — Dhananjay Bhole v. RBI](https://indiankanoon.org/doc/145919365/)
- [CERT-In Directions under s.70B, 28 Apr 2022](https://www.cert-in.org.in/PDF/CERT-In_Directions_70B_28.04.2022.pdf)
- [Data Protection Board portal](https://dpbi.gov.in/)

This is a research reference, not legal advice; confirm client-facing compliance positions with counsel.
