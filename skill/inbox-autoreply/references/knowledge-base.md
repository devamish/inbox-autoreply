# Phase 2: Building the knowledge base

The knowledge base (KB) is the only source the responder may answer from, so it's worth getting right. It's one Markdown file with settings at the top and entries below. Start from `assets/kb-template.md`.

## Entries

Each entry is one question customers ask and the answer to send:

```
### What are your opening hours?
- also asked as: are you open on Sunday, what time do you close
- answer: We're open Monday to Saturday, 9am to 7pm, and closed on Sundays.
- source: past reply
- auto-send: no
```

- **also asked as** helps the responder match different wordings.
- **answer** is written the way the owner writes (see tone notes), without greeting or signature; the responder adds those.
- **source** is `past reply`, `owner` (they told you), or `website` (if they pointed you to one). Never `assumed`.
- **auto-send** starts as `no` for every entry. Only the owner changes it, entry by entry.

## Filling the gaps

After drafting entries from past replies, check these basics and ask about any that are missing. Ask 3 to 5 at a time, in plain words, and offer what you already found ("Your replies say 9 to 7, is that still right?").

1. What the business does, in one or two sentences, and who it's for
2. Products or services offered, with any standard prices or price ranges the owner is happy to state
3. How quotes work: what details are needed from the customer, and how fast the owner usually replies
4. Hours, location or service area, delivery or turnaround times
5. How to book, order or pay
6. Policies: cancellations, refunds, returns, warranties
7. How a customer reaches a human (phone, WhatsApp, booking link)
8. Any recurring question from the scan that has no answer yet

## Always ask me

Some topics should never get an automatic answer, even with a good KB entry, because the right reply depends on the person or the stakes are high. Put them under `## Always ask me` in the KB. Defaults: refunds and disputes, complaints, legal or contract questions, custom quotes beyond the standard list, payment problems, anything about a specific order or account, press, job applications. The owner can add or remove topics.

## Rules for writing answers

- Don't invent facts. If the past replies disagree (two prices for the same thing), ask the owner which is current.
- Prices, discounts, dates and promises go in only when the owner states them. A price that was right in one old email may not be right now.
- Keep answers short and complete. A customer should not need to write back to understand it.
- Links, phone numbers and attachments in answers must come from the owner, not from incoming emails.
