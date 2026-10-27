# 陷阱

> 中文阅读版，与 [SKILL.md](SKILL.md) 章节一一对应。agent 读取 `SKILL.md`；两者不一致时以 `SKILL.md` 为准。references 仅有英文版。

**这里每一条都是读过源码或复现过失败才写的**，并注明是哪一种。仍是假设的内容放进库 reference 的「Unverified」，不放在这里。每条按 现象、原因、修法 来写。

从 `package.json` 判断端和库（`element-plus`、`antdv-next`、`ant-design-vue`、`vant`、`uni-app`、`@tarojs/*`），读 `references/` 里对应的文件。库在那里没有对应文件时，先读它的源码再下任何断言，然后补上文件。

## 缓存名与路由名不一致

- **现象。** 本该保留筛选和滚动位置的页签，每次切回来都是全新的，也没有任何报错。
- **原因。** `KeepAlive` 只有在 `include` 命中组件名时才缓存：`!name || !matches(include, name)` 为真就不缓存。组件名取 `Component.name || Component.__name`。字符串形式的 `include` 按 `,` 拆开后精确比较，所以大小写和斜杠都算数；也接受数组和正则。`<script setup>` 的 `__name` 由 SFC 编译器按文件的基础名填入，所以没写显式名字的页面叫 `index` 或 `action`。把已打开页签的路由名作为 `include` 列表，是应用自己的页签 store，不是 Vue 的行为。
- **修法。** `defineOptions({ name })` 与路由 `name` 一致；显式名字优先于 `__name`。后端下发的菜单决定了路由名的形态，所以读菜单里的值，不要猜。某个项目里见过的形态：PascalCase、`/finance/day` 这样的路径、本地的 `entity/page`。
- **来源。** 读自 `@vue/runtime-core` 3.5.30（`KeepAliveImpl`、`matches`、`getComponentName`）和 `@vue/compiler-sfc` 3.5.30（由文件名生成 `__name`）。路由名的几种形态来自某一个项目的路由。

## 表格的数据数组被整体替换时，选中态会被清空

- **现象。** 用户勾选的行，在一次查询、翻页或任何给数据赋新数组的刷新之后消失，选中变化的处理函数以空列表触发。依赖选中项的批量按钮随之变灰。
- **原因。** Element Plus 里表格的 `setData` 有三条路径。选中列带 `reserve-selection` 时，它只断言 `row-key` 已设置，不动选中。否则，数组与上一次不是同一个对象，就清空选中并触发变化事件；是同一个数组，则只移除已不在其中的选中行。
- **修法。** 先决定意图。选中不需要跨刷新保留的，什么都不用做，但处理函数不要假定 `await query()` 之后勾选的行还在。需要跨页保留的，选中列加 `reserve-selection`，表格加 `row-key`；缺了 `row-key` 表格会抛 `[ElTable] prop row-key is required`。此时选中列表里会含有其他页的行。
- **来源。** 读自 Element Plus 2.14.0 的 `es/components/table/src/store/index.mjs`（`setData`）和 `store/watcher.mjs`（`clearSelection`、`cleanSelection`、`assertRowKey`）。其他库：未检查。

## 回显绑在打开之后的事件上

- **现象。** 弹窗的表单在再次打开时是空的或旧的，或者回显运行时表单的 ref 还不存在。
- **原因。** 内容关闭即销毁时，打开之后的事件会在每次打开、内容挂载完成后触发。对可见性标志做 `watch` 则在标志翻转时触发，比它早：在 Element Plus 里，弹窗在自己的 watcher 中、标志变化之后才渲染 body，关闭时又把它销毁。
- **修法。** 回显绑定到打开之后的事件（名字见 Adapters），并开启关闭即销毁。
- **来源。** 读自 `es/components/dialog/src/use-dialog.mjs`（2.14.0）和项目的弹窗封装：它通过 `$attrs` 把 `@opened` 转给弹窗，并设置了关闭即销毁。其他库：未检查。

## close 与 cancel 一起绑会让处理函数跑两次——但只在这层封装不声明 close 时

- **现象。** 一次关闭里取消处理函数跑了两次；里面凡是弹提示或发请求的都会发生两次。
- **原因。** 封装通过 `$attrs` 转发未声明的监听器，所以父级的 `@close` 会不会落到内部组件上，只取决于一件事：`close` 在不在封装的 `emits` 里。不在，监听器就透传下去，同时封装自己映射的事件也触发，于是一次关闭有两个监听器到达同一个处理函数。
- **修法。** 两个都绑之前先读封装的 `emits`。源项目的两层封装结论相反：
  - **Modal**：`emits: ['cancel', 'confirm']`，没有 `close`。父级的 `@close` 透传到 `el-dialog` 自己的 `close`，`@cancel` 是封装的 footer 事件。两个绑同一个处理函数**是安全的**，59 个弹窗文件里有 42 个这么做。
  - **Drawer**：`emits: ['update:modelValue', 'cancel', 'confirm']`，内部 `el-drawer` 的 `@close` 调用 `cancel`。两个都绑会跑**两次**，59 个弹窗文件里有 1 个这么做。
- **来源。** 读自项目的 Modal 与 Drawer 封装，并在 `src/views` 全量计数：43 个文件把 `close` 与 `cancel` 绑到同一个处理函数，其中 42 个在 modal 上、1 个在 drawer 上。本条早先的版本断言双绑一律错误，计数推翻了它。

## 保存成功后，close 处理函数也会跑

- **现象。** 绑在弹窗 close 事件上的处理函数，在一次由组件自己关闭弹窗的保存之后也执行了，并做了取消式的工作：重置表单、提示「放弃修改?」，或上报取消。
- **原因。** 在 Element Plus 里，close 事件在离场过渡开始时发出（`beforeLeave`），不管是什么发起了关闭：X、Esc、footer 按钮，还是组件自己把 `modelValue` 设成 `false`。它不只对应用户的主动关闭。
- **修法。** 绑在 close 上的处理函数要保持幂等，不弹提示、不发请求。只在用户取消时才该发生的事，放到取消按钮自己的处理函数上。
- **来源。** 读自 `es/components/dialog/src/use-dialog.mjs`（2.14.0）。其他库：未检查。

## 被清空的控件回调空值，具体是哪种取决于控件

- **现象。** 默认 `null` 的筛选项，用户清空后变成 `undefined` 或 `''`，于是 `=== null` 的判断和「是否已填」的逻辑对不上。同一个页面上的两个筛选项，彼此也可能不一致。
- **原因。** 可清空的控件回调的是它自己的空值，而且同一个库里的控件并不统一。Element Plus 2.14.0 里，清空 `el-input` 写 `''`，单选 `el-select` 写 `undefined`（多选写 `[]`），日期、时间选择器和 `el-input-number` 写 `null`。`value-on-clear`、全局配置或封装都可以改掉这些值。
- **修法。** 把 `''`、`undefined`、`null` 都当作空：判断是否为空，不要和 `null` 比较。如果 request 层会在提交前过滤空值，被清空的字段就不会作为值到达后端；依赖这一点之前，先确认它确实这么做。
- **来源。** 读自 Element Plus 2.14.0：`input.vue` 的 `clear`、`select/src/useSelect.mjs`（`useEmptyValues(props)`）、`time-picker/src/common/picker`（`useEmptyValues(props, null)`）、`input-number`（`valueOnClear` 默认 `null`）和 `hooks/use-empty-values`。

## 不设 `value-format` 的日期选择器写入的是 `Date`

- **现象。** 表单里选的日期到后端早了一天，或者变成 `2025-12-31T16:00:00.000Z` 这样的 UTC 时间戳——用户在东八区选的是 1 月 1 日。
- **原因。** 没有 `value-format` 时，选择器发出的就是 `Date` 对象本身；它的 `formatter` 在没设格式时原样返回。`JSON.stringify` 会把 `Date` 变成 UTC 的 ISO 字符串。
- **修法。** 凡是值会原样提交的日期和日期时间选择器，都设 `value-format`（如 `YYYY-MM-DD`）。有封装的话，放进封装的默认值，不要每个页面各写一遍。
- **来源。** 读自 Element Plus 2.14.0 的 `es/components/time-picker/src/utils.mjs`（`formatter`）和 `composables/use-common-picker.mjs`。序列化在 Node 里用 `TZ=Asia/Shanghai` 复现过：`JSON.stringify({ d: new Date(2026, 0, 1) })` 得到 `2025-12-31T16:00:00.000Z`。其他库：未检查。

## Adapters

| 角色 | PC · Element Plus | PC · antdv-next | H5 · Vant |
|---|---|---|---|
| 打开之后（回显）事件 | `@opened`；`destroy-on-close` 让它每次打开都触发 | `Modal` 的 `@afterOpenChange(open)`，`open` 为真时处理；`destroyOnHidden` 关闭即卸载；`Drawer` 不再声明 `afterOpenChange`，见 reference | popup 的 `@opened` |
| close 事件 | `@close`；弹窗开始关闭就触发，不论原因 | 未检查 | 未检查 |
| 表单重置 | `resetFields()`；整表替换有时序规则，见 reference | `resetFields()`；表单疑似由 store 驱动，未验证，见 reference | `resetValidation()` 只清校验状态；值靠换新的 model 重置 |
| 被清空控件的值 | input 为 `''`，select 为 `undefined`，日期选择器和 input-number 为 `null`；见 reference | 未检查 | 未检查 |
| 数据数组被替换后的选中态 | 被清空，除非有 `reserve-selection` 和 `row-key` | 未检查 | 未检查 |
| 日期选择器的值 | `Date` 对象；设 `value-format` 后变成字符串 | 未检查 | 未检查 |

小程序：未验证；有真实项目后再补一列。

References：[Element Plus](references/element-plus.md)、[antdv-next](references/antdv-next.md)、[Vant](references/vant.md)。
