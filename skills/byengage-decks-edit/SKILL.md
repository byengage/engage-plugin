---
name: byengage-decks-edit
description: Read and apply targeted edits to an existing Engage Decks presentation via Engage MCP (update specific slides, add or reorder slides, switch themes or fonts) without altering untouched slides.
---

# Edit an Existing Engage Decks Presentation

Use the connected `byengage` MCP server to inspect and precisely modify an existing presentation in **Engage Decks**.

## Workflow

1. **Locate the presentation:**
   - If the user did not supply a `deckId`, call `byengage_decks_list_options` (`includeDecks: true`) to list their recent presentations and identify the right `deckId`.
2. **Read before editing:** Call `byengage_decks_get` with `deckId` so you see exact slide numbers (`1`-based), slide kinds, and current text.
3. **Apply minimal, surgical edits:** Call `byengage_decks_edit` with `deckId` and only the exact `operations` needed (`update_slide`, `add_slide`, `delete_slide`, `move_slide`, `set_title`, `set_theme`, `set_fonts`).
   - To add a real photo to a slide, first call `byengage_decks_search_images` with an Arabic or English query, pick a fitting high-res URL, and pass `image`, `imageLayout` (`beside`, `backdrop`, or `above`), and optional `imageSide` (`start` or `end`) inside `update_slide` or `add_slide`.
   - Do not rewrite untouched slides.
   - Keep Arabic clean and concise, with no decorative guillemets or em-dashes.
4. **Confirm what changed:** Summarize the applied operations, note any warnings, and provide the direct `editUrl` from the tool response.
