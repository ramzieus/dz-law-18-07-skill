# Algeria Law 18-07: Agent Skill

An agent skill for **Algeria's Law No. 18-07 of 10 June 2018** on the protection of natural persons in the processing of personal data (JORA n°34), **as amended by Law No. 25-11 of 24 July 2025** (JORA n°48).

---

## Quick Install

### Universal (skills.sh CLI)

Install into any AI coding assistant that supports agent skills (Claude Code, Cursor, Copilot, Windsurf, Codex, Gemini CLI and others) with the standard `skills` CLI:

```bash
# Install to your current project
npx skills add ramzieus/dz-law-18-07-skill

# Or install globally across all projects on your machine
npx skills add ramzieus/dz-law-18-07-skill -g
```

### Manual installation (git clone)

The skill lives in the `dz-law-18-07/` folder of this repository. Clone the repo, then copy that folder into your agent's skills directory:

```bash
git clone https://github.com/ramzieus/dz-law-18-07-skill.git

# Project-level install (Claude Code shown; use .agents/skills for Codex and other agents)
mkdir -p .claude/skills
cp -r dz-law-18-07-skill/dz-law-18-07 .claude/skills/

# Or global install, shared by all agents that read ~/.agents/skills
mkdir -p ~/.agents/skills
cp -r dz-law-18-07-skill/dz-law-18-07 ~/.agents/skills/
```

Then ask your agent: _"Audit this project for Law 18-07."_

---

## 1. What Does the Skill Do?

This skill turns an AI agent into an expert advisor and project auditor for Algerian personal data protection. It covers:

- **Project audits**: scoping the project, mapping its features and data flows, checking them against the law, writing a report, then proposing and applying fixes one by one with the user's approval
- **Website audits without source code**: passive checks of a public site for trackers that load before consent, cookie and consent banners, privacy policy completeness and published rights channels
- The governance duties added in 2025: DPO, processing register and operations log
- Declaration and authorization dossiers for the national authority (ANPDP)
- Consent forms, privacy notices and direct marketing rules
- Data subject rights requests: access, rectification (10 days), opposition
- Breach notification by service providers (Art. 43)
- Processor contracts and security measures (Art. 38-41)
- Cross-border transfers out of Algeria (Art. 44-45)
- Penalties and the one-year transition (Art. 46-75)

---

## 2. Intended Audiences

- **Software developers and teams** building apps, websites or APIs used in Algeria
- **Startups and companies** that process customer, employee or patient data in Algeria
- **Foreign companies** that use means located in Algeria, or serve people in Algeria
- **Compliance officers and lawyers** preparing declarations or reviewing practices
- **Consultants and auditors** running data protection reviews

---

## 3. Common Use Cases

1. **Project audit**: "Audit this project for Law 18-07." Or for a website: "Check https://example.dz against Law 18-07."
2. **Declaration**: "Prepare the declaration file for the national authority for our delivery app."
3. **Consent review**: "Is our signup form compliant with Algerian law?"
4. **Marketing**: "Can we email our existing customers about new products?"
5. **Rights request**: "A user asks us to delete their data. What do we do, and how fast?"
6. **Breach**: "Our database leaked. Who do we notify and when?"
7. **Transfer**: "We host user data on a foreign cloud. Do we need authorization?"
8. **Sensitive data**: "We collect health information. What does Art. 18 require?"
9. **Penalties**: "What are we exposed to if we process data without declaring it?"

---

## 4. How to Use

### Install the skill

The skill is plain Markdown in the open `SKILL.md` format. It is shipped two ways:

- `dz-law-18-07/`: the source folder (`SKILL.md` plus `references/`)
- `dz-law-18-07.skill`: the same folder packaged as a `.skill` archive

| Agent                                       | Install                                                                                                                                                                                  |
| ------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Claude (desktop app)                        | Settings, Skills, Add Skill, upload `dz-law-18-07.skill`                                                                                                                                 |
| Claude Code                                 | Copy `dz-law-18-07/` to `~/.claude/skills/` (all projects) or `.claude/skills/` (one project)                                                                                            |
| Codex CLI                                   | Copy `dz-law-18-07/` to `~/.codex/skills/` or `.agents/skills/`                                                                                                                          |
| Gemini CLI                                  | Copy `dz-law-18-07/` to `~/.gemini/skills/` or `.gemini/skills/`                                                                                                                         |
| Other agents (Cursor, Windsurf, Cline, ...) | Use the tool's skills folder if it has one. Otherwise add this line to `AGENTS.md` or the tool's rules file: `For Algerian data protection work, read and follow dz-law-18-07/SKILL.md.` |

Skills folder locations change between tool versions. Check your agent's documentation if the skill is not picked up. Any agent can also be told: "Read `dz-law-18-07/SKILL.md` and follow it."

### Example prompts

- _"Audit this project for Law 18-07. Walk me through it and fix the problems one by one."_
- _"We are a foreign SaaS with users in Algeria. Which parts of Law 18-07 apply to us?"_
- _"Review this registration form and privacy notice against Art. 7 and Art. 32."_
- _"Draft the Art. 14 declaration for our e-commerce site."_
- _"A customer asked for their data to be corrected 12 days ago. Are we late?"_

### How an audit runs

1. **Scope**: who the controller is, where the data subjects are, whether the law applies.
2. **Discover**: the agent reads the repo and builds a feature map and data classification, which you correct.
3. **Walk the checklist**: each control gets PASS, PARTIAL, FAIL, UNKNOWN or N/A with evidence.
4. **Report**: findings by severity, saved as `compliance-audit-18-07.md`.
5. **Fix one by one**: for each finding the agent shows the change, you approve or skip it, then it applies the change, adds tests and runs them.
6. **Close**: statuses are re-checked and the actions you must take outside the code are listed.

---

## 5. Skill Implementation Details

| Property             | Value                                                                                                                              |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| **Skill identifier** | `dz-law-18-07`                                                                                                                     |
| **Law covered**      | Loi n° 18-07 du 10 juin 2018 (76 articles, 7 titles), as amended by Loi n° 25-11 du 24 juillet 2025                                |
| **Source text**      | JORA n°34 (10 June 2018) and JORA n°48 (24 July 2025); both PDFs are in this repository                                            |
| **Reference files**  | `references/articles-overview.md`, `references/audit-checklist.md`, `references/report-template.md`, `references/website-audit.md` |
| **Workflows**        | 6 (project or website audit, declaration dossier, consent and notice review, rights requests, breach response, transfer review)    |
| **Last verified**    | 2026-12-02                                                                                                                         |

### Limits

- Based on the official French texts of Law 18-07 and Law 25-11. Implementing regulations and deliberations of the national authority were not checked, including any issued after 24 July 2025.
- Law 25-11 sets no penalties of its own and puts the 5-day breach deadline, impact assessment and automated-decision rule in Title V bis (criminal-purpose processing). The skill says so and does not present them as general rules.
- The law has no data-portability right and no cookie article. The skill applies Art. 7 and 32 to trackers and says so.
- It is an engineering review, not legal advice.

---

## License

The skill, checklists, README and other original files are released under the [MIT License](LICENSE).

The two PDFs in this repository (`Loi_n_18-07.pdf` and `Loi_n_25-11.pdf`) are official texts published in the Journal Officiel de la République Algérienne. They are included for reference only and are not covered by the MIT License. For the authoritative versions, use the official Journal Officiel.

---

## Disclaimer

This skill provides general compliance information, not legal advice. Verify current requirements against official sources and consult a qualified lawyer or the national authority for decisions.
