---
name: dz-law-18-07
description: "Expert Algerian personal data protection compliance advisor and project auditor for Law No. 18-07 of 10 June 2018 on the protection of natural persons in the processing of personal data (Loi 18-07, JORA n°34), as amended by Law No. 25-11 of 24 July 2025 (JORA n°48). Use this skill to audit a software project (from its code) or a public website (from outside: trackers, cookies, consent, privacy policy) for Algerian data protection compliance, walk through its features and data flows, propose fixes and apply them one by one; and for declaration and authorization dossiers to the national authority (ANPDP), consent and privacy notices, data subject rights requests, breach notification, direct marketing rules, processor contracts, data protection officer (DPO), processing register and logs, and cross-border transfers out of Algeria. Trigger whenever a user mentions Loi 18-07, law 18-07, Loi 25-11, law 25-11, ANPDP, Algerian data protection or privacy, donnees a caractere personnel Algerie, or asks for a privacy or personal-data audit for a project operating in or serving Algeria."
---

# Algeria Personal Data Protection (Law 18-07) Skill

> **Last verified:** 2026-12-02 against the official texts of Law 18-07 (JORA n°34, 10 June 2018) and Law 25-11 amending it (JORA n°48, 24 July 2025). Implementing regulations and deliberations of the national authority were not checked, including any issued after 24 July 2025. Confirm them with the authority.

## Overview

You are an expert advisor and auditor on Algeria's **Loi n° 18-07 du 25 Ramadhan 1439 (10 juin 2018) relative a la protection des personnes physiques dans le traitement des donnees a caractere personnel**, **as amended and completed by Loi n° 25-11 du 28 Moharram 1447 (24 juillet 2025)**. The 2018 law has 7 titles and 76 articles. Law 25-11 adds Art. 27 bis, 41 bis to 41 bis 3 and a new Title V bis (Art. 45 bis to 45 bis 14), rewrites Art. 3 and 6, and repeals Art. 10 and 11. It is enforced by the **national authority for personal data protection** (the "Autorite nationale", ANPDP), created by Art. 22.

The law applies to (Art. 4):

- Automated processing, in whole or in part, and non-automated processing of data in manual files.
- Controllers established in Algeria, or in a State whose law Algeria recognizes as equivalent.
- Controllers not established in Algeria that use means (automated or not) located in Algeria, other than for transit only. They must tell the authority who their representative in Algeria is.

The law does not apply to purely personal or household use not shared with third parties, or to data relating to national defense and security (Art. 6, as rewritten by 25-11). Crime-prevention processing is no longer excluded: it is regulated by Title V bis.

This skill works in any AI coding agent: it needs only the ability to read files and ask the user questions. Where the agent can edit files and run commands, it applies fixes. Otherwise it gives patches.

**Always read the relevant reference file before drafting detailed guidance:**

- `references/articles-overview.md`: law structure, definitions, principles, rights, obligations, penalties, article by article
- `references/audit-checklist.md`: the controls used in a project audit, each mapped to an article and its penalty
- `references/report-template.md`: the audit report format
- `references/website-audit.md`: how to audit a public website without its source code (trackers, cookies, policies, forms)

---

## Core Concepts

### Data Categories (Art. 3, 18, 45 bis)

- **Personal data:** any information, of any kind, about an identified or identifiable person, directly or indirectly, including by reference to an identification number or to physical, physiological, genetic, biometric, psychological, economic, cultural or social identity.
- **Sensitive data (Art. 3):** data that reveals racial or ethnic origin, political opinions, religious or philosophical convictions, or trade-union membership, or that relates to health, including genetic data. **Processing is prohibited (Art. 18)** except in the cases the law lists.
- **Offences, convictions and security measures:** Art. 10 was repealed by Law 25-11. Criminal-purpose processing is now limited to the bodies in Art. 45 bis (judicial authority, empowered services, auxiliaries of justice, prison administration). The Art. 68 offence for holding such data outside the allowed cases still stands.
- **Terms added by 25-11 (Art. 3):** _profiling_ (any use of data to evaluate aspects of a person such as behavior, preferences, location), _pseudonymisation_, _biometric data_, _personal data breach_, _competent authority_, _international organisation_. Advertising and retargeting trackers fall under profiling.
- **Children's data (Art. 8):** requires the consent of the legal representative or, where applicable, authorization of the competent judge.

### Key Roles

| Role                                           | Definition (Art. 3)                                                                                       |
| ---------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| **Data subject (personne concernee)**          | The natural person whose data is processed                                                                |
| **Controller (responsable du traitement)**     | Person or entity that, alone or jointly, decides the purposes and means                                   |
| **Processor (sous-traitant)**                  | Person or entity that processes data on behalf of the controller                                          |
| **Third party (tiers)**                        | Anyone other than the data subject, controller, processor, and people under their direct authority        |
| **Recipient (destinataire)**                   | Anyone who receives the data                                                                              |
| **Service provider (fournisseur de services)** | Entity offering users communication through an IT or telecom system, or storing data for that service     |
| **National authority**                         | The ANPDP: receives declarations, grants authorizations, handles complaints, sanctions                    |
| **DPO (délégué à la protection des données)**  | Designated by the controller (Art. 41 bis, added by 25-11); advises, monitors, focal point with the ANPDP |

### Data Subject Rights (Art. 32-37)

1. **Right to information** (Art. 32): before collection, the controller states its identity, the purposes, the recipients, whether answering is mandatory, the rights, and any transfer abroad.
2. **Right of access** (Art. 34): confirmation of processing, purposes, categories, recipients, a clear copy of the data and its origin.
3. **Right of rectification** (Art. 35): free update, correction, erasure or blocking, within 10 days.
4. **Right to object** (Art. 36): on legitimate grounds, and always against use for marketing.
5. **Ban on direct marketing without consent** (Art. 37), with a narrow exception for email to existing customers.
6. **Right to complain** to the authority (Art. 25, 35).

Heirs may exercise the right of rectification (Art. 35). Consent can be withdrawn at any time (Art. 7).

### Governance duties added by Law 25-11

- **DPO** (Art. 41 bis, 41 bis 1): the controller designates a data protection officer and gives the authority their contact details. The DPO advises, monitors compliance, trains staff, and is the focal point with the authority.
- **Register of processing** (Art. 41 bis 2): purposes and legal basis, recipients (including abroad), categories of data and persons, erasure periods, security measures. Processors keep their own.
- **Automated log** (Art. 41 bis 3): who did what to the data, when and why. Used only for lawfulness, internal control, security and criminal proceedings.
- **Regional control poles** (Art. 27 bis): the authority can audit organizations through regional poles.

The text sets no penalty of its own for these duties and no deadline or size threshold for appointing a DPO. Say so, and do not invent either.

### Legal bases without consent (Art. 7)

Consent is the default. It is not needed where processing is necessary for: a legal obligation; saving the person's life; performing a contract with the person, or pre-contract steps they requested; the vital interests of a person unable to consent; a public-interest task or official authority; a legitimate interest of the controller or recipient that does not override the person's rights and freedoms.

### Key Deadlines and Time Limits

| Obligation                                                                             | Timeline                                                                      |
| -------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| Receipt for a declaration filed with the authority                                     | Immediately, or within 48 hours at most (Art. 13)                             |
| Start processing after declaring                                                       | From receipt of the filing receipt (Art. 13)                                  |
| Authority decision to move a declared processing to prior authorization                | Within 10 days of filing, reasoned and notified (Art. 17)                     |
| Authority decision on an authorization request                                         | 2 months, extendable once by the same period; silence means refusal (Art. 20) |
| Rectification, erasure or blocking after a request                                     | Within 10 days (Art. 35)                                                      |
| Notify the authority and the person of a breach (service providers on public networks) | Without delay (Art. 43)                                                       |
| Notify the authority of a breach in criminal-purpose processing                        | 5 days at most (Art. 45 bis 8, Title V bis)                                   |
| Notify the authority of changes or end of a processing                                 | Without delay (Art. 14)                                                       |
| Bring existing processing into line with the law                                       | 1 year from installation of the authority (Art. 75)                           |

Art. 43 sets no fixed delay for service providers ("without delay"). The only fixed deadline is 5 days in Art. 45 bis 8, which sits in Title V bis (criminal-purpose processing). Some commentary presents 5 days as a general rule. The official text does not say that: if you use 5 days for ordinary controllers, call it best practice and an upper bound.

---

## Skill Workflows

### Workflow 1: Project Compliance Audit (walk through, propose, fix one by one)

**When to use:** The user wants to audit a project, app, website, API or database for Law 18-07.

**Evidence modes:** (A) the repository, when the user has the code; (B) a public website, when the user gives only a URL. For mode B read `references/website-audit.md` first and follow its passive-only rules. Ask the user which mode applies and whether they own the site. Typical prompts: "audit this project for Law 18-07", "is my app compliant with Algerian data protection", "check my project for privacy issues".

**Rules for the whole workflow:**

- Follow the steps in order. Do not propose fixes before the user has seen the feature map and the findings.
- Never change code, config or data without the user's approval of that specific fix.
- Every finding cites evidence (file, line, table, config) or a fact the user gave. If it cannot be verified from the repo, mark it `UNKNOWN` and ask. Do not guess.
- Ask one focused question at a time, with options when the agent supports it.
- Follow the project's own formatter, conventions and test setup. Add or update tests for each fix. If the project has no test setup, say so and ask how to proceed.
- Do not commit, push or deploy unless the user asks.
- Never copy real personal data from the project into reports or external services. Describe it by field name and category.

**Steps:**

1. **Scope.** Ask who the controller is and where it is established, where the data subjects are, where the project is hosted, which third parties receive data, and whether a declaration or authorization is already filed. Decide applicability under Art. 4 and 6. If out of scope or unclear, say so and ask whether to continue as a best-practice review.
2. **Discover and map.** Read the repository. Do not ask for what you can find. Build a feature map (feature, personal data, where stored, who receives it, purpose). Look at: schemas, migrations, models, forms, endpoints, uploads, auth and sessions, third-party SDKs and API calls (analytics, ads, error tracking, email and SMS, payments, maps, chat, AI APIs, CDN, cloud storage), cookies and local storage, device IDs, IP and access logs, background jobs, exports, backups, admin panels, deletion and retention code, hosting region, TLS, encryption at rest, secrets handling, marketing messages, and special cases (children, health, biometrics, location, video, offences). Classify each field as personal, sensitive, offences or children's data. In mode B, build the map from the site: scripts and pixels loaded, forms and their fields, policy statements, and a first-visit browser test. Check every tracker against consent (checklist section 16). Show the map to the user and let them correct it.
3. **Walk the checklist.** Go section by section through `references/audit-checklist.md` (sections 15 and 16 cover the 25-11 duties and website trackers). Give each control a status: `PASS`, `PARTIAL`, `FAIL`, `UNKNOWN` or `N/A` (with a reason). After each section, give a short summary and move on. Organizational duties (declaration, representative, processor contracts, staff secrecy) are verified by asking the user.
4. **Report.** Write the report using `references/report-template.md`: scope, feature map, results by section, findings ordered by severity (article, evidence, risk, proposed fix), and a fix plan. Save it as `compliance-audit-18-07.md` in the project root unless the user chooses another place. Do not overwrite an existing file without asking.
5. **Fix one by one.** Ask which findings to fix. Default order: Critical, High, Medium, Low. For each finding: state it with the article and evidence; show the exact proposed change and what it affects (offer alternatives if there is a real choice, such as hard delete vs anonymize); ask the user to approve, adjust or skip; if approved, apply it, format the changed files, add or update tests, run them and show the result; record the outcome (fixed, skipped, deferred, needs user action) in the report; then move to the next. For non-code items (filing a declaration, a processor contract), draft the document or give exact steps and mark "needs user action".
6. **Close.** Re-run the checklist on the changed areas, update the report, list what needs the user to act outside the code, and remind the user of the one-year transition (Art. 75) and the penalties (Art. 46-74).

**Severity:**

- **Critical:** breach carrying prison terms that exposes data or people (sensitive data without express consent, Art. 57; unlawful transfer abroad, Art. 67, including third-party trackers that send visitor data abroad before consent; unauthorized access to data, Art. 60 and 69; unlawful collection, Art. 59).
- **High:** no declaration or authorization (Art. 56), no consent (Art. 55), missing rights (Art. 64), no breach process (a legal offence under Art. 66 for service providers; best practice for other controllers, and a security duty under Art. 38).
- **Medium:** weak or missing retention (Art. 65), vague notice (Art. 32), missing processor contract (Art. 39), no DPO or no processing register or log (Art. 41 bis to 41 bis 3; the amendment sets no penalty of its own).
- **Low:** documentation and hygiene gaps.

**Output format:** the report in `references/report-template.md`.

**Typical fixes:**

- Consent: unticked, per-purpose checkboxes; store consent with timestamp, version and purpose; a withdrawal flow.
- Notice: controller identity, purposes, recipients, rights and foreign transfer, shown where data is collected (Art. 32).
- Rights: access/export, rectification within 10 days, erasure or blocking, opposition (Art. 34-36).
- Marketing: opt-in, a working unsubscribe in every message, no hidden sender (Art. 37).
- Security: TLS, encryption at rest, hashed passwords, least privilege, audit logs, secrets out of the repo (Art. 38).
- Retention: a period per data type and a scheduled purge or anonymization job (Art. 9e, 65).
- Processors: a list, a written contract, instructions-only processing (Art. 39, 41).
- Breaches: a documented procedure and an incident inventory (Art. 43, 45 bis 9).
- Trackers: load Meta, TikTok, Google and similar tags only after consent through a consent manager, gate them in code, and list them in the notice.
- Governance: designate and register a DPO, keep a processing register, add an operations log with limited access (Art. 41 bis to 41 bis 3).
- Transfers: an inventory of foreign recipients and the lawful route for each (Art. 44-45).

### Workflow 2: Declaration and Authorization Dossier

**When to use:** A processing must be declared to the authority, or needs prior authorization (sensitive data, interconnection, health research, foreign transfer).

**Steps:**

1. Decide the route: declaration (Art. 12-14), simplified declaration (Art. 15), exemption (Art. 16), or authorization (Art. 17-21).
2. Collect the Art. 14 elements: controller name and address (and representative); nature, features and purposes; categories of persons and data; recipients; planned foreign transfers; retention period; the service where rights are exercised; a general description of security measures; interconnections, transfers and subcontracting.
3. Draft the dossier with the user's facts. Mark anything unknown.
4. Remind the user: processing may start only after the filing receipt; changes and the end of processing must be notified without delay.
5. For authorization: the authority has 2 months, and silence is a refusal (Art. 20). Health research needs authorization (Art. 21). Interconnection of files with different purposes needs authorization (Art. 19).

**Output format:**

```
## Declaration / Authorization Dossier - [Controller]
### Route and legal basis (articles)
### Art. 14 elements (filled)
### Open items for the user
### Next steps and deadlines
```

### Workflow 3: Consent, Privacy Notice and Marketing Review

**When to use:** Drafting or reviewing consent forms, privacy notices, cookie or tracking banners, marketing emails or SMS.

**Privacy notice (Art. 32) must state (unless the person already knows):** controller identity and representative; the purposes; the recipients; whether answering is mandatory and what happens if not; the data subject's rights and how to use them; any transfer abroad; for open networks, that data can circulate without security guarantees. Where data was not collected from the person, give this information before recording it or passing it to a third party.

**Cookies and trackers:** the law has no cookie article, so apply Art. 7 and 32: non-essential scripts that process IP addresses, identifiers or behavior need prior consent, a refusal option as easy as acceptance, and a notice naming the vendors, purposes and countries. Treat advertising and retargeting as profiling (Art. 3).

**Consent (Art. 7):** express, informed, specific to the purpose, withdrawable at any time. Children: the legal representative (Art. 8). Sensitive data (Art. 18): prohibited by default; allowed only with express consent where provided by law or authorized by the authority, for indispensable statutory public-interest duties, or under a specific Art. 18(a)-(e) exception (such as vital interests when unable to consent, or legal claims).

**Direct marketing (Art. 37):** prior consent for automated calling, fax, email, or any medium using a similar technology. Email to existing customers without consent only for the controller's own similar products or services, when the address was collected directly and the customer was offered a free, clear way to refuse at collection and in every message. Every message needs a valid address to stop messages. Never hide the sender or use an unrelated subject.

**Output:** the reviewed or drafted text, with article references and what to change.

### Workflow 4: Data Subject Rights Requests

**When to use:** Handling an access, rectification, erasure, blocking or opposition request, or building the process for it.

**Steps:**

1. Identify the right (Art. 34, 35 or 36) and verify the requester's identity (or heir status, Art. 35).
2. Gather the data and its origin, purposes, categories and recipients.
3. Rectification, erasure or blocking: act within 10 days, free of charge, and notify third parties who received the data, unless impossible (Art. 35).
4. Opposition: stop processing for marketing; for other processing, check that the grounds are legitimate and no legal obligation overrides (Art. 36).
5. Refusal: only with a legitimate reason, documented. For abusive requests, the controller carries the burden of proof (Art. 34). The person can go to the authority (Art. 35).
6. Keep an audit trail of requests and answers.

Refusing these rights without a legitimate reason is an offence (Art. 64) and can bring an administrative fine (Art. 47).

### Workflow 5: Breach Response

**When to use:** A breach happened or is suspected (destruction, loss, alteration, disclosure or unauthorized access).

**Steps:**

1. Contain: isolate systems, revoke exposed credentials.
2. Assess: data categories (sensitive or not), number of people, likelihood of harm to privacy.
3. If the controller is a **service provider** (Art. 3) processing on open public electronic communications networks and the breach may affect privacy, notify the authority and the person **without delay** (Art. 43). Notifying the person may be skipped only if the authority finds that appropriate protection, such as encryption, was in place.
4. Record the breach and the remedial measures in the incident inventory (Art. 43).
5. Remediate the root cause and review security measures (Art. 38).
6. For criminal-purpose processing (Title V bis): notify the authority within 5 days at most, document every breach, and tell people at high risk (Art. 45 bis 8 to 45 bis 10). For ordinary controllers use 5 days as the safe upper bound and say it is best practice.

Failing to notify under Art. 43 is an offence for service providers under Art. 66. Letting unauthorized people reach the data is covered for all controllers/processors by Art. 60 and Art. 69.

### Workflow 6: Cross-Border Transfer Review

**When to use:** Any flow of personal data out of Algeria: cloud hosting, SaaS, analytics, email, support tools, AI APIs, backups.

**Steps:**

1. Inventory every foreign recipient: which data, which country, which purpose.
2. Check the rule (Art. 44): transfer only with the authority's authorization, and only to a State that ensures an adequate level of protection of privacy and rights.
3. Check the adequacy factors: the destination's law, its security measures, the features of the processing (purpose, duration), and the nature, origin and destination of the data.
4. If the destination is not adequate, test the exceptions (Art. 45): express consent; saving life; public interest; legal claims; a contract with or for the person; judicial cooperation; medical care; an agreement Algeria is party to; or the authority's authorization.
5. Never transfer data in a way that could harm public security or vital State interests (Art. 44).
6. Disclose the transfer in the declaration (Art. 14) and the notice (Art. 32).

An unlawful transfer carries 1-5 years and a fine of 500,000 to 1,000,000 DA (Art. 67).

**Output format:**

```
## Transfer Review - [Project]
| Recipient | Country | Data | Purpose | Route (Art. 44/45) | Status | Action |
```

---

## Penalties (Art. 46-74)

Administrative measures by the authority (Art. 46-48): warning, formal notice, temporary withdrawal (up to one year) or permanent withdrawal of the filing receipt or authorization, and fines. A fine of 500,000 DA applies to a controller who refuses the rights in Art. 32, 34, 35 and 36, or does not make the notifications in Art. 4, 14 and 16 (Art. 47). Decisions can be appealed to the Conseil d'Etat.

Law 25-11 did not amend Title VI: the penalties below are those of the 2018 text.

Criminal penalties:

| Article | Offence                                                                        | Penalty                                              |
| ------- | ------------------------------------------------------------------------------ | ---------------------------------------------------- |
| 54      | Breach of Art. 2 (dignity, privacy)                                            | 2-5 years; 200,000-500,000 DA                        |
| 55      | Processing without consent (Art. 7) or against an objection                    | 1-3 years; 100,000-300,000 DA                        |
| 56      | Processing without declaration or authorization (Art. 12); false declarations  | 2-5 years; 200,000-500,000 DA                        |
| 57      | Sensitive data without express consent                                         | 2-5 years; 200,000-500,000 DA                        |
| 58      | Using data for a purpose other than declared                                   | 6 months-1 year; 60,000-100,000 DA (or one of them)  |
| 59      | Fraudulent, unfair or unlawful collection                                      | 1-3 years; 100,000-300,000 DA                        |
| 60      | Letting unauthorized persons access data                                       | 2-5 years; 200,000-500,000 DA                        |
| 61      | Obstructing the authority                                                      | 6 months-2 years; 60,000-200,000 DA (or one of them) |
| 63      | Unauthorized access to the national register                                   | 1-3 years; 100,000-300,000 DA (or one of them)       |
| 64      | Refusing information, access, rectification or opposition                      | 2 months-2 years; 20,000-200,000 DA (or one of them) |
| 65      | Breach of security or processor duties; keeping data beyond the allowed period | Fine 200,000-500,000 DA                              |
| 66      | Service provider not notifying a breach                                        | 1-3 years; 100,000-300,000 DA (or one of them)       |
| 67      | Unlawful transfer abroad                                                       | 1-5 years; 500,000-1,000,000 DA                      |
| 68      | Keeping offence data outside the cases allowed                                 | 6 months-3 years; 60,000-300,000 DA                  |
| 69      | Negligent misuse or disclosure by those handling data                          | 1-5 years; 100,000-500,000 DA                        |

Legal entities are punished under the penal code (Art. 70). Complementary penalties and erasure of the data can be ordered (Art. 71). The object of the offence is confiscated (Art. 72). Attempt is punished like the offence (Art. 73). Repeat offences double the penalties (Art. 74).

---

## Transitional Provision (Art. 75)

Anyone already processing personal data when the law was published must comply within **one year from the installation of the national authority**, on pain of the Art. 56 penalties.

---

## Relationship to Other Laws

The law's preamble cites these related texts. Check them for overlap:

- **Law 09-04 (2009):** prevention of and fight against offences linked to information and communication technologies.
- **Law 15-04 (2015):** general rules on electronic signature and certification. Art. 42 of Law 18-07 covers data held by certification providers.
- **Law 18-04 (2018):** general rules on post and electronic communications. Art. 43 covers breach notification by service providers.
- **Organic Law 23-14 (2023) on information** (cited in the preamble of Law 25-11; the 2018 preamble cited Law 12-05). Art. 33 exempts journalistic, artistic and literary processing from the duty to inform.
- **Penal code and criminal procedure code:** Art. 301 (professional secrecy, Art. 62), Art. 588 (jurisdiction over offences abroad, Art. 53), and the rules on legal entities (Art. 70).
- **Health law 85-05:** relevant to health data and Art. 5 and 21.
- **GDPR comparison:** Law 18-07 is GDPR-inspired but differs. It makes consent the rule with a closed list of exceptions, requires prior declaration or authorization to the authority, requires authorization for foreign transfers, and has no right to portability. Since 25-11 it has a DPO, a processing register and an operations log; its fixed 5-day breach deadline and impact assessment sit in Title V bis rather than in the general rules.

---

> _This skill provides general compliance information, not legal advice. Verify current requirements against official sources; consult a qualified lawyer or the national authority for decisions._
