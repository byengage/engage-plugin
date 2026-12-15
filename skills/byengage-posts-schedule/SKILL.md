---
name: byengage-posts-schedule
description: Prepare post text, target channels, and schedule metadata on an Engage Posts draft via Engage MCP, list connected social accounts, and present the complete sample for explicit user approval without ever auto-publishing.
---

# Prepare and Schedule an Engage Posts Draft

Use the connected `byengage` MCP server to prepare a finished **Engage Posts** draft for publishing while strictly enforcing the quality and approval gate.

## Workflow

1. **Verify the visual sample first:** Call `byengage_posts_preview` on the target `draftId` (and all key slides if a carousel) to confirm the final visual quality meets Engage standards.
2. **Prepare the full post text:** Write natural, channel-appropriate post text (never use decorative guillemets or em-dashes; refer to it in Arabic as نص المنشور).
3. **Save schedule draft and inspect accounts:** Call `byengage_posts_schedule_draft` with `draftId`, `postText`, optional `platforms`, and optional `scheduledFor`.
   - This tool NEVER auto-publishes; it saves the draft and returns the user's connected accounts and direct `studioUrl`.
4. **Ask for explicit approval:** Present the complete post text per channel, target platforms, proposed time, and `studioUrl`, and wait for explicit user approval before any publishing or scheduling action.
