# Element Plus

Verified against the `element-plus` 2.14.0 source in `node_modules`, and against a project that wraps `el-dialog` and `el-drawer`. Paths are relative to the package. Sections that cite a path under `es/` were read there; sections that say "the project's" wrapper were read in that project.

## Whole-model replacement and `resetFields()` must share a tick

- **Symptom.** A page replaces its whole form object, for example "add the next order" after a save, and also needs the validation state cleared. Calling `resetFields()` after an `await` or `nextTick` puts the new object's fields back to the values they had when the form mounted. Calling only `clearValidate()` leaves the assignment free to trigger change validation and show errors on a form that was just reset.
- **Cause.** Reading `es/components/form/src/form-item.vue_vue_type_script_setup_true_lang.mjs`:
  - Each form item captures `initialValue` once, when it mounts (`setInitialValue` inside `onMounted`), and again if its `prop` changes.
  - `resetField()` writes `cloneDeep(initialValue)` into `formContext.model[prop]`, sets `isResettingField = true`, awaits `nextTick`, calls `clearValidate()`, and sets the flag back to `false`. While the flag is `true`, `validate()` returns early.
  - `formContext.model` is the form's `model` prop. After `form.value = newObject` it still points at the old object until the parent re-renders.
- **So.** In the same tick as the assignment, `resetFields()` writes the initial values into the old object, so the new values survive; it clears the validation state; and `isResettingField` suppresses the change validation the assignment would trigger. After an `await` or `nextTick`, the model is the new object and the reset overwrites it with the mount-time values. `clearValidate()` does not set `isResettingField`, so it cannot stand in.
- **Fix.** Assign the new object and call `resetFields()` synchronously, with no `await` between them.

```js
form.value = createForm()
formRef.value.resetFields() // same tick; do not move it after an await
```

## `@opened` through `$attrs` with `destroy-on-close`

A modal wrapper that binds `v-bind="$attrs"` on `el-dialog` and sets `destroy-on-close` receives a parent's `@opened` on the dialog itself. Read in the project's modal wrapper. In `es/components/dialog/src/use-dialog.mjs`:

- `opened` is emitted from the enter transition's `afterEnter`, so it fires on every open.
- The dialog's own watcher on `modelValue` sets `rendered = true` when the flag becomes true; the body renders after that. With `destroy-on-close`, `afterLeave` sets `rendered = false`, so the body is gone between opens.
- A `watch` in the parent on the visibility flag therefore runs before the body exists on each open; a form ref inside the dialog is not bound yet. `@opened` fires after the body is mounted and the enter transition has finished.

## `close` fires on every leave

`use-dialog.mjs` emits `close` from `beforeLeave`, the start of the leave transition. That happens whatever started the close: the X, Esc, a footer button, or the component setting its own `modelValue` to `false` after a successful confirm. `closed` and `update:modelValue(false)` follow in `afterLeave`. A handler bound to `close` runs after a save that closed the dialog; keep it idempotent and free of prompts and requests.

## A drawer wrapper that maps `close` to `cancel`

Read in the project's drawer wrapper: the inner `el-drawer` has `@close="cancel"`, `v-bind="$attrs"` is applied, and the declared emits are `update:modelValue`, `cancel`, `confirm`. A parent that binds both `@close` and `@cancel` gets the handler twice for one close, so bind `@cancel` only. The modal wrapper maps no such event, which is why a modal binds `close`, `cancel`, and `confirm` as three separate things.

## Cleared controls report different empty values

`es/hooks/use-empty-values/index.mjs`: `valueOnClear` resolves to the prop, then the global config, then the caller's default, then `undefined`. What each control passes as the caller's default decides what a clear writes:

| Control | Written on clear | Where |
|---|---|---|
| `el-input` | `''` | `input.vue` `clear`: `emit('update:modelValue', '')` |
| `el-select`, single | `undefined` | `select/src/useSelect.mjs` calls `useEmptyValues(props)` with no default; multiple writes `[]` |
| date and time pickers | `null` | `time-picker/src/common/picker` calls `useEmptyValues(props, null)` |
| `el-input-number` | `null` | `valueOnClear` prop default is `null`; emptying the text box also writes `null` (`handleInput`) |

A wrapper can write something else: the project's remote select sets `''` in its own clear handler. Test emptiness instead of comparing to `null`.

## `el-table` clears the selection when `data` is replaced

`es/components/table/src/store/index.mjs`, `setData`, runs on every `data` change:

- `reserveSelection` on (the selection column's `reserve-selection`): only `assertRowKey()`; the selection is left as it was.
- Off, and `data` is a different array from the previous one: `clearSelection()`, which sets the selection to `[]` and emits `selection-change` with `[]` if anything was selected.
- Off, and `data` is the same array: `cleanSelection()` drops only the selected rows that are no longer in `data`, compared by `row-key` when set and by identity otherwise.

`assertRowKey()` throws `[ElTable] prop row-key is required` when `reserve-selection` is on without `row-key` (`store/watcher.mjs`). A page that assigns `tableData.value = res.rows` after each query therefore starts every query with an empty selection. The project's table wrapper was not checked for whether it passes `reserve-selection` or `row-key` through.

## A date picker without `value-format` emits a `Date`

`es/components/time-picker/src/composables/use-common-picker.mjs`: `onPick` converts the dayjs result with `toDate()`, and `emitInput` passes it through `formatter` from `time-picker/src/utils.mjs`. `formatter` returns the value unchanged when `format` is empty, writes `+date` for `'x'`, and otherwise `dayjs(date).format(format)`. So the model holds a `Date` unless `value-format` is set, and `JSON.stringify` turns that into a UTC ISO string. Reproduced in Node with `TZ=Asia/Shanghai`: `JSON.stringify({ d: new Date(2026, 0, 1) })` is `{"d":"2025-12-31T16:00:00.000Z"}`. The reverse direction, `parseDate`, parses the model with the same `value-format` and returns `undefined` when the result is not a valid date, so a model string in another shape shows as empty.
