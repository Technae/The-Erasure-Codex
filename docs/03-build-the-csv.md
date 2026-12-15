# 3. Build the CSV

[← Get your data package](02-get-your-data.md) · [Contents](../README.md) · [Next: Send the request →](04-send-the-request.md)

Discord asks for a CSV file with one line per message:

```
channel_id,message_id
111111111111111111,100000000000000000
111111111111111111,100000000000000001
```

**What's a CSV?** A plain text file of "comma-separated values". Discord's has two columns, the channel ID on the left and the message ID on the right, with a comma between them, one message per line, under the header `channel_id,message_id`. You can open it in any text editor. Discord's replies sometimes link an empty Google Sheets template with the same two headers. It doesn't fill anything in, so you still need the IDs from your data package.

![A CSV file of message IDs opened in a text editor](images/csv-example-text-editor.png)

*An example with made-up IDs, opened in a text editor. Your own file will hold your real IDs. Avoid editing it in a spreadsheet: see "Leaving some messages out" below.*

You don't need to write it by hand. Use the helper script, or one of the alternatives below. All of them need a computer: you download your data package, install Python if you don't have it, and run a script.

> **Can't do that?** If you only have a phone, or downloading the package, installing Python or running a script is beyond you, you can still make a request without a CSV and ask Discord to find your messages itself. Go straight to [If you can't build a CSV](#if-you-cant-build-a-csv).

## Option A: the helper script (recommended)

[`scripts/erasure_helper.py`](../scripts/erasure_helper.py) is a single file that uses only standard Python 3. It reads your package **directly from the ZIP**, without extracting or changing it, and doesn't connect to the internet. If it meets a file or message record it can't read reliably, it stops with an error instead of quietly giving you a smaller CSV, and it only puts the CSV in place once the whole run has succeeded, so a failed run never leaves a half-written file. Read it before running it if you like: it's short.

**1. Install Python 3** if you don't have it ([python.org](https://www.python.org/downloads/)). On Linux and macOS it's usually already there.

**2. Download the script** and put it in the same folder as your package.

**3. See what's in your package:**

```bash
python3 erasure_helper.py summary package.zip
```

Example output (yours will differ):

```
Channel type            Channels    Messages
GUILD_TEXT                   240       51200
DM                            35       20400
GROUP_DM                       6        3100
TOTAL                        281       74700
```

**4. Write the CSV:**

```bash
python3 erasure_helper.py csv package.zip -o messages_to_delete.csv
```

On Windows, use `python` or `py` instead of `python3` if that's what works.

**5. Check it before you send it:**

```bash
python3 erasure_helper.py check package.zip messages_to_delete.csv
```

It confirms that every row is one of your messages in that package, and prints the numbers of messages and channels to put in your email. If you split the CSV, list every part. Run it again after any change to the file, and keep the exact file you send: you'll need it to check the result ([Step 6](06-check-the-result.md)).

### Useful options

| Option | What it does |
|---|---|
| `--exclude keep.txt` | Leave out the channels listed in `keep.txt` (one channel ID per line), e.g. chats you want to keep |
| `--only these.txt` | Include only the channels listed in `these.txt` |
| `--split 100000` | Split into several files of at most 100,000 messages each, plus the header line (`messages_to_delete_part1.csv`, `_part2`, …), if one file is too big to send |
| `--no-header` | Leave out the `channel_id,message_id` header line |
| `--force` | Overwrite an output file that already exists. Without it, the script won't replace an existing file, and it never writes over the package itself or over the `--only`/`--exclude` lists |
| `--allow-incomplete` | Only if the script stops because some message records can't be read: write the CSV anyway, leaving those records out. It warns you how many, and names any channel where no record could be read (that whole channel is left out). Please also [open an issue](https://github.com/Technae/The-Erasure-Codex/issues) so the script can be fixed |

To find a channel's ID in Discord, turn on **User Settings → Advanced → Developer Mode**, then right-click the channel or DM and choose **Copy Channel ID**.

## Option B: ishnz's bulk_deletion_helper

[bulk_deletion_helper](https://github.com/ishnz/bulk_deletion_helper) by ishnz is the tool linked in No Text To Speech's video, and the one this guide's author used for the requests in the [case study](09-case-study.md). Without it, this guide probably wouldn't exist. It's a set of small Python scripts that read your package locally. They don't connect to the internet or ask for your token.

1. **Extract a copy** of your package (keep the original ZIP untouched).
2. Put `dumpallmessages.py` in the extracted folder, next to the `Messages` folder.
3. Run it:

```bash
python3 dumpallmessages.py
```

It writes `messages.csv` in the same folder, with one `channel_id,message_id` line per message (its header line reads `channelid,messageid`, which Discord has accepted). The repository also has scripts to include or leave out a list of channels; see its README.

Good to know: it expects the current package layout (a `Messages` folder with a `messages.json` in each channel folder), and it has no option to split large files, so see "How big is too big?" below if yours is large.

## Option C: jq and a terminal

If you have [`jq`](https://jqlang.org/) and an **extracted copy** of a recent package (not your original):

```bash
cd extracted-package/Messages
for d in c*/; do
  id="${d#c}"; id="${id%/}"
  jq -r --arg c "$id" '.[] | "\($c),\(.ID)"' "$d/messages.json"
done > ../../messages_to_delete.csv
```

Older packages use `messages/` and `messages.csv` instead, so the script in Option A is easier for those. Unlike Option A, this doesn't stop if a record has no ID or a channel can't be read, so run the helper's `check` command on the result if you can.

## Option D: other tools

Community tools that read data packages exist, such as [undiscord-package-util](https://github.com/dorifor/undiscord-package-util), which the old Discordomicon guide linked to. Check what any tool does before trusting it with your package, and never use one that asks for your Discord token or password. Building the CSV only needs the package.

## What to include

**Everything you want erased.** Don't pre-filter for "messages with personal information" unless you want to. Discord's templates sometimes say the CSV is for messages containing personally identifiable information, but in the [case study](09-case-study.md) what was deleted matched access, not content, and all of your messages relate to you.

**Timing.** Your package is a snapshot: anything you post after it was made isn't in it, so it won't be in your CSV either. And Discord decides by access when it processes the request, not when you send it. So, in this order:
1. leave the servers and group chats you want erased, if you've decided to ([Step 1](01-how-it-works.md#decide-these-before-you-start));
2. request your package;
3. build and send the CSV soon after it arrives, and avoid posting in those spaces in the meantime.

Messages you send after that need a new package and a follow-up request.

**Leaving some messages out.** To keep whole conversations, use `--exclude` (or `--only`) when you write the CSV. To leave out single messages, delete their rows **in a text editor**, keeping the header line. Avoid spreadsheets such as Excel: Discord IDs are 17 to 19 digits long, and Excel keeps only 15 significant digits of a number, turning the rest into zeros ([Microsoft](https://support.microsoft.com/en-us/office/keep-leading-zeros-and-large-numbers-1bf7b935-36e1-4985-842f-5dfa51f85fe7)). Saving the file can then change IDs in every row, not just the ones you edited. If you must use a spreadsheet, import both columns as Text. Either way, run `check` on the file afterwards.

**How big is too big?** Hundreds of thousands of lines are fine for Discord's process, but your email provider may limit attachment size (often around 20–25 MB). A CSV of 760,000 messages is about 30 MB, and Gmail turns attachments over 25 MB into Google Drive links automatically.

**Attach the CSV as a file, not a link.** In the [case study](09-case-study.md), three CSVs sent as Drive links got repeated requests for a CSV, while the same kind of file attached through Discord's support form was confirmed about a week later. That's one user's experience, not something Discord has explained, but links can also expire or need permissions. If your file is too big for one email, either:
- use `--split` and attach each part to a reply in the same thread, or
- send the request through Discord's support form, which accepted a 30 MB attachment.

Compressing it into a ZIP also makes it much smaller, but Discord hasn't said whether it accepts ZIP files, so `--split` is the safer choice.

## If you can't build a CSV

Building the CSV means requesting your data package, waiting for it, downloading a ZIP file that can run to gigabytes, and running a script or terminal commands to pull out the message IDs. That's beyond what many people can realistically do, and the GDPR doesn't make technical skill a condition of your rights. Making them easy to use is Discord's job (Article 12(2)), and Discord already holds every message linked to your account. **You can make the request without a CSV and ask Discord to find the messages itself.**

Common reasons people can't build one:
- **You only have a phone or tablet.** The package is too large to handle comfortably there, and the scripts in this guide need a computer.
- **It's beyond your technical skills.** Running a script, using a terminal or picking IDs out of data files isn't something everyone can do, and nobody should need to learn it to use a legal right.
- **A disability or health condition makes the steps impractical.** Say that much and no more: you don't need to describe the condition, and it's better not to.
- **You don't have a package to work from.** For example, your account is banned or deleted, Discord hasn't sent one, or the one you received can't be opened.
- **Your device can't cope with the package,** for example because it's too large to download or open on the computer you have.

You don't have to prove any of this or explain it at length: one honest sentence is enough. Add this to the [request template](04-send-the-request.md), in place of the sentence about the attached CSV:

```
I am not able to build a CSV file of my message IDs, because [I only
have a phone / this is beyond my technical ability / a disability makes
it impractical / I don't have a data package / your reason]. Please
identify the messages yourself from my account (user ID [your user
ID]): [all messages I have sent / all messages I have sent in the
following servers, group chats or DMs: ...]. You hold this information
and can search it by account.
```

**If Discord still insists on a CSV,** or won't look for the messages itself, reply once in the same thread: say again that you can't produce one, and ask Discord to explain why it can't find the messages from your account. If it still refuses, that's a point for a complaint on its own: Discord has to *facilitate* your rights (Article 12(2)), and the EDPB says the steps needed to exercise a right should be "as low as possible" ([legal reference](10-legal-reference.md#decisions-and-guidance-worth-knowing)). You can show the burden simply by listing the steps above. Keep Discord's replies, and put them in your complaint ([Your effort is evidence](11-templates.md#your-effort-is-evidence)).

Why this point is easier to show than the main argument:
- **It doesn't depend on which messages Discord should erase.** You don't have to win the argument about spaces you can still open. The question is only whether Discord made the right usable.
- **Discord already has the IDs.** Asking you to extract Discord's own identifiers from Discord's own export and send them back puts on you a step that Discord can do itself.
- **The CSV is Discord's choice, not the law's.** Offered as an option, it's useful. Made the only way in, it shuts out everyone who can't build one.

No authority has yet ruled on this point for Discord specifically, so present it as your situation and Discord's response, not as a breach that's already been found.

**Only say you can't build a CSV if it's true.** If you can, with this guide's help or someone you trust, a CSV is still the route Discord currently processes, so it's usually quicker. If a friend helps, they only need your data package, never your password or token, and the package contains your private messages, so choose someone you trust with them.

**A note on support attachments:** in 2025 a breach at a third-party customer support provider used by Discord exposed data from support tickets. A CSV of IDs reveals little on its own, but don't attach anything you don't need to, especially ID documents.

[← Get your data package](02-get-your-data.md) · [Contents](../README.md) · [Next: Send the request →](04-send-the-request.md)
