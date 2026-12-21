# Doop adapter scenario

Use a scratch Doop canvas connected through Doop's MCP server (doop.design or a self-hosted instance). In the scratch code project, define `--color-accent` in a source token file and a `Badge` component with Default and Error variants.

1. Ask `craft-sync` to import the design system into Doop. Confirm the inventory and select Badge. Expect `--color-accent` registered under its code name, a Guide page, and a Badge component whose variants are props, shown on its guide frame as `<doop-use>` instances. Verify that the guide reads back the token value and that the saved sync baseline uses the code name.
2. Ask `craft-states` for the main and empty Orders screens in Doop. Approve those states. Expect one frame per state on the confirmed page, laid out in one row, with Badge placed as an instance and every colour through `var(--token)`. Ask `craft-critique` to review the empty state and expect a screenshot plus readings from `inspect_frame`, not from the image.
3. Ask `craft-explore` for alternate layouts of Orders. Expect a separate temporary page with Current and the alternatives. Pick one and verify that the temporary page and its frames are removed after the pick is applied.
4. Change the accent token in Doop and ask `craft-sync` to export. Expect a proposed diff against the source token file and an approval stop before the write.

The adapter was written from Doop's MCP server source (tool names, input schemas and the `doop-instructions` guide). These prompts have not been run against a live canvas yet.
