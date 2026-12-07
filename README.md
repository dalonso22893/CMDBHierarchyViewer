# CMDB Hierarchy Viewer

A ServiceNow UI Page that shows the full CMDB class model, every table that extends
`cmdb_ci`, as a collapsible, numbered tree, with CI counts per class on demand. Use it to
see how the class hierarchy is shaped and where your CMDB data actually lives.

## Features

- **Full class tree** from `cmdb_ci` down, with stable dotted numbering (`1`, `1.1`,
  `1.1.2`, …). It opens with the first level expanded; each branch has its own caret,
  and **Expand all** / **Collapse all** act on the whole tree.
- **CI counts on demand.** **Show counts** loads the number of CIs in each class with a
  single aggregate query and rolls them up into subtree totals. Nothing is counted
  until you ask, so the page opens quickly even on large CMDBs.
- **Hide empty classes.** Once counts are loaded, hide every branch that contains no CIs.
- **Quick links** on each row, shown on hover or keyboard focus: the class's list view,
  its table definition, and a new-record form, each in a new tab.
- **Accessible.** Real buttons with `aria-expanded` and descriptive labels, full keyboard
  support, and text contrast of at least 4.5:1 (WCAG 2.0 AA).

## Requirements

- Tested on the Zurich release. It uses only long-established APIs (`GlideRecord`,
  `GlideAggregate`, `GlideAjax`, Jelly UI Pages).
- Global scope. No plugins beyond the CMDB. If the CMDB CI Class Models store app
  (`sn_cmdb_ci_class`) is installed, the page header shows its name and version.
- An admin to import the two records.

## Install

1. Download the two record files from [`src/global/`](src/global/).
2. In your instance, open **System UI > UI Pages**, right-click the list header, choose
   **Import XML**, and upload
   `sys_ui_page/sys_ui_page_f43ed1f2877c471ca5fea7530cbb35e0.xml`.
3. Open **System Definition > Script Includes** and import
   `sys_script_include/sys_script_include_dacf91f687bc471ca5fea7530cbb3513.xml` the same way.
4. Check that the Script Include **CMDBHierarchyAjax** is **Active** with
   **Client callable** checked.

To move it between instances, capture both records in an update set.

## Use

Open `https://<your-instance>/cmdb_hierarchy_ajax.do`.

## Security

The page itself shows only table names and labels. CI counts come from a client-callable
Script Include, which any signed-in user can call directly, so the Script Include checks
the role itself. By default it requires **`itil`**; to limit counts to CMDB
administrators, change the `gs.hasRole('itil')` check in `CMDBHierarchyAjax` to a role
such as `cmdb_admin`. The quick links grant no extra access: each target page enforces
its own ACLs.

## Documentation

[docs/CMDBHierarchyViewer_Documentation.md](docs/CMDBHierarchyViewer_Documentation.md)
covers how it works, accessibility details, a test checklist, and editing gotchas for
anyone changing the UI Page (Jelly XML escaping and Polaris style conflicts).

## Repository layout

```
CMDBHierarchyViewer/
├── docs/          Full documentation
├── update-set/    Reserved for an exported update set
└── src/global/    The two ServiceNow records, as exported XML
    ├── sys_ui_page/          cmdb_hierarchy_ajax (UI Page)
    └── sys_script_include/   CMDBHierarchyAjax (Script Include)
```

## License

[MIT](LICENSE)
