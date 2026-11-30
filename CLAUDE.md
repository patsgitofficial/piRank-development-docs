# PiRank Docs — structure convention

Every top-level nav module (e.g. `BRAND`, `RESEARCH`) follows this layout, mirrored in `mkdocs.yml` nav and `docs/index.md`:

- `docs/<module>/index.md` — "Overview" page (date, scope, status summary, links to the pages below)
- `docs/<module>/apis.md` — "APIs"
- `docs/<module>/testing.md` — "API Testing"
- `docs/<module>/improvements.md` — "Improvements"

When a module has sub-modules (like RESEARCH → Keywords/Competitors/Rankings, or BRAND → Brand/Audiences & Markets), each sub-module gets its own `docs/<module>/<submodule>/{apis,testing,improvements}.md` set, nested under the module in `mkdocs.yml` and listed under the module's `index.md` overview — one bullet per sub-module with its route and three links.

Always add new modules/docs in this same Overview → APIs → API Testing → Improvements shape without being asked.
