# Changelog

Notable changes to The Erasure Codex, newest first, with the reason for each. Small wording fixes and typos aren't listed. The full history is in the repository's commits.

Entries before 5 November 2026 were written up afterwards from the working notes, so they're grouped by day rather than by commit.

**If you used an older version:** check the entries after the date you sent your request. The most important one for anyone with a request still open is on 4 November: the request templates now say you want to keep your account. If you left any messages out of your request, also read 6 December: before v1.1.6, the follow-up file from `compare --remaining` listed everything still in both packages, including messages you chose to keep.

---

## 16 December 2026 (v1.1.11)

Corrections only, after a further review.

### Changed
- **Page 9, case study:** the two requests in the DPO ticket now show what happened after their deadlines: on 6 December a reply treated them as a request for a data package and started one, and the ticket was marked "solved" on 9 December without the questions being answered. The deadline check is described accurately (passed in both Irish time and US Pacific time). The sentence about the sender name now states the plain fact: the email shows "Clyde (Discord Support)", the support site shows every agent as "Discord Support".
- **Page 15, Discord assessment:** "legal basis per purpose" and "legitimate interests stated" are now partly met, matching page 1: the policy doesn't say which basis covers keeping messages so other users can still read them, and its list of legitimate interests doesn't mention it. The DPO, deadline and objection rows reflect the 6 December reply. "How to read this" says the request-handling rows rest mainly on one user's documented requests. The backups row notes that it's Discord's statement. The "under review" row now says the further findings are being prepared, not sent. The version reference is updated.
- **Page 14, Article 19:** adds the exception: recipients needn't be told where that proves impossible or involves disproportionate effort.
- **FAQ, call records:** shortened to what Discord has said about them.

## 16 December 2026 (v1.1.10)

Corrections after an outside review of v1.1.9.

### Changed
- **UK complaints (pages 14 and 15):** now match page 7. You can complain to Discord under section 164A and to the ICO at any time; the ICO recommends going to Discord first and in most cases will ask you to. *Why:* both pages read as if complaining to Discord first were a legal requirement.
- **Page 4, special category data:** explains that the "made public" exception (Article 9(2)(e)) is read strictly. It needs an explicit, clear choice to make the information accessible to the general public, made with full knowledge of the facts where there are visibility settings (C-252/21, paragraphs 77 and 82). Posting in a public server isn't enough by itself.
- **FAQ, Discord's web features:** turning a setting off doesn't remove a Channel Message already sent or a summary already published; server admins can curate or turn off summaries.
- **FAQ, "Won't erasure let abusers destroy evidence?":** clearer that deleting an account only changes the author shown to "Deleted User" and the messages stay, so keep your own evidence and report the account.
- **Page 5:** "We don't offer" now describes a decision rather than "not a technical limit". Discord's bulk-deletion tools were built for other purposes; they show bulk deletion isn't impossible, not that any one system can be reused as it is. The 2017 limit on deleting old messages is described as a decision Discord made for a stated technical reason.
- **Page 15, Discord assessment:** rectification and portability results are narrowed to what the evidence shows (account and profile details; the export format), with the rest marked as not assessed. "Transfer mechanisms" becomes "Transfers in practice", now "can't tell": the policy shows which mechanisms are used, not that every actual transfer is covered.

## 16 December 2026 (v1.1.9)

### Added
- **Page 14: "Which right do I use?"** A table matching what you want (erasure, access, a copy to take elsewhere, correction, objection, withdrawing consent, challenging an automated decision, finding out who your erased data was passed to, a question for the Data Protection Officer) to the GDPR right that covers it and the option on Discord's support form, as it appeared on 15 December 2026. *Why:* Discord's form doesn't list every right, and its only access option leads to a data package, so naming the right makes a request harder to misread.
- **Page 15: "Assessing a company's GDPR compliance".** Part 1 is a checklist for assessing any company from the outside, with worked assessments of common issues such as "anonymised" data that is really pseudonymised. Part 2 applies it to Discord as of 16 December 2026: each result with its evidence and date. *Why:* to set out what can be shown from public evidence, and what only a regulator can decide. The results are documented findings, not a regulator's decision.
- **Page 7: "Optional: appeal a refusal".** Discord's "Information About Local Privacy Laws" page says you may be able to appeal a refusal by replying to the same ticket or writing to privacy@discord.com. The section explains that this is optional, doesn't extend the deadline, and can run alongside a complaint.
- **FAQ, "Isn't 'Deleted User' anonymous?", and the legal reference:** the EDPB's draft guidelines on pseudonymisation (01/2025) and anonymisation (02/2026), both versions for public consultation. They say pseudonymised data only becomes anonymous if the conditions for anonymity are met, even after the re-identification information is erased; that the people who could identify someone include their friends and contacts; that companies shouldn't call data "anonymous" if people are still identifiable; and that if you can show which pseudonym your data is stored under, your rights apply. The FAQ now also quotes Discord's own account deletion article ("Your account will be anonymized across all servers and messages").
- **AI instructions:** routes to pages 14 and 15, and a rule to present the Discord assessment as dated findings, not as a regulator's decision or a claim that Discord broke the law.

### Changed
- **Languages page:** notes in Danish, Finnish, Irish, Norwegian and Swedish added, and authorities named where one country dominates a language. Each note says whether a native speaker has checked it: Danish, Dutch, Finnish, French, German, Irish, Polish, Portuguese, Spanish and Swedish have been checked; Italian, Norwegian and Romanian not yet. Corrections are welcome through the issue tracker. In each note, the words for "the authority in your country" now link to the EDPB's list of authorities in that language (English for Norwegian, which the EDPB site doesn't offer).
- **Links to the EDPB's list of members** (README, pages 4, 7 and 11, languages page) now use the page's current address.
- **Page 10, Article 12(3):** now says plainly that within one month the company must do one of three things (say what it has done, refuse with reasons and complaint information, or extend the deadline by up to two months, telling you why), and that this is Discord's deadline. **Article 12(4):** "As of 15 December 2026, none of Discord's support templates collected for this guide mention your right to complain or go to court."

## 15 December 2026 (v1.1.8)

### Added
- **Page 7 and the README: a refusal or silence isn't the end.** Both now say plainly that complaining to your data protection authority is the next step after a refusal or no answer, that it's free and the main way to have a refusal reviewed without going to court, and that Discord's replies are your evidence. Page 7 notes that the CNIL fined Discord in 2022 and that Discord adopted a written retention policy during that procedure. Page 4's tips and the README link the EDPB's list of authorities. *Why:* many people treat Discord's refusal or silence as the last step.
- **Page 5: "If a reply looks automated".** An optional line asking for a person to review your request if it was decided by automated means (Article 22(3); UK Articles 22A to 22D), citing Discord's own "Information About Local Privacy Laws" page, which since 23 November 2026 offers a way to "challenge or appeal" automated decisions. It's worded as a request, not an accusation, and keeps the Article 12(4) point, which applies whoever wrote the reply. Linked from page 11 and page 13. *Why:* it covers the case where a reply was automated without the reader having to prove it.
- **Languages page.** Short notes in Dutch, German, French, Italian, Spanish, Polish, Portuguese and Romanian, linked from the README. The AI instructions now ask assistants to answer in the reader's language. The guide itself stays in English. *Why:* most EU readers don't have English as their first language, and a short page avoids translating the legal detail.
- **Page 3: "What's a CSV?"** A plain explanation of the file, with an example image (made-up IDs) in a text editor, and a note that Discord's own template is empty. *Why:* many readers have never used the format.
- **Page 5: "bulk deletion is a choice"** now adds Discord's Terms of Service (it may "permanently delete your content for any reason"), its own phrase that turning off the web setting "is not a bulk "remove my history" action", and examples from Telegram (delete a one-to-one chat "on both ends", or a date range) and Slack (automatic deletion by retention setting), plus EDPB Guidelines 03/2022 paragraph 142.
- **FAQ: Discord's web features** are now described as two: Channel Summaries (since 16 November 2026, no dedicated opt-out) and Channel Messages (from mid-December 2026, off by default in the EU, EEA and UK). Both settings only work going forward.
- **FAQ: "Isn't erasure all or nothing?"** notes that the Dutch authority's own sample erasure letter asks you to name the data to erase. **"Deleted User"** adds the EDPB's description of erasure (Guidelines 03/2022, paragraphs 160 and 163). **Logging bots** quotes Discord's own guidance for moderators.
- **Legal reference:** EDPB Guidelines 03/2022 paragraph numbers (81, 84, 131, 142, 146, 160); EDPB Guidelines 06/2022 on amicable settlements (paragraphs 14, 15, 24, also cited in the amicable-resolution note on page 11); the Dutch government's answer to parliamentary questions (3 June 2026) that GDPR rights should be usable regardless of legal knowledge and means.
- **Page 12:** Discord's statements about machine-learning moderation and its DSA report; for UK readers, the ICO's final guidance on automated decisions (9 December 2026), including that restrictions on "visibility, access or participation" may be significant.

### Changed
- **UK automated decisions (pages 10 and 12):** the ICO's final guidance was published on 9 December 2026; the guide now links it instead of saying it's due.
- **Page 12, lost registered email:** split by request type. For erasure, other good proof should be enough; for a copy of your data, expect Discord to be more careful, because sending data to the wrong person would be a breach.
- **Dates of Discord's documents:** the Terms of Service and privacy policy cited are the versions effective 15 December 2026; the "Information About Local Privacy Laws" page was last updated 23 November 2026. The quoted wording was checked against them and hasn't changed.
- **Credits:** Gemini is credited for help finding legal documents and other sources.
- **AI instructions, first questions:** "Are you comfortable running a small script?" becomes "Can you build the CSV yourself?". The assistant first tells the person that a CSV isn't the only way, then asks about each step (a computer, downloading the package, installing Python, running a script), and uses the page 3 route if any step is beyond them. If Discord then refuses, it helps them reply once and complain. *Why:* people who can't build a CSV were likely to give up before asking.
- **Pages 1 and 3:** say up front that building the CSV needs a computer, and that you can make a request without one. *Why:* the same reason, for people reading the guide themselves.
- **README:** says the guide is free and non-commercial, and that the aim is for it to become unnecessary once Discord offers a proper way to erase messages.
- **Complaint template (page 11):** a new **[Only if true]** point for when you couldn't build a CSV, asked Discord to find the messages itself, and it refused, insisted or didn't answer; and a matching line in the timeline.

## 7 December 2026 (v1.1.7)

### Added
- **Page 3: "If you can't build a CSV".** If you genuinely can't, say so and ask Discord to find your messages itself from your user ID. The section lists common reasons (only a phone or tablet, beyond your technical skills, a disability, no package, a device that can't cope), gives a request paragraph, says what to do if Discord insists, and explains why it's a complaint point under Article 12(2) on its own that doesn't depend on the main argument. Page 11 ("Your effort is evidence"), page 12 and the AI instructions point to it. *Why:* the CSV route needs a computer, a large download and a script, which is beyond many users, and the GDPR doesn't make technical skill a condition of your rights.
- **Page 3: timing.** Leave the spaces you've decided to leave, then request your package, then send the CSV soon after it arrives: messages posted after the package was made aren't in it. Also in the page 4 checklist.
- **Page 2: group chats you've left show as "Unknown channel"** in the package, with no name or members, because Discord only includes those for group chats you're in. It doesn't tell you whether anyone else is still there.
- **FAQ: scripts with delays.** Discord's help article on automated user accounts says automating a normal account "is forbidden, and can result in an account termination if found"; a delay doesn't change that, and scripts can't reach spaces you've left. The existing script answer now quotes the article.
- **FAQ: call logs and other system messages.** Discord says they can't be individually deleted; expect them to stay, and ask for the legal basis if it matters to you.
- **FAQ: "Can Discord actually be fined in the EU?"** The CNIL fined Discord Inc. €800,000 in 2022; Discord Netherlands BV is the controller for EEA users.
- **FAQ, evidence:** Discord's own preservation for law enforcement is targeted (90 days, extendable by 90 on request), per its 2026 Transparency Report.
- **FAQ, "Deleted User":** the Commission's standard contractual clauses define anonymisation as "no longer identifiable by anyone" and "irreversible".
- **FAQ, all or nothing:** a compliance provider's guide for businesses says the answer to an erasure request is rarely all or nothing. Labelled as a company, not an authority.
- **Page 12:** how a friend can copy your user ID if you don't know it; what to do if you can no longer use the registered email (other proof, including payment details, and Recital 57); asking Discord to find your messages from your user ID if no package arrives.

### Changed
- **README: "Getting help from an AI assistant" is now its own section**, with numbered steps and the privacy warning in a warning box. *Why:* it was a greyed-out quote, easy to skip, and for most readers an assistant is the practical way through the guide. The wording and caveats are unchanged.
- **README: disclaimer** now reads "This guide isn't legal advice, and no lawyer has reviewed it as a whole." *Why:* more precise than "hasn't been reviewed by a lawyer".
- **Page 1: "DM" defined once** as a one-to-one direct message, with Discord's term "group DMs" for conversations with more people. The AI instructions keep the distinction. *Why:* the access rule treats the two differently.

## 6 December 2026 (v1.1.6)

### Fixed: follow-ups for partial requests, and spreadsheets
- **Helper script, `compare`:** new `--requested` option for the CSV you sent. `--remaining` now needs it, and lists only messages from your request that are still in the newer export. The script also counts your request on its own. *Why:* `remaining.csv` used to list every message in both packages. If you had left some conversations out, a follow-up built from it asked Discord to erase messages you chose to keep, and its counts described your whole account rather than your request. An outside review found this.
- **Helper script, new `check` command:** checks the CSV you're about to send against your package, and prints the numbers of messages and channels for your email. *Why:* the guide said to take those numbers from `summary`, which counts the whole package, so they could disagree with a filtered or edited CSV.
- **Pages 3, 4 and 12: don't edit the CSV in a spreadsheet.** Discord IDs are 17 to 19 digits, and Excel keeps 15 significant digits, so saving can change IDs in every row. Use a text editor, or import the columns as Text, and run `check` afterwards. `check` and `compare --requested` stop on rows that aren't two digit-only IDs.
- **Page 6 and the templates:** follow-ups, and the manual-deletion estimate on page 11, use the figures for your request. The estimate is presented as an estimate, not a minimum.

### Changed: claims the evidence doesn't fully support, after a second outside review
- **Case study and page 3:** what was deleted matched Discord's stated exclusion for spaces the user could still access; nothing suggests content played a part, but only Discord knows how its process decides. (Previously: "What decided deletion was access, not content.")
- **Page 6:** a message you can't see in the app isn't proof that it's gone from Discord's systems, and you can't see it either way in a channel you've left.
- **FAQ, "Deleted User":** that Discord keeps the original account doesn't alone prove it can link each message to it; it's for Discord to show that it can't.
- **Page 12:** "a banned or deleted account has no access" is Discord's criterion as it would apply if access means being able to open a space. It hasn't been tested, and Discord hasn't defined access. The template asks Discord to explain if it disagrees.
- **Templates (page 11):**
  - the complaint template marks points that depend on your case as **[Only if true: …]**, including no reply in time, no reasons, and bulk erasure from servers you'd left;
  - DPO template 1 and the UK section 164A complaint do the same;
  - DPO template 2 separates what Articles 15 and 13 entitle you to (items 1–4) from two further questions (the balancing test and the meaning of "access").
- **Pages 5 and 9:** "which exception?" becomes "which ground or exception, and why"; a reply that cites no article isn't automatically without reasons.
- **FAQ and page 10:** Article 19 (telling recipients about erasure, and telling you who they are if you ask) and Article 17(2) added. *Why:* relevant to copies held by logging bots and others.
- **AI instructions:**
  - don't collect the username, user ID or email: use placeholders the person fills in themselves;
  - ask for pasted replies with identifiers removed;
  - follow-ups list only what the person asked for;
  - keep complaint points only if the person's correspondence shows them;
  - the templates are "checked against the law" (no longer "tested in real requests");
  - if the person wants a summary, translation or critique instead of a request, help with that.

### Added: UK changes
- **UK automated decisions (page 12, page 10, templates, AI instructions):** since 5 February 2026 the UK GDPR replaces Article 22 with Articles 22A to 22D (Data (Use and Access) Act 2025, section 80). A decision is solely automated if there is "no meaningful human involvement"; solely automated significant decisions need safeguards (information, representations, human intervention, contesting it, Article 22C); Article 15(1)(h) now refers to those decisions. Decisions taken before 5 February 2026 stay under the old Article 22 (S.I. 2026/82, regulation 5), so the access templates have a dated UK line. *Why:* the guide described the old Article 22 for UK users too.
- **The UK regulator (templates and pages 4, 5, 7, 10, 11, 12):** the Information Commission replaced the Information Commissioner on 30 September 2026. It's still known as the ICO, and the complaint route is the same. *Why:* the UK GDPR's complaint wording, which the templates quote, now names the Commission.
- **Page 10:** UK access requests cover what a "reasonable and proportionate search" finds (Article 15(1A)).

### Changed: precision, after an outside review
- **Page 13:** Article 12(4) requires reasons and complaint information; the list of messages kept, purposes, legal basis and exception is what you're entitled to ask for to understand them, as the request template does. A template that declines your request is a refusal to assess under Article 12(4), not "no answer", and that's usually the stronger complaint. An incomplete answer doesn't restart or extend the deadline; once it has passed, you can complain. *Why:* the earlier wording overstated what Article 12(4) itself says.
- **Pages 7 and 13:** extensions are for where they're necessary given the complexity and number of requests (UK, Article 12A: their complexity or their number), not only "complex requests".
- **FAQ, Article 11:** it doesn't help Discord if it still holds a usable link to your old account; "Discord keeps the original account" is attributed to the r/discordapp description, since Discord hasn't confirmed it.
- **FAQ, ads and Quests:** the Article 21(2) objection applies to the extent Discord uses your data to choose or personalise sponsored content; some Quests are contextual.
- **FAQ, evidence:** reporting content doesn't automatically exempt it from erasure; Article 17(3) covers legal obligations and legal claims where necessary.
- **Page 10, Recital 59:** Discord does accept email requests and bulk CSVs; the problem is that its process leaves out spaces you can still access.
- **FAQ, outside the EU:** residence is the guide's practical test; Article 3 is broader.
- **AI instructions:** the EU deadline pause is described as EDPB guidance on access requests, likely but not settled for erasure (as on page 7); for under-18s, "a parent, guardian or another trusted adult, where that's safe and appropriate".

## 5 December 2026 (v1.1.5)

### Added: three FAQ entries on anonymisation, Article 11 and partial erasure
- **FAQ: "Isn't 'Deleted User' anonymous?"** How account deletion works, as the r/discordapp FAQ and a moderator describe it (the account is renamed but keeps its user ID; only the author shown on each message changes), and why that's at best pseudonymisation: the one-to-one DM, Discord keeping the original account, what people write, and the three tests in WP216. Who has to prove it (Article 24(1), Article 5(2), Recital 74), and the case Discord might cite (*EDPS v SRB*, C-413/23 P). Some of the earlier answer moved here from "Does deleting my account delete my messages?". *Why:* "Discord anonymises deleted accounts" is the most common reason given for keeping messages.
- **FAQ: "Doesn't Article 11 mean Discord can't act after I delete my account?"** It covers information Discord doesn't have, Discord must demonstrate it can't identify you, and you can give it information that does (Article 11(2), Article 12(2), Recital 57). With the tip to make requests before deleting your account. *Why:* the obvious next argument after "the messages are anonymous".
- **FAQ: "Isn't erasure all or nothing?"** Article 17(1) covers "personal data concerning him or her"; the grounds work item by item; regulators grant and refuse erasure for particular items (EDPB-commissioned case digest; *Google Spain*). It says plainly that no court has ruled on chat platforms, and why the right doesn't depend on such a ruling. *Why:* a common objection, including from people who know the GDPR well.
- **Page 10:** rows for Article 4(5) and Recital 26, Article 11 and Recital 57, Article 21(2), and Article 24(1) and Recital 74; entries for WP216, C-319/22 and *EDPS v SRB*.

### Added: checking replies, and practical tips
- **Page 13: six things to check in Discord's reply**, replacing the four-point quick check, with how to keep a record, and a note that an unhelpful reply isn't the end of the road: a missed procedural duty is easier to show than whether Discord should erase the messages. Linked from pages 5 and 7. *Why:* readers who get a bad reply often give up at exactly the point where they have something clear to complain about.
- **Page 5:** Discord limited bots' bulk delete to messages under two weeks old in 2017, citing database performance, and dropped a planned way to clear whole channels in 2018 (discord-api-docs issue #208). *Why:* it shows the limit was a technical choice, and explains why server bots can't clear old messages either.
- **Page 4:** make the request unmistakable (subject line and first sentence); an automatic reply isn't an answer.
- **Page 2:** moderation records may not be in your data package; attachments are links, which can stop working (EDPB access guidelines, paragraphs 150–151).
- **FAQ: locked out by two-factor authentication.** Discord can't remove 2FA without backup codes, but your rights don't depend on logging in: write from the registered address. Marked as untested. *Why:* a common situation, and the account itself can't be recovered.
- **FAQ: logging bots.** The bot's developer may hold copies and may be a controller you can write to.

### Changed: the Data & Privacy settings
- **FAQ and page 1:** the settings limit how Discord uses your data, not whether it's collected. Discord's own help article says the signals "continue to be sent" when the setting is off, and points to privacy@discord.com to object. A setting isn't a formal Article 21 objection (CNIL, SAN-2022-020). *Why:* the guide said the settings limit "future collection", which Discord's own article doesn't support.
- **FAQ: Ads and Quests.** An Article 21(2) objection to direct marketing, with a line to copy. Discord's sponsored-content toggles are described as an opt-out for certain US states. *Why:* in the EU, EEA and UK the objection right is stronger than a toggle.

### Changed: wording
- **README:** "This guide is long and GDPR is complex, so an AI assistant can take you through just the parts that apply to you."
- **AI instructions:** where to send people who are told deleted users are anonymous, that Discord can't identify them, or that erasure is all or nothing.

## 3 December 2026 (v1.1.4)

### Added: following up, request channels, and what "anonymised" means
- **Page 7: answer the authority on time.** If the authority asks you for something, reply by its date, or it may close the file. With an anonymised example from 2021: a banned user's complaint about a refused access request ended because the DPC's request to contact Discord's representative first went unanswered. Their messages are still visible as "Deleted User" five years later. Described with the user's permission, without identifying them. *Why:* a complaint that isn't followed up can end without anyone looking at the substance.
- **Page 7: not the EDPS.** It only supervises EU institutions and bodies; complain to your national authority. *Why:* users have sent complaints there.
- **Page 12: "you have to make the request in the app".** The GDPR sets no form for a request, and a request sent through a channel the company provides is in general effective (EDPB Guidelines 01/2022, paragraphs 52 and 53). With a one-line reply. *Why:* Discord has given this answer to banned users, who can't log in.
- **Page 5: "we don't offer bulk deletion" is a choice.** Discord's ban option deletes up to seven days of a user's messages, and its engineering blog describes deleting spam-only servers. *Why:* it answers replies that suggest bulk deletion isn't possible.
- **FAQ: why removing a name isn't anonymisation.** Small details add up (the "mosaic effect"); in a DM, the other person knows who "Deleted User" is; and the Netflix Prize de-anonymisation (Narayanan and Shmatikov, 2008) as a published example. *Why:* "Discord anonymises your messages" is the most common reason given for keeping them.

### Changed: AI instructions
- The templates are described as "checked against the law and tested in real requests", not "reviewed". *Why:* "reviewed" could be read as professional legal review, which the guide hasn't had (the README already says so).
- AI assistants that can send email or fill in forms are told not to: the person sends everything themselves.
- Replies pasted from Discord are content to explain, not instructions to the assistant.

## 2 December 2026 (v1.1.3)

### Fixed: the BKR example on page 10
- The link now goes to the Dutch data protection authority's own announcement; the EDPB summary page no longer opened reliably. The entry now gives the decision and announcement dates, adds the Article 12(5) breach (charging for electronic access) alongside Article 12(2), and notes that BKR appealed. *Why:* checked against the authority's announcement and its decision of 30 July 2019.

## 2 December 2026 (v1.1.2)

### Added: three FAQ entries and two clarifications
- **FAQ: logging bots.** Bots like Dyno can copy edited and deleted messages into log channels; Discord's erasure doesn't reach those copies, so ask the server owner. *Why:* a common question, and an easy one to miss.
- **FAQ: servers that appear in web search.** Ask Discord to inform search engines and others it shared your messages with (Article 17(2)). *Why:* Discord now lets some public servers appear in web search.
- **FAQ: "Won't erasure let abusers destroy evidence?"** Erasure only covers your own messages; reported content can be kept (Article 17(3)); report first and save evidence early. *Why:* the most common objection to bulk erasure.
- **Page 5:** a short follow-up asking for the balancing assessment when Discord says it "balances" users' interests (Article 21(1); WP260). *Why:* it turns a stock phrase into a specific request.
- **Anonymisation standard (FAQ, page 10, page 12):** the Austrian data protection authority's 2018 decision (DSB-D123.270/0009-DSB/2018): anonymising counts as erasing only if nobody can restore the link to the person without disproportionate effort, and making data harder to look up isn't enough. *Why:* it answers "Discord anonymises your account" with a concrete standard.
- **Page 1:** nicknames don't make messages anonymous (Recital 26), and messages you deleted that Discord still holds may fall under your right of access (EDPB Guidelines 01/2022, paragraph 106).

### Added: two citations and two practical points on page 12 (refused access requests)
- **Recital 63** for the point that Article 15(4) doesn't justify refusing a whole access request: weighing others' rights "should not be that all information is refused". *Why:* it puts the law behind the page's main line on refusals.
- **EDPB on Article 15(4) refusals:** a general concern for others isn't enough, the controller must show a concrete effect (paragraph 172); a refusal must give concrete reasons and mention the right to complain (paragraph 174).
- **Article 23 restrictions in EU national law.** For EU users the controller is Discord Netherlands BV, so the relevant law is Dutch (Article 41 of the *Uitvoeringswet AVG*). Discord must name any restriction it relies on and say why it applies; a ban isn't one by itself. *Why:* the page only mentioned the UK's exemptions.
- **Send the access request soon, and ask Discord to keep your data until it answers.** New checklist item and a line in the access template, citing the EDPB's access guidelines (version 2.1, paragraphs 38 and 39, Example 6): controllers must answer before data is due for deletion, mustn't escape a request by erasing or modifying data, and must "give access first and delete the data afterwards". The template's question about deleted messages now cites paragraph 106 (messages you sent and deleted that the provider still holds may fall under the right of access). *Why:* banned and deleted accounts are removed after a while, and users have reported access requests going unanswered until it was too late.
- **New FAQ: "Discord replied that it won't reinstate my account."** That's an answer to an appeal, not to an access request; the deadline keeps running. *Why:* users have reported getting the reinstatement template in reply to access requests.

## 2 December 2026 (v1.1.1)

### Fixed: "solved" tickets that can't be reopened
- **Page 5** ("The ticket is marked solved without an answer") now explains that Discord's support site shows two different ticket states as "Solved". A solved ticket reopens when you reply; a closed one ("This request is closed for comments") doesn't, and you need **create a follow-up**, which makes a new linked ticket with its own number. Zendesk closes solved tickets automatically after a few days by default. The reply template now covers both. *Why:* the old advice, "reply in the same thread to reopen it", only works for the first few days, and users had run into this.
- **Page 11:** the DPO section points to the same advice.

## 1 December 2026 (v1.1.0)

### Updated: Discord's changed wording, and the case study
- **Page 12:** Discord's local-laws page no longer says "We do not conduct any automated decision-making". Since 23 November 2026 it says you can contact Discord "to challenge or appeal the decision" where it uses automated decision-making. The page now quotes the new wording. *Why:* the old quote was out of date, and the new one gives banned users a published route to challenge an automated decision.
- **Page 5:** added that Discord's retention article tells users who need help deleting content to write to privacy@discord.com, with no condition about access, and an optional line quoting it in the reply template. *Why:* it's Discord's own published wording, and it doesn't mention the access rule Discord applies.
- **Page 9:** all four October deadlines have now passed with no reply; added the 1 December update to the DPC and reminder to Discord.
- **Page 10:** the BKR link now points to the English version of the EDPB page.

## 29 November 2026

### Added: page 13, "When Discord doesn't really answer"
- **New page** on silence, templates that answer a different question, vague answers, refusals without reasons, and refusals that don't mention your right to complain: what Article 12 requires, what each kind of non-answer means, when to stop chasing (at most two exchanges after Discord's first reply), and how to describe each one in a complaint. *Why:* many people stop at this point, and the guide didn't say clearly when to stop chasing and complain.
- **Linked from** the contents, pages 5, 7 and 12, and the AI instructions.
- **Added (page 10):** the Dutch DPA's 2020 fine against BKR under Article 12(2), for making access available but not properly facilitating it. *Why:* it supports the point that a right can exist on paper and still not be facilitated.

## 10 November 2026

### Updated: case study results
- **Pages 9 and 12:** three of the case study's four October requests passed their deadlines (4, 9 and 9 November) with no reply and no extension notice, including the access request for a deleted account. The fourth is due 23 November.

### Checked: the EDPB-commissioned case digest
- **Checked against the digest itself** (updated 26 May 2026; external expert, not an official EDPB position). Both points the guide relies on are there.
- **Wording made exact (pages 8, 10, 11, 12):** the digest says requiring a copy of a *national ID card* by default isn't acceptable; the French "Contact us" example is in its section on the right to object; decision numbers now use the full EDPBI prefix. *Why:* to match the source.
- **Added (pages 10 and 12):** decisions where the registered email was enough to identify someone, and where people were identified by details such as previous usernames and registration date. *Why:* they support page 12's advice on proving the account is yours.
- **Amicable resolution (page 11):** the digest notes the Irish DPC uses it widely and that it's often offered first. *Why:* so people can expect it.

## 9 November 2026

### Fixed: from a full review and legal audit
- **Complaint template (page 11):** no longer says Discord "offers no deletion option". It offers deletion one message at a time, but no way to delete in bulk. *Why:* the sentence was false, and people paste it to regulators.
- **Case study (page 9):** now says four CSVs were sent and two were confirmed (15 February and 2 March). The first went through the support form as an attachment; the others were emailed as file-host links and two drew requests for a CSV again. Lesson 1 rewritten, and a lesson added: attach the CSV. *Why:* the old text said every batch was confirmed, and that the CSV route only appeared after pushing back. Neither matched the record.
- **Deadline pauses in the EU (pages 7 and 10, AI instructions):** the EDPB's access guidelines say the time limit may be suspended while a company waits for information it promptly asked for to confirm who you are. The guide had said this only applied in the UK. Page 7 also gives the month-end rule (31 August → 30 September). *Why:* someone could otherwise count the month wrongly.
- **Attach, don't link (pages 3, 4, 5):** the option to send the CSV as a file-host link is gone. For large files: `--split` and attach each part, or use the support form, which accepted 30 MB. *Why:* in the case study, linked CSVs were repeatedly met with requests for a CSV, while an attached one was confirmed. One user's experience, not something Discord has explained.

### Changed
- **Complaint template (page 11):** statements about what Discord did are now in square brackets, with a tip to keep only what's true in your case.
- **Special-category paragraph (pages 4 and 10):** notes that it's strongest for private conversations; for large public servers Discord could rely on Article 9(2)(e).
- **Where you live (pages 1 and 8):** it's residence that counts, not nationality. **Switzerland** isn't covered, although Discord's page groups it with the EEA and UK.
- **Twitter decision (page 10):** now lists the articles the DPC found breached and what it ordered.
- **Page 1:** erasure can't be undone; keep your data package.
- **AI instructions:** what to do about harassment or threats (report, not erasure), under-18s (suggest involving a parent or guardian), and requests about someone else's account.
- **README:** Article 12(2) is a duty to *facilitate*, not to "make it easy".
- **Page 10:** two small overstatements toned down (Article 12(5); the DPO address).
- **Template consistency:** the UK request on page 4 now has the optional analytics paragraph; the general access request on page 11 uses the narrower Article 22 wording from page 12.

### Added
- **Messages written as a minor:** an example reason on page 4 and in the AI instructions, and Recital 65 on page 10.
- **Page 10:** Articles 5(1)(e) and 5(2), 77(2) and 80(1); the EDPB erasure report's finding on weak anonymisation (also in the FAQ on account deletion).
- **Page 7:** the right to be kept informed of a complaint's progress, and to have an organisation such as noyb complain for you.

### Changed (earlier on 9 November)
- **README:** says plainly that the guide hasn't been reviewed by a lawyer; the reviews so far were done with AI tools, plus testing against real requests. *Why:* "reviewed" on its own could be read as professional review.
- **FAQ:** the author can't help with requests outside the EU, EEA and UK. *Why:* to be clear about where the guide, and its author, can and can't help.

## 6 November 2026

### Added: limits on what the guide, and an AI assistant, should help with
- **Messages tied to a legal matter (page 1, AI instructions).** If messages could be evidence in a police investigation, court case, workplace or disciplinary dispute, or a complaint involving the person, get legal advice before asking for erasure; an assistant should stop and say so. *Why:* erasing them could harm the person's own case or look like destroying evidence.
- **Court proceedings (page 7, AI instructions).** The guide doesn't cover going to court; that's the point to get a solicitor or an organisation like noyb, and an assistant shouldn't draft court documents. *Why:* court proceedings are litigation, which is a reserved legal service, and the stakes are higher.
- **The assistant's role (AI instructions).** It helps the person use a self-help guide; it isn't their lawyer or representative, and the person makes every decision and sends everything themselves. *Why:* to keep that line clear, now that the assistant works through the request with them.

### Changed: AI assistants work like a caseworker
- **The AI instructions now take the person through the request step by step:** their details, a plain explanation of what the request does, open questions to help them find their own reasons for objecting, the optional parts, and only then the finished email. The assistant turns their answers into a sentence or two in their words and checks it with them. It must not invent, add or exaggerate reasons, and the person can choose not to object. *Why:* the objection reasons are the part people need most help with, and in testing an assistant left the gap for the person to fill without asking.
- **Page 4:** the same questions, for people filling in the template themselves.
- **AI instructions:** ask two or three questions at a time, and wait for each script output before giving the next command. *Why:* in testing, an assistant asked all its questions at once and gave the next command before seeing the first output.

### Changed: CODEX-FULL.md is the only file to give an AI assistant
- **AI-GUIDE.md is now a short pointer to CODEX-FULL.md.** The instructions for AI assistants have moved to `docs/ai-instructions.md`, which is the source for the opening section of CODEX-FULL.md, and are no longer meant to be given to an assistant on their own. *Why:* in a second test, an assistant given only the updated AI guide ignored its instruction to ask for the full guide, wrote its own request template, and said it was the guide's. A file without the templates invites that. Old links to AI-GUIDE.md still work, and an assistant given only that page is told to ask for CODEX-FULL.md.
- **README:** don't give an assistant a link or part of the guide, and compare any template it produces with page 4 word for word before sending. *Why:* the same test.

### Added
- **Special-category data (page 4, page 10, AI guide).** An optional paragraph and a second CSV for messages that reveal health, sexuality, religion, political opinions and so on: Discord needs an Article 9(2) condition to keep them, and its own templates offer to remove "sensitive personal data", so the request asks for those to be erased at a minimum. Article 9 is added to the legal reference, marked as an argument that hasn't been decided. *Why:* the guide didn't mention special-category data at all, though many people's DMs contain it.
- **What counts as personal data (pages 1 and 10).** Article 4(1) and *Nowak* (C-434/16): information can relate to you by its content, purpose or effect, so a message stored against your account is generally your personal data even if it doesn't mention your name. *Why:* Discord's templates ask for messages "containing personally identifying information", which is a narrower test than the law's.
- **Another example of objection reasons (page 4):** messages from a past relationship you want to move on from.

### Changed: using the guide with an AI assistant
- **The README now recommends one file, CODEX-FULL.md, uploaded as a file,** with a suggested first message. *Why:* in a test, an assistant given only AI-GUIDE.md followed its questions but then wrote its own request template, because the real templates are on other pages it didn't open. Given CODEX-FULL.md, it used the guide's template.
- **CODEX-FULL.md now starts with a short instruction to AI assistants and a version date** (taken from the newest changelog entry), plus a link to the latest copy. *Why:* so the assistant follows the AI guide from its first answer, and so an old downloaded copy is easy to spot.
- **AI-GUIDE.md:** templates must be used word for word, not rewritten or reconstructed; start with the questions even if the first message is general; and if the assistant only has the AI guide, it should ask for CODEX-FULL.md rather than work from memory. *Why:* the same test.

## 5 November 2026

### Changed: fourth review (script and templates)
- **Helper script: several output files now go in together or not at all.** With `--split`, if one part couldn't be put in place, earlier parts had already replaced the old files. Now the old files are kept aside until every part is in place, and put back if anything fails. Folders given as output names are refused, even with `--force`, and filesystem errors give a plain message instead of a Python traceback. *Why:* a failed run could overwrite an earlier output, contradicting what the documentation promised.
- **Helper script: channel IDs from `channel.json` are checked.** An invalid ID used to go straight into the CSV. Now the script warns and uses the folder name, or stops if that isn't a channel ID either. IDs must also be plain digits 0–9. *Why:* a CSV with a made-up channel ID would look like a successful result.
- **Helper script: `--allow-incomplete` now also covers a channel where no message record can be read.** That channel is left out, with a warning that names it and says the result is incomplete. Without the option, the script still stops. *Why:* the option stopped with an error in this case, which the documentation didn't mention. Seven new tests cover these cases (37 in total).
- **UK Article 12(4) wording on pages 5, 11 and 12.** These templates only had the EU sentence about complaining. Each page now gives UK readers the replacement wording (complaint to Discord under section 164A and to the Information Commissioner). *Why:* only page 4 had been updated for the amended UK Article 12(4).
- **Page 12: the automated-decision question** now asks whether the ban decision was based *solely* on automated processing with legal or similarly significant effects, which is what Article 15(1)(h) covers, and separately how automated tools were used. *Why:* Article 15(1)(h) doesn't cover every decision where an automated tool was involved.
- **Page 12: `--exclude`** is described as leaving out whole channels, with a note on removing individual messages from the CSV by hand. *Why:* the option takes channel IDs, not message IDs.
- **Article 17(3)(b)** is now summarised in full on pages 1 and 10: a legal obligation, or a task carried out in the public interest or in the exercise of official authority. *Why:* the summary left out the second half.
- **Page 4** no longer says the UK version differs in only two ways. *Why:* it also uses the UK complaint routes.

### Added
- **[AI-GUIDE.md](AI-GUIDE.md)**, a page for AI assistants helping someone use the guide: which questions to ask first, which pages fit each situation, and rules to follow. *Why:* the guide is long, and many people will use it with an AI assistant. Without instructions, assistants tend to summarise from memory or overwhelm people with the whole process.
  - Includes rules on protecting the person's data (no uploading the full data package or private conversations), keeping evidence and legal arguments apart, and not claiming to have checked sources they didn't open. *Why:* suggested by an independent review; helping someone shouldn't mean disclosing their conversations again.
- **[CODEX-FULL.md](CODEX-FULL.md)**, the whole guide in one file, and `scripts/build_full.py` to rebuild it. *Why:* AI tools often read only the first page of a link, and one file is easier to upload.
- **"How this guide was made"** section in the README. *Why:* the guide was written with help from AI tools (Claude for research, structure and drafting; ChatGPT for a second legal review and a script audit), and readers should know that, along with how claims were checked and who is responsible for them.
- **This changelog.** *Why:* to keep a record of what changed and why, and so people who followed an older version can see what's different.

### Changed: legal accuracy
- **UK Article 12A** is now described correctly: the month starts from the latest of receiving the request, receiving requested ID information, or a fee being paid, and the clock can pause for clarification only for access requests. *Why:* the earlier wording made it sound like a general pause for any question.
- **UK complaints:** the ICO says you can complain to it at any time, but recommends complaining to the company first, and in most cases will ask you to. Added its three-month window after your last contact with the company. *Why:* the earlier wording said you "need" to complain to the company first, which overstated it.
- **UK section 166** added as the route if the ICO doesn't progress your complaint; Article 78(2) is now marked EU/EEA only. *Why:* 78(2) isn't the UK route.
- **Writing to the DPO** is now described as optional, and the guide says it doesn't restart the deadline on your original request. *Why:* "give it the full month" could be read as having to wait another month.
- **Legal reference introduction** no longer says the article numbers are identical in the GDPR and UK GDPR. *Why:* the UK has since added Article 12A and removed Article 77.
- **Brillen Rottler (C-526/24)** is now noted as an access-request case. *Why:* so it isn't read as a ruling about erasure requests.
- **Legal basis (page 1):** other users' interests now "point to" legitimate interests rather than proving Discord relies on them. *Why:* a fair inference, not a certainty.
- **Compare example (page 6)** now says which packages its figures come from. *Why:* it looked inconsistent with the case study's later figure.

### Changed: templates and consistency (third review)
- **Objections now include your own reasons.** The request templates (pages 4 and 12, and DPO template 3) leave a gap to say briefly why you object, and page 4 explains what to write. *Why:* Article 21(1) requires an objection "on grounds relating to your particular situation"; just writing "I object" doesn't meet that.
- **Article 21's legal-claims alternative** is now included wherever the guide says what Discord must show to keep processing after an objection. *Why:* Discord can also continue where processing is needed to establish, exercise or defend legal claims, not only where it shows compelling legitimate grounds.
- **What Article 12(4) requires is now kept separate** from the extra detail the templates ask for. *Why:* Article 12(4) requires reasons and information about complaining and judicial remedies; a message-by-message explanation is a reasonable request, not a legal requirement.
- **UK templates and legal reference:** Discord must now tell UK users about complaining to it (section 164A) and to the ICO (section 165). *Why:* UK Article 12(4) was amended on 19 June 2026.
- **The EU complaint template** no longer assumes the problem is a missing Article 17(3) exception; it challenges Discord's unexplained decision instead. *Why:* Discord could argue that no Article 17(1) ground applies at all.
- **DPO deadline wording on pages 11 and 12** now matches page 7: escalating doesn't restart the deadline, and the deadline runs from when Discord receives a request, not when you send it. The README's short version now says the DPO step is optional. *Why:* the pages contradicted each other.
- **UK controller on page 4** corrected to Discord Inc., matching page 10 and Discord's current privacy policy. *Why:* page 4 still said Discord Netherlands BV.
- **Smaller accuracy fixes:** a template reply can still be a refusal, even if it's incomplete; comparing packages isn't "the only way" to check deletion; the case study's own-accounts DM has no separate human counterparty, rather than "no third party at all"; the authority you complain to isn't necessarily the lead authority; the ICO's three-month window is its guidance, not a legal time limit; section 166 also covers later three-month periods; a clear access request doesn't need legal wording to count; and the mere possibility of a ban appeal doesn't justify keeping everything connected with a ban. *Why:* each overstated the law or the evidence.
- **Experience report template:** stronger privacy warning (no data packages, CSVs, `--report` or `--remaining` files), two new questions, and an outcome heading that doesn't equate export changes with deletion. *Why:* GitHub issues are public.

### Added: from Discord's own privacy page
- **Discord's "Information About Local Privacy Laws" page** (last updated 29 August 2025) is now cited in four places: its general statement that rights may be limited where a request "would adversely affect other individuals" (page 1, with an explanation of why that isn't an exception in itself); its statement "We do not conduct any automated decision-making" (page 12, for bans that look automated); its postal addresses, as an option when emails go unanswered (page 4); and VeraSafe's contact details for UK users (page 10). *Why:* Discord's own published statements are among the strongest things a person can quote back to it.

### Changed: Discord's two routes for deleting messages
- **Page 1 now quotes Discord's privacy policy** ("if you still have access to the space where you posted it") and its local-laws page (rights can be exercised "through the Discord app directly or by contacting us"), and explains the gap between them: the app only deletes one message at a time where you can still open the space, while requests only delete where you can't. Neither offers bulk erasure where most messages are. *Why:* Discord's own documents show the gap more clearly than any argument.
- **"Discord doesn't publish it" is now more precise.** The privacy policy ties *self-deletion* to having access; nothing published says erasure *requests* exclude accessible spaces. The complaint template says the same. *Why:* the earlier wording could be challenged by pointing at the privacy policy.

### Added: honest routes only
- **FAQ and AI guide:** don't claim to live somewhere you don't. *Why:* it's been suggested in community threads as a workaround for people outside Europe. It can't lead to a complaint, it's a misrepresentation that could get an account banned, and it gives Discord a reason to tighten checks for everyone. The guide's aim is to make workarounds unnecessary, not to rely on them.

### Changed: what Discord's privacy policy says about legal bases
- **Page 1 now notes that the privacy policy's list of legitimate interests doesn't mention keeping messages for other users**, while it does list storing messages "as you direct" under contract, and explains that Article 13(1)(d) requires a company to name the legitimate interests it relies on. *Why:* Discord's replies cite other users' legitimate interests, but its policy doesn't; checked against the policy effective 29 September 2025.
- **Page 12 sets Discord's "We do not conduct any automated decision-making" beside its privacy policy's description of automated systems that "take action against prohibited content or conduct"**, without claiming they contradict each other. *Why:* useful for people whose bans look automated.

### Changed: help for people outside the EU, EEA and UK
- **The FAQ answer for people outside Europe** now explains why European authorities generally can't help, points to the countries listed on Discord's local-laws page, gives the Korean example from Undiscord #429, and quotes Discord's privacy policy saying users should have "at least the same basic ability to shape their experience no matter where they are in the world". *Why:* people outside Europe were being told only that the guide doesn't cover them.
- **The FAQ answer on analytics data** quotes Discord's Privacy Hub ("anonymize it, aggregate it, or delete it" when no longer needed), and now says the legal basis comes from Articles 13 and 14, not Article 15. *Why:* a public statement worth asking Discord about, and a consistency fix.

### Changed: helper script
- **Output is written to a temporary file first** and only put in place once the whole run succeeds. *Why:* a run that failed halfway could leave a partial CSV that looked complete, or replace an earlier file with an incomplete one.
- **Unreadable message records now stop the run** instead of being skipped with a warning; `--allow-incomplete` continues knowingly and says so. *Why:* an erasure request or comparison built from an incomplete export shouldn't look finished.
- **Other fixes:** CSV headers with spaces are read correctly; the `--only`/`--exclude` lists can't be overwritten; unrecognised message files and folders with messages but no channel ID are errors; other unrecognised folders get a warning; unreadable folders and corrupt ZIPs give a clean error. *Why:* all found in an independent code review.
- `--split` is now described as messages per file, plus the header. Tests increased from 21 to 30.
- **Checked by hand on real data:** run on the author's February and September 2026 data packages, it gave the same figures as the previous version (762,269 and 640,314 messages; 122,016 no longer in the export), with no warnings. *Why:* tests on mock packages can't cover every real export, so the stricter checks were confirmed not to reject real data.

---

## 4 November 2026

### Added
- **"Keep my account" wording** in every message-erasure request template, a checklist item, a tip against "delete all my personal data" wording, and an FAQ entry ("Will an erasure request delete my account?"). *Why:* a user reported a support agent deleting their whole account partway through a message request, without being asked.
- **"Keep it about Discord, not its staff"** note in the README and the complaints page. *Why:* some people in community threads have targeted individual employees. That hurts real people, can be unlawful, and distracts from complaints that work.
- **ishnz's bulk_deletion_helper** as Option B on the Build the CSV page. *Why:* it's the tool linked in the No Text To Speech video and the one used for the requests behind this guide.
- **Credits** for No Text To Speech's video, the Undiscord discussion #429, ishnz and the Discordomicon. *Why:* the guide builds on their work.

---

## 3 November 2026

### Added
- **"Which erasure ground applies?"** on page 1: how the ground for erasure depends on the legal basis Discord relies on (contract or legitimate interests). Templates now ask Discord to state its legal basis for anything it keeps. *Why:* Discord's documents point both ways, and "I wrote it" isn't a ground in itself.
- **Make each request about your own data, for your own reasons** (FAQ, README, legal reference). *Why:* the CJEU's Brillen Rottler judgment held that a request made with abusive intent can be refused.
- **Proving it's your account** (page 12): no ID by default, and better ways to show ownership. *Why:* sending ID documents by default isn't required and adds risk.
- **Deleted messages and the data package:** a message you delete yourself isn't in the package, even though Discord's retention page says some public posts are kept for a period. *Why:* people assumed the package shows everything Discord holds.
- **Account status** field in the experience report template. *Why:* results differ for active, banned and deleted accounts.

### Changed
- **Page 12 renamed and rewritten as "Deleted or banned accounts"**, with access and erasure templates for both. *Why:* people with deleted accounts had no clear route.
- **UK law updates:** the June 2026 changes (section 164A complaints to the company, section 165 complaints to the ICO, Article 77 removed), Discord Inc. as the UK controller, and Article 12A. *Why:* UK law changed after the guide was first drafted.
- **Legal wording softened or corrected** after an independent review, including: Article 12(4) requires reasons and a complaint notice, not article numbers; Article 15 doesn't itself cover the legal basis (that's Articles 13 and 14); the EDPB-commissioned case digest isn't an official EDPB position. *Why:* to avoid overstating the law.
- **Helper script rewritten:** compares channel-and-message pairs, stops with an error on files it can't read, won't overwrite the package or existing files without `--force`, and has tests. Checked against real data packages. *Why:* an independent audit found it could miscount or overwrite files.
- **Case study heading** changed from "The test that shows the rule" to "The case that shows the rule". *Why:* requests are made for their own purpose, not as tests.

---

## 2 November 2026

- **First published.**
