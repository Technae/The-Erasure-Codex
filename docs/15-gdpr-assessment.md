# 15. Assessing a company's GDPR compliance

[← Which right do I use?](14-which-right.md) · [Contents](../README.md)

This page has two parts. [Part 1](#part-1-the-checklist) is a checklist for assessing any company's GDPR compliance from the outside, using its public documents, your own requests and published decisions. [Part 2](#part-2-discord-as-of-16-december-2026) applies it to Discord, as of 16 December 2026.

It covers the EU GDPR; UK differences are noted at the end of Part 1. It isn't legal advice.

## Part 1: The checklist

### How to use it

Record each item in the same way:

| Field | What to record |
|---|---|
| Result | Met, partly met, not met, or can't tell |
| Evidence | A link, a short quote, or a dated email or screenshot |
| Date checked | The day you looked |
| Version | The policy or page version, or its "last updated" date |

Evidence is what turns an opinion into a finding. Without a date and a version, a finding can't be checked later, because policies change.

"Can't tell" is not "not met". Much of the internal side (records, contracts, impact assessments) only a regulator can check.

### 0. Scope

- Does the GDPR apply? It does if the company is established in the EU, or offers goods or services to people in the EU, or monitors their behaviour there (Art 3).

### 1. Who is responsible

- Is the controller named as a legal entity, with contact details? (Art 13(1)(a))
- With no EU establishment but covered by Art 3(2): has it designated a representative in the EU? (Art 27)
- Is there a Data Protection Officer where one is required, and can you reach them? (Arts 37, 38(4))
- With a main establishment in the EU: which regulator leads on its cross-border cases? (Art 56) Without one there is no one-stop shop, and each national regulator can act.

### 2. Legal basis

- Is each purpose matched to a specific legal basis? (Arts 6, 13(1)(c))
- Where it relies on legitimate interests, does it say what they are? (Art 13(1)(d))
- Is consent freely given, specific, informed and as easy to withdraw as to give? (Arts 4(11), 7(3))
- Is a service made conditional on consent that the service doesn't need? (Art 7(4))
- Is there an extra condition for special category data, such as health, religion or sex life? (Art 9)
- Where an online service offered directly to children relies on consent: is parental consent obtained below the national age? (Art 8)

### 3. Core principles (Art 5)

- Lawfulness, fairness, transparency: is processing done openly and as people would reasonably expect? (5(1)(a))
- Purpose limitation: is data reused only for compatible purposes? (5(1)(b))
- Minimisation: is collection limited to what the purposes need? (5(1)(c))
- Accuracy: can inaccurate data be corrected or deleted promptly? (5(1)(d))
- Storage limitation: are there retention periods, or at least clear criteria, rather than "as long as necessary"? (5(1)(e), 13(2)(a))
- Accountability: can the company demonstrate compliance when asked? (5(2))

### 4. Transparency (Arts 12–14)

- Is the privacy information clear, specific and easy to find? (Art 12(1))
- Does it name recipients or categories of recipient? (Art 13(1)(e))
- Does it tell you your rights, including the right to complain to a regulator? (Art 13(2)(b), (d))
- Does it say whether automated decision-making takes place? (Art 13(2)(f))
- Does it say whether data leaves the EEA, on what basis, and how to get a copy of the safeguards? (Art 13(1)(f))
- Do the privacy policy, help pages and in-app text agree with each other and with what the service does?

### 5. Individual rights

- Deadline: does the company, within one month, either say what it has done, refuse with reasons, or extend by up to two months with reasons? (Art 12(3))
- Refusals: do they give reasons and mention the right to complain and go to court? (Art 12(4))
- Cost: are requests free, unless manifestly unfounded or excessive? (Art 12(5))
- Identity checks: are they limited to cases of reasonable doubt? (Art 12(6))
- Access: do you get a copy of your data, plus purposes, recipients, retention and source? (Art 15)
- Rectification: can inaccurate data be fixed? (Art 16)
- Erasure: is data actually erased, and does a refusal name the ground or exemption relied on? (Art 17)
- Notification: does the company tell those it shared data with about an erasure or rectification, and tell you who they are if you ask? (Art 19)
- Portability: is data you provided available in a machine-readable format, where processing is automated and based on consent or contract? (Art 20)
- Objection: can you object to legitimate-interest processing, with processing stopping unless compelling grounds are demonstrated, and absolutely to direct marketing? (Art 21(1), (3))
- Is the right to object explicitly brought to your attention, separately, no later than the first communication? (Art 21(4))
- Automated decisions: are you subject to solely automated decisions with legal or similarly significant effects, and if so, can you get human intervention, express your view and contest the decision? (Art 22)

### 5a. Facilitation (Art 12(2))

Art 12(2) says the controller "shall facilitate the exercise of data subject rights".

- Can you make a request without unnecessary steps, dead ends or being sent in circles? (EDPB Guidelines 03/2022, paras 81, 84, 131)
- Does the request form offer each right, or does "access" only lead to a data download?
- Are requests by email or letter accepted as well as the form?
- Do requests reach the privacy team or DPO, or a general support queue?
- Are requests answered, or closed as "solved" or met with an automated acknowledgement or a help-article link?
- Does the company require a technical format (a file of IDs, say) that many users can't produce?

### 5b. How thorough erasure is

- Can you erase specific data, not only everything or nothing?
- Does erasure cover attachments, copies, derived data and backups, with a stated timeline?
- If the company made the data public, does it take reasonable steps to tell others processing it? (Art 17(2))
- What happens to your content after you delete your account, and is "anonymised" really anonymous? (See [Common issues A and B](#a-anonymised-or-pseudonymised).)

### 5c. Settings and rights

- Do privacy toggles do what they say: does switching one off stop collection, or only use?
- Is a setting treated as a substitute for a formal objection under Art 21?

### 5d. The download and a full access answer

- Is the self-service export complete, and does the company also answer the Art 15(1) questions (purposes, recipients, retention, source, automated decisions)?

### 6. Design and accountability

- Are the default settings the privacy-protective ones? (Art 25(2))
- Does design take account of the state of the art, for example features other services already offer? (Art 25(1))
- Are there contracts with processors? (Art 28)
- Does it keep records of processing? (Art 30)
- Has it done impact assessments for high-risk processing? (Art 35)

### 7. Security and breaches

- Is security appropriate to the risk: encryption, access controls, strong logins? (Art 32)
- Is the regulator told within 72 hours of the company becoming aware of a breach, where feasible, unless the breach is unlikely to result in a risk? (Art 33)
- Are affected people told without undue delay when the risk is high? (Art 34)

### 8. International transfers (Chapter V)

- Which non-EEA countries receive data?
- What covers each transfer: an adequacy decision (Art 45), standard contractual clauses or binding corporate rules (Arts 46–47), or a narrow derogation (Art 49)?

### 9. Track record and comparison

- Are there past fines or decisions, and were the problems fixed?
- Are there documented complaints showing the same failure repeatedly?
- How do comparable services handle the same thing? Published features elsewhere show what is technically possible.

### Common issues: worked assessments

These are assessments for problems that come up repeatedly with large online services. Each gives the legal test and the questions to check.

#### A. Anonymised or pseudonymised?

A company's label doesn't decide this. The test is whether anyone, the company included, can still link the data to the person by means reasonably likely to be used.

What the law says:

- Data that has been pseudonymised but "could be attributed to a natural person by the use of additional information" is still personal data. Anonymous data is data where the person "is not or no longer identifiable" (Recital 26).
- Identifiability counts the means reasonably likely to be used "either by the controller or by another person" (Recital 26).
- Pseudonymisation means the data can't be attributed to a person without additional information, kept separately and protected (Art 4(5)).
- The Article 29 Working Party: pseudonymisation "is not a method of anonymisation". Effective anonymisation prevents singling out a person, linking records, and inferring information about them (WP216, 2014).
- The CJEU, in *EDPS v SRB* (C-413/23 P, 2025): where the controller holds the additional information, the data stays personal for it (para 76). Data may be non-personal only for a recipient who has no means of re-identifying (para 86). Personal opinions and views are "necessarily closely linked" to their author (para 58). The case concerns the EU institutions' regulation, whose definitions match the GDPR's.
- The Austrian data protection authority (2018): removing the link to a person can count as erasure only if neither the controller nor a third party can restore it without disproportionate effort. Merely blocking targeted access isn't enough.
- The EDPB's draft guidelines (both versions for public consultation):
  - Pseudonymised data stays personal, and "Even if all additional information retained by the pseudonymising controller has been erased, the pseudonymised data becomes anonymous only if the conditions for anonymity are met" (Guidelines 01/2025, para 22).
  - Anonymity is judged for each party that could get the data, and the people who might identify someone include their "partners, friends, colleagues, neighbours" (Guidelines 02/2026, paras 6–7, 30). The three WP216 tests are kept under new names: no record isolation, no linkage and no inference (paras 2–3).
  - Companies "should not use descriptions like 'anonymous', 'de-identified' or 'de-personalised' if individuals are actually still identifiable" (Guidelines 02/2026, para 40).
  - The 2026 draft doesn't say whether anonymising counts as erasing under Art 17 (para 10).

Questions to check:

- What is removed (name, avatar, profile) and what is kept (account ID, message IDs, links between messages and the account)?
- Does the company still hold any record that links the data to the person: the account ID in its systems, logs, or support, payment or safety records?
- Can the content itself identify the person: names, photos, places, events, or simply who they were talking to?
- Can the data still be found or attributed inside the service, for example by search?
- If the company calls the data "anonymised", can it demonstrate that it is? The burden is on the controller (Arts 5(2), 24(1)).

Typical finding: replacing a name with a placeholder while keeping an internal ID is pseudonymisation at most, so the data remains personal data for the company.

#### B. Can the person still use their rights over pseudonymised data?

Yes, as long as the company can attribute the data to them. Pseudonymised data is personal data (Recital 26), so every right applies in full.

The only exception is narrow (Art 11):

- It applies where the company's purposes no longer require identifying the person, **and** the company can demonstrate that it is not in a position to identify them. It must then tell the person, if possible (Art 11(2)).
- Even then, Arts 15 to 20 apply again where the person provides additional information enabling identification (Art 11(2)).
- In these cases the company may not refuse requests under Arts 15 to 22 unless it demonstrates that it can't identify the person (Art 12(2)).
- The company "should not refuse to take additional information provided by the data subject in order to support the exercise of his or her rights" (Recital 57).
- The EDPB's draft guidelines on pseudonymisation: if the person can provide the pseudonym their data is stored under "and proof that those pseudonyms pertain to them, the controller should be able to identify the data subjects", so the rights apply. The company should tell people how to obtain their pseudonyms and use them to prove who they are (Guidelines 01/2025, paras 78–79, version for public consultation).
- Art 11 is not a reason to keep data. A company that still holds the link can't rely on it at all.

Questions to check:

- Does the company refuse requests about such data by saying it can't identify the person? If so, has it demonstrated that, and told the person?
- Does it accept additional information, such as an account ID, message IDs, the registered email or other proof?
- Does it explain how a former user can identify themselves?
- After account deletion, does it delete the details people would use to prove who they are, while keeping content it can still attribute? That leaves rights hard to use in practice.
- Does it warn users, before they delete their account, that their content will stay and how to erase it first?

#### C. Erasing selected data

The right covers "personal data concerning him or her" (Art 17(1)). The grounds apply to particular data: data no longer necessary for its purpose (17(1)(a)), or data processed after a successful objection (17(1)(c)). A request needn't cover everything the company holds.

- The Dutch regulator's own model erasure letter asks the requester to name the data to erase.
- No court has ruled on selected messages on a chat platform. The right comes from the article's wording, not from such a ruling.

Questions to check: does the company accept requests for specific data? If it refuses, does it name a ground or exemption, or only say the feature "isn't offered"?

#### D. Blanket conditions on erasure

Some companies erase only under a condition they set themselves, such as content in spaces the user can no longer access.

- Is the condition tied to an Art 17(1) ground that doesn't apply, to an Art 17(3) exemption, or to compelling grounds demonstrated after an objection (Art 21(1))?
- Is the condition published, so users can know it in advance (Arts 12(1), 13)?
- Is each request assessed, or is the condition applied as a blanket rule? The Dutch data protection authority found that communicating a restrictive policy that discourages people from using a right breaches Art 12(2), even if the company does more in practice (BKR decision, 30 July 2019, section 3.4.3).

#### E. Retention without a period

- Does the company state a retention period for each kind of data, or only "as long as needed"? Criteria are allowed only where a precise period isn't possible (Art 13(2)(a)).
- The CNIL fined Discord in 2022 partly for having no written retention policy, and found its "as long as necessary" wording insufficient (SAN-2022-020, paras 31–32, 43–45).
- Is there a stated purpose for keeping data that nobody can still use, for example data that nobody can still use? (Art 5(1)(e))

#### F. Copies, attachments and backups

- Does deleting an item also delete its attachments and copies, and by when?
- Are backup and cache periods stated?
- Erasure means nobody can perceive the data any more, and data kept for another reason shouldn't stay publicly visible (EDPB Guidelines 03/2022, paras 160 and 163).

#### G. Settings and objections

- A privacy toggle is a setting, not a formal objection under Art 21. In the Discord decision the CNIL accepted that reasoned objections were handled separately from the setting (SAN-2022-020, paras 48–53).
- Check whether switching a setting off stops collection or only use, and whether the policy and the help pages say the same thing.
- If you want processing to stop, send a reasoned objection based on your particular situation (Art 21(1)).

#### H. The download is not a full access answer

- A self-service export often holds your own content but not the Art 15(1) information: purposes, recipients, retention, source, automated decisions.
- A Dutch court held in 2024 that a platform's download-your-data archive didn't answer an access request, and that referring someone to general information isn't enough ([ECLI:NL:RBAMS:2024:4019](https://uitspraken.rechtspraak.nl/details?id=ECLI:NL:RBAMS:2024:4019), paras 4.7 and 4.20).
- Check whether the company answers each Art 15(1) item separately when asked.

#### I. Template and automated replies

- An automated acknowledgement, a help-article link or a ticket marked "solved" is not a response under Art 12(3).
- A refusal, in whole or in part, needs reasons and complaint information, whoever or whatever wrote it (Art 12(4)).
- If a reply seems automated, ask for a person to review it (Art 22(3)). Whether a refused rights request is a "decision" under Art 22 is untested, so rely mainly on Art 12(4).

#### J. Technical formats as a condition

- Does the company require a file the user must build from its own export, such as a list of IDs?
- The company already holds those identifiers. Requiring users to extract and return them is a facilitation question (Art 12(2)), and some users, such as those with only a phone, can't do it.
- Electronic requests should be possible, and answered electronically where possible (Art 12(3), Recital 59).

#### K. Third-party apps on a platform

- Apps and bots run by other companies are usually separate controllers. Send requests to the app's operator, and complain to its regulator.
- Check whether the platform's developer terms require apps to comply with the GDPR and offer a way to report them.

#### L. Special category data in user content

- Messages can reveal health, sex life, religion or political views, directly or through context (CJEU, *OT*, C-184/20, 2022).
- Keeping such data needs an Art 9(2) condition as well as an Art 6 basis. Ask the company which condition it relies on.
- "Manifestly made public" (Art 9(2)(e)) doesn't fit private messages.

### Reading the results

Procedural failures are the easiest to prove, so list them first. Substantive questions take far more work to settle.

| Kind of finding | Examples | How easy to prove |
|---|---|---|
| Procedural | Missed deadline, no extension notice, no reasons, no complaint information (Art 12(3)–(4)) | Easy: dates and the reply itself show it |
| Transparency | No retention period, legal basis not named, condition for erasure not published (Arts 12–14) | Easy: the policy shows it |
| Facilitation | Dead ends, required formats, form misroutes requests (Art 12(2)) | Moderate: needs a description of the steps, with screenshots |
| Substantive | Whether keeping the data is justified, whether "anonymised" data really is (Arts 5, 17, 21) | Hard: the regulator usually has to obtain the company's reasoning |

- Sections 3, 4, 5 and 9 are the most useful from outside, because policies, your own requests and published decisions can test them.
- Much of sections 6 and 7 is internal. You can ask, but the company generally doesn't have to show you; mark it "can't tell" unless you have evidence.
- A refusal or no reply is a step towards a complaint, not the end. Complain to the regulator where you live (Art 77; [page 7](07-deadlines-and-complaints.md)).

### UK differences

This checklist follows the EU GDPR. The UK GDPR differs in places since the Data (Use and Access) Act 2025:

- Arts 12A and 15(1A): time limits, and a reasonable and proportionate search for access requests.
- Arts 22A–22D: a new framework for automated decisions, in force since 5 February 2026.
- Data Protection Act 2018, section 164A: you can complain to the company. You can also complain to the ICO at any time, but the ICO recommends complaining to the company first, and in most cases will ask you to.

### Changes still pending

The EU's Digital Omnibus proposals would change parts of the GDPR. The Commission's proposal included changing the definition of personal data; the Council's position of October 2026 keeps the definition but adds a provision on when pseudonymised data is personal data. The European Parliament hadn't agreed its position as of 16 December 2026. None of this is law yet. If it passes, recheck sections 2, 5 and 7 and Common issues A and B.

## Part 2: Discord, as of 16 December 2026

### How to read this

This applies the checklist to Discord, as of 16 December 2026 (Codex version 1.1.11). Every result rests on public evidence: Discord's own documents, published decisions, and the replies documented in this guide.

**These are documented findings, not a regulator's decision.** "Can't tell" means there is no public evidence yet, not that Discord is in breach. Discord's documents and practice change, so check the date before relying on a result. The rows on how requests are handled rest mainly on one user's documented requests (the [case study](09-case-study.md)), so "not met in documented cases" means those cases. The coloured markers are only a quick guide: the words in each result are what count.

| Result | Meaning |
|---|---|
| 🟢 Met | Public evidence shows the requirement is met |
| 🟡 Partly met | Met in some respects or cases, not others |
| 🔴 Not met | Public evidence shows the requirement is not met |
| 🟠 Not met in documented cases | Not met in the cases documented in this guide; how often it happens isn't known |
| ⚪ Can't tell | No public evidence either way |
| 🔵 For the regulator | The facts are documented, but whether they breach the GDPR needs a regulator's assessment |
| 🟣 Under review | Evidence exists but is with a regulator; details will follow |
| ⚫ Identified, Context | Background, not a finding: who is responsible, or a past decision |

### Responsibility and legal basis

| Item | Finding and evidence | Result |
|---|---|---|
| Controller named (Art 13(1)(a)) | The privacy policy names Discord Netherlands BV as data controller for users in the EEA | 🟢 Met |
| EU representative (Art 27) | Not needed in the EU: Discord has an EU establishment. For the UK, the policy names VeraSafe as Discord's representative | 🟢 Met |
| Data Protection Officer (Arts 37–38) | The policy gives dpo@discord.com. In the case study, four requests sent to the DPO and the privacy team weren't answered by their deadlines; two later got a reply that only started a data package ([page 9](09-case-study.md)) | 🟡 Partly met |
| Lead regulator (Art 56) | Main establishment in the Netherlands, so the Dutch Autoriteit Persoonsgegevens is the likely lead authority. Discord's Developer Terms name it as the competent supervisory authority for data transfers to developers | ⚫ Identified |
| Legal basis per purpose (Arts 6, 13(1)(c)) | The policy groups its purposes under contract, legitimate interests and other bases. It doesn't say which basis covers keeping messages so other users can still read them, including after an erasure request; support replies point to legitimate interests ([page 1](01-how-it-works.md)) | 🟡 Partly met |
| Legitimate interests stated (Art 13(1)(d)) | The policy lists them, but the list doesn't mention keeping messages so other users can still read them. That interest appears only in the retention article and support replies ([page 1](01-how-it-works.md)) | 🟡 Partly met |
| Basis for keeping messages after an erasure request | Replies refer to other users' interests in conversations, without naming a legal basis, an exemption or an assessment ([pages 5](05-replies-decoded.md) and [9](09-case-study.md)) | 🔵 For the regulator |
| Condition for special category data (Art 9) | Messages can reveal health, sex life, religion or political views. Neither the 2025 nor the 2026 privacy policy names an Art 9(2) condition | 🔵 For the regulator |
| Consent and children's consent (Arts 7, 8) | Not assessed in this guide | ⚪ Can't tell |

### Principles and transparency

| Item | Finding and evidence | Result |
|---|---|---|
| Retention periods (Arts 5(1)(e), 13(2)(a)) | The retention article gives periods for some data: backups 30–45 days, email addresses and phone numbers 180 days after deletion (up to two years if reported), deleted public posts 180 days to two years, for example to train models that detect rule-breaking content. For messages the policy says only that data is kept "until we determine it is no longer needed" | 🟡 Partly met |
| Retention after account deletion | The privacy policy says deleting an account "permanently deletes identifying information and anonymizes other data". No period is stated for messages left behind. The EDPB's draft guidelines on anonymisation say companies should not call data "anonymous" if people are still identifiable (Guidelines 02/2026, para 40, version for public consultation) | 🔵 For the regulator |
| Rights and complaint information (Art 13(2)(b), (d)) | The "Information About Local Privacy Laws" article lists the rights and says users can complain to the regulator where they live or work | 🟢 Met |
| Automated decisions (Art 13(2)(f)) | The policy describes automated moderation and ranking systems. The local-laws article says users can "challenge or appeal" automated decisions, without saying whether solely automated decisions with significant effects are made | 🟡 Partly met |
| Transfers (Art 13(1)(f)) | The policy names standard contractual clauses, adequacy decisions and the EU-US Data Privacy Framework, and says how to get the clauses | 🟢 Met |
| Erasure conditions published (Arts 12(1), 13) | The retention article says users can delete their own messages "if you still have access to the space". The rule that erasure requests exclude spaces a user can still access appears in support replies, not in the policy or help pages ([pages 1](01-how-it-works.md) and [5](05-replies-decoded.md)) | 🔴 Not met |
| Documents agree with practice | Support templates say bulk deletion isn't offered, while a CSV erasure process exists ([page 5](05-replies-decoded.md)) | 🟡 Partly met |

### Individual rights

| Item | Finding and evidence | Result |
|---|---|---|
| Deadline (Art 12(3)) | In the case study, four formal requests made in October 2026 passed their deadlines (4, 9, 9 and 23 November) with no reply and no extension notice. About a month later, two got a reply that only started a data package ([page 9](09-case-study.md)) | 🟠 Not met in documented cases |
| Refusals: reasons (Art 12(4)) | Some replies give a rationale, such as other users' interests, but none collected names a legal ground or exemption ([page 5](05-replies-decoded.md)) | 🟡 Partly met |
| Refusals: complaint information (Art 12(4)) | As of 15 December 2026, none of Discord's support templates collected for this guide mention the right to complain or go to court ([page 10](10-legal-reference.md)) | 🟠 Not met in documented cases |
| Cost (Art 12(5)) | No fees are charged | 🟢 Met |
| Identity checks (Art 12(6)) | Not assessed in this guide | ⚪ Can't tell |
| Access (Art 15) | A data package is available from the settings. By Discord's own account it leaves out support and Trust & Safety correspondence, and moderation records may be missing. It holds data, not the Art 15(1) information such as purposes, recipients and retention ([page 2](02-get-your-data.md)) | 🟡 Partly met |
| Rectification of account and profile details (Art 16) | Account and profile details can be changed in the settings. Whether other inaccurate or incomplete data, such as moderation records, can be corrected hasn't been assessed | 🟢 Met |
| Erasure (Art 17) | Requests listing message IDs are carried out in spaces the user has left, but not in spaces they can still open, including one-to-one DMs. Refusals name no ground or exemption ([pages 1](01-how-it-works.md), [5](05-replies-decoded.md) and [9](09-case-study.md)) | 🟡 Partly met |
| Rights after account deletion (Arts 11(2), 12(2)) | Discord's data package article tells people having trouble accessing their account to contact privacy@discord.com. As checked on 16 December 2026, neither the privacy policy nor the account deletion article says how a former user can identify themselves for data kept after deletion. The EDPB's draft guidelines on pseudonymisation say controllers should explain how people can obtain and use the pseudonyms their data is stored under (Guidelines 01/2025, paras 78–79, version for public consultation). In the case study, an access request for an account deleted in 2024 passed its deadline with no reply ([pages 9](09-case-study.md) and [12](12-banned-accounts.md)) | 🟡 Partly met |
| Telling recipients about erasure (Art 19) | Not assessed in this guide | ⚪ Can't tell |
| Portability: export format (Art 20) | The data package is machine-readable (JSON files; CSV in older packages). Whether it includes all the data Article 20 covers, and whether direct transfer to another service is offered where technically feasible, hasn't been assessed | 🟢 Met |
| Objection (Art 21(1)) | Settings let users switch off some uses of data. In the case study, an objection made in October 2026 wasn't answered: a reply two months later started a data package instead ([page 9](09-case-study.md)) | 🟠 Not met in documented cases |
| Automated decisions (Art 22) | Discord describes automated moderation and offers appeals. Whether any decisions are solely automated isn't public ([page 12](12-banned-accounts.md)) | ⚪ Can't tell |

### Facilitation and how thorough erasure is

| Item | Finding and evidence | Result |
|---|---|---|
| Self-service deletion (Arts 12(2), 25(1)) | Messages can be deleted one at a time. There is no tool to delete all of one's messages, or all in a DM or server. At least one other service that keeps messages on its servers offers such tools ([pages 1](01-how-it-works.md) and [5](05-replies-decoded.md)) | 🔵 For the regulator |
| Request routes (Art 12(2)) | Requests are accepted by email and through the support form. As checked on 15 December 2026, the form's only access option is "Request your data package" ([page 14](14-which-right.md)) | 🟡 Partly met |
| Required file format (Art 12(2)) | Bulk erasure is carried out only from a CSV file of channel and message IDs, built from the user's own data package. Users with only a phone, or without the technical skills, can't build one ([page 3](03-build-the-csv.md)) | 🔵 For the regulator |
| Replies that don't answer (Art 12(3)–(4)) | Documented replies include templates and help-article links that don't address the request ([pages 5](05-replies-decoded.md) and [13](13-no-real-answer.md)) | 🟠 Not met in documented cases |
| Selective erasure | Possible by listing message IDs, but only in spaces the user has left | 🟡 Partly met |
| Backups | Backups are kept 30–45 days, as stated in the retention article. This is Discord's statement; it hasn't been checked | 🟢 Met |
| Content after account deletion | Discord says a deleted account "will be anonymized across all servers and messages". Messages stay visible under "Deleted User". The guide's FAQ sets out the public arguments that this is pseudonymisation, not anonymisation ([page 8](08-faq.md)). The EDPB's draft guidelines say pseudonymised data stays personal until the conditions for anonymity are met, even if the re-identification information is erased (Guidelines 01/2025, para 22), and count a person's friends and contacts among those who could identify them (Guidelines 02/2026, para 30). Both are versions for public consultation | 🔵 For the regulator |

### Design, security, transfers and track record

| Item | Finding and evidence | Result |
|---|---|---|
| Appeal against a refused request | The local-laws article says users may be able to appeal a refusal by replying to the same ticket or writing to privacy@discord.com. Refusals collected for this guide don't mention this ([page 7](07-deadlines-and-complaints.md#optional-appeal-a-refusal)) | 🟡 Partly met |
| Data protection by design and default (Art 25) | The CNIL found a breach of Art 25(2) in 2022 (see below). Current defaults are not assessed here | ⚪ Can't tell |
| Security (Art 32) | The CNIL found a breach in 2022 over password rules. Current measures are not public | ⚪ Can't tell |
| Impact assessments (Art 35) | The CNIL found a breach in 2022. Whether current assessments exist isn't public | ⚪ Can't tell |
| Records of processing (Art 30) | Not public | ⚪ Can't tell |
| Transfers in practice (Arts 44–49) | The policy names standard contractual clauses, adequacy decisions and the EU-US Data Privacy Framework (see "Transfers" above for what the policy discloses). Whether each actual transfer is covered by a valid mechanism can't be shown from the policy alone | ⚪ Can't tell |
| Data Privacy Framework listing | On 7 December 2026 Discord, Inc. was listed as an active participant, with a next certification due date of 29 August 2026. The listing may lag behind re-certification | ⚪ Can't tell |
| Track record | On 10 November 2022 the CNIL fined Discord Inc. €800,000 for breaches of Arts 5(1)(e) (retention), 13 (information), 25(2), 32 and 35. It did not find breaches of Art 12 or Art 21 (deliberation SAN-2022-020) | ⚫ Context |

### Under review

| Item | Finding and evidence | Result |
|---|---|---|
| Further findings on erasure, access and data use | Several further findings are being prepared for a data protection authority. They will be added here once the authority has contacted Discord | 🟣 Under review |

## Sources

Quotes and paragraph numbers were checked against these texts on 16 December 2026.

Law, decisions and guidance:

- [Regulation (EU) 2016/679 (GDPR)](https://eur-lex.europa.eu/eli/reg/2016/679/oj), Official Journal L 119, 4 May 2016.
- [CJEU, *EDPS v SRB*, C-413/23 P](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:62023CJ0413), 4 September 2025: paras 58, 76, 86.
- [CJEU, *Gesamtverband Autoteile-Handel*, C-319/22](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:62022CJ0319), 9 November 2023: paras 46, 49.
- [CJEU, *OT*, C-184/20](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:62020CJ0184), 1 August 2022: special category data revealed indirectly.
- [Article 29 Working Party, Opinion 05/2014 on anonymisation techniques (WP216)](https://ec.europa.eu/justice/article-29/documentation/opinion-recommendation/files/2014/wp216_en.pdf), 10 April 2014.
- [EDPB Guidelines 01/2025 on Pseudonymisation](https://www.edpb.europa.eu/public-consultations/guidelines-012025-on-pseudonymisation_en), adopted 16 January 2025, version for public consultation: paras 22, 78–79.
- [EDPB Guidelines 02/2026 on Anonymisation](https://www.edpb.europa.eu/system/files/2026-07/edpb_guidelines_202602_anonymisation_v1_en_0.pdf), adopted 7 July 2026, version for public consultation: paras 2–3, 6–7, 10, 30, 40.
- Austrian data protection authority, decision DSB-D123.270/0009-DSB/2018, 5 December 2018 ([page 10](10-legal-reference.md#decisions-and-guidance-worth-knowing)).
- EDPB Guidelines 03/2022 on deceptive design patterns, version 2.0: paras 81, 84, 131, 160, 163.
- CNIL, délibération SAN-2022-020 of 10 November 2022 (Discord Inc.): paras 31–32, 43–45, 48–53, and the operative part.
- Autoriteit Persoonsgegevens, decision on BKR, 30 July 2019: section 3.4.3.
- [Autoriteit Persoonsgegevens, model letters](https://autoriteitpersoonsgegevens.nl/nl/zelf-doen/voorbeeldbrieven): "Voorbeeldbrief verzoek om verwijdering".
- [Rechtbank Amsterdam, ECLI:NL:RBAMS:2024:4019](https://uitspraken.rechtspraak.nl/details?id=ECLI:NL:RBAMS:2024:4019), 4 July 2024: paras 4.7, 4.20.

Discord documents, saved and hashed for this guide:

- Privacy Policy, effective 15 December 2026 (printed 7 December 2026), and the version effective 29 September 2025.
- Help articles: How long Discord keeps your information; Information About Local Privacy Laws; How to Delete your Discord Account; Requesting a Copy of your Data.
- Developer Terms of Service (Annex I(C) to the clauses).
- Data Privacy Framework listing for Discord, Inc., 7 December 2026.

[← Which right do I use?](14-which-right.md) · [Contents](../README.md)
