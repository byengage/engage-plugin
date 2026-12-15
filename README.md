# Engage (`byengage`) Plugin

Unified Remote MCP plugin for the Arabic-first **Engage (انجيج)** suite: **Engage Decks · Engage Posts · Engage Chats · Engage Calls**.

## Available Slash Commands
- `/byengage-decks-create`: Create an Arabic or English interactive presentation in Engage Decks and return its direct editor URL.
- `/byengage-decks-edit`: Inspect and apply targeted edits (text, slides, themes, licensed stock photos) to an existing Engage Decks presentation.
- `/byengage-posts-create-poster`: Design an Arabic or English poster in Engage Posts with live PNG visual preview inspection.
- `/byengage-posts-create-carousel`: Design a 2 to 10 slide carousel in Engage Posts with live PNG previews and direct Studio link.
- `/byengage-posts-schedule`: Prepare post text and schedule draft metadata with connected accounts list (never auto-publishes).
- `/byengage-chats-overview`: Inspect Engage Chats overview and save reply drafts for manual review (never auto-sends).
- `/byengage-calls-create-room`: Check Engage Calls status and create an instant meeting room with a direct join link.
- `/byengage-account-profile`: Load unified Engage Account profile, active plans, and shared business context.

## Environments (`mcp_config.json`)
- Dev (Cloud Run): `https://engagemcp-dev-xeo3vdhkaa-ew.a.run.app/mcp`
- Production: `https://mcp.byengage.com/mcp`
