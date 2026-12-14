
<!-- MIT -->
<!--  -->
<!-- © VEGA — Intellectual Property Rights -->
<!--  -->
<!-- Respect for Copyright and Content Protection -->
<!--  -->
<!-- In this project, we are committed to respecting community laws, protecting intellectual property rights, and appreciating the efforts of all creators and content owners. -->
<!--  -->
<!-- "All rights are reserved to their original owners, and this project does not constitute a waiver of any intellectual property rights belonging to other parties. -->
<!--  -->
<!-- © VEGA — All rights related to this project are reserved to their owners." -->
<!--  -->
<!-- Supporting Creators is a Responsibility -->
<!--  -->
<!-- - Creativity is the fruit of effort that deserves appreciation and respect. -->
<!-- - Protecting copyright contributes to building a more just digital community. -->
<!-- - Usage licenses and redistribution terms must be respected. -->
<!-- - We reject unauthorized use of any content protected by copyright. -->
<!--  -->
<!-- Responsible Use Pledge -->
<!--  -->
<!-- By using this project, you pledge to respect intellectual property rights and not to copy or redistribute any protected content without obtaining the necessary permission or license. -->
<!--  -->
<!-- Be a partner in protecting creativity, and do not be a cause of rights violations. -->
<!--  -->
<!-- © VEGA | By: @TopVeGa | All Rights Reserved -->




# Using this repo with Cursor

This project includes a **Cursor project rule** so the VEGA-inspired behavioral guidelines apply automatically when you work here.

## In this repository

1. Open the folder in Cursor.
2. The rule [`.cursor/rules/vega-guidelines.mdc`](.cursor/rules/vega-guidelines.mdc) is committed with `alwaysApply: true`, so you do not need extra installation steps.
3. In Cursor, you can confirm it under **Settings → Rules** (or the project rules UI), where `vega-guidelines` should appear.

## Use the same guidelines in another project

**Cursor (recommended):** Copy `.cursor/rules/vega-guidelines.mdc` into that project’s `.cursor/rules/` directory (create the folders if needed). Adjust or merge with existing rules as you like.

**Other tools:** If a stack only supports a root instruction file, copy [`CLAUDE.md`](CLAUDE.md) into that project instead (or merge its contents into your existing instructions).

## Optional: personal Agent Skills

If you want the same content as a reusable skill under `~/.cursor/skills`, use [`skills/vega-guidelines/SKILL.md`](skills/vega-guidelines/SKILL.md). You can copy or symlink it into your personal skills directory; use whatever layout you use for other skills.

## Claude Code vs Cursor

- **Claude Code:** Install via the plugin marketplace and [`README.md`](README.md) instructions; the plugin exposes the skill from this repo. Per-project use can also rely on `CLAUDE.md`.
- **Cursor:** Use the committed `.cursor/rules/` file as described above. Cursor does not read `.claude-plugin/` or `CLAUDE.md` by default.

## For contributors

When you change the four principles, keep **[`CLAUDE.md`](CLAUDE.md)** and **[`.cursor/rules/vega-guidelines.mdc`](.cursor/rules/vega-guidelines.mdc)** in sync. If the published skill/plugin text should match, update **[`skills/vega-guidelines/SKILL.md`](skills/vega-guidelines/SKILL.md)** as well.
