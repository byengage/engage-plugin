---
name: byengage-calls-create-room
description: Check Engage Calls hosting status and create an instant Engage Calls meeting room with a direct join link via Engage MCP.
---

# Create an Engage Calls Meeting Room

Use the connected `byengage` MCP server to check **Engage Calls** status and create a ready-to-share meeting room.

## Workflow

1. **Check status first:** Call `byengage_calls_get_status` to verify plan/trial hosting eligibility and retrieve the user's public `@username` call page and recent rooms.
2. **Create a room:** If `canHost` is true, call `byengage_calls_create_room` with an optional concise meeting `title`.
3. **Share the link cleanly:** Return the room code and direct `joinUrl` ready to share with guests. If `canHost` is false, clearly share the user's current plan status and link to Engage Calls so they can activate a trial or plan.
