# CMDB Class Hierarchy Explorer — Feature Documentation

**Feature:** UI Page showing the CMDB class tree with on-demand CI counts
**Tables:** `sys_ui_page`, `sys_script_include` (records); reads `sys_db_object`, `cmdb_ci`, `sys_store_app`
**Surfaces:** Classic UI, `/cmdb_hierarchy_ajax.do`
**Scope:** Global
**Platform release:** Zurich
**Last Updated:** 2026-12-06

> Install by importing the two `src/` records (see [Deploying / importing](#deploying--importing)).

---

A ServiceNow **UI Page** that renders the full CMDB class tree (every table
descending from `cmdb_ci`) as a collapsible, numbered hierarchy, with
on-demand CI counts per class. Built for architects/admins who need to see
the CMDB class model and where the data actually lives.

Access it at: **`https://<instance>/cmdb_hierarchy_ajax.do`**

---

## What it does

- **Renders the class hierarchy** — recursively walks `sys_db_object.super_class`
  starting at `cmdb_ci`, producing a nested tree with stable dotted hierarchy
  numbers (`1`, `1.1`, `1.1.2`, …). The number is generated server-side so it
  stays stable even when classes are hidden.
- **Collapse / expand** — the tree loads with the **first level open** (root
  expanded, every deeper node collapsed). Each node with children has a caret
  toggle; **Expand all** / **Collapse all** buttons act on the whole tree.
- **On-demand CI counts** — the **Show counts** button calls the Script Include
  (`getCiCounts`) via GlideAjax and fills a `(n)` count next to each class.
  Counts roll up into subtree totals.
- **Hide empty classes** — once counts are loaded, hides any class whose entire
  subtree has zero CIs (CSS-driven, using the rolled-up subtotal).
- **Quick-action links** — each row reveals (on hover/focus) three glyph links:
  list view (`☰`), table definition (`⚙`), and new record (`＋`), each opening
  in a new tab. They grant no extra access — the target pages enforce their own
  ACLs.
- **Alternating row shade** — re-computed client-side ("restripe") whenever rows
  are shown/hidden so the zebra striping always matches what's visible.

---

## Components

| Record | Type | Scope | sys_id |
|---|---|---|---|
| `cmdb_hierarchy_ajax` | UI Page (`sys_ui_page`) | Global | `f43ed1f2877c471ca5fea7530cbb35e0` |
| `CMDBHierarchyAjax` | Script Include (`sys_script_include`) | Global | `dacf91f687bc471ca5fea7530cbb3513` |

The UI Page record holds **all three fields inline**:

- **HTML** (`html`) — Jelly template: CSS, the server-side `<g:evaluate>` tree
  builder, and `<g:no_escape>` output.
- **Client script** (`client_script`) — browser-side collapse/expand, count
  loading, hide-empty, and restripe logic.
- **Processing script** — intentionally empty (this page does not submit a form).

### File inventory

| File | Purpose |
|---|---|
| `src/global/sys_ui_page/sys_ui_page_f43ed1f2877c471ca5fea7530cbb35e0.xml` | Exported UI Page record (HTML, client script, empty processing script). |
| `src/global/sys_script_include/sys_script_include_dacf91f687bc471ca5fea7530cbb3513.xml` | Exported Script Include record (`getCiCounts`). |
| `update-set/` | Deployable update set, once exported from the PDI. |

> These are single-record **unload XML** exports and are the source of truth. The
> older split files (`*.client_script.js`, `CMDBHierarchyAjax.js`, and a raw Jelly
> page that computed counts at render time) were consolidated into these two records.

---

## How it works (data flow)

1. **Server render** — On page load, `<g:evaluate>` runs `getChildTables('cmdb_ci', '')`,
   which recurses through `super_class` children (ordered by label) and emits the
   nested `<ol>/<li>` structure. Each `<li>` carries `data-class="<table_name>"`
   so the client can map counts onto it later. Structure only — **no counts at
   render time** (keeps first paint fast).
2. **First paint** — Every node with children renders `class="collapsed"` except
   the root, so only the first level is visible. The hiding is pure CSS
   (`li.collapsed ol { display: none }` — a **descendant** selector, not `>`;
   see the editing gotcha below). The caret direction is driven by
   `aria-expanded` (`.ci-toggle[aria-expanded="true"]` rotates it), so CSS and
   the accessible state stay in lockstep. A `window load` handler runs
   `cmdbRestripe()` once so the zebra shade matches the collapsed view.
3. **Counts (on demand)** — **Show counts** → `GlideAjax('CMDBHierarchyAjax')` →
   `getCiCounts` runs one `GlideAggregate` on `cmdb_ci` (`COUNT` grouped by
   `sys_class_name`) and returns `{ counts: { class: n } }` as JSON. Classes with
   zero CIs are simply absent and treated as 0 client-side.
4. **Roll-up & filter** — The client writes each direct count, computes subtree
   subtotals (`data-subtotal`), and enables **Hide empty classes**, which is a
   pure CSS filter on `li[data-subtotal="0"]`.

---

## Security

- **The Script Include role check is the real boundary.** A `client_callable`
  Script Include is reachable by **any authenticated user** via `xmlhttp.do`,
  independent of who can open the UI Page. `getCiCounts` enforces
  `gs.hasRole('itil')` and logs unauthorized attempts. **Tighten this role**
  (e.g. `cmdb_admin` / `asset`) if this should be an architect-only tool.
- **No PII exposed** — the API returns only class names and counts.
- **Errors reveal nothing internal** — failures are logged server-side
  (`gs.error`) and returned as a generic `server_error`.
- **Scope:** currently **Global**. The Script Include access is
  `package_private`. Consider moving to a scoped app if this graduates from a
  utility tool.

---

## Accessibility (Section 508 / WCAG 2.0 AA)

- Caret toggles are real `<button>` elements with `aria-expanded` and dynamic
  `aria-label` ("Expand/Collapse <class>"); leaf rows get an empty placeholder
  cell (the fixed grid gutter reserves the column, so numbers stay aligned).
  `aria-expanded` is also what the CSS uses to rotate the caret, so the visual
  and the assistive-tech state can never drift apart.
- Caret keyboard focus is shown by a **colour change** rather than an outline
  ring — the ring overlapped the adjacent number, and an outline `:focus` box
  could not be made to fit the tight gutter. Softer than an outline, but the
  focus cue is preserved. Mouse clicks show no box at all.
- Quick-action links keep focus order (revealed via `opacity`, not `display`)
  and have unique `aria-label`s and visible focus outlines.
- All text colors meet the 4.5:1 contrast minimum on both white and the
  `#f0f0f0` shaded rows.

---

## Deploying / importing

**Option A — Import XML (quick, per record):**
1. Navigate to the target list (`System UI > UI Pages`, and
   `System Definition > Script Includes`).
2. Right-click the list header → **Import XML** → upload the matching file.
3. Repeat for both records.

**Option B — Update Set (preferred for promotion):**
Add both records to an update set and promote normally. Both are global-scope.

After import, confirm the Script Include `CMDBHierarchyAjax` is **Active** and
`Client callable = true`, then open `/cmdb_hierarchy_ajax.do`.

---

## Tests

| # | As | Do | Expect |
|---|---|---|---|
| 1 | admin | Open `/cmdb_hierarchy_ajax.do` | Title shows the CMDB CI Class Models app name, version and description. Tree shows `cmdb_ci` expanded and its first-level children collapsed. |
| 2 | admin | Click a caret, then **Expand all** and **Collapse all** | Child lists open and close; carets rotate; row shading stays alternating on visible rows. |
| 3 | `itil` user | Click **Show counts** | A `(n)` count appears on every class; button becomes **Refresh counts**; **Hide empty classes** enables. |
| 4 | `itil` user | Click **Hide empty classes** | Every class whose subtree has zero CIs disappears; shading re-stripes. |
| 5 | user without `itil` | Click **Show counts** | Button reads **Counts unavailable — retry**; a `CMDBHierarchyAjax: unauthorized count request` warning appears in the system log. |
| 6 | admin | Hover a row and tab through its glyph links | List view, table definition and new-record links appear on hover/focus and open in a new tab. |
| 7 | keyboard only | Tab to a caret and press Enter/Space | Node toggles; the caret's accessible name changes between "Expand …" and "Collapse …". |

---

## ⚠️ Editing gotcha — the HTML field is parsed as XML (Jelly)

The UI Page **HTML field must be well-formed XML before the JavaScript runs**.
Keep these rules in mind when editing the `<g:evaluate>` or `<style>` blocks:

- **`&` → `&amp;`** — a logical `&&` must be written `&amp;&amp;`. A bare `&`
  triggers "entity name must immediately follow the '&'".
- **`<` → `&lt;`** — a bare `<` (e.g. `a < b`) starts a tag. (`>` alone is
  tolerated, which is why `length > 0` is fine.)
- **No tag-like text in comments** — `<button>` inside a CSS/JS comment is read
  as a real, unclosed element ("element type button must be terminated").
- **Keep tags statically shaped** — `<tag attr="...">`. Put conditionals only
  *inside* a quoted attribute value, e.g.
  `class="' + (cond ? 'collapsed' : '') + '"` — never inject a whole attribute
  conditionally (`'<li'` + (cond ? ' class="x"' : '') + '>'` breaks the parse).
- **Avoid the `>` child combinator in the `<style>` block** — a `>` in a UI
  Page style can be emitted as `&gt;`, which makes the selector invalid CSS so
  the browser silently drops the rule (symptom: the styling/behavior just
  doesn't happen, no error). Use descendant selectors (`a b`), attribute
  selectors (`[aria-expanded="true"]`), or `:scope` in **client-script**
  `querySelectorAll` (that's plain JS, where `>` is fine).

None of this applies to the **Client script** field — that's plain JS, no
escaping needed.

### ⚠️ Editing gotcha — OOTB Polaris styles outrank bare class selectors

The platform's Polaris stylesheet styles raw form controls, e.g.
`BUTTON:not(.btn) { border…; background…; border-radius…; min-width: 2.25em;
padding: 6px 9px }`. That selector's specificity is **(0,1,1)** (element +
the class inside `:not()`), so it **beats a single-class rule like `.ci-toggle`
(0,1,0)** — your `border: none` / `width` resets silently lose and the control
renders with a native-looking box and a 2.25em min-width.

- **Symptom:** a button/input you styled shows an unwanted border/background/box
  or is wider/taller than you set, and your rule looks correct in the source.
- **Fix used here:** scope the caret rules under the tree's ID
  (`#cmdb-tree .ci-toggle`, specificity **(1,1,0)**) and explicitly reset
  `min-width`/`min-height`/`border-radius`/`padding`/`border`/`background`.
  Prefer an ID-scoped selector over `!important` for this.
- The toolbar buttons dodge the rule entirely because they carry `.btn`
  (`btn btn-primary` / `btn btn-default`), which `:not(.btn)` excludes.

### ⚠️ Editing gotcha — each `.ci-row` is a 2-column grid

`.ci-row` is `display: grid` with a fixed caret gutter and a single
`.ci-content` cell holding everything else (number, label, count, links).
Two consequences:

- The row must have **exactly two grid children** — the toggle and `.ci-content`.
  Don't add a third direct child to `.ci-row` or it lands in a phantom third
  column.
- Client-script lookups into a row go **through `.ci-content`**:
  `:scope > .ci-row > .ci-content > strong` / `> .ci-count`. The toggle
  button is the exception — it stays a direct child
  (`:scope > .ci-row > button.ci-toggle`).

---

## Compatibility

- Built and tested on **Zurich**. Uses only long-established APIs (`GlideRecord`,
  `GlideAggregate`, `GlideAjax`, `AbstractAjaxProcessor`, classic Jelly UI Page) and no
  release-specific behaviour, so earlier releases are likely to work but have not been
  tested.

---

## Release history

**1.0 (2026-12-06)**: first public release.

- Server-rendered class tree from `cmdb_ci` with stable dotted numbering.
- On-demand CI counts from a single `GlideAggregate`, role-gated and logged.
- Hide empty classes, using rolled-up subtree totals.
- Quick-action links (list, table definition, new record) per class.
- Collapse/expand with per-node carets and Expand all / Collapse all.
- Accessible alternating row shading, recomputed as rows show and hide.

---

## Ideas

- Tighten the default `getCiCounts` role from `itil` to `cmdb_admin` or `asset`.
- Persist expand/collapse state, or deep-link to a specific class.
- Package as a scoped application.
