---
name: byengage-decks-create
description: Create a new Arabic or English interactive presentation in Engage Decks via Engage MCP, choosing an appropriate theme, slide mix, and interactive polls or quizzes, then returning the direct editor link.
---

# Create an Engage Decks Presentation

Use the connected `byengage` MCP server to build a clean, high-impact Arabic or English presentation in **Engage Decks**.

## Workflow

1. **Discover available themes and options:** Call `byengage_decks_list_options` (with `includeDecks: false` if you do not need existing decks) so you pick a real theme key that matches the topic and mood (for example `engage` for modern dark, `raml` or `billawr` for clean light, `hawiya` or `zakhrafa` for formal heritage).
2. **Design a crisp slide plan:**
   - Start with a `section` cover slide (short headline + concise subtitle).
   - Mix visual slide kinds rather than repeating plain bullets: combine `content`, `cards`, `stats`, `table`, `chart`, and `statement`.
   - When the presentation is for an audience or workshop, include interactive slides (`poll`, `quiz`, `wordcloud`, `open`, `brainstorm`, `qa`), avoiding two interactive slides back-to-back unless running a quiz sequence.
   - Keep Arabic natural, clear, and scannable. Never use decorative guillemets or em-dashes in slide copy, and never use real or invented personal/family names in examples (use neutral roles or placeholders).
3. **Create and save the deck:** Call `byengage_decks_create` with `title`, `lang`, `theme`, and `slides`.
4. **Return the result cleanly:** Share the presentation title, slide count, chosen theme, and the direct `editUrl` so the user can open and present or refine it immediately in Engage Decks.
