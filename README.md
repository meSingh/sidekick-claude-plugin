# Claude Plugin for Google Tasks MCP Server (Sidekick)

A remote MCP server for Google Tasks, packaged as a Claude plugin by Sidekick. Ask Claude about your Google Tasks the way you'd ask a person: what's overdue and what can wait, what to take on this week, a new task for next Tuesday, the tasks you wrote down twice. Every change lands in Google Tasks straight away, so you see it in Gmail, Calendar and the Tasks app.

Nothing is deleted until you've seen exactly which tasks would go and said yes. Google Tasks has no bin, so that step is never skipped.

## What's in it

- **The Sidekick connector**, a remote MCP server run by Sidekick, with tools to read, search, add, edit, complete, move and delete tasks.
- **A skill**, google-tasks, that tells Claude how to use those tools well: review before planning, confirm before changing several tasks, and always preview a delete.

## Your data

Each request Claude makes goes to Sidekick's server, which passes it to Google Tasks with access only to your tasks and your email address. Your tasks pass through to answer you: they're held only briefly, never logged, and never used to train AI. The plugin itself runs no code on your computer.

## Things to try

- "What's overdue in my Google Tasks, and what can wait?"
- "Plan my week from what's due."
- "Find the duplicates in my lists and clear them out."
- "Which tasks haven't I touched in a month?"

## Plans

Sidekick is free forever with one Google account and one of its lists. Sidekick Premium, paid once, works with every list and every Google account.

Google Tasks is a trademark of Google LLC.
