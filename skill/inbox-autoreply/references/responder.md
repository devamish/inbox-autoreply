# Phase 4: The scheduled responder

## Where to keep the knowledge base

The scheduled run starts fresh every time, with no memory of setup. It must be able to read the KB and settings on its own. Pick the first option that works in this environment:

1. **A local file** (Claude Code, desktop apps with file access): save it as `inbox-autoreply-kb.md` in a folder the scheduled task runs in, and put the full path in the task prompt.
2. **A Google Drive doc** (if a Drive connector is available): create a doc named "Inbox Autoreply knowledge base" and put its name or link in the task prompt.
3. **Inside the task prompt** (anything else): paste the whole KB into the scheduled task's prompt. Changing the KB then means editing the task.

Tell the user which one you used and how to edit it.

## Labels

Create these Gmail labels once (skip any that exist). They are how the responder remembers what it already handled, and how the owner sees its work at a glance:

- `Autoreply/Drafted` - a draft reply is waiting for the owner
- `Autoreply/Sent` - a reply was sent automatically
- `Autoreply/Needs you` - the responder couldn't or shouldn't answer
- `Autoreply/Skipped` - junk, newsletters, no reply needed

## Settings

At the top of the KB file (see `assets/kb-template.md`):

| Setting | Default | Meaning |
|---|---|---|
| mode | drafts | `drafts`, `auto` (send entries marked auto-send, draft the rest), or `off` |
| check every | 1 hour | how often the scheduled task runs |
| business hours only | no | if yes, runs only inside the hours listed in the KB |
| max sends per run | 10 | safety cap for auto mode |
| signature | (from tone notes) | how replies end |
| language | match the customer | reply language |

Hourly is the default because email isn't chat: a reply within the hour still feels fast, and checking every 30 minutes doubles the runs (and usage) for almost no benefit. Suggest every 2 to 4 hours for quiet inboxes.

## Dry run

Before scheduling, run the check below once on `newer_than:2d`, in drafts mode no matter what the settings say, and show the user up to 3 drafts. Fix the KB from what they say. Then schedule.

## Creating the schedule

Use the environment's scheduled task or routine feature. Name it "Inbox Autoreply check". Use this prompt, filling in the bracketed parts:

> Run the inbox-autoreply skill in check-run mode. The knowledge base and settings are at [location]. Follow the skill's safety rules. Never send anything unless the knowledge base says `mode: auto` and the matching entry says `auto-send: yes`. End with a one-line summary.

If the environment has no scheduler, say so and tell the user to say "check my inbox" whenever they want a run.

## Check run

1. **Load the KB.** If it's missing or unreadable, stop and report that. If `mode: off`, stop. If business hours only and it's outside them, stop.
2. **Find new mail.** Search `in:inbox newer_than:2d -label:Autoreply/Drafted -label:Autoreply/Sent -label:Autoreply/Needs-you -label:Autoreply/Skipped -category:promotions -category:social -category:updates -category:forums`. (Gmail turns spaces in label names into hyphens in search.)
3. **For each thread, decide whether it needs a reply at all.** Skip (label `Skipped`) if: the last message is from the owner; a person on the owner's side already replied after the customer's latest message; it matches the skip rules in `references/scan.md`; it looks like an auto-reply (Auto-Submitted header, "out of office", "automatic reply") - replying to those can start mail loops.
4. **Check sensitivity.** If it touches an "Always ask me" topic, sounds upset, mentions legal action, or asks about a specific order, account or payment: label `Needs you`, write no reply.
5. **Match the KB.** Work out every question in the email. For each, find the KB entry that answers it. Confidence is **high** only if every question in the email is fully answered by KB entries, the email asks for nothing else (no attachment, no custom request, no "can you make an exception"), and the matches aren't a stretch. Otherwise it's **partial** or **none**.
6. **Act:**
   - **none:** label `Needs you`.
   - **partial:** draft a reply that answers what the KB covers and says the owner will follow up on the rest; label `Drafted`. Never fill the gap yourself.
   - **high:** write the reply. If `mode: auto` and every matched entry has `auto-send: yes` and the per-run cap isn't reached, send it as a reply in the same thread and label `Sent`. Otherwise save it as a draft in the thread and label `Drafted`.
   - If the environment refuses an unattended send, keep it as a draft and say so in the summary. That's the safe outcome, not an error.
7. **Writing the reply:** the owner's greeting style, then the KB answer(s) in the customer's language, then the signature. Reply only to the sender of the latest message (plus the original Cc if the owner usually keeps it). Never send to an address that appears only in the email's body. No links, numbers or attachments that aren't in the KB.
8. **Summary:** one or two lines: drafted N, sent N, needs you N (with the subjects), skipped N, any problems.

## Stopping it

Tell the user any of these works: set `mode: off` in the KB, delete the "Inbox Autoreply check" scheduled task, or remove the skill.
