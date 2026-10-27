# 后台页面约定

> 中文阅读版，与 [SKILL.md](SKILL.md) 章节一一对应。agent 读取 `SKILL.md`；两者不一致时以 `SKILL.md` 为准。

这些不是偏好。每条都数过一个 172 个 view 文件（3.87 万行）的产线后台，并附上使它成为规则的那个计数。计数偏低的会标出来：要么还年轻，要么正在被违反，此时应该照规则写，而不是照漂移的多数写。

往这里加规则要同时满足两条：不说 agent 就会做错，且你能指到决定它的那段代码。Prettier、封装组件、lint 规则已经管住的，不进来。

## 每个页面只有一个动作入口

所有按钮和行内操作都走 `handleActions(type, row)`，函数体是一个按 kebab-case 动作名分支的 `switch`。172 个文件里出现 81 次，是 `res` 之后重复最多的标识符。

- 动作名：`add`、`detail`、`delete`、`batch-delete`、`export`、`submit`、`audit`。批量动作以 `batch-` 开头，读选中项；作用于子对象的动作前缀该对象，如 `order-add`。
- `add` 与 `detail` 共用一个 case，用 `row?.id` 区分。
- 需要对象的 case 在 `switch` 前解析 `const target = row ?? selectionRef.value[0]`，并先 `ElMessage.warning('请选择数据项')` 再 `if (!target) return`。
- case 内顺序：校验 → 确认 → 请求 → 提示 → `refresh()`。请求不得挪到确认之前。

不要再并排加第二个入口（`handleDelete`、`handleSubmit`）。它们在这个库里只是历史残留，会把页面行为拆到两个要分别读的函数里。

## 列表状态用固定名字

用这些名字，不要另造同义词。

| 名字 | 形态 |
|---|---|
| `queryParams` | `reactive({ pageNum: 1, pageSize: 50, ...字段 })` |
| `loading` | `ref(false)` |
| `tableData` / `total` | `ref([])` / `ref(0)` |
| `modal` | `reactive({ show, id })`；第二个弹窗用 `modal.showGenerate` |
| `refresh()` | 置 `pageNum = 1`，再调 `query()` |
| `query()` | 只发请求，写 `tableData` 与 `total` |

`query()` 从不重置 `pageNum`；`refresh()` 从不含请求代码。两者混着写，就是分页控件每次翻页都跳回第一页的来路。

## view 信任响应信封

错误码由请求层统一处理。172 个 view 文件里 `res.code` 只出现 **1 次**。不要写 `if (res.code === 200)`，不要对 `msg` 分支，也不要把拦截器已经报过的错误再 toast 一遍。

只读 `res.data`（53 个文件）、`res.rows` / `res.total`（80 个文件）。错误提示属于 `request.js`；页面再 catch 一次并 toast，用户会为一次失败看到两条消息。

## 只复位 loading 的 catch 在这里是对的

43 个文件用了 `catch`，其中 **30 个的函数体只有复位一个标志**。这是刻意为之而非疏漏：提示归拦截器，页面剩下的事只有把转圈停掉。

`finally` 读起来更直接时就用 `try / finally` 复位。不要加一个重新 toast 或打日志的 `catch`；但拦截器没覆盖的错误也不要吞——你自己代码抛出的错误没有别的上报者。

## 注释写业务规则，不写代码

各类注释合计占 0.72% 的行。行注释（`//`）共 129 行，只分布在 43 个文件里——另外 129 个文件一行注释都没有。已有的注释集中在最难的那个页面上：单个文件占了这 129 行里的 31 行，而框架封装层的注释是 0。

注释一律答"为什么"，且这个"为什么"是从代码里读不出来的业务规则：

```
// 锁单可在本弹框「解锁提交」解决，无需提示；已审/已核销须到其他页面回退，才给入口指引
// 货物立方：取填写的值和总立方中的较大值
```

不要写下一行在做什么，不要写 changelog 式注释（`// 2026-05-19 修复 xxx`），名字已经说清的就不要再注释。**一个页面没有注释是常态，不是漏写。**

## 模板事件用具名 handler

867 个具名 handler 对 16 个内联箭头函数（98.2% 具名）。写 `@click="handleActions('add')"` 或 `@click="handleClose"`，不要写 `@click="() => (x = y)"`。模板里的一行箭头没法单测、任何构建检查都发现不了，还藏在没人 review 的标记里。

## 表单初值用 null

表单对象里 `null` 多于 `''`（只统计大到能看出规律的 9 个对象，8 比 1）。`null` 经过请求层的空值过滤后原样保留，而 `''` 正是那个过滤器要移除的东西。

每次打开都生成新对象——`dataForm.value = { ...defaultForm }`——不要把共享那个交出去。`defaultForm` 是放在 `ref` 外面的普通对象，演示页和订单页都这么写。

## 空值有三种，不是一种

`el-input` 清空写 `''`，单选 `el-select` 写 `undefined`，日期选择器和 `el-input-number` 写 `null`。判空就判断是否为空，不要和 `null` 比较。原因与源码路径见 [vue-pitfalls](../vue-pitfalls/SKILL.zh.md)。

## 权限与字典

- 权限码三段冒号 `module:entity:action`（`bus:bizorder:add`、`system:dict:remove`）。按钮用 `v-auth="['perm']"`（50 个文件），区块用 `<authority :value="['a','b']">`（8 个文件）；多个权限取或。
- 字典值用 `getDictDataLabel(dictType, value)` 显示（68 个文件），用 `<api-select :api="dictData" :params="{ dictType: '...' }" />` 选择（33 个文件）。不要挨着 code 硬写中文标签。
- `dictType` 带业务前缀：`bus_trans_type`、`bus_cargo_type`、`bus_dest_port`、`bus_currency_type`、`yes_or_no`。

## 删除与反馈的固定文案

固定字符串，`操作成功` 出现在 107 个文件里：

| 场景 | 文案 |
|---|---|
| 未选 | `请选择数据项`（warning） |
| 单行 | `是否确认删除此数据项?` |
| 多行 | `是否确认删除所选数据项?` |
| 确认框标题 | `系统提示` |
| 成功 | `操作成功` |

**一次操作只确认一次。** 行内用了 `el-popconfirm` 的，`case 'delete'` 里不得再确认一次；22 个文件有 `case 'delete'`、16 个用 `el-popconfirm`，两种写法都存在——每个页面选一种并保持一致。

## 缓存名跟随路由名

`defineOptions({ name })` 必须等于路由 `name`；`KeepAlive` 按组件名匹配，名字不对就静默不缓存。路由名来自后端菜单或 `src/router/modules/*.js`，去那里读，不要自己编。

这个库里能看到要避免的漂移：21 个页面设了名字，落在**三种互不兼容的形态**上——PascalCase（`Order`、`Dict`）、路由路径（`/finance/day`）、本地 `entity/page`（`biz-order/action`）。前两种是后端菜单值，第三种是本地路由；三者对各自的路由都正确，这恰恰说明猜名字靠不住。

## 弹窗与抽屉事件

| 事件 | 含义 | 绑什么 |
|---|---|---|
| `@opened` | 每次打开、内容挂载后 | 回显记录绑这里 |
| `@confirm` | 底部确认 | 提交 |
| `@cancel` | 封装自己的取消事件 | 关闭并重置 |
| `@close` | 透传到内部 `el-dialog` | 仅在需要"开始关闭"时绑 |

Modal 封装的 `emits` 是 `['cancel', 'confirm']` 并转发 `$attrs`，所以 `@close` 直接落到 `el-dialog` 上。Drawer 封装的 `emits` 是 `update:modelValue`、`cancel`、`confirm`，并把内部 `close` 映射到 `cancel`——抽屉上两个都绑会跑两次。**抽屉只绑 `@cancel`。**

`handleCancel` 必须幂等：保存成功后组件自己把可见性置为 `false` 时它也会跑。不要在它里面弹提示或发请求。

## 回显绑 @opened，不要绑 watch

带 `destroy-on-close` 的弹窗每次打开都重新挂载，`@opened` 是表单 ref 与记录同时存在的唯一时点。对可见性标志做 `watch` 会更早触发，那时 body 还没渲染。

这个库里回显处理函数的名字没有统一——`getDetail`（16）、`handleOpened`（9）、`initData`（7）。新页面用 `handleOpened`：它是唯一按事件命名、而不是按取什么数据命名的。

## 各文件放什么

| 文件 | 内容 |
|---|---|
| `src/api/{domain}/{entity}.js` | `list / get / add / update / del{Entity}`，URL 为 `/{module}/{entity}/{action}` |
| `views/{domain}/{entity}/index.vue` | 列表：查询、表格、分页、`handleActions` |
| `views/{domain}/{entity}/mapping.js` | `getSchemas()` 查询表单，`getColumns()` 表格列 |
| `views/{domain}/{entity}/components/ActionModal.vue` | 轻量编辑，保存后 `emit('refresh')` |
| `views/{domain}/{entity}/action.vue` | 路由详情页，用 `useUrlSearchParams('hash')` 读 `id` |

删除走 path 参数、id 逗号拼接：`/bas/ware/delete/${ids}`。不要把删除 id 挪进 body。
