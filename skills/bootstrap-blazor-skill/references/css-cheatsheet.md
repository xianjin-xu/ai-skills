# BootstrapBlazor CSS 速查（AI 用）

> BootstrapBlazor 10.x / Bootstrap 5.3。优先用 BootstrapBlazor 组件，工具类只做布局/间距/显隐；类名或变量不确定就查 bundle/源码，不要猜。

## 规则

- 工具类多带 `!important`；覆盖优先改 CSS 变量；`razor.css` 作用域影响子组件内部用 `::deep`。
- 不写不存在的类：`mt-6`/`mt-8`（间距只到 5）、`align-items-left`（用 `start`）、`text-bold`（用 `fw-bold`）、`flex-1`、`bg-brand`、`ml-2`、`btn-md` 样式等；同一断点不写冲突类（如 `d-flex d-block`）。
- `bg-*` 不改字色，用 `text-bg-*` 或补 `text-white`/`text-dark`。项目 motronic 下 `text-secondary` 是 `#E4E6EF` 极浅色，灰字用 `text-muted` / `text-body-secondary`。
- 颜色遵循 BootstrapBlazor 主题：组件用 `Color` 参数和 8 主题色，不新增、不覆盖主题色变量。
- 间距刻度：`0=0`，`1=4px`，`2=8px`，`3=16px`，`4=24px`，`5=48px`，`auto` 仅 margin。
- 方向：`t`上 `b`下 `s`start `e`end `x`左右 `y`上下；LTR 下 `ms`=左、`me`=右。Bootstrap 5 无 `ml-*`/`mr-*`/`pl-*`/`pr-*`。
- `--bb-*` 变量定义在组件根节点（不一定在 `:root`），不确定就搜 bundle 或 `wwwroot/scss/variables.scss`。

## 断点

`xs <576`（无中缀）/ `sm ≥576` / `md ≥768` / `lg ≥992` / `xl ≥1200` / `xxl ≥1400`；mobile-first，`md` = ≥768 起生效。

- 支持响应式中缀：`d-*`、`flex-*`、`justify-content-*`、`align-*`、`order-*`、`m/p-*`、`gap-*`、`row-gap-*`、`column-gap-*`、`text-*` 对齐、`float-*`、`col-*`、`row-cols-*`、`g-*`、`sticky-*`、`object-fit-*`、`table-responsive-*`。
- 不支持：`text-{color}`、`bg-*`、`fw-*`、`fs-*`、`border*`、`rounded*`、`shadow*`、`w/h-*`、`opacity-*`。
- 组件默认多按 `xxl` 适配；`BreakPoint` 枚举的 `<375`/`≥375` 仅 JS 检测，不能当 CSS 类后缀。

## 间距 / 尺寸 / 显示

- 间距：`m/p` + `t|b|s|e|x|y` + `-{0..5|auto}`（padding 无 auto）；一组元素优先 `gap-{0..5}`；行/列 `row-gap-*`/`column-gap-*`。
- 尺寸：`w/h-25|50|75|100|auto`、`mw-100`、`mh-100`、`vw/vh-100`、`min-vh-100`。
- 居中/贴边：块居中 `mx-auto`；flex 子项推到最右 `ms-auto`。
- 显示：`d-none`、`d-block`、`d-inline`、`d-inline-block`、`d-flex`、`d-inline-flex`、`d-grid`、`d-table[-row|-cell]`。
- 隐藏：`d-none`（不占位）、`invisible`（占位）、`visible`、`opacity-0`（占位可点）、`visually-hidden`（读屏可读）。
- 其他：`pe-none/auto`、`user-select-none/all/auto`、`overflow-auto|hidden|visible|scroll` 及 `overflow-x/y-*`。
- 显隐模板：大屏才显示 `d-none d-md-block`；仅小屏 `d-block d-md-none`。

## Flex

- 容器：`d-flex`/`d-inline-flex`；方向 `flex-row`（默认）`/row-reverse/column/column-reverse`；换行 `flex-wrap`/`nowrap`（默认）`/wrap-reverse`。
- 主轴（row 左右，column 上下）：`justify-content-start|end|center|between|around|evenly`。
- 交叉轴（row 上下，column 左右）：`align-items-start|end|center|baseline|stretch`（默认）；单个子项 `align-self-*`；多行 `align-content-*`。
- 子项：`flex-fill`、`flex-grow-0|1`、`flex-shrink-0|1`、`order-0..5|first|last`；堆叠 `hstack`/`vstack`。
- 注意：`align-*`/`justify-*` 需父级 flex/grid；row 水平垂直居中 = `justify-content-center align-items-center`；图标加 `flex-shrink-0`；flex 子项单行省略需 `text-truncate` + `min-width:0`：
  ```html
  <div class="d-flex align-items-center gap-2"><i class="fa-solid fa-user flex-shrink-0"></i><span class="text-truncate flex-fill" style="min-width:0">@LongText</span></div>
  ```

## 文本

- 对齐：`text-start|center|end`（响应式 `text-md-start` 等）。
- 颜色：`text-muted`/`text-body-secondary`（灰）、`text-body`/`text-body-emphasis`、`text-{primary|secondary|success|danger|warning|info|light|dark}`、`text-{color}-emphasis`、`text-black|white`（`-50`）、`text-reset`、`text-opacity-25|50|75|100`。
- 字体：`fs-1`（最大）~`fs-6`（1rem）；`fw-bold`(700)/`semibold`(600)/`medium`(500)/`normal`/`light`/`lighter`；`fst-italic|normal`；`lh-1|sm|base|lg`；`small`、`lead`、`mark`、`display-1..6`。
- 换行：`text-nowrap`、`text-wrap`、`text-break`、`text-truncate`（单行省略，需宽度约束）；多行省略无工具类，自定义 `-webkit-line-clamp`。
- 装饰：`text-decoration-none|underline|line-through`、`text-lowercase|uppercase|capitalize`；链接 `link-{color}`、`link-offset-1..3`、`link-underline-opacity-*`。

## 颜色

- 8 主题色：`primary secondary success danger warning info light dark`。
- 工具族：`text-`、`bg-`、`border-`、`link-`、`btn-`、`btn-outline-`、`alert-`、`table-`、`list-group-item-`、`form-check-` + `{color}`。
- 变体：`bg-{color}-subtle`、`border-{color}-subtle`、`text-{color}-emphasis`、`bg-opacity-25|50|75|100`、`text-bg-{color}`（背景+对比字）。
- 背景：`bg-body`、`bg-body-secondary`、`bg-body-tertiary`、`bg-transparent`、`bg-white`、`bg-black`。
- 组件：`Color="Color.X"`（`None/Active/Primary/Secondary/Success/Danger/Warning/Info/Light/Dark/Link`）；`IsOutline="true"` → `btn-outline-{color}`。
- Button：`Size` 描述值生成 `btn-{xs|sm|md|lg|xl|xxl}`（`md` 无规则=默认）；`IsBlock→btn-block`；`ButtonStyle.Round/Circle→btn-round/btn-circle`。

## 其他 utility

- 边框：`border`、`border-0..5`、`border-top|bottom|start|end`（加 `-0` 去掉）、`border-{color}`、`border-opacity-*`。
- 圆角/阴影：`rounded`、`rounded-0..5`、`rounded-circle`、`rounded-pill`、`rounded-top|start|end|bottom-*`；`shadow-none|sm|默认|lg`。
- 定位：`position-static|relative|absolute|fixed|sticky`、`top|bottom|start|end-{0|50|100}`、`translate-middle`（`-x/-y`）、`z-0..3|z-n1`。
- 其他：`img-fluid`、`img-thumbnail`、`ratio-16x9|1x1|4x3|21x9`、`object-fit-contain|cover|fill|none|scale`、`float-start|end|none`、`stretched-link`、`clearfix`。

## 常用 CSS 变量

- 全局 `:root`：`--bb-height:35px`、`--bb-font-size:.875rem`、`--bb-row-label-width:120px`、`--bb-row-control-padding:7px`、`--bb-primary-color:#409eff`、`--bb-dropdown-max-height:274px`、`--bb-border-focus-color`、`--bb-border-hover-color`、`--bb-shadow`、`--bb-hover-shadow`。
- Table（`.table-container`）：`--bb-table-td-padding-x:.5rem`、`--bb-table-td-padding-y:.5rem`、`--bb-table-header-min-height:37px`、`--bb-table-row-hover-bg`、`--bb-table-row-active-bg`、`--bb-table-header-hover-bg`。
- Layout（`.layout`）：`--bb-layout-header-height:50px`、`--bb-layout-footer-height:40px`、`--bb-layout-sidebar-width:214px`、`--bb-layout-sidebar-collapse-width:70px`、`--bb-layout-header-background`、`--bb-layout-sidebar-background`、`--bb-layout-footer-background`、`--bb-layout-header-color`、`--bb-layout-sidebar-color`。
- 其他前缀按需搜：`--bb-drawer-*`、`--bb-mask-*`、`--bb-tree-*`、`--bb-calendar-*`、`--bb-tag-*`、`--bb-switch-*`、`--bb-select-*`、`--bb-tabs-*`。
- 局部覆盖：外包 `<div class="my-wrap">`，写 `.my-wrap .table-container{--bb-table-td-padding-y:.35rem}`；`razor.css` 写 `.my-wrap ::deep .table-container{...}`。
