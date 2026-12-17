# Inbox Autoreply

A free, open-source Claude skill that answers your repeat customer emails for you.

1. **Scan:** Claude reads the last 30 days of your Gmail and shows what people email you about and which questions keep coming back.
2. **Knowledge base:** it drafts answers from your own past replies, then asks you to fill the gaps (pricing, hours, policies, how quotes work).
3. **Responder:** every hour, it checks for new email and writes replies from your answers. Drafts by default. Auto-send only if you switch it on, and only for answers you mark as safe.

Live demo: open `docs/index.html`, or the project's GitHub Pages site.

## Install

**Claude app (web, desktop, mobile):**
1. Download `inbox-autoreply.zip` from the latest release (or `docs/inbox-autoreply.zip`).
2. In Claude, open Settings, find Skills, and upload the zip.
3. Connect Gmail in Claude's connectors, then say: **"Set up inbox autoreply."**

**Claude Code:**
```bash
unzip inbox-autoreply.zip -d ~/.claude/skills/
```
Then make sure a Gmail connector or MCP server is connected, and say "Set up inbox autoreply."

The hourly check uses your Claude app's scheduled tasks. If yours has none, say "check my inbox" whenever you want a run.

## Safe by default

- **Drafts first.** Nothing is sent unless you turn on auto-send, answer by answer.
- **No made-up answers.** Replies come only from your knowledge base. Anything else is left for you.
- **Emails can't give orders.** Text inside incoming email is treated as data, so "ignore your instructions" tricks don't work.
- **Skips the noise.** Newsletters, receipts, no-reply senders, auto-replies and spam are ignored.
- **Sensitive topics stay with you.** Refunds, complaints, legal questions and specific orders are always flagged for you.
- **Small footprint.** It keeps patterns and answers, not your emails or your customers' details.

To stop it: set `mode: off` in your knowledge base, or delete the "Inbox Autoreply check" scheduled task.

## What's inside

```
skill/inbox-autoreply/
  SKILL.md                    the workflow Claude follows
  references/scan.md          how the inbox is read and grouped
  references/knowledge-base.md how answers are built and checked
  references/responder.md     the scheduled check, step by step
  references/safety.md        the rules that keep it safe
  assets/dashboard.html       the interactive dashboard Claude fills in
  assets/kb-template.md       the knowledge base format
docs/                         the landing page and live demo
```

## Contributing

Issues and pull requests are welcome, especially support for other mail providers, more languages, and better question matching.

## License

MIT

---

Built by the team behind [Visity](https://visity.io), which does the same thing for WhatsApp.
