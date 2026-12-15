# 1. How it works

[← Contents](../README.md) · [Next: Get your data package →](02-get-your-data.md)

## Your rights

If you live in the **EU or EEA**, the GDPR applies. If you live in the **UK**, the UK GDPR applies (it's where you live that counts, not your nationality), and it's nearly identical for this purpose. Both give you:

- **The right to erasure (Article 17).** You can ask for your personal data to be erased. The usual grounds are that Discord no longer needs it for the purpose it was collected for (17(1)(a)), or that you object to its processing and Discord has no overriding grounds to continue (17(1)(c), together with Article 21).
- **The right to object (Article 21).** Where a company relies on "legitimate interests", you can object, on grounds relating to your particular situation (say briefly why, in your own words). Discord's replies refer to other users' legitimate interests when it keeps your messages, though it hasn't clearly said which legal basis it relies on. It must then stop unless it can show *compelling* legitimate grounds that override your interests, rights and freedoms, or that the processing is needed to establish, exercise or defend legal claims.
- **The right to a proper answer (Article 12).** Discord must reply within one month. If it doesn't do what you asked, it must tell you why and that you can complain to a data protection authority or a court. Requests are free.

Article 17(3) lists specific exceptions to the right to erasure: freedom of expression and information, a legal obligation or a task carried out in the public interest or in the exercise of official authority, public health, archiving or research, and legal claims. A company can also argue that none of the Article 17(1) grounds applies in the first place, and a few other rules can limit requests (for example, where a request is manifestly excessive). But an unpublished "accessible space" rule isn't a statutory exception. "Other users would like to keep reading your messages" isn't on that list as such. Discord might try to argue that it falls under freedom of expression and information, or that it's a compelling ground under Article 21, but the replies quoted in this guide's [case study](09-case-study.md) don't cite any of these, or any article at all.

### Which erasure ground applies?

Article 17(1) lists several grounds for erasure. Which one fits depends on the **legal basis** Discord uses to keep your messages, and Discord hasn't said clearly which that is. Different purposes can have different bases, and its own documents point two ways:

| If Discord keeps your messages on the basis of… | What points to this | Your ground for erasure | To refuse, Discord must show… |
|---|---|---|---|
| **Legitimate interests** (Article 6(1)(f)) | Template replies say other users "have a legitimate interest in having access to content sent to them". That suggests legitimate interests are part of Discord's justification, though it hasn't formally said so. The privacy policy's list of legitimate interests (security, performance reporting, personalisation, sponsored content, improving and advertising the service) doesn't mention keeping messages for other users | Object under Article 21(1), giving your own reasons. Erasure then follows under **17(1)(c)** | Compelling legitimate grounds that override your interests, rights and freedoms, or that keeping them is needed for legal claims, or an Article 17(3) exception |
| **Contract** (Article 6(1)(b)) | The privacy policy (effective 29 September 2025) lists storing and displaying your messages "as you direct" under fulfilling its contract with you | **17(1)(a):** the messages are no longer necessary for that purpose. Your erasure request is strong evidence of what you now direct, but it doesn't settle the question by itself: the test is whether keeping them is still necessary for the purpose Discord relies on | Why keeping them is still necessary for its contract *with you*, or an Article 17(3) exception |

Three points follow from this:
- **Contract only covers the contract with you.** Article 6(1)(b) applies to a contract "to which the data subject is party", meaning you. Other users wanting to keep reading your messages isn't part of your contract. If that's Discord's reason, it points to legitimate interests rather than contract, and you can object. Either way, the safest request is to ask Discord to state the purpose and legal basis for keeping each set of messages, and why keeping them is still necessary.
- **If Discord relies on legitimate interests to keep your messages for other users,** its privacy policy should say so: Article 13(1)(d) requires it to name the legitimate interests it pursues. The current policy doesn't, so asking which basis Discord relies on is a fair question, not a technicality.
- **If Discord has no valid basis at all** for keeping a message, **17(1)(d)** applies (unlawful processing). That's a fallback, not something to lead with.
- **The Article 17(3) exceptions apply whichever basis it is.** If Discord relies on one, its reasons for refusing should say so.

That's why the templates cite both 17(1)(a) and 17(1)(c): you don't know which basis Discord will rely on, and citing both covers each case. They also ask Discord to state the legal basis and purpose for anything it keeps, so it has to commit to one. (Strictly, Article 12(4) requires *reasons* and a notice of your right to complain, not an article number. But asking for the basis and the exception makes vague reasons easy to spot.)

What's still uncertain is how authorities will treat conversations other people can still read. Discord could argue freedom of expression and information (17(3)(a)) for those. The clearest cases are ones where nobody else is left to read the messages, such as DMs with users who have deleted their accounts.

**The delete-button argument.** Discord's stated reason for keeping your messages is that other users rely on them, and that removing them would leave conversations "missing important context". But Discord already lets you delete any of those same messages yourself, one at a time, and that disrupts the conversation in exactly the same way. Discord's own CSV process also removes messages in bulk from servers you've left, where other members can still read the conversation. So conversation context can't explain why Discord refuses to process the messages you can still open. This doesn't prove Discord must build a bulk-delete tool. It does show that its justification is inconsistent, and that a refusal needs a better legal explanation than the one it gives.

**Discord's own wording.** Discord's [Information About Local Privacy Laws](https://discord.com/terms/local-laws) page (last updated 23 November 2026) says your rights "may be limited by law", for example where fulfilling a request "would adversely affect other individuals". That's a general statement, not an exception in itself. For erasure, a limit has to rest on something specific: an Article 17(3) exception, the Article 21 test, or a national law restriction (below). If Discord relies on it, ask which.

**National rules.** The GDPR applies across the EU and EEA, but countries can add limited restrictions, for example to protect freedom of expression (Articles 23 and 85). This guide doesn't cover them country by country. If one might apply to you, your data protection authority can tell you.

**Are your messages personal data?** Generally yes, when they're linked to your account. Under Article 4(1), personal data is any information relating to an identifiable person, and the CJEU has held that information can relate to you through its content, its purpose or its effect (*Nowak*, C-434/16). A message stored against your account is a record of what you said, to whom and when, so it doesn't need to contain your name or address to count. "Personally identifiable information" (PII) is a narrower, mostly American idea; the GDPR doesn't use it. Discord itself says so: its data package gives you your messages as part of your data, and one of its own template replies calls them "part of the sender's personal data". Using a nickname doesn't change this: data counts as personal if you can be identified by means reasonably likely to be used, and Discord knows exactly whose account sent each message (Recital 26). The EDPB adds that messages you sent and deleted from your own device, but that the service still holds, may fall under your right of access ([Guidelines 01/2022](https://www.edpb.europa.eu/system/files/2023-04/edpb_guidelines_202201_data_subject_rights_access_v2_en.pdf), paragraph 106). Some messages contain more about you than others, and that can matter if Discord argues about a specific message, but it isn't the test Discord applies in practice (see below).

## What Discord actually does (as of 2026)

**A note on words.** In this guide, a **DM** means a *one-to-one* direct message between two people. Discord calls conversations with more people **group DMs**; this guide also calls them group chats. The difference matters: you can leave a group chat, but you can't leave a one-to-one DM, so under Discord's current practice its messages stay.

| What you ask for | What usually happens |
|---|---|
| "Please delete all my messages" with no CSV | A template: "We don't offer the ability to delete your messages in bulk right now", the Shift-click tip, and a suggestion to delete your account |
| A CSV of `channel_id,message_id` | Processed, with a template confirmation that the IDs were "submitted for deletion" |
| Messages in **servers or group chats you've left**, or deleted channels | Usually deleted |
| Messages **anywhere you can still open** (current servers, DMs, group chats you're still in) | Usually **not** deleted. The confirmation says spaces you can access are excluded |
| A definition of "access" | "Access permissions are managed dynamically", and nothing more |
| The legal basis for keeping the rest | Usually no answer |

This "accessible space" rule is the core problem. It isn't in the GDPR, and it's applied mechanically. Discord's [privacy policy](https://discord.com/privacy) comes closest to it, but only for self-deletion: it says you can delete any message you've sent "if you still have access to the space where you posted it". Nothing in Discord's published policies says that erasure *requests* exclude those same spaces; you only find that out from its replies.

Put the two together and you can see the gap. Discord's [Information About Local Privacy Laws](https://discord.com/terms/local-laws) page says EEA and UK users can exercise their rights, including erasure, "through the Discord app directly or by contacting us". In practice:
- **In the app,** you can only delete messages one at a time, and only in spaces you can still open.
- **By contacting Discord,** messages are only deleted in spaces you *can't* open.

Each route covers what the other leaves out, but neither lets you erase messages in bulk anywhere you can still open. That can be most of what you've sent: in the case study, over 99% of the remaining messages are in DMs that can still be opened. That's the heart of the Article 12(2) argument: the right to erasure has to be *facilitated*, not just technically available one message at a time.

In the [case study](09-case-study.md), the rule kept a DM between two accounts belonging to the same person, after **both** accounts asked for it to be erased. It also kept DMs with users who had already deleted their accounts, where nobody else is left to "keep access".

## Decide these before you start

**1. Are any of these messages tied to a legal matter?**
If your messages could be evidence in a police investigation, a court case, a workplace or disciplinary dispute, or a complaint involving you, get legal advice before asking for them to be erased. Erasing them could harm your own case or look like destroying evidence.

**2. Do you want to leave servers and group chats first?**
Under Discord's current practice, leaving is what makes messages deletable. Leaving costs you:
- **Servers:** you can rejoin a public server, but not an invite-only one without a new invite.
- **Group chats:** once you leave, you can't get back in unless someone adds you. You lose the history.
- **One-to-one DMs:** you can't leave one. Closing it only hides it, and you can still open it. In practice, one-to-one DMs stay "accessible".

Leaving isn't required to make a request, and you shouldn't have to do it. If you stay, you're asking Discord to apply the law rather than its rule, so expect a longer fight (Steps 5 and 7). Many people do both: leave what they don't need, and ask for everything.

**3. Do you want to delete your account?**
Deleting your account does **not** delete your messages. Discord says it anonymises them: your name is replaced with "Deleted User", and your email and IP addresses are removed. The messages stay visible, and relabelling them isn't the same as making them anonymous ([FAQ](08-faq.md)). Once your account is gone, or "pending deletion", you can't make requests through it. **Make your erasure request first, and keep your account until you've checked the result.**

**4. Do you own any servers?**
As owner you can delete channels, or the whole server, and that removes your messages in them. It also removes everyone else's. Think about the other members, and give them a chance to save anything they need, before you do that.

**5. What else do you want erased?**
Your data package also contains analytics and other "activity" data, sometimes going back many years. You can object to and ask for erasure of that too (see [Step 4](04-send-the-request.md)). The settings in **User Settings → Data & Privacy** limit how Discord uses it, not whether it's collected ([FAQ](08-faq.md)).

**6. Are you sure you won't want them back?**
Erasure can't be undone. Keep your data package somewhere safe: it may be the only copy of your messages you'll have.

## What you'll need

- Access to the **email address registered to your account**. Requests from other addresses get bounced or ignored.
- About an hour, spread over a few weeks, to request your data package, wait for it, build the CSV and send the request.
- **A computer, to build the CSV:** you'll download your data package and run a small script. If you only have a phone, or that's beyond you, you can still make a request without a CSV ([If you can't build a CSV](03-build-the-csv.md#if-you-cant-build-a-csv)). Don't let the CSV stop you from asking.
- Patience. Expect templates, and expect to reply more than once.

[← Contents](../README.md) · [Next: Get your data package →](02-get-your-data.md)
