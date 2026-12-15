---
name: byengage-account-profile
description: Load the user unified Engage Account profile, @username, active plans across Engage Decks, Engage Posts, Engage Chats, and Engage Calls, and shared business knowledge context.
---

# Read Unified Engage Account Context

Use the connected `byengage` MCP server to fetch the user's shared profile and business context once so all presentations, posters, carousels, and messages stay on-brand.

## Workflow

1. **Call `byengage_account_get_overview`** to fetch `@username`, country/city, active plans across **Engage Decks · Engage Posts · Engage Chats · Engage Calls**, and shared business knowledge.
2. **Apply context seamlessly:** Summarize key profile details concisely if requested, or use the returned business context directly when creating decks or posts.
