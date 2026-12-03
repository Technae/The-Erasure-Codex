# 8. FAQ

[← Deadlines and complaints](07-deadlines-and-complaints.md) · [Contents](../README.md) · [Next: Case study →](09-case-study.md)

**Can't I just use a script to delete my messages myself?**
Tools that automate your account (often called self-bots) exist, but Discord's terms don't allow automating user accounts, and Discord can terminate accounts for it. [Undiscord](https://github.com/victornpb/undiscord)'s own README warns that using it could get your account terminated. The GDPR route puts the work on Discord, which is where the law puts it.

**Will an erasure request delete my account?**
It shouldn't. A request under Article 17 covers what you ask for and nothing more, so ask for your messages, not "all your personal data", and say plainly that you want to keep your account. The templates in this guide include that line. It matters because at least one user has reported an agent deleting their whole account partway through a message request without being asked, which also left them unable to follow up. If it happens to you, reply in the same thread straight away, point to the line in your request, and include it in any complaint.

**Does deleting my account delete my messages?**
No. Discord says it anonymises them: your username is replaced with "Deleted User", and your email and IP addresses are removed. The messages stay. If they can still be linked to you, they're still your personal data ([page 12](12-banned-accounts.md#deleted-accounts-can-discord-still-identify-you)), and the EDPB's February 2026 report on erasure criticises relying on weak anonymisation instead of deletion. Anonymising can count as erasing, but only if nobody, the company included, can restore the link to you without disproportionate effort, and the company should be able to show how it did it ([Austrian data protection authority, 2018](https://www.ris.bka.gv.at/Dokumente/Dsk/DSBT_20181205_DSB_D123_270_0009_DSB_2018_00/DSBT_20181205_DSB_D123_270_0009_DSB_2018_00.pdf)). Removing a name is rarely enough on its own, because small details add up: what you wrote about, who you talked to, when, and what you've written elsewhere can together point to you. In a DM with one other person, they know exactly who "Deleted User" is. Researchers showed the same effect in 2008, when they identified people in Netflix's "anonymised" dataset of movie ratings by matching a handful of ratings and dates against public reviews on IMDb ([Narayanan and Shmatikov](https://arxiv.org/abs/cs/0610105), IEEE Symposium on Security and Privacy 2008). Make your erasure request, and check the result, **before** you delete your account. Once your account is deleted or pending deletion, you can't make requests through it. You can still make them by email (see [Deleted or banned accounts](12-banned-accounts.md)), but it's harder.

**What about DMs with people who've deleted their accounts?**
You can usually still open them, so under Discord's "access" rule they tend to be kept. But nobody else is left to benefit from keeping them, which makes "other users have a legitimate interest" hard to apply. Point that out in your follow-up, and list those channel IDs separately.

**I want to help change how Discord handles this. Can I make a request for that reason?**
Make each request about **your own data, for your own reasons**: you want your messages erased, or you want to know what Discord holds about you. Those are the purposes the rights exist for. In 2026 the EU's Court of Justice held that a company can refuse even a first request if it shows the request was made with abusive intent rather than to protect the person's rights (Brillen Rottler, C-526/24). That case was about an access request, not erasure, but the principle is worth keeping in mind. A real request about your own messages is nothing like that. So keep requests to your own data, ask for what you actually want, and don't send requests just to test Discord or to build a case. If you later share your result, that helps other people know their options, but it should be a side effect, not the reason for the request.

**Does my data package include messages I deleted?**
No. Discord's [data package article](https://support.discord.com/hc/en-us/articles/360004957991) says a message you delete is "no longer stored in Discord" and won't be in your package. But Discord's [retention article](https://support.discord.com/hc/en-us/articles/5431812448791) says some public posts may be kept for 180 days to two years after deletion. If Discord still holds any deleted messages, your package won't show them. To ask about them, use item 1(e) of the [general access request](11-templates.md#access-request-everything-discord-holds-about-you-general-dsar).

**Will Discord ban me for making a request?**
Exercising your legal rights isn't against Discord's rules, and we know of no case where a request led to a ban.

**Do I have to leave servers first?**
No. The law doesn't require it. In practice, leaving is what currently gets messages deleted. See [Step 1](01-how-it-works.md) for what leaving costs you.

**What about servers I own?**
You can delete channels, or the whole server, yourself. That removes everyone's messages, not just yours, so warn other members first. For servers you own but want to keep, include those channels in your CSV like any other.

**Do bots that log messages keep copies?**
Some servers use moderation bots, such as Dyno, that copy edited and deleted messages into a log channel. Discord's erasure only covers what Discord holds, so it doesn't reach those copies. If a server you were in used a logging bot, ask its owner or moderators to remove your messages from the logs.

**My messages were in a server that appears in web search. What happens to copies there?**
Discord lets some public servers show their messages in web search results (off by default in the EU). If yours were among them, ask Discord in your erasure request to tell search engines and anyone else it shared them with that you've asked for erasure. Where a company has made your data public, Article 17(2) requires it to take reasonable steps to do that. Search engines may keep copies for a while, and deleting a message yourself still only works one at a time.

**Won't erasure let abusers destroy evidence?**
Not in the way people fear. Erasure only ever covers your own messages, never anyone else's. Discord can keep content that has been reported, or that's needed for an investigation or a legal claim (Article 17(3)). If someone is harassing you:
- **report them in the app first,** so Discord keeps what it needs;
- **save your own evidence early:** screenshots with dates, and your own data package;
- **contact the police** if it's a crime; they can ask Discord to preserve data.

Today, an abuser doesn't need an erasure request anyway: deleting their account already hides their name from their messages.

**Does this cover other people's messages to me?**
Mostly not. This guide's CSV process covers messages you sent. You can't ask for someone else's messages to be erased just because they were sent to you. But a message written by someone else can contain personal data about *you*, for example your name, address or photo. You can ask for that to be erased, subject to the same Article 17 conditions and the rights of the person who wrote it.

**Discord asked me for ID. Should I send it?**
Article 12(6) lets a company ask for more information if it has *reasonable doubts* about who you are. If you're writing from your account's registered email, that's normally enough. Ask why they doubt it before sending any documents. An EDPB-commissioned case digest on erasure says that requiring a copy of a national ID card by default isn't acceptable. There are better ways to show the account is yours, and what to do if Discord insists: see [Proving it's your account](12-banned-accounts.md#proving-its-your-account).

**My data package seems to be missing messages.**
Others have reported the same. Note what seems to be missing and how you know (for example, a message you can see in the app that isn't in the package), and mention it in your follow-up. You also have a right of access under Article 15 to a complete copy of your data ([general access request](11-templates.md#access-request-everything-discord-holds-about-you-general-dsar)).

**Can I ask about the other data in my package?**
Yes. The `Activity` folders can contain years of analytics events with device, network and location details. You can ask what it's used for and how long it's kept (Article 15), and on what legal basis (which Discord should state under Articles 13 and 14), object to it (Article 21), and ask for it to be erased (Article 17). Discord's [Privacy Hub](https://discord.com/safety-privacy) says that when your data is no longer needed, Discord will "anonymize it, aggregate it, or delete it". If you find analytics events from many years ago, that's a fair question to put to Discord. You can also limit future collection in **User Settings → Data & Privacy**.

**How long does all this take?**
Building and sending the request takes an hour or two. Expect a few weeks of back and forth with Discord, a month or so between data packages, and months if you complain to a regulator.

**My account is deleted or banned. Can I still do this?**
Yes. Deletion or a ban doesn't end your GDPR rights. You can ask for your data and for your ordinary messages to be erased by email. If you're banned, erasure isn't an appeal, and the two can conflict. See [Deleted or banned accounts](12-banned-accounts.md).

**I'm not in the EU, EEA or UK.**
In practice it's where you live that matters, not your citizenship: Discord's EEA company covers users who live in the EEA, whatever their nationality, and an EU citizen living elsewhere is generally treated as a user of Discord Inc.

This guide only covers the GDPR and UK GDPR, and European data protection authorities generally can't help you: Discord's EU company only covers EEA users, and everyone else falls under Discord Inc. and their own country's law. But you may still have rights. Discord's [Information About Local Privacy Laws](https://discord.com/terms/local-laws) page has sections for users in Brazil, Canada, the Republic of Korea and certain US states, including California. If you're in one of those places, start there, and look for your own country's privacy regulator. One user in Korea got most of their messages deleted after complaining to the Korean regulator ([Undiscord #429](https://github.com/victornpb/undiscord/discussions/429)).

Wherever you live, Discord's own [privacy policy](https://discord.com/privacy) says that "while local laws may require different things", its users should have "at least the same basic ability to shape their experience no matter where they are in the world". That's worth quoting if you ask Discord to delete your messages from outside the EU.

**Switzerland:** Discord's local privacy laws page groups Swiss users with the EEA and UK, but Switzerland isn't in either. Swiss data protection law (the Federal Act on Data Protection) has its own rights, and its own authority, the Federal Data Protection and Information Commissioner (FDPIC). This guide doesn't cover it.

**Don't claim to live somewhere you don't.** It can't lead to a complaint, because you can only complain to the authority where you actually live, work or were affected. It's a misrepresentation that could get your account banned, and it gives Discord a reason to demand proof of residence from everyone, which makes things harder for the people who do have these rights. Like self-bots, it might sometimes work, but this guide sticks to routes that are lawful and honest.

**I can't help with other countries.** I only know the EU, EEA and UK rules, so I can't advise on requests elsewhere, and I won't be able to answer questions about them. If you know another country's rules well, consider contributing a section.

**Is any of this legal advice?**
No. It's what users have learned from their own requests. For anything important, get advice from a lawyer or a data protection organisation.

[← Deadlines and complaints](07-deadlines-and-complaints.md) · [Contents](../README.md) · [Next: Case study →](09-case-study.md)
