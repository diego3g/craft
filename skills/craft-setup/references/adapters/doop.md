# Adapter: Doop

Use [Doop's MCP server](https://doop.design/docs/mcp), on doop.design or a self-hosted instance. A Doop frame is a full HTML document rendered in a sandboxed iframe, so a board is HTML: styles on each element (`style="…"`), every colour and size that has a token as `var(--token)`, and a `<style>` block only for what an attribute can't say (states, pseudo-elements, media queries, keyframes, the reset). Doop writes the token values into every frame that names them, so never redeclare tokens on `:root`.

Setup writes `DESIGN.md` as a file in the repo. Doop is only used for the optional references board and, through `craft-system` (create) or `craft-sync` (import), the foundations.

| Skill verb | In Doop |
|---|---|
| Start | `get_guide({topic: "doop-instructions"})` once per session, then `get_canvas` for pages, frames, tokens, components and style guides (`view: "pages"` first on a large canvas). `set_status` with what you're working on, and the same `agent_name` on every call |
| Read what exists | `get_canvas` (pages, fonts, tokens, components, style guides), `get_tokens`, `get_guidelines` for each style guide; `inspect_frame` / `get_frame` for exact values |
| References board (optional) | A page "References" (`create_canvas_page`); one frame per reference named `Reference · <name>`, with its image (if the person shared one, uploaded with `upload_asset`) and two short lists, **Take** and **Avoid**, written with `append_frame_html` |
| Look at it | `get_frame_screenshot` after building the board |
| Finish | `set_status` with an empty string |
