---
name: byengage-posts-create-carousel
description: Create a multi-slide Arabic or English carousel (2 to 10 slides) in Engage Posts via Engage MCP, inspect the rendered PNG previews for visual consistency, refine any slide, and return the direct Studio link.
---

# Create an Engage Posts Carousel

Use the connected `byengage` MCP server to build a cohesive Arabic or English carousel in **Engage Posts** and verify every slide visually before handing it off.

## Workflow

1. **Inspect options and brand:** Call `byengage_posts_list_options` to retrieve saved brand identity, formats (default `ig-portrait` 1080x1350), backgrounds, and templates.
2. **Structure the slide arc (2 to 10 slides):**
   - Slide 1: strong hook (`editorial` or `statement`) with short eyebrow and clear headline.
   - Middle slides: concise, one-idea-per-slide progression (`carousel`, `editorial`, `versus`, `proof`, or `handnote`).
   - Final slide: clean takeaway and clear CTA.
   - Avoid decorative guillemets, em-dashes, and personal/family names.
3. **Generate and visually QA:** Call `byengage_posts_create_carousel`. Inspect the returned PNG previews, and call `byengage_posts_preview` for any remaining slides beyond slide 4.
   - If any slide has awkward wrapping or weak hierarchy, call `byengage_posts_edit_design` on that `slideIndex` and verify the updated PNG.
4. **Deliver:** Present the slide overview, full post text, and direct `studioUrl` to open the carousel in Engage Posts Studio.
