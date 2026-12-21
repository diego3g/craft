# Adapter: Doop

Use [Doop's MCP server](https://doop.design/docs/mcp), on doop.design or a self-hosted instance. A Doop frame is a full HTML document rendered in a sandboxed iframe, so a board is HTML: styles on each element (`style="…"`), every colour and size that has a token as `var(--token)`, and a `<style>` block only for what an attribute can't say (states, pseudo-elements, media queries, keyframes, the reset). Doop writes the token values into every frame that names them, so never redeclare tokens on `:root`.

| Skill verb | In Doop |
|---|---|
| Start | `get_guide({topic: "doop-instructions"})` once per session, then `get_canvas` for pages, frames, tokens, components and style guides (`view: "pages"` first on a large canvas). `set_status` with what you're working on, and the same `agent_name` on every call |
| Register tokens (import) | `get_tokens` first. A name that already exists **with a different value is a conflict** for the inventory stop, never a silent `set_tokens`. Then `create_tokens` under the code's names, kept exactly (`--color-accent`, `--sand-200`): Doop names are CSS custom properties, so they go in unchanged. After the person settles a conflict, `set_tokens` for it. Doop holds colour, opacity, radius, spacing, container, breakpoint, font family, weight and size, line height and letter spacing; types it can't hold (shadows, durations, easings) go on the foundations board as text, marked "not registered in Doop" |
| Guide page | `create_canvas_page` "Guide"; frames `Guide · Foundations · Colour`, `Guide · Foundations · Type & scales`, `Guide · Component index`, `Guide · <Component>`; content with `append_frame_html` in small sections, every value through `var(--token)` |
| Component index | One bordered table frame: name, variants, code path, status (`drawn` / `in code only`) |
| Draw a component | `create_component` from the code's markup and CSS, its variants as props (the main lands on Doop's Components page). One frame per component: a legend (its guideline text), examples, and a states matrix of `<doop-use>` instances; "proposed" states labelled as such |
| Read guide values (export) | `get_tokens` for token values (`format: "css"` gives one `:root` block per theme); `get_component` for a component's template and CSS; `inspect_frame` on component boards for sizes and colours; never `get_frame_screenshot` for values |
| Look at it | `get_frame_screenshot` after each section |
| Finish | `set_status` with an empty string |

In `design-sync.json`, `naming` stays "CSS custom property names as written in the source" and `tool` is a short label such as `doop: canvas 'Fieldnote', page 'Guide'`.

Fonts: a family `get_canvas` lists under `fonts` or `webFonts` only needs naming in CSS. If the code's font is in neither, add it with `upload_font`; if you can't, use the closest available family and note it in the legend.
