# Huisstijl contributor instructions

- This package is the single source of colours and shared components for ControlDeck, Myscripts and pcmanager. Projects must not redefine token values.
- Colours only as tokens in `css/tokens.css`, defined for both dark (default) and `data-theme="light"`. `components.css` uses `var(--…)` only; a test enforces it.
- Components in `react/` contain markup and behaviour only — no inline colours or layout CSS.
- Icons are original drawings. Do not copy code, CSS or assets from ProxMenux (GPL-3.0) or other projects; inspiration only.
- Every change: update `demo/index.html` when a component is added or changed, run `npm test` and `npm run typecheck`, and check the demo in both themes and at 375px width.
- Version format is yyyy.mm.dd.buildnr in `VERSION` (package.json: yyyy.mm.dd+buildnr); bump both and tag `v<VERSION>` for every release. Removing or renaming a class or token breaks projects: say so in the commit.

## graphify

This project has a knowledge graph at graphify-out/ with god nodes, community structure, and cross-file relationships.

When the user types `/graphify`, use the installed graphify skill or instructions before doing anything else.

Rules:
- When graphify-out/graph.json exists, run `graphify query "<question>"` before your first grep, search or source-file read for a codebase question, and put this rule in every subagent prompt that explores code. Read raw files only for lines the graph or an earlier read already located. Use `graphify path "<A>" "<B>"` for relationships and `graphify explain "<concept>"` for focused concepts. These return a scoped subgraph, usually much smaller than GRAPH_REPORT.md or raw grep output.
- Dirty graphify-out/ files are expected after hooks or incremental updates; dirty graph files are not a reason to skip graphify. Only skip graphify if the task is about stale or incorrect graph output, or the user explicitly says not to use it.
- If graphify-out/wiki/index.md exists, use it for broad navigation instead of raw source browsing.
- Read graphify-out/GRAPH_REPORT.md only for broad architecture review or when query/path/explain do not surface enough context.
- After modifying code, run `graphify update .` to keep the graph current (AST-only, no API cost).
- A committed graphify-out/graph.json is rewritten whole on every build, so a large diff to it in a pull request is expected. Do not flag it as churn or suggest skipping the graph rebuild or its hooks.
