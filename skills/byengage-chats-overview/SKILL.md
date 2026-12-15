---
name: byengage-chats-overview
description: Inspect the user Engage Chats overview and public messaging page, and optionally save a clean Arabic or English reply draft for review without ever auto-sending.
---

# Engage Chats Overview and Reply Drafting

Use the connected `byengage` MCP server to inspect the user's **Engage Chats** setup and save clean reply drafts for manual review.

## Workflow

1. **Read Engage Chats status:** Call `byengage_chats_get_overview` to retrieve the user's plan, public `@username` page URL, and inbox link.
2. **Draft a reply when requested:** Keep Arabic warm, clear, and concise (never use decorative guillemets or em-dashes). Call `byengage_chats_save_reply_draft` to save the draft without auto-sending.
3. **Return for review:** Present the drafted message text and the direct `inboxUrl` so the user can review and send from Engage Chats.
