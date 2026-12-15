---
name: byengage-posts-create-poster
description: Design and visually inspect an Arabic or English social poster in Engage Posts via Engage MCP, verify the rendered PNG preview for typography and layout balance, refine if needed, and return the direct Studio link.
---

# Create an Engage Posts Poster

Use the connected `byengage` MCP server to create a crisp, on-brand Arabic or English poster in **Engage Posts**, visually inspect the rendered PNG preview, and deliver a Studio link ready for final export.

## Workflow

1. **Check options and brand identity:** Call `byengage_posts_list_options` to see available templates, formats, backgrounds, fonts, and the user's saved brand colors and handle.
2. **Draft strong, concise copy:**
   - Match the visual template to the message (`editorial`, `statement`, `proof`, `versus`, `drop`, `sale`, `quote`, `handnote`, etc.).
   - Keep Arabic headlines punchy, natural, and scannable. Never use decorative guillemets or em-dashes, and never use personal or family names in examples.
3. **Create and visually inspect:** Call `byengage_posts_create_poster`. The tool returns the actual rendered PNG preview.
   - Inspect the rendered PNG carefully for line wrapping, contrast, visual hierarchy, and Arabic readability.
   - If anything looks cramped or off-balance, call `byengage_posts_edit_design` to refine it and re-inspect the updated PNG.
4. **Deliver the final result:** Show the final design summary, full post text (if drafted), and the direct `studioUrl` so the user can open and export or publish from Engage Posts Studio.
