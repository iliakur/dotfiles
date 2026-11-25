---
name: project-stretch-refresh
description: Refresh the state of the Agent Integrations Project Stretch cards (AI-7330 and its in-progress children) from their breadcrumb comments and the agent-fa-stretch FAQ. Use when asked to refresh or update Stretch card state, draft breadcrumb comments, or follow up on the AI-7330 tree.
---

Read https://datadoghq.atlassian.net/browse/AI-7330 and its child cards that are in progress.
For each card update its state based on the breadcrumb comments.
Also read the #project-stretch-org-migration slack channel and incorporate any new developments there into the status.
Don't post anything, show me the drafts after running /edit-writing on them.

# Gotchas

- Mine every open Slack thread for replies before drafting. Asks are often mirrored; replies land in the original thread, not the copy. Track the original thread, not the follow-up link.
- Route "does Anthropic use X" questions to the program's customer-facing owner; Phase 1 asks the customer nothing directly.
- Jira comments: bare URLs render as plain text. Use `[label](url)` markdown links.
- Link code references to the checkout the finding was verified against, and label the pin: datadog-agent @ 2c90045, dogweb @ f6a2c89 (or @ 80c90cb9 for CODEOWNERS evidence), dd-go @ 33789fb, dd-source @ c2ed352. These are the 16–19 Nov 2026 research states; re-pin if research was redone.
- Read the #agent-fa-stretch FAQ canvas (hourly-updated) before drafting. Key entries: FAQ-039/062 RC switchover and org UUID; FAQ-044 api.us5 dual-write; FAQ-049 Anthropic integration inventory; FAQ-061 monitor IDs; FAQ-067 Agent/Integrations boundary.
- Breadcrumb format: "Session breadcrumb — pick up here (date)", with sections for answered, open, and next actions. Each breadcrumb supersedes the previous one. State the card's close condition.
