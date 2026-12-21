# Adapter: Doop

Use [Doop's MCP server](https://doop.design/docs/mcp), on doop.design or a self-hosted instance. A Doop frame is a full HTML document rendered in a sandboxed iframe, so a board is HTML: styles on each element (`style="…"`), every colour and size that has a token as `var(--token)`, and a `<style>` block only for what an attribute can't say (states, pseudo-elements, media queries, keyframes, the reset). Doop writes the token values into every frame that names them, so never redeclare tokens on `:root`.

| Skill verb | In Doop |
|---|---|
| Start | `get_guide({topic: "doop-instructions"})` once per session, then `get_canvas` for pages, frames, tokens, components and style guides (`view: "pages"` first on a large canvas). `set_status` with what you're working on, and the same `agent_name` on every call |
| Read the design system | `get_tokens`; `list_components`, then `get_component` for a component's template, CSS and props; `get_guidelines` for each style guide `get_canvas` lists |
| Read exact values | `inspect_frame` for computed styles and boxes (`selectors` for the elements you need), `get_frame` for the HTML. Never read sizes or colours from a screenshot |
| Create a board | `create_frame` (one frame per board, empty `html`, the board's `width` and `height`) on the page's `pageId`, named `<n> · <page> · <state>`, at an explicit `x`/`y` so each page gets one row on the canvas, in the order of the confirmed scope; `create_canvas_page` for a new canvas page |
| Build a section | `append_frame_html` into the board, one complete section per call in document order (`start: true` on the first chunk, `done: true` on the last); use `var(--token)` for every colour and size that has a token |
| Reuse a piece | A component `list_components` shows goes in as `<doop-use component="…">` with its props, never redrawn. Anything else: copy its markup from `get_frame` |
| Make a state variant of a board | Doop has no duplicate: `get_frame` the main board, `create_frame` with that HTML beside it (instances stay `<doop-use>`), then `edit_frame_html` only what the state changes |
| Look at it | `get_frame_screenshot` after each section; `inspect_frame` lists clipped text, overflow and overlaps as `problems` |
| Fix clipping | `update_frame` with `fit_to_content: "height"` once the stream is done; don't guess heights |
| Temporary exploration area | a page of its own (`create_canvas_page`, `Exploration · <topic>`). After the pick, `delete_frame` its frames, then remove the page with `set_canvas_pages` (a page that still holds frames can't be deleted) |
| Finish | `set_status` with an empty string |

Notes:
- Doop's guide asks for its own brief, an inspiration search, and tokens and components before the first frame. Here `DESIGN.md` is the brief, and tokens and components come through `craft-system` or `craft-sync` after the person approves them, so don't call `create_tokens` or `create_component` unasked. Where the guide and the skill disagree on process (brief, stops, approvals), the skill wins; on how a Doop tool works, the guide wins.
- Never call `set_frame_approval` unless the person asks: sign-off is theirs.
- Doop is multiplayer: check `updatedBy` and `updatedAt` in `get_canvas`, and don't edit a frame someone else touched moments ago.
- Fonts: a family `get_canvas` lists under `fonts` or `webFonts` only needs naming in CSS. A brand font that is in neither goes in with `upload_font`.
- Repeated rows: fixed-width slots (`width` + `flex-shrink: 0`) for icons and trailing actions, so columns line up.
- Don't show frame ids to the person; refer to boards by name.
