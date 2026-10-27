# antdv-next

**Status: mapped from the official documentation, not yet used in a real page.** Nothing here was verified by running or reading the library's source. Sources: the Modal and Form pages and the migration guide at antdv-next.com, and the component changelog (latest version listed when read: 1.7.0). Re-read the pages for the installed version before relying on a row.

## Role mapping

| Role | antdv-next |
|---|---|
| Visibility binding | `v-model:open` on `Modal` |
| After-open event | `afterOpenChange(open: boolean)`, called when the open or close animation ends; Vue usage `@afterOpenChange`. Act when `open` is `true` |
| After-close event | `afterClose` |
| Destroy content on close | `destroyOnHidden`. The older `destroyOnClose` is deprecated in its favor (migration guide). Without it, the Modal's state is kept for the component's lifecycle |
| Form instance methods | `resetFields(nameList?)` resets values, status, and validation results; `clearValidate(nameList?)` clears validation only; `validateFields()` returns a promise of the values; `validate()` is an alias of it; also `setFieldsValue`, `getFieldsValue`, `setFieldValue`, `scrollToField` |
| Form events | Vue event names drop the React `on` prefix: `@finish`, `@finishFailed`, `@valuesChange`, `@fieldsChange`, `@validate` |
| Confirm dialog | `Modal.confirm(...)` |
| Message toast | `message.success` / `.warning` / `.error` |
| Popover confirm | `Popconfirm` |

## Unverified

These are the places where the Element Plus entries in [the main page](../SKILL.md) assume behavior that this library may not share. Read the source before settling any of them, then move the answer into a proper entry.

- **The form looks store-driven.** The docs describe `initialValues`, `getFieldsValue`, and `setFieldsValue`, which is the Ant Design store model, not Element Plus's `:model` binding. Whether "initial values `null`, build a fresh object on every reset" holds, and whether `resetFields()` returns to `initialValues` or to the current object, is not established. The whole-model replacement rule in [the Element Plus reference](element-plus.md) does not carry over until this is read.
- **`Drawer` has no `afterOpenChange`.** The component changelog (1.6.0, #976) says the never-implemented `afterOpenChange` declaration and docs were removed from `Drawer`. Find the drawer's echo hook in its source before assuming the Modal's.
- **`Modal.confirm` is callback style** (`onOk`). Whether an awaitable form exists is not checked.
- **Value of a cleared control**: not checked.
- **Close event timing for `Modal`** (whether a handler fires on programmatic close, as Element Plus's `close` does): not checked.
