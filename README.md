# se16n

[![abap2UI5-addons](https://img.shields.io/badge/abap2UI5--addons-app-1873b4)](https://github.com/abap2UI5-addons)
[![ABAP](https://img.shields.io/badge/ABAP-Cloud%20%7C%20Standard%20%E2%89%A5%207.50%20%7C%207.02-blue)](#installation)
[![abap2UI5](https://img.shields.io/badge/requires-abap2UI5-blue)](https://github.com/abap2UI5/abap2UI5)
[![layout-management](https://img.shields.io/badge/requires-layout--management-blue)](https://github.com/abap2UI5-addons/layout-management)
[![range-filter](https://img.shields.io/badge/requires-range--filter-blue)](https://github.com/abap2UI5-addons/range-filter)
[![License](https://img.shields.io/github/license/abap2UI5-addons/se16n)](LICENSE)
<br>
[![CI](https://img.shields.io/github/actions/workflow/status/abap2UI5-addons/se16n/ci.yaml?branch=main&label=CI)](https://github.com/abap2UI5-addons/se16n/actions/workflows/ci.yaml)
[![ABAP 7.02](https://img.shields.io/github/actions/workflow/status/abap2UI5-addons/se16n/ci-702.yaml?branch=main&label=ABAP%207.02)](https://github.com/abap2UI5-addons/se16n/actions/workflows/ci-702.yaml)
[![check-abap2UI5](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fabap2UI5-addons%2Fse16n%2Fbadges%2Fcheck-abap2ui5.json)](https://github.com/abap2UI5-addons/se16n/actions/workflows/ci.yaml)
[![abap2UI5](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fabap2UI5-addons%2Fse16n%2Fbadges%2Fabap2ui5.json)](https://github.com/abap2UI5-addons/se16n/actions/workflows/ci.yaml)

> [!WARNING]
> **Legacy - superseded by [app-system-cockpit](https://github.com/abap2UI5-addons/app-system-cockpit).**
> se16n is no longer developed. app-system-cockpit combines table-maintenance,
> se16n and table-content-loader in one app and builds on
> [ui-toolkit](https://github.com/abap2UI5-addons/ui-toolkit) instead of
> layout-management, popups and range-filter: `z2ui5_cl_se16_app_01` here is `z2ui5_cl_asc_app_select` there, `z2ui5_cl_se16_app_02` is `z2ui5_cl_asc_app_display`. Both can stay installed
> side by side - see
> [Switching from table-maintenance, se16n or table-content-loader](https://github.com/abap2UI5-addons/app-system-cockpit#switching-from-table-maintenance-se16n-or-table-content-loader).
> Saved layouts and variants are not taken over. New installations should use
> app-system-cockpit.

**Browse and filter table content in your browser - the classic SE16N, as an abap2UI5 app.**
Enter a table name, narrow the selection with select-options for every field,
pick a saved layout and see the result as a table whose columns you can
rearrange and save as a layout. It runs on ABAP Cloud, where there is no
SE16N, as well as on premise. A tool for developers and consultants.

> Part of [abap2UI5-addons](https://github.com/abap2UI5-addons) - addons and apps for [abap2UI5](https://github.com/abap2UI5/abap2UI5), installed with [abapGit](https://abapgit.org). Documentation: [abap2ui5-addons.github.io/se16n](https://abap2ui5-addons.github.io/se16n/).

## Why

Looking into a table is one of the most common things a developer does - and
on ABAP Cloud there is no SAP GUI and no SE16N to do it. se16n gives you the
same quick look as a browser app.

It is also a compact example of how the addons fit together: the selection
comes from [range-filter](https://github.com/abap2UI5-addons/range-filter),
the result table and its layouts from
[layout-management](https://github.com/abap2UI5-addons/layout-management).

## Installation

**Requirements**

- ABAP Cloud (S/4 Public Cloud, BTP ABAP Environment), S/4 Private Cloud or
  On-Premise, or SAP NetWeaver AS ABAP 7.50 or higher
- NetWeaver 7.02 - 7.40: the branch `702`, downported automatically from
  `main` on every push - pull abap2UI5, layout-management and range-filter from their `702` branches as well
- [abap2UI5](https://github.com/abap2UI5/abap2UI5)
- [abap2UI5-addons/layout-management](https://github.com/abap2UI5-addons/layout-management) -
  the result table and its layouts
- [abap2UI5-addons/range-filter](https://github.com/abap2UI5-addons/range-filter)
  (formerly selection-screen) - the select-options and their variants

**Renamed (2026-11).** `z2ui5_cl_tm_se16_01`/`_02` are `z2ui5_cl_se16_app_01`/`_02` now - the `tm` segment belongs to table-maintenance. After the pull abapGit lists the old classes as deleted in the repository: delete them, and update `?app_start=` links.

**Steps** - with [abapGit](https://abapgit.org), in this order:

1. [abap2UI5](https://github.com/abap2UI5/abap2UI5)
2. [abap2UI5-addons/layout-management](https://github.com/abap2UI5-addons/layout-management)
3. [abap2UI5-addons/range-filter](https://github.com/abap2UI5-addons/range-filter)
4. this repository - branch `main`, or `702` on NetWeaver 7.02 - 7.40

**Start** - run it like any abap2UI5 app: `?app_start=z2ui5_cl_se16_app_01`.
Before you open it to other users, read [Security](#security).

### Parallel installation (namespace rename)

To run a second copy next to the original in the same system, rename it the
way abap2UI5 itself is renamed: run the workflow **build-rename** (Actions →
build-rename → Run workflow) with the name your abap2UI5 installation was
renamed to - e.g. `ZMYUI5` or `/CA2UI5/`. It pushes the branch `rename_<name>`, in
which every object and every reference to abap2UI5 and to the addons this one
needs carries that name; pull it with abapGit. Rename abap2UI5 and every addon
of the installation with the same name.

## Usage

1. **Table** - enter the table name and press **Load**. The select-options for
   all its fields appear below; variants can be saved and loaded there.
2. **Layout** (optional) - **Choose Layout** picks a layout saved earlier for
   this table.
3. **Go** - shows the content, at most 100 rows. The settings button of the
   table opens the layout popup: columns, order, labels, sorting - saved per
   table. **Refresh** reads the data again.

| Class | Purpose |
|---|---|
| `z2ui5_cl_se16_app_01` | Start app: table name, selection, layout |
| `z2ui5_cl_se16_app_02` | Result list |
| `z2ui5_cl_se16_context` | Trimmed copy of abap-util's `zabaputil_cl_util_context`: the two utility methods the app uses and their helpers |
| `z2ui5_cx_se16_error` | Copy of abap-util's `zabaputil_cx_util_error`, the exception of the context class |

## Features

* SE16N transaction in your browser
* Select-options for every field of the table, with saved variants (range-filter)
* Result list with user-defined layouts per table (layout-management)

## Demo

### Selection
<img width="600" alt="Selection screen" src="https://github.com/user-attachments/assets/903c6a3b-a4bb-4c52-85c7-c63cc680580a" />

### View
<img width="600" alt="Table display" src="https://github.com/user-attachments/assets/43565e2b-0eab-47bc-a0ed-e822a476aeb4" />

## Security

This is a developer tool. It reads the contents of any table the user names, without an authorization check of its own — access is therefore only bounded by whatever restrictions exist on the underlying handler/service. Before using it beyond a development system, add your own authorization checks (e.g. `AUTHORITY-CHECK` on `S_TABU_DIS`/`S_TABU_NAM`) and restrict who may run the app.

**That is a deliberate decision, not an open item.** abap2UI5 itself has no
central authorization hook either: the framework leaves the check to the app,
and this addon leaves it to the installation. Which check is the right one -
`S_TABU_NAM`, `S_TABU_DIS`, an authorization object of your own, or what ABAP
Cloud releases - depends on the system the addon runs in, so none is built in
and none is planned. Whoever opens the app to more people than its developers
adds the check that fits their system.

## Development

```bash
npm ci
npm run check           # all gates below, as in CI
npm run lint            # abaplint, Standard ABAP (v750)
npm run check:702       # a scratch copy downported to 7.02 and linted (src/ untouched)
npm run check:cloud     # abaplint, ABAP Cloud
npm run check:abap2ui5  # abap2UI5-linter over apps and views
npm run rename          # namespace rename check
npm run unit            # ABAP Unit tests on abap2UI5's transpiled Node runtime
npm run downport        # downport the source to 7.02 syntax
npm run site            # the GitHub Pages site (VitePress) into build/site
npm run site:dev        # the same with the VitePress dev server
```

## Contributing

Issues and pull requests are welcome - whether you're fixing bugs, adding new
functionality, or improving documentation. Read
[CONTRIBUTING.md](CONTRIBUTING.md) first.

## License

MIT - see [LICENSE](LICENSE).
