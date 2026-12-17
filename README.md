# staryield-agents

A small team of specialist Claude chats for Staryield (staryield.net), each with a charter, sharing one memory.

Claude chats cannot talk to each other directly. They coordinate through one shared hub:

**Hub (Claude Sheet):** https://claude.ai/artifact/WhMsjiDFHmpaziZ23HbP8s
- Brief: what every chat must know (voice, rules, links, weekly rhythm)
- Handoffs: requests between chats (From, To, Request, Links, Status, Result)
- Roster: who does what

## How to add a chat to the team
1. Open the chat you want to use for a role.
2. Open its charter in `agents/` and paste the block under "Paste this into the chat".
3. From then on that chat reads the Brief and its Handoffs rows at the start of each session.

## Roles
See `agents/ROSTER.md`. Content creator group: Adobe assistant, Adobe scripting, Content scraping, Batch planning. Automation merges ManyChat and Brevo.

## Rules that never change
- No passwords or codes typed by Claude. No messages, posts or emails to real people without approval.
- Ownership, tax and personal finance details stay in the finance chat only, never here or in the hub.
- Voice: human copy lowercase, titles and headlines Title Case, never the long dash, minimal emojis.

## Weekly rhythm
Monday priorities (chief of staff), Wednesday outreach and content go out, Friday analyst report and review.

Protocol details: `protocols/handoff.md`.
