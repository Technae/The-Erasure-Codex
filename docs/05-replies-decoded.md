# 5. Discord's replies, decoded

[← Send the request](04-send-the-request.md) · [Contents](../README.md) · [Next: Check the result →](06-check-the-result.md)

Discord's privacy team mostly replies with templates. Recognising them saves you a lot of frustration. **A template isn't necessarily a complete or properly reasoned answer**, though it may still be a refusal: look at what it actually says. Does it explain what Discord won't erase, why it's keeping it, and how you can challenge the decision? Each section below quotes the template as users have received it in 2026, explains what it means, and gives a reply you can adapt.

Always reply **in the same email thread**, keeping the quoted text and the `[XXXXXX-XXXXX]` tag.

**UK users:** these templates use the EU wording for Article 12(4). Wherever a template says *"tell me that I can complain to a supervisory authority and seek a judicial remedy, as Article 12(4) requires"*, write instead:

```
tell me how I can complain (to you under section 164A of the Data
Protection Act 2018, and to the Information Commission) and seek a
judicial remedy, as Article 12(4) UK GDPR requires
```

Since 19 June 2026, UK Article 12(4) requires the company to mention both of those complaint routes.

---

## "We don't offer the ability to delete your messages in bulk right now"

**What it looks like:** a long reply saying bulk deletion isn't offered, that other users "have a legitimate interest in having access to content sent to them", that "Discord balances the privacy interests of the user against the interests other users have in a conversation", the tip to hold Shift while clicking the delete icon, and the note that deleting your account "anonymizes" your messages. Near the end there's often a line offering to help with "specific messages containing personally identifying information that you no longer have access to".

**What it means:** this is the standard first response. It's not accurate as a full answer: Discord's privacy team *does* process bulk deletions from a CSV, and the line at the end is pointing at that process. The reply cites no exception under Article 17(3) and doesn't mention your right to complain.

"We don't offer" also describes a decision not to give users this feature. Discord's own tools already delete messages in bulk in particular situations. Those systems were built for other purposes and may not be reusable as they are, but they show that bulk deletion isn't impossible: banning someone from a server can delete up to the last seven days of their messages there ([Discord's developer documentation](https://discord.com/developers/docs/resources/guild#create-guild-ban)), and Discord's engineering blog describes working with its Safety team to find servers that existed only to spam messages and delete them ([How Discord Indexes Trillions of Messages](https://discord.com/blog/how-discord-indexes-trillions-of-messages), 2025). The limits on deleting old messages are also a decision Discord made, though it gave a technical reason for them. In January 2017, Discord limited bots' bulk delete to messages less than two weeks old, citing database performance, and said a way to clear a whole channel's messages was planned. In March 2018 it said it had no plans, and the promise was removed from its developer documentation ([discord-api-docs issue #208](https://github.com/discord/discord-api-docs/issues/208)). That's about bots clearing channels, not your own erasure rights, but it's why server bots can't clear old messages either, and the reason Discord gave was technical, not other users' interests. Discord's own Terms of Service also reserve the right to "permanently delete your content for any reason", including where it "negatively impacts the experience or interests of other Discord users" ([Terms of Service](https://discord.com/terms), effective 15 December 2026). And when Discord shows your messages on the web, its help page says turning the setting off "is not a bulk "remove my history" action" ([Discoverable Content on the Web](https://support.discord.com/hc/en-us/articles/44302319454359)): Discord's own description of the missing feature.

Other services show it can be done. Telegram, which also keeps messages on its servers, lets you delete a whole one-to-one chat history "on both ends", or all the messages from a range of dates, at any time ([Telegram FAQ](https://telegram.org/faq#q-can-i-delete-my-messages), checked December 2026). Slack lets workspace owners set how long messages and files are kept, after which they're deleted automatically ([Slack Help Center](https://slack.com/help/articles/203457187-Customize-data-retention-in-Slack)). The EDPB says platforms should use "automation as well as other functionalities" to make rights easy to exercise ([Guidelines 03/2022](10-legal-reference.md#decisions-and-guidance-worth-knowing), paragraph 142).

None of this decides your request, which stands under Article 17 either way, but it's worth knowing if a reply suggests bulk deletion isn't possible.

**Reply:**

```
Thank you for your reply.

This is a request for erasure under Article 17 GDPR, not a feature
request. Your reply mentions helping with specific messages; please
process the attached CSV (channel_id, message_id), which lists the
messages I want erased.

If you will not erase some or all of them, please give me your reasons
and tell me that I can complain to a supervisory authority and seek a
judicial remedy, as Article 12(4) requires. Please also say which
messages you are keeping and what exception or other justification you
rely on (for example under Article 17(3), or Article 21(1), including
legal claims).
```

---

## "Please provide us with a CSV file of the messages containing personally identifying information"

**What it looks like:** "If, however, you believe you have sent messages which include specific identifiable personal data and/or sensitive personal data – your name, or other information about you – we can certainly help you remove such information… Please provide us with a CSV file… channel_id, message_id".

**What it means:** this is the CSV route. In practice Discord processes the whole CSV and filters by whether you can still access the space, not by what the messages say.

**Reply:** send the CSV (again, if you already have), and say:

```
Please find attached the CSV of the messages I want erased. All of them
are my personal data: they were written by me, are linked to my account,
and are included in my data package as my data.
```

If you sent the CSV as a link (for example, a Google Drive link) and Discord keeps asking for a CSV, send it again as an attachment, split with `--split` if it's too big for one email.

---

## "We have successfully submitted the message IDs … for deletion"

**What it looks like:** a confirmation that the IDs were "submitted for deletion", with three exclusions: messages in spaces you still have access to, messages sent by other users, and invalid IDs.

**What it means:** messages in servers and group chats you've left will probably be deleted. Messages anywhere you can still open, including DMs, probably won't. "Submitted" isn't "deleted", so check ([Step 6](06-check-the-result.md)).

**Reply** (after checking):

```
Thank you. Comparing my data packages from [date] and [date],
[number] of the [number] messages I asked you to erase are still present.
They are listed in the attached file.

Please erase them, or explain your reasons for keeping each group of
messages, including any exception under Article 17(3) or other
justification under Article 21(1) (such as legal claims) that you rely
on. Please also explain what you
mean by spaces I "have access to", since that is not a ground for refusal
in the GDPR.
```

The helper script's `compare … --requested … --remaining remaining.csv` options write that file for you, listing only messages you asked to erase ([Step 6](06-check-the-result.md#compare-with-the-helper-script)).

---

## "Access permissions are managed dynamically"

**What it looks like:** "We are unable to provide further internal details, as access permissions are managed dynamically", usually with a suggestion to delete messages manually.

**What it means:** Discord won't define "access". This is the point where many people give up. Don't: you now have a clear record that Discord has refused part of your request without giving a legal reason.

**Discord's own article doesn't mention this condition.** Its retention article, [How long Discord keeps your information](https://support.discord.com/hc/en-us/articles/5431812448791), says that "if you need help deleting content, you can write in to privacy@discord.com". It says nothing about leaving out spaces you can still access. The only access condition on that page is for deleting messages yourself ("if you still have access to the space where you posted it"). You can quote this in your reply.

**Reply:** send one final, short message, optionally escalate to the Data Protection Officer ([DPO template 1](11-templates.md#dpo-template-1-escalating-an-erasure-request)), then move on to [Step 7](07-deadlines-and-complaints.md). Escalating doesn't restart the deadline on your original request.

```
Thank you. You have not erased [number] of the messages I asked you to
erase, and have not given reasons for keeping them: you have not identified
the purpose and legal basis, or explained why it applies to these
messages. [Your article "How long Discord keeps your information" says
that if I need help deleting content, I can write to privacy@discord.com.
It mentions no condition about access.] Unless I
receive that information, or confirmation that they have been erased,
within the one-month period under Article 12(3), I will complain to
[your data protection authority].
```

UK users: the ICO recommends complaining to the company before you go to it, and in most cases will ask you to. Make it explicit: *"Please treat this as a data protection complaint under section 164A of the Data Protection Act 2018."* Discord then has 30 days to acknowledge it.

**If the reply says Discord "balances" users' interests:** that describes a balancing test, so ask to see it. If Discord relies on legitimate interests and you've objected, Article 21(1) puts the burden on Discord to *demonstrate* compelling grounds. The transparency guidelines the EDPB endorsed (WP260) also say information about the balancing test should be available to you on request. You can add this to your final message:

```
You say you balance users' interests. Please provide the balancing
assessment you relied on for my messages: the interests you weighed,
whose they are, and why they override my rights and my objection
(Article 21(1)). Please also say whether it was made for my request or
is a general rule.
```

---

## The ticket is marked "solved" without an answer

**What it looks like:** an email saying your request has been solved, or a support-site ticket showing "Solved" when nothing was answered. Some replies come from a profile named "Clyde (Discord Support)", the name of Discord's system bot. Users widely report these as automated.

**What it means:** someone, or an automatic rule, marked the ticket as solved. It doesn't change your legal deadline, which runs from when Discord received your request.

Discord's support site runs on Zendesk, which has two end states for a ticket, and **the site shows both as "Solved"**:

| What you see on the ticket page | What it really is | Can you reply to reopen it? |
|---|---|---|
| "Solved", with a box to add a reply at the bottom | **Solved** | Yes. Replying, on the site or to the email, reopens it |
| "Solved", and the page says *"This request is closed for comments. You can create a follow-up."* | **Closed** | No. Use **create a follow-up** instead |

A solved ticket becomes closed automatically after a while with no reply. [Zendesk's default](https://support.zendesk.com/hc/en-us/articles/4408887712154) is four days, and at most 28. Discord hasn't published its own setting, so if you want to reply in the same ticket, do it soon.

**Reply:** screenshot the status with the date first, including the "closed for comments" line if it's there. Then:
- **If you can still reply:** reply in the same ticket, or to the email.
- **If it's closed for comments:** click **create a follow-up** at the bottom of the ticket. It opens the request form with the old subject filled in ("Re: …") and a first line saying it follows up your previous request number. Leave that line, paste your message under it, pick a topic under "What do you need assistance with?", and submit. The follow-up is a **new ticket with its own number**, linked to the old one, so note both numbers. If you reply by email to a closed ticket instead, Zendesk normally creates a follow-up ticket for you, so check your requests list for a new number.

```
This request has been marked as solved, but it has not been answered.
Please reopen it [or: Please treat this as the continuation of request
#[old ticket number]]. My request for erasure under Article 17 GDPR of
[date] is still outstanding, and the one-month deadline under
Article 12(3) runs from that date.
```

A follow-up ticket doesn't start a new deadline either: the deadline still runs from your original request.

---

## If a reply looks automated

Many replies look like templates, and some people suspect a bot sent them. You can't usually tell, and you don't need to prove it. If you think a decision about your request may have been made by automated means, you can add this to your reply. It's optional, and it isn't an accusation: it only asks for a person to look at your request if no one has.

```
If this reply was produced or decided by automated means, please have
a person review my request (Article 22(3) GDPR, and the route in your
article "Information About Local Privacy Laws" to challenge or appeal
automated decisions). Either way, please give me your reasons and tell
me that I can complain to a supervisory authority and seek a judicial
remedy, as Article 12(4) requires.
```

**UK users:** write *"(Articles 22A to 22D UK GDPR, and the route in your article …)"* instead, and use the UK wording for Article 12(4) above.

**Why this line works:** Discord's [Information About Local Privacy Laws](https://discord.com/terms/local-laws) page (last updated 23 November 2026) says: "To the extent we may conduct any automated decision making in some contexts, you can contact us to challenge or appeal the decision." The GDPR's own right to human intervention (Article 22(3)) applies only to decisions based *solely* on automated processing with legal or similarly significant effects, and whether refusing a rights request counts as one hasn't been tested. In the UK, the ICO's final guidance (9 December 2026) says that "merely checking that the system operated as intended does not, on its own, count as human intervention" ([ICO](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/individual-rights/automated-decision-making/)).

**The stronger point doesn't depend on any of that.** Whoever or whatever wrote the reply, a refusal must give reasons and tell you that you can complain (Article 12(4)). Keep that in every reply, and don't claim in a complaint that a reply was automated unless you know it was.

## Nothing at all

If a month passes with no reply and no notice of an extension, Discord has missed the deadline. See [Step 7](07-deadlines-and-complaints.md).

For silence, vague answers and refusals without reasons in general, and when to stop chasing and complain, see [When Discord doesn't really answer](13-no-real-answer.md). Before you reply to anything, check it against the [six things a reply should do](13-no-real-answer.md#six-things-to-check-in-discords-reply).

## General tips

- **Answer what they said, briefly.** Long replies get templated answers too.
- **Repeat the key question every time:** if Discord is keeping these messages, does it say that no Article 17(1) ground applies, or which exception or justification does it rely on, and why does it apply to these messages? A refusal without real reasons (Article 12(4)) is the strongest thing you can show a regulator. A reply that cites no article isn't automatically without reasons, though: judge the reasons it does give.
- **Save every reply,** with its date. Use your email client's "download message" or "show original" option to keep a full copy.
- **Stay calm.** Your messages may end up in front of a regulator, so write as if they'll read them.

[← Send the request](04-send-the-request.md) · [Contents](../README.md) · [Next: Check the result →](06-check-the-result.md)
