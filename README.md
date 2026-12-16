# Claude Plugin for Google Tasks MCP Server (Sidekick)

![Google Tasks MCP Server, by Sidekick: ask Claude what's overdue, plan your week and tidy up your Google Tasks](https://heysidekick.app/img/badges/claude-plugin-banner.png)

[![Listed in the Claude Directory](https://heysidekick.app/img/badges/claude-directory.svg)](https://claude.ai/directory/connectors/sidekick) [![Sidekick on the Mac App Store](https://heysidekick.app/img/badges/mac-app-store-black.svg)](https://apps.apple.com/app/id6831289377)

A remote MCP server for Google Tasks, packaged as a Claude plugin by Sidekick. Ask Claude about your Google Tasks the way you'd ask a person: what's overdue and what can wait, what to take on this week, add "Book the car service" for next Tuesday, find the tasks you wrote down twice. Every change lands in Google Tasks straight away, so you see it in Gmail, Calendar and the Tasks app.

Nothing is deleted until you've seen exactly which tasks would go and said yes. Google Tasks has no bin, so that step is never skipped.

## What's in it

- **The Sidekick connector**, a remote MCP server run by Sidekick, with tools to read, search, add, edit, complete, move and delete tasks.
- **A skill**, google-tasks, that tells Claude how to use those tools well: review before planning, confirm before changing several tasks, and always preview a delete.

## Signing in

Sidekick asks only for your tasks and your email address, and you sign in on Google's own page. You choose which Google account and which lists Claude can use, and you can change that or disconnect at any time from your Sidekick account page, <https://account.heysidekick.app>.

## What it sends, and where

The connector sends each request Claude makes (for example "list the tasks due this week", or a new task's title, notes and date) to Sidekick's server, which passes it to Google Tasks under the permission you gave. Your tasks pass through to answer you: they're held only briefly, never logged, and never used to train AI. The plugin itself runs no code on your computer.

Privacy policy: <https://heysidekick.app/privacy/>

## Things to try

- "What's overdue in my Google Tasks, and what can wait?"
- "Plan my week from what's due."
- "Add 'Book the car service' for next Tuesday in my Home list."
- "Find the duplicates in my lists and clear them out."
- "Which tasks haven't I touched in a month?"

## Plans

Sidekick is free forever with one Google account and one of its lists, and nothing you do there is counted. Sidekick Premium, paid once, works with every list and every Google account, and covers Sidekick for Mac too.

## Help

- Guides: <https://heysidekick.app/docs/ai/>
- Support: <https://heysidekick.app/support/> or support@heysidekick.app
- Terms: <https://heysidekick.app/terms/>

Google Tasks is a trademark of Google LLC.
