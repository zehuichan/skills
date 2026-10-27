# Vant

**Status: mapped from an existing H5 project's conventions and the Vant documentation, not verified against Vant's source.** The project facts were checked against a real H5 repository; the component rows are from Vant 4 documentation and should be re-read for the installed version.

## Role mapping

| Role | Vant |
|---|---|
| List and paging | `van-list` with a `finished` flag; each successful request appends to `tableData` and then does `pageNum++`; `pageSize` is 10 |
| Edit carrier | `van-popup`, or a route page |
| Visibility binding | `v-model:show` on `van-popup` |
| After-open event | `@opened` on `van-popup` |
| Form | `van-form`: `validate()` and `resetValidation()`. There is no `resetFields`; reset values by replacing the model object |
| Message toast | `showToast`, `showSuccessToast`, `showFailToast` |
| Loading toast | `showLoadingToast`, closed with `closeToast` |
| Confirm dialog | `showConfirmDialog(...)`; rejects on cancel |
| Popover confirm | none; use the confirm dialog |

## Project conventions seen in the H5 repository

- The cache name is PascalCase, equals the route `name` (for example `WarehouseOrderIndex`), and the route `meta` carries `keepAlive`, `titleKey`, and `showNavBar`.
- Permissions follow the role enum and a route flag `meta.ignoreAuth`, not permission codes.
- Visible text goes through `$t('module.page.key')`.
- No `mapping.js`; list fields are written in the page.
- API module directory, the five function names, and URL shapes match the PC project.

## Pitfalls

None recorded yet. Add an entry only after reading Vant's source or reproducing the failure, in the same symptom, cause, fix, source format as the main page.
