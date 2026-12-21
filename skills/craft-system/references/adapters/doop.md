# Adapter: Doop

Use [Doop's MCP server](https://doop.design/docs/mcp), on doop.design or a self-hosted instance. A Doop frame is a full HTML document rendered in a sandboxed iframe, so a board is HTML: styles on each element (`style="…"`), every colour and size that has a token as `var(--token)`, and a `<style>` block only for what an attribute can't say (states, pseudo-elements, media queries, keyframes, the reset). Doop writes the token values into every frame that names them, so never redeclare tokens on `:root`.

| Skill verb | In Doop |
|---|---|
| Start | `get_guide({topic: "doop-instructions"})` once per session, then `get_canvas` for pages, frames, tokens, components and style guides (`view: "pages"` first on a large canvas). `set_status` with what you're working on, and the same `agent_name` on every call |
| Register tokens | After the person approves the foundations: `create_tokens` for new tokens (the CSS custom property name, a type and a value; an alias is `var(--other)`), `set_tokens` to change or rename them, `set_token_themes` for themes such as dark. Tokens are canvas-wide, so registering them is part of that approval, not before it; then rebind the foundation boards to the tokens. Doop holds colour, opacity, radius, spacing, container, breakpoint, font family, weight and size, line height and letter spacing; anything else (shadows, durations, easings) goes on the foundations board as text, marked "not registered in Doop" |
| Make a component | After the person approves it: `create_component` from markup and CSS, or from an element already in a frame; its variants are props. Its main lands on Doop's Components page. `update_component` changes every instance at once, so propagate through it, never instance by instance |
| Read the design system | `get_tokens`; `list_components`, then `get_component` for a component's template, CSS and props; `get_guidelines` for each style guide `get_canvas` lists |
| Read exact values | `inspect_frame` for computed styles and boxes (`selectors` for the elements you need), `get_frame` for the HTML. Never read sizes or colours from a screenshot |
| Create a board | `create_frame` (one frame per board, empty `html`, the board's `width` and `height`) on the page's `pageId`, named after what it shows (for example `Guide · Buttons`) |
| Build a section | `append_frame_html` into the board, one complete section per call in document order (`start: true` on the first chunk, `done: true` on the last); use `var(--token)` for every colour and size that has a token |
| Reuse a piece | A component `list_components` shows goes in as `<doop-use component="…">` with its props, never redrawn; a variants × states matrix is a grid of instances. Anything else: copy its markup from `get_frame` |
| Make a state variant of a board | Doop has no duplicate: `get_frame` the main board, `create_frame` with that HTML beside it (instances stay `<doop-use>`), then `edit_frame_html` only what the state changes |
| Look at it | `get_frame_screenshot` after each section; `inspect_frame` lists clipped text, overflow and overlaps as `problems` |
| Fix clipping | `update_frame` with `fit_to_content: "height"` once the stream is done; don't guess heights |
| Temporary exploration area | a page of its own (`create_canvas_page`, `Exploration · <topic>`). After the pick, `delete_frame` its frames, then remove the page with `set_canvas_pages` (a page that still holds frames can't be deleted) |
| Finish | `set_status` with an empty string |

Notes:
- Never call `set_frame_approval` unless the person asks: sign-off is theirs.
- Doop is multiplayer: check `updatedBy` and `updatedAt` in `get_canvas`, and don't edit a frame someone else touched moments ago.
- Fonts: a family `get_canvas` lists under `fonts` or `webFonts` only needs naming in CSS. A brand font that is in neither goes in with `upload_font`.
- Repeated rows: fixed-width slots (`width` + `flex-shrink: 0`) for icons and trailing actions, so columns line up.
- Don't show frame ids to the person; refer to boards by name.
- Doop's guide asks for tokens and components before the first frame. Here they wait for the person's approval of the foundations and of each component; where the guide and the skill disagree on process (stops, approvals), the skill wins; on how a Doop tool works, the guide wins.
