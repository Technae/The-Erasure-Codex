# 8. FAQ

[← Deadlines and complaints](07-deadlines-and-complaints.md) · [Contents](../README.md) · [Next: Case study →](09-case-study.md)

**Can't I just use a script to delete my messages myself?**
Tools that automate your account (often called self-bots) exist, but Discord doesn't allow them. Its help article on [automated user accounts](https://support.discord.com/hc/articles/115002192352) says automating a normal user account "is forbidden, and can result in an account termination if found". [Undiscord](https://github.com/victornpb/undiscord)'s own README warns that using it could get your account terminated. The GDPR route puts the work on Discord, which is where the law puts it.

**What if the script adds delays so it looks like a person?**
A delay might make it less likely to be noticed, but it doesn't make it allowed: the rule is about automating your account at all, not about speed. Three more things to weigh:
- **A ban makes things worse.** Your messages stay where they are, and you lose the ability to delete anything yourself.
- **Scripts can't reach spaces you've left.** A script acting as your account can only do what you can do in the app, so it can't touch servers or group chats you've already left, which is often where most of your old messages are. Only a request reaches those.
- **The request route has no ban risk.** Exercising your legal rights isn't against Discord's rules.

**Will an erasure request delete my account?**
It shouldn't. A request under Article 17 covers what you ask for and nothing more, so ask for your messages, not "all your personal data", and say plainly that you want to keep your account. The templates in this guide include that line. It matters because at least one user has reported an agent deleting their whole account partway through a message request without being asked, which also left them unable to follow up. If it happens to you, reply in the same thread straight away, point to the line in your request, and include it in any complaint.

**Isn't erasure all or nothing?**
No. Article 17(1) gives you the right to erasure of "personal data concerning him or her" where one of its grounds applies. Nothing in it says you must ask for everything, or close your account. Each ground works item by item: whether particular messages are "no longer necessary" (17(1)(a)), or whether your objection, made "on grounds relating to [your] particular situation", outweighs Discord's reasons for keeping particular messages (Article 21(1) and 17(1)(c)). Recital 69 describes the objection right as covering "any personal data relating to his or her particular situation".

Regulators handle erasure this way in practice. An EDPB-commissioned digest of real decisions ([page 10](10-legal-reference.md#decisions-and-guidance-worth-knowing)) describes a request to remove over 100 web links that was granted for twelve of them. It says that where some data may be kept, everything not needed must still be deleted, and it lists as failings a company that erased only part of what it should have and one that just marked data as unusable. The best-known erasure case, *Google Spain* ([C-131/12](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:62012CJ0131), 2014), was about removing particular search results, not everything about the person. That was a search engine, under the GDPR's predecessor, but the principle is the same. Discord itself erases subsets: its CSV process deletes the messages you list in spaces you've left, without touching your account. Even guides written for companies say the same: one compliance provider tells businesses that the answer to an erasure request "is rarely 'delete everything' or 'delete nothing'. Usually it is: delete part and retain part with a valid reason," and that this must be communicated clearly ([GDPRWise](https://gdprwise.eu/en/kennisbank/rechten-en-verzoeken/right-to-erasure/), a compliance software company, not an authority).

The Dutch data protection authority's own sample erasure letter works the same way: it asks you to fill in which personal data you want erased ([Voorbeeldbrief verwijdering](https://autoriteitpersoonsgegevens.nl/nl/zelf-doen/voorbeeldbrieven), in Dutch).

**No court has yet ruled on erasing selected messages on a chat platform.** You don't need such a ruling: the right comes from the wording of Article 17 itself, and regulators already apply erasure to specific items rather than all or nothing.

**Does deleting my account delete my messages?**
No. As a moderator of r/discordapp has put it, "At no stage in the account deletion process does Discord go and delete all of your messages, or even just the DMs" ([thread](https://www.reddit.com/r/discordapp/comments/1y6hv6k/)). Discord says it anonymises them: your username is replaced with "Deleted User", and your email and IP addresses are removed. The messages stay. Whether that makes them anonymous in the GDPR's sense is the next question. Make your erasure request, and check the result, **before** you delete your account. Once your account is deleted or pending deletion, you can't make requests through it. You can still make them by email (see [Deleted or banned accounts](12-banned-accounts.md)), but it's harder.

**Isn't "Deleted User" anonymous?**
Not in the GDPR's sense, as far as anyone outside Discord can tell. Data is anonymous only if nobody can identify the person using "all the means reasonably likely to be used", whether by the company itself "or by another person" (Recital 26). Data that could still be attributed to someone with extra information is *pseudonymised*, and Recital 26 says it "should be considered to be information on an identifiable natural person". It's still personal data.

What deletion changes, as the r/discordapp [FAQ](https://www.reddit.com/r/discordapp/wiki/faq/) and moderator describe it:
- **The account itself is renamed** `deleted_user_` followed by letters and numbers, **but keeps its original user ID.** Copying the ID from the DM list still gives that original ID.
- **Each message's author is switched** to one shared placeholder account called "Deleted User".

So only the name shown on each message changes. The subreddit's FAQ calls the messages "anonymised", which describes what you see, not the legal test. Why it's at best pseudonymisation:
- **In a one-to-one DM, every message you didn't send is from the other person.** The placeholder doesn't hide who that is, from Discord or from the person you talked to.
- **Discord keeps the original account,** according to that description. That alone doesn't prove Discord can still link each "Deleted User" message to it: only Discord knows what it kept. But it's for Discord to show that it can't (below). Pseudonymised data stays personal data for a company that still holds the information needed to re-identify it ([EDPS v SRB](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:62023CJ0413), C-413/23 P, 2025, paragraph 76). And data a company makes available to people who can identify the person is personal data for them, and indirectly for the company ([C-319/22](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:62022CJ0319), 2023, paragraph 49; *EDPS v SRB*, paragraph 84). Your DM partner knows who "Deleted User" is.
- **What you wrote points to you.** The Court of Justice has said that personal opinions or views, "as an expression of a person's thinking, are necessarily closely linked to that person" (*EDPS v SRB*, paragraphs 58–59). Small details add up too: what you wrote about, who you talked to, when, and what you've written elsewhere. Researchers showed this in 2008, when they identified people in Netflix's "anonymised" movie ratings by matching a handful of ratings and dates against public reviews on IMDb ([Narayanan and Shmatikov](https://arxiv.org/abs/cs/0610105), IEEE Symposium on Security and Privacy 2008). Writing style alone can identify an author too (WP216, below, page 31).
- **It fails the regulators' own tests.** The EU regulators' 2014 opinion on anonymisation ([WP216](https://ec.europa.eu/justice/article-29/documentation/opinion-recommendation/files/2014/wp216_en.pdf)) asks whether a person can still be singled out, whether records about them can be linked, and whether anything about them can be inferred. It says "pseudonymisation is not a method of anonymisation" and rates it as failing all three. One shared placeholder doesn't stop anyone linking the messages in a DM: the conversation itself links them. The European Commission uses the same strict standard elsewhere: its standard contractual clauses define anonymising as making the data such that the person "is no longer identifiable by anyone", in a process that is "irreversible" ([Decision 2021/914](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32021D0914), Annex, Clause 8.4, footnote 2).

**What erasure means.** The EDPB describes erasure as making it impossible to perceive the information: "it must no longer be possible for anyone to perceive the information in question without disproportionate effort" ([Guidelines 03/2022](10-legal-reference.md#decisions-and-guidance-worth-knowing), paragraph 160). It also says that data a platform keeps under an exception "should not be publicly visible for other users" (paragraph 163). Messages shown under "Deleted User" are still visible.

**It's for Discord to show, not for you to disprove.** A company must be able to *demonstrate* that it complies (Article 24(1); Article 5(2) for the principles, including keeping data in identifiable form no longer than necessary), including that its measures actually work (Recital 74). If Discord says relabelling counts as erasing, it has to show that nobody can restore the link without disproportionate effort. That's the standard the Austrian data protection authority applied in 2018. There, the company overwrote the customer's record, merged it so the history couldn't be rebuilt, removed the links in its logs, and proved it with screenshots ([DSB-D123.270/0009-DSB/2018](https://www.ris.bka.gv.at/Dokumente/Dsk/DSBT_20181205_DSB_D123_270_0009_DSB_2018_00/DSBT_20181205_DSB_D123_270_0009_DSB_2018_00.pdf), in German). The EDPB's February 2026 report on erasure also criticises relying on weak anonymisation instead of deleting.

**What Discord might say:** *EDPS v SRB* also says pseudonymised data isn't personal data "in all cases and for every person" (paragraph 86). It can stop being personal for someone who receives it and genuinely can't identify anyone, even by cross-checking with other information (paragraph 77). That's unlikely to help Discord: it keeps the original account, so unless it shows that it can no longer link your messages to it, they're still personal data for Discord. And the people you talked to can usually identify you anyway. (*EDPS v SRB* was decided under the EU institutions' version of the GDPR, which uses the same definitions.)

**Doesn't Article 11 mean Discord can't act after I delete my account?**
Article 11 is the rule a company would point to. If it no longer needs to identify you, it doesn't have to keep or collect extra information just to comply with the GDPR, and if it can *demonstrate* that it can't identify you, your rights under Articles 15 to 20 don't apply. But:
- **It doesn't help Discord if it can still make the link.** Article 11 means Discord needn't keep or collect extra information just to identify you. But according to the r/discordapp description above, the original account is kept behind "Deleted User". If Discord still holds a usable link between that account and your messages, it can't simply say it's unable to identify you.
- **Discord has to demonstrate it,** not just say it. Until it does, it can't refuse your request (Article 12(2)).
- **You can bring your rights back** by giving Discord information that identifies you (Article 11(2)), and it "should not refuse to take additional information provided by the data subject" (Recital 57). Your user ID, the account's registered email address and Discord's emails to it all help ([page 12](12-banned-accounts.md#deleted-accounts-can-discord-still-identify-you)).
- **Ask before you delete.** Recital 57 counts logging in with your own credentials as a way of identifying you. While you can still log in, who you are isn't in question. Save your user ID and a data package first.

**What about DMs with people who've deleted their accounts?**
You can usually still open them, so under Discord's "access" rule they tend to be kept. But nobody else is left to benefit from keeping them, which makes "other users have a legitimate interest" hard to apply. Point that out in your follow-up, and list those channel IDs separately.

**I want to help change how Discord handles this. Can I make a request for that reason?**
Make each request about **your own data, for your own reasons**: you want your messages erased, or you want to know what Discord holds about you. Those are the purposes the rights exist for. In 2026 the EU's Court of Justice held that a company can refuse even a first request if it shows the request was made with abusive intent rather than to protect the person's rights (Brillen Rottler, C-526/24). That case was about an access request, not erasure, but the principle is worth keeping in mind. A real request about your own messages is nothing like that. So keep requests to your own data, ask for what you actually want, and don't send requests just to test Discord or to build a case. If you later share your result, that helps other people know their options, but it should be a side effect, not the reason for the request.

**Does my data package include messages I deleted?**
No. Discord's [data package article](https://support.discord.com/hc/en-us/articles/360004957991) says a message you delete is "no longer stored in Discord" and won't be in your package. But Discord's [retention article](https://support.discord.com/hc/en-us/articles/5431812448791) says some public posts may be kept for 180 days to two years after deletion. If Discord still holds any deleted messages, your package won't show them. To ask about them, use item 1(e) of the [general access request](11-templates.md#access-request-everything-discord-holds-about-you-general-dsar).

**Can Discord actually be fined in the EU?**
Yes. In 2022 France's regulator, the CNIL, fined Discord Inc. €800,000. The breaches included having no written data retention policy and not telling users clearly enough how long their data is kept (decision SAN-2022-020, also summarised by the [EDPB](https://www.edpb.europa.eu/news/national-news/2023/french-sa-fines-discord-eur-800000_en)). Discord Inc. is the US company, so being based outside the EU didn't stop the fine. Discord's privacy policy now names **Discord Netherlands BV**, in the Netherlands, as the data controller for users in the EEA. A complaint won't necessarily lead to a fine: authorities can also order a company to comply. But "Discord is American, so the GDPR can't touch it" isn't true.

**Will Discord ban me for making a request?**
Exercising your legal rights isn't against Discord's rules, and we know of no case where a request led to a ban.

**Do I have to leave servers first?**
No. The law doesn't require it. In practice, leaving is what currently gets messages deleted. See [Step 1](01-how-it-works.md) for what leaving costs you.

**What about servers I own?**
You can delete channels, or the whole server, yourself. That removes everyone's messages, not just yours, so warn other members first. For servers you own but want to keep, include those channels in your CSV like any other.

**Do bots that log messages keep copies?**
Some servers use moderation bots, such as Dyno, that copy edited and deleted messages into a log channel. Discord's erasure only covers what Discord holds, so it doesn't reach those copies. Discord's own guidance for moderators says that with public logs, "additional messages and usernames may be visible even if the original messages are later deleted by their authors" ([Transparency in Moderation](https://discord.com/safety/transparency-in-moderation)). If a server you were in used a logging bot, ask its owner or moderators to remove your messages from the logs. The bot's developer may also keep copies on its own servers, and may be a controller in its own right. If so, you can send it your own access or erasure request: its privacy policy should say where. When Discord erases data under Article 17(1), Article 19 also requires it to tell each recipient it disclosed the data to, unless that's impossible or involves disproportionate effort, and to tell you who they are if you ask. Whether a logging bot counts as such a recipient depends on the facts, and being told isn't the same as deleting a copy, so ask the server and the bot's developer too.

**My messages were in a server that appears on the web. What happens to them?**
Public channels in Discord's Discoverable servers can appear on the web in two ways ([Discoverable Content on the Web](https://support.discord.com/hc/en-us/articles/44302319454359), checked 15 December 2026):
- **Channel Summaries** (since 16 November 2026): automated summaries of conversations on the server's web page, without usernames. There's "currently no dedicated Channel Summaries opt-out". Turning off **Use data to improve Discord** (User Settings → Data & Privacy) keeps your messages out of summaries from then on.
- **Channel Messages** (rolling out from mid-December 2026): individual messages that can be found in web search, without usernames or avatars. The setting is **Show my message content from Discoverable channels on web pages**, in the same place. It's off by default in the EU, the EEA and the UK, and can't be turned on in the teen age group.

Both work only for what you send from then on. Discord says turning the setting off "is not a bulk "remove my history" action": messages sent while it was on can still appear, and its answer is to delete them one at a time. Leaving out your username doesn't make a message anonymous either: what you wrote can still point to you (see "Isn't 'Deleted User' anonymous?").

If your messages were shown this way, include them in your erasure request and ask Discord to tell search engines and anyone else it shared them with that you've asked for erasure. Where a company has made your data public, Article 17(2) requires it to take reasonable steps to do that. Search engines may keep copies for a while.

**Won't erasure let abusers destroy evidence?**
Not in the way people fear. Erasure only ever covers your own messages, never anyone else's. Reporting something doesn't automatically exempt it from erasure, but Discord can keep particular records where a legal obligation requires it, or where they're necessary to establish, exercise or defend legal claims (Article 17(3)), or where it can show another valid reason to keep them. If someone is harassing you:
- **report them in the app first,** so Discord has a record and can act;
- **save your own evidence early:** screenshots with dates, and your own data package;
- **contact the police** if it's a crime; they can ask Discord to preserve data.

Discord's own way of keeping evidence for the police is targeted, not keep-everything: its 2026 [Transparency Report](https://discord.com/safety-transparency-reports) says it preserves information when law enforcement asks, for 90 days, extended by another 90 on request. A specific hold like that is different from keeping every message for ever.

Today, an abuser doesn't need an erasure request anyway: deleting their account already hides their name from their messages.

**Will erasure remove call logs and other system messages?**
Probably not. Messages such as "started a call that lasted 2 hours" are stored as messages from you, each with its own message ID, but you can't delete them yourself: the menu has no delete option, even for calls you started. Discord has told at least one user that system messages "like call logs, are tied to core functionality and cannot be individually deleted" and "are not stored as typical user-generated content". So expect them to stay after an erasure request, including in group chats you've left. They still record when you called and for how long, which is personal data. If that matters to you, ask Discord in your request which legal basis it relies on to keep them, and for how long. "Tied to core functionality" isn't one of the exceptions in Article 17(3).

**Does this cover other people's messages to me?**
Mostly not. This guide's CSV process covers messages you sent. You can't ask for someone else's messages to be erased just because they were sent to you. But a message written by someone else can contain personal data about *you*, for example your name, address or photo. You can ask for that to be erased, subject to the same Article 17 conditions and the rights of the person who wrote it.

**Discord asked me for ID. Should I send it?**
Article 12(6) lets a company ask for more information if it has *reasonable doubts* about who you are. If you're writing from your account's registered email, that's normally enough. Ask why they doubt it before sending any documents. An EDPB-commissioned case digest on erasure says that requiring a copy of a national ID card by default isn't acceptable. There are better ways to show the account is yours, and what to do if Discord insists: see [Proving it's your account](12-banned-accounts.md#proving-its-your-account).

**My data package seems to be missing messages.**
Others have reported the same. Note what seems to be missing and how you know (for example, a message you can see in the app that isn't in the package), and mention it in your follow-up. You also have a right of access under Article 15 to a complete copy of your data ([general access request](11-templates.md#access-request-everything-discord-holds-about-you-general-dsar)).

**Can I ask about the other data in my package?**
Yes. The `Activity` folders can contain years of analytics events with device, network and location details. You can ask what it's used for and how long it's kept (Article 15), and on what legal basis (which Discord should state under Articles 13 and 14), object to it (Article 21), and ask for it to be erased (Article 17). Discord's [Privacy Hub](https://discord.com/safety-privacy) says that when your data is no longer needed, Discord will "anonymize it, aggregate it, or delete it". If you find analytics events from many years ago, that's a fair question to put to Discord.

The settings in **User Settings → Data & Privacy** limit how Discord uses this data, not whether it's collected. Discord's help article on "Use data to improve Discord" says that when you turn it off, "the signals associated with your use of Discord continue to be sent", and that "if you'd like to further assert your right to object", you should email privacy@discord.com ([Data Used to Improve Discord](https://support.discord.com/hc/en-us/articles/21864805694999)). A setting isn't a formal objection: France's regulator accepted Discord's argument that the toggle isn't an Article 21 objection, and that the proper route is a request giving reasons (CNIL, SAN-2022-020, paragraphs 52–53). If you want this processing to stop, use the optional objection paragraph in the [request template](04-send-the-request.md).

**Ads and Quests:** Discord says it may use "data about you that we may receive from advertisers and third-party data providers" to choose sponsored content, and that its toggles "support an opt out for residents of certain U.S. states" ([Data Used for Sponsored Content](https://support.discord.com/hc/en-us/articles/22225542459415)). In the EU, EEA and UK you have a stronger right. To the extent Discord uses your personal data to choose or personalise sponsored content, including Quests, that's likely to count as processing for direct marketing: you can object to it at any time, without giving reasons, and the company must then stop processing your data for it (Article 21(2) and (3)). Some Quests are shown by context, such as the server you're in, rather than personalised, so an objection may not stop all of them. Add this to your request, or send it on its own (UK users: write "UK GDPR"):

```
I object under Article 21(2) GDPR to any processing of my personal data
for direct marketing, including profiling related to it, such as
personalised sponsored content and Quests. Under Article 21(3), please
stop processing my personal data for these purposes and confirm in
writing that you have done so.
```

If Discord replies that it doesn't use your data for direct marketing, ask it to confirm that in writing.

**How long does all this take?**
Building and sending the request takes an hour or two. Expect a few weeks of back and forth with Discord, a month or so between data packages, and months if you complain to a regulator.

**My account is deleted or banned. Can I still do this?**
Yes. Deletion or a ban doesn't end your GDPR rights. You can ask for your data and for your ordinary messages to be erased by email. If you're banned, erasure isn't an appeal, and the two can conflict. See [Deleted or banned accounts](12-banned-accounts.md).

**I'm locked out by two-factor authentication. Can I still make a request?**
Yes, but not through the app, and it won't get you back in. Discord says that if you don't have your backup codes, it "is unable to remove MFA or issue you new backup codes" ([Discord's help article](https://support.discord.com/hc/en-us/articles/115001221072)). Your GDPR rights don't depend on being able to log in. Email privacy@discord.com from the address registered to the account, and include your username and user ID if you have them. Discord can ask for more only if it has reasonable doubts about who you are (Article 12(6)), and requiring an ID document by default isn't acceptable ([Proving it's your account](12-banned-accounts.md#proving-its-your-account)). We haven't yet seen how Discord handles a request like this. If you try it, an [experience report](https://github.com/Technae/The-Erasure-Codex/issues/new/choose) helps others.

**I'm not in the EU, EEA or UK.**
This guide uses where you live as the practical test, not your citizenship (the GDPR's own rules on territorial scope, in Article 3, are broader, so unusual cases may differ): Discord's EEA company covers users who live in the EEA, whatever their nationality, and an EU citizen living elsewhere is generally treated as a user of Discord Inc.

This guide only covers the GDPR and UK GDPR, and European data protection authorities generally can't help you: Discord's EU company only covers EEA users, and everyone else falls under Discord Inc. and their own country's law. But you may still have rights. Discord's [Information About Local Privacy Laws](https://discord.com/terms/local-laws) page has sections for users in Brazil, Canada, the Republic of Korea and certain US states, including California. If you're in one of those places, start there, and look for your own country's privacy regulator. One user in Korea got most of their messages deleted after complaining to the Korean regulator ([Undiscord #429](https://github.com/victornpb/undiscord/discussions/429)).

Wherever you live, Discord's own [privacy policy](https://discord.com/privacy) says that "while local laws may require different things", its users should have "at least the same basic ability to shape their experience no matter where they are in the world". That's worth quoting if you ask Discord to delete your messages from outside the EU.

**Switzerland:** Discord's local privacy laws page groups Swiss users with the EEA and UK, but Switzerland isn't in either. Swiss data protection law (the Federal Act on Data Protection) has its own rights, and its own authority, the Federal Data Protection and Information Commissioner (FDPIC). This guide doesn't cover it.

**Don't claim to live somewhere you don't.** It can't lead to a complaint, because you can only complain to the authority where you actually live, work or were affected. It's a misrepresentation that could get your account banned, and it gives Discord a reason to demand proof of residence from everyone, which makes things harder for the people who do have these rights. Like self-bots, it might sometimes work, but this guide sticks to routes that are lawful and honest.

**I can't help with other countries.** I only know the EU, EEA and UK rules, so I can't advise on requests elsewhere, and I won't be able to answer questions about them. If you know another country's rules well, consider contributing a section.

**Is any of this legal advice?**
No. It's what users have learned from their own requests. For anything important, get advice from a lawyer or a data protection organisation.

[← Deadlines and complaints](07-deadlines-and-complaints.md) · [Contents](../README.md) · [Next: Case study →](09-case-study.md)
