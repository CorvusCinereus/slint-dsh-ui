# 组件使用文档

本文档逐个说明 `slint-dsh-ui` 的 24 个公开组件、`DSIcon` 与全局 `DSTheme` 的用法。概览、设计令牌列表和展示程序说明见仓库根目录的 [`README.md`](../README.md)。

- [通用约定](#通用约定)
- [图标 DSIcon](#图标-dsicon)
- [Buttons（按钮）](#buttons按钮)
  - [DSButton](#dsbutton) · [DSIconButton](#dsiconbutton)
- [Inputs（输入）](#inputs输入)
  - [DSInput](#dsinput) · [DSTextArea](#dstextarea) · [DSCheckbox](#dscheckbox) · [DSSwitch](#dsswitch)
- [Navigation（导航）](#navigation导航)
  - [DSSegmentedControl](#dssegmentedcontrol) · [DSTabs](#dstabs) · [DSBreadcrumb](#dsbreadcrumb) · [DSSidebarItem](#dssidebaritem)
- [Display（展示）](#display展示)
  - [DSTag](#dsttag) · [DSAvatar](#dsavatar) · [DSStateDot](#dsstatedot) · [DSKbd](#dskbd) · [DSProgressBar](#dsprogressbar)
- [Feedback（反馈）](#feedback反馈)
  - [DSAlert](#dsalert) · [DSToast](#dstoast) · [DSEmptyState](#dsemptystate) · [DSModal](#dsmodal)
- [Data（数据）](#data数据)
  - [DSCard](#dscard) · [DSListItem](#dslistitem) · [DSCodeBlock](#dscodeblock) · [DSMessageBubble](#dsmessagebubble)
- [常用组合模式](#常用组合模式)

---

## 通用约定

### 导入

所有内容都从根目录的 `index.slint` 导入（路径按你的项目位置调整）：

```slint
import {
    DSTheme,
    DSIcon, DSIconName,
    DSButton, DSButtonTheme, DSButtonSize,
    DSIconButton, DSIconButtonTheme, DSIconButtonSize,
    DSInput, DSInputTheme,
    DSTextArea, DSTextAreaTheme,
    DSCheckbox, DSCheckboxTheme,
    DSSwitch, DSSwitchTheme,
    DSSegmentedControl, DSSegmentedControlTheme,
    DSTabs, DSTabsTheme,
    DSBreadcrumb,
    DSSidebarItem, DSSidebarItemTheme,
    DSTag, DSTagTheme,
    DSAvatar, DSAvatarTheme,
    DSStateDot, DSStateDotState,
    DSKbd, DSKbdTheme,
    DSProgressBar, DSProgressBarTheme,
    DSAlert, DSAlertTheme,
    DSToast, DSToastTheme,
    DSEmptyState, DSEmptyStateTheme,
    DSModal, DSModalTheme,
    DSCard, DSCardTheme,
    DSListItem, DSListItemTheme,
    DSCodeBlock, DSCodeBlockTheme,
    DSMessageBubble, DSMessageBubbleTheme,
} from "path/to/slint-dsh-ui/index.slint";
```

下文各组件示例都假设已经导入所需的组件和枚举。

### 主题

- `DSTheme` 是一个 `global`，其中 `in-out property <bool> dark: false` 是唯一的外观开关。
- 所有组件只引用 `DSTheme` 的语义令牌（`bg-*`、`label-*`、`border-*`、`accent` 等），不写死浅色/深色颜色。修改 `DSTheme.dark` 后整个界面立即重绘，**不需要**给单个组件传主题模式。
- 同一个组件的不同外观通过实例上的 `theme` 属性选择（例如 `theme: DSButtonTheme.accent`），`theme` 不影响浅色/深色。
- 从 Rust 切换主题：宿主 `.slint` 文件需 `export { DSTheme }`，然后 `ui.global::<DSTheme>().set_dark(true)`。详见 [`README.md`](../README.md)。

### 属性表记号

| 记号 | 含义 |
| --- | --- |
| 普通属性 | `in property`，由父级写入 |
| `in-out` | 双向属性，组件和父级都可以修改，可写 `prop <=> 你的变量` |
| `out` | 只读输出属性，用于观察组件状态（如 `has-focus`） |

属性表中未列出的 `x`、`y`、`width`、`height`、`visible`、`opacity`、`horizontal-stretch`、`vertical-stretch` 等均为 Slint 标准属性，可直接使用。`enabled` 是各交互组件自己声明的属性（默认 `true`）。

### 布局与尺寸

Slint 布局的两条规律在本文档中反复出现：

1. `VerticalLayout` 默认在交叉轴上拉伸子项，所以放在 `VerticalLayout` 里的 `Rectangle` 组件（按钮、标签、输入框、卡片等）会自动占满整行宽度。放在 `HorizontalLayout` 里时，需要撑开宽度就写 `horizontal-stretch: 1`，需要保持内容宽度就让该行 `alignment: start`。
2. 内容自适应宽度的组件（尤其 `DSTag`、`DSKbd`、`DSButton`）如果直接放进 `VerticalLayout` 会被拉宽；请把它们包进一行 `HorizontalLayout`（需要左对齐时加 `alignment: start`）或横向排列的容器里。

各组件条目中的“布局与尺寸”一节会说明该组件的固定尺寸、默认高度或拉伸行为。

### 交互与无障碍

- `DSButton`、`DSIconButton`、`DSCheckbox`、`DSSwitch`、`DSSidebarItem`、`DSListItem` 支持键盘操作：点击或 Tab 聚焦后，按 `Space` 或 `Enter` 触发与鼠标点击相同的回调，并显示 `focus-ring` 焦点环。
- 这些组件的 `has-focus` 是只读的 `out property`。
- `DSInput` / `DSTextArea` 内部包装了 `TextInput`，聚焦和输入由 Slint 处理。
- `DSModal` / `DSToast` 没有内置焦点陷阱、Esc 关闭或自动消失，详见各自条目。

---

## 图标 DSIcon

线性单色图标，24px viewBox 的 SVG 通过 `colorize` 按 `tint` 着色，自动跟随当前主题。

### 属性

| 属性 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `icon` | `DSIconName` | `DSIconName.none` | 要显示的图标；为 `none` 时整个组件隐藏 |
| `size` | `length` | `16px` | 宽高同时等于 `size` |
| `tint` | `brush` | `DSTheme.label-secondary` | 图标颜色 |

### `DSIconName` 全部取值

`none`, `search`, `plus`, `close`, `check`, `chevron-down`, `chevron-right`, `chevron-left`, `sun`, `moon`, `palette`, `copy`, `info`, `warning`, `alert`, `check-circle`, `sparkles`, `settings`, `folder`, `file`, `terminal`, `code`, `message`, `send`, `paperclip`, `trash`, `more`, `refresh`, `external-link`, `menu`, `arrow-right`, `arrow-left`, `eye`, `eye-off`, `layers`, `download`, `command`, `loader`。

### 示例

```slint
HorizontalLayout {
    alignment: start;
    spacing: 8px;

    DSIcon { icon: DSIconName.sparkles; size: 18px; tint: DSTheme.accent; }
    DSIcon { icon: DSIconName.search; }
    DSIcon { icon: DSIconName.trash; size: 16px; tint: DSTheme.danger; }
}
```

### 说明

- `DSIcon` 的根是 `Rectangle`，尺寸由 `size` 固定，不会在布局中被拉伸。
- 很多组件（`DSButton`、`DSAlert`、`DSListItem` 等）用 `DSIconName.none` 表示“不显示图标”，并把 `none` 作为可选图标的默认值。

---

## Buttons（按钮）

### DSButton

文本按钮，支持前置/后置图标、两种尺寸和六种视觉风格。

#### 枚举

- `DSButtonTheme`：`primary`（默认，单色反色填充）、`accent`（DeepSeek 蓝填充）、`secondary`（浅灰填充）、`outline`（透明底 + 描边）、`ghost`（透明底，悬停显示底色）、`danger`（红色填充）。
- `DSButtonSize`：`md`（默认，高 36px）、`sm`（高 28px）。

#### 属性

| 属性 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `text` | `string` | `""` | 按钮文字，同时用作无障碍标签 |
| `theme` | `DSButtonTheme` | `primary` | 视觉风格 |
| `size` | `DSButtonSize` | `md` | 尺寸；`sm` 使用更小的字号、内边距、圆角和图标 |
| `icon` | `DSIconName` | `none` | 文字前的图标 |
| `trailing-icon` | `DSIconName` | `none` | 文字后的图标 |
| `enabled` | `bool` | `true` | 为 `false` 时禁用点击并降到 40% 不透明度 |
| `has-focus` | `bool`（`out`） | — | 是否持有键盘焦点 |

#### 回调

| 回调 | 触发时机 |
| --- | --- |
| `clicked()` | 鼠标点击、键盘 `Space` / `Enter`、无障碍默认动作 |

#### 示例

```slint
HorizontalLayout {
    alignment: start;
    spacing: 8px;

    DSButton {
        text: "保存";
        icon: DSIconName.check;
        clicked => { /* ... */ }
    }

    DSButton { text: "发布"; theme: DSButtonTheme.accent; }
    DSButton { text: "次要"; theme: DSButtonTheme.secondary; }
    DSButton { text: "取消"; theme: DSButtonTheme.outline; }
    DSButton { text: "稍后"; theme: DSButtonTheme.ghost; }
    DSButton { text: "删除"; theme: DSButtonTheme.danger; trailing-icon: DSIconName.trash; }
    DSButton { text: "小号"; size: DSButtonSize.sm; }
    DSButton { text: "不可用"; enabled: false; }
}
```

#### 说明

- 宽度由内容决定（`min-width` 为 56px / 44px）。在 `HorizontalLayout` 中写 `alignment: start` 可避免同排按钮被拉伸；在 `VerticalLayout` 中会默认占满整行。
- 获得焦点时边框变为 2px `focus-ring`；`outline` 未聚焦时为 1px 描边，其余风格无边框。
- `icon` / `trailing-icon` 与文字同色，并随 `size` 在 16px / 14px 之间切换。

---

### DSIconButton

方形图标按钮，常用于工具栏、输入框旁、对话框关闭按钮。

#### 枚举

- `DSIconButtonTheme`：`ghost`（默认，透明底）、`outline`（透明底 + 描边）、`primary`（单色反色填充）、`danger`（红色填充）。
- `DSIconButtonSize`：`md`（默认，36×36px，图标 18px）、`sm`（28×28px，图标 16px）。

#### 属性

| 属性 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `icon` | `DSIconName` | `settings` | 显示的图标 |
| `label` | `string` | `""` | 无障碍标签，不绘制；图标按钮没有可见文字，务必填写 |
| `theme` | `DSIconButtonTheme` | `ghost` | 视觉风格 |
| `size` | `DSIconButtonSize` | `md` | 尺寸 |
| `enabled` | `bool` | `true` | 禁用点击并降到 40% 不透明度 |
| `selected` | `bool`（`in-out`） | `false` | 选中态；`ghost` / `outline` 使用 `bg-selected` 底色，`primary` / `danger` 的填充色优先 |
| `show-dot` | `bool` | `false` | 右上角显示 6px 的 `accent` 提示点 |
| `has-focus` | `bool`（`out`） | — | 是否持有键盘焦点 |

#### 回调

| 回调 | 触发时机 |
| --- | --- |
| `clicked()` | 鼠标点击、键盘 `Space` / `Enter`、无障碍默认动作 |

#### 示例

```slint
HorizontalLayout {
    alignment: start;
    spacing: 8px;

    DSIconButton { icon: DSIconName.settings; label: "Settings"; }
    DSIconButton {
        icon: DSIconName.moon;
        label: "Toggle dark theme";
        size: DSIconButtonSize.sm;
        clicked => { DSTheme.dark = !DSTheme.dark; }
    }
    DSIconButton { icon: DSIconName.close; label: "Close"; theme: DSIconButtonTheme.outline; }
    DSIconButton { icon: DSIconName.send; label: "Send"; theme: DSIconButtonTheme.primary; }
    DSIconButton { icon: DSIconName.trash; label: "Delete"; theme: DSIconButtonTheme.danger; }
    DSIconButton {
        icon: DSIconName.refresh;
        label: "Notifications";
        selected: true;
        show-dot: true;
    }
}
```

#### 说明

- 尺寸固定为 28×28 或 36×36，不会被布局拉伸。
- `selected` 声明为 `in-out`，可以直接用 `<->` 绑定到自己的状态变量；但只有 `ghost` 和 `outline` 会在视觉上使用选中底色。
- `show-dot` 的提示点带一圈与背景同色的描边，使其在填充色按钮上仍然清晰。

---

## Inputs（输入）

### DSInput

单行文本输入框，支持前置/后置装饰图标和两种表面风格。

#### 枚举

`DSInputTheme`：`outline`（默认，`bg-input` 底 + 1px 描边，悬停加深、聚焦变蓝）、`filled`（`bg-module` 底，无描边，聚焦出现 2px `accent` 描边）。

#### 属性

| 属性 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `text` | `string`（`in-out`） | `""` | 输入内容 |
| `placeholder` | `string` | `""` | `text` 为空时显示的占位文字（单行省略） |
| `theme` | `DSInputTheme` | `outline` | 视觉风格 |
| `leading-icon` | `DSIconName` | `none` | 左侧图标，聚焦时变为 `accent` 色，并为文字让出 38px 起始缩进 |
| `trailing-icon` | `DSIconName` | `none` | 右侧**装饰性**图标（不可点击），为文字让出 38px 结尾缩进 |
| `enabled` | `bool` | `true` | 禁用输入并降到 50% 不透明度 |
| `read-only` | `bool` | `false` | 只读：可选中复制但不能修改 |
| `has-focus` | `bool`（`out`） | — | 输入框是否持有焦点 |

#### 回调

| 回调 | 参数 | 触发时机 |
| --- | --- | --- |
| `edited(string)` | 当前文本 | 每次内容变化后 |
| `accepted()` | — | 按回车提交时 |

#### 示例

```slint
DSInput {
    text <=> root.query;
    placeholder: "搜索组件…";
    leading-icon: DSIconName.search;
    edited(text) => { root.apply-filter(text); }
    accepted => { root.submit-search(); }
}

DSInput {
    placeholder: "Filled variant";
    theme: DSInputTheme.filled;
    trailing-icon: DSIconName.eye;
}
```

#### 说明

- 默认高 36px，`min-width: 140px`。放在 `VerticalLayout` 或 `HorizontalLayout` 中请用 `width` / `horizontal-stretch: 1` 指定宽度。
- `trailing-icon` 只是图标块，不是按钮；需要“清除”“显示密码”等点击行为时，把 `DSIconButton` 放在 `DSInput` 旁边的 `HorizontalLayout` 中自行组合。
- `placeholder` 仅在 `text == ""` 时显示，不会渲染为 `TextInput` 的原生占位符。
- 占位文字单行省略；`read-only` 也不会阻止聚焦选中。

---

### DSTextArea

多行文本输入框。

#### 枚举

`DSTextAreaTheme`：`outline`（默认）、`filled`，外观规则与 `DSInput` 相同。

#### 属性

| 属性 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `text` | `string`（`in-out`） | `""` | 输入内容 |
| `placeholder` | `string` | `""` | `text` 为空时显示，自动按词换行 |
| `theme` | `DSTextAreaTheme` | `outline` | 视觉风格 |
| `enabled` | `bool` | `true` | 禁用输入并降到 50% 不透明度 |
| `read-only` | `bool` | `false` | 只读 |
| `has-focus` | `bool`（`out`） | — | 是否持有焦点 |

#### 回调

| 回调 | 参数 | 触发时机 |
| --- | --- | --- |
| `edited(string)` | 当前文本 | 每次内容变化后 |

#### 示例

```slint
DSTextArea {
    height: 120px;
    text <=> root.notes;
    placeholder: "写点备注…";
    edited(text) => { root.dirty = true; }
}
```

#### 说明

- 默认高 104px、`min-width: 180px`；可以用 `height`、`vertical-stretch` 或显式宽度调整。
- 内部使用 `TextInput { single-line: false }`，文本按词换行。
- 没有 `accepted` 回调；需要快捷键提交时请在外层用 `FocusScope` / `key-pressed` 处理。
- 选中文本使用 `DSTheme.selection` 作为选区底色。

---

### DSCheckbox

带文字标签的复选框，支持半选状态。

#### 枚举

`DSCheckboxTheme`：`default`（选中为单色反色填充）、`accent`（选中为 DeepSeek 蓝填充）。

#### 属性

| 属性 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `checked` | `bool`（`in-out`） | `false` | 是否选中 |
| `indeterminate` | `bool`（`in-out`） | `false` | 是否为半选状态；为 `true` 时显示横线，优先于勾选图标 |
| `text` | `string` | `""` | 右侧可见标签，同时作为无障碍标签 |
| `theme` | `DSCheckboxTheme` | `default` | 视觉风格 |
| `enabled` | `bool` | `true` | 禁用并降到 45% 不透明度 |
| `has-focus` | `bool`（`out`） | — | 是否持有键盘焦点 |

#### 回调

| 回调 | 参数 | 触发时机 |
| --- | --- | --- |
| `toggled(bool)` | 切换后的 `checked` | 鼠标点击或键盘 `Space` / `Enter` 后；触发前半选状态会被清除 |

#### 示例

```slint
VerticalLayout {
    spacing: 8px;

    DSCheckbox {
        text: "启用自动保存";
        checked <=> root.auto-save;
    }

    DSCheckbox {
        text: "同时归档";
        theme: DSCheckboxTheme.accent;
        checked <=> root.archive;
        toggled(checked) => { root.log("archive", checked); }
    }

    // 全选 / 半选：由父级根据子项计算
    DSCheckbox {
        text: "全选";
        checked: root.all-checked;
        indeterminate: root.some-checked && !root.all-checked;
        toggled(checked) => { root.set-all(checked); }
    }
}
```

#### 说明

- 高度固定 24px，宽度由文字决定。直接放在 `VerticalLayout` 中会占满整行（整行可点击，但 `alignment: start` 不可直接用于自身；如需只占文字宽度，放进 `HorizontalLayout { alignment: start; }`）。
- 点击区域覆盖整行内容（方框 + 文字）。
- 勾选后状态点/勾号使用 `label-on-primary` / `label-on-accent`，与填充色保持对比。

---

### DSSwitch

36×20 的胶囊开关。

#### 枚举

`DSSwitchTheme`：`default`（开启为单色反色填充）、`accent`（开启为 DeepSeek 蓝填充）。

#### 属性

| 属性 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `checked` | `bool`（`in-out`） | `false` | 是否开启 |
| `label` | `string` | `""` | **无障碍名称，不会绘制**；请在布局中配一个可见的 `Text` |
| `theme` | `DSSwitchTheme` | `default` | 视觉风格 |
| `enabled` | `bool` | `true` | 禁用并降到 40% 不透明度 |
| `has-focus` | `bool`（`out`） | — | 是否持有键盘焦点 |

#### 回调

| 回调 | 参数 | 触发时机 |
| --- | --- | --- |
| `toggled(bool)` | 切换后的 `checked` | 鼠标点击或键盘 `Space` / `Enter` 后 |

#### 示例

```slint
HorizontalLayout {
    alignment: start;
    spacing: 10px;

    Text {
        text: "深色主题";
        color: DSTheme.label-primary;
        font-family: DSTheme.font-sans;
        font-size: DSTheme.font-base;
        vertical-alignment: center;
    }

    // 直接双向绑定全局主题开关
    DSSwitch {
        checked <=> DSTheme.dark;
        theme: DSSwitchTheme.accent;
        label: "深色主题";
    }
}
```

#### 说明

- 尺寸固定为 36×20，不会被布局拉伸。滑块位置和底色有 120ms 动画。
- `label` 只作为 `accessible-label`，与 `DSInput` 的 `placeholder` 不同，它从不显示在界面上。
- 可直接绑定 `checked <=> DSTheme.dark`，用开关切换整站主题。

---

## Navigation（导航）

### DSSegmentedControl

分段切换器，在 `track` 中带滑动指示块，或在 `pill` 中使用蓝色胶囊。

#### 枚举

- `DSSegmentedControlTheme.track`（默认）：半透明轨道 + 抬升的滑块（`bg-layer-1` + 1px 边框），圆角 12px。
- `DSSegmentedControlTheme.pill`：`bg-module` 胶囊轨道 + `accent-fill` 选中段，圆角 18px。

#### 属性

| 属性 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `items` | `[string]` | `[]` | 各分段文字；建议 2–5 个短标签 |
| `current` | `int`（`in-out`） | `0` | 当前选中的索引 |
| `theme` | `DSSegmentedControlTheme` | `track` | 视觉风格 |
| `enabled` | `bool` | `true` | 禁用点击并降到 45% 不透明度 |

#### 回调

| 回调 | 参数 | 触发时机 |
| --- | --- | --- |
| `changed(int)` | 新选中的索引 | 点击**另一个**分段时（点击当前段不触发） |

#### 示例

```slint
DSSegmentedControl {
    width: 260px;
    items: ["Day", "Week", "Month"];
    current <=> root.period;
    changed(index) => { root.reload(index); }
}

DSSegmentedControl {
    width: 220px;
    items: ["Build", "Preview"];
    theme: DSSegmentedControlTheme.pill;
    current <=> root.mode;
}
```

#### 说明

- 高度固定 36px，**没有固有宽度**：每段宽度按 `root.width` 平均计算，因此必须设置 `width` 或在布局中 `horizontal-stretch: 1`，否则分段宽度会不足。
- 指示块的位置和宽度有 180ms 动画；分段文字过长时省略。
- `items` 为空时按 1 段计算，避免除零。

---

### DSTabs

标签页，支持下划线和胶囊两种样式。

#### 枚举

- `DSTabsTheme.underline`（默认）：高 42px，底部通栏 1px 分隔线，选中项下方 2px `accent` 下划线，间距 24px。
- `DSTabsTheme.pill`：高 36px，选中项使用 `bg-selected` 底、10px 圆角，间距与内边距 6px / 12px。

#### 属性

| 属性 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `items` | `[string]` | `[]` | 标签文字 |
| `current` | `int`（`in-out`） | `0` | 当前选中的索引 |
| `theme` | `DSTabsTheme` | `underline` | 视觉风格 |

#### 回调

| 回调 | 参数 | 触发时机 |
| --- | --- | --- |
| `changed(int)` | 新选中的索引 | 点击**另一个**标签时 |

#### 示例

```slint
DSTabs {
    items: ["Trajectory", "Files", "Terminal"];
    current <=> root.tab;
    changed(index) => { root.load-tab(index); }
}

DSTabs {
    items: ["All", "Running", "Done"];
    theme: DSTabsTheme.pill;
    current <=> root.filter;
}
```

#### 说明

- 根是 `Rectangle`，没有固有宽度：在 `VerticalLayout` 中会占满整行（下划线随之通栏），在 `HorizontalLayout` 中请给 `width` 或 `horizontal-stretch`。
- 标签行本身 `alignment: start`，内容不会被拉伸。
- `DSTabs` 没有 `enabled` 属性；需要禁用时由父级拦截 `changed` 或遮罩处理。
- `DSTabs` 只负责标签切换，不包含内容面板；内容区用 `current` 条件展示。

---

### DSBreadcrumb

面包屑导航，最后一项自动作为当前页显示。

#### 属性

| 属性 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `items` | `[string]` | `[]` | 从根到当前页的路径文字；项间自动插入 `chevron-right` 分隔符 |

#### 回调

| 回调 | 参数 | 触发时机 |
| --- | --- | --- |
| `item-clicked(int)` | 被点击项的索引 | 点击任意一项时都会触发（包括最后一项，见说明） |

#### 示例

```slint
DSBreadcrumb {
    items: ["Workspace", "slint-dsh-ui", "Components"];
    item-clicked(index) => {
        if (index < 2) { root.navigate(index); }
    }
}
```

#### 说明

- 继承 `HorizontalLayout`，高 24px，`alignment: start`；放在 `VerticalLayout` 中占满整行但内容靠左。
- 最后一项使用 `label-primary` + 中等字重且没有悬停底色；其他项悬停时出现圆角底色并显示指针光标。
- 回调没有内置“最后一项不可点”的拦截：点击最后一项仍会发出 `item-clicked(last)`，需要时在处理器里判断索引。
- 每项左右各有 6px 内边距，分隔符为 12px 的 `chevron-right` 图标（`label-tertiary`）。

---

### DSSidebarItem

侧边栏导航行，可带图标、徽标和两种选中样式。

#### 枚举

- `DSSidebarItemTheme.accent`（默认）：选中行使用 `bg-accent-soft` 底，图标与文字变为强调色。
- `DSSidebarItemTheme.neutral`：选中行使用 `bg-selected` 中性底，文字为 `label-primary`。

#### 属性

| 属性 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `text` | `string` | `""` | 行标题；过长时省略 |
| `icon` | `DSIconName` | `folder` | 左侧 18px 图标 |
| `badge` | `string` | `""` | 尾部徽标文字；非空时以 `DSTag` 显示（选中为 `info`，否则 `neutral`） |
| `selected` | `bool` | `false` | 是否为当前选中行 |
| `theme` | `DSSidebarItemTheme` | `accent` | 选中样式 |
| `enabled` | `bool` | `true` | 禁用点击并降到 45% 不透明度 |
| `has-focus` | `bool`（`out`） | — | 是否持有键盘焦点 |

#### 回调

| 回调 | 触发时机 |
| --- | --- |
| `clicked()` | 鼠标点击、键盘 `Enter` / `Space`、无障碍默认动作 |

#### 示例

```slint
VerticalLayout {
    spacing: 2px;

    DSSidebarItem {
        text: "Overview";
        icon: DSIconName.layers;
        selected: root.page == 0;
        clicked => { root.page = 0; }
    }

    DSSidebarItem {
        text: "Components";
        icon: DSIconName.sparkles;
        badge: "24";
        selected: root.page == 1;
        theme: DSSidebarItemTheme.neutral;
        clicked => { root.page = 1; }
    }

    DSSidebarItem {
        text: "Archived";
        icon: DSIconName.folder;
        enabled: false;
    }
}
```

#### 说明

- 高度固定 38px、圆角 12px，左右内边距 12px / 10px；根是 `Rectangle`、没有固有宽度，在 `VerticalLayout` 中会占满整行，也可在横向布局中设 `width` 或 `horizontal-stretch`。
- 整行可点击（`TouchArea` 覆盖全宽），聚焦时显示 2px 焦点环；文字占据剩余宽度并省略，徽标贴右。
- 注意默认主题是 `accent`（不是 `neutral`）。

---

## Display（展示）

### DSTag

20px 高的胶囊标签，用于状态、分类和计数。

#### 枚举

`DSTagTheme`：

| 取值 | 外观 |
| --- | --- |
| `neutral`（默认） | `bg-module` 底，`label-secondary` 文字 |
| `outline` | 透明底 + 1px `border-l4` 描边，`label-tertiary` 文字 |
| `solid` | 单色反色填充，`bg-layer-3` 文字 |
| `quiet` | 透明底、无描边，`label-tertiary` 文字 |
| `success` | `bg-success-soft` 底，`success` 文字 |
| `info` | `bg-info-soft` 底，`info`（强调蓝）文字 |
| `warning` | `bg-warning-soft` 底，`warning` 文字 |
| `danger` | `bg-danger-soft` 底，`danger` 文字 |

#### 属性

| 属性 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `text` | `string` | `""` | 标签文字（11px 中等字重） |
| `theme` | `DSTagTheme` | `neutral` | 视觉风格 |
| `show-dot` | `bool` | `false` | 文字左侧显示 5px 状态圆点，圆点颜色与文字色一致 |

#### 示例

```slint
HorizontalLayout {
    alignment: start;
    spacing: 6px;

    DSTag { text: "neutral"; }
    DSTag { text: "outline"; theme: DSTagTheme.outline; }
    DSTag { text: "solid"; theme: DSTagTheme.solid; }
    DSTag { text: "quiet"; theme: DSTagTheme.quiet; }
    DSTag { text: "Ready"; theme: DSTagTheme.success; show-dot: true; }
    DSTag { text: "Beta"; theme: DSTagTheme.info; }
    DSTag { text: "Warning"; theme: DSTagTheme.warning; }
    DSTag { text: "Failed"; theme: DSTagTheme.danger; }
}
```

#### 说明

- 宽高由内容决定（高 20px、圆角 10px、左右内边距各 8px；`show-dot` 时左内边距 16px）。**不要**把它直接放进 `VerticalLayout`，否则会被交叉轴拉伸；用一行 `HorizontalLayout` 包起来。
- 状态圆点是叠加在文字前的覆盖层，不参与布局，所以标签在水平布局中始终是内容宽度。

---

### DSAvatar

圆形首字母头像，按 `avatar-size` 自动缩放字号。

#### 枚举

`DSAvatarTheme`：

| 取值 | 背景 / 文字 |
| --- | --- |
| `neutral`（默认） | `bg-selected` 底，`label-primary` 文字 |
| `accent` | `accent-fill` 底，`label-on-accent` 文字 |
| `success` | `bg-success-soft` 底，`success` 文字 |
| `warning` | `bg-warning-soft` 底，`warning` 文字 |
| `violet` | `bg-accent-soft` 底，`done`（紫色）文字 |

#### 属性

| 属性 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `initials` | `string` | `""` | 显示的首字母或缩写 |
| `theme` | `DSAvatarTheme` | `neutral` | 配色 |
| `avatar-size` | `length` | `36px` | 直径；字号为 `avatar-size * 0.36`，半粗体 |

#### 示例

```slint
HorizontalLayout {
    alignment: start;
    spacing: 8px;

    DSAvatar { initials: "DS"; }
    DSAvatar { initials: "LI"; theme: DSAvatarTheme.accent; avatar-size: 32px; }
    DSAvatar { initials: "OP"; theme: DSAvatarTheme.success; avatar-size: 28px; }
    DSAvatar { initials: "QA"; theme: DSAvatarTheme.warning; }
    DSAvatar { initials: "AI"; theme: DSAvatarTheme.violet; avatar-size: 48px; }
}
```

#### 说明

- 尺寸完全由 `avatar-size` 决定，不会被布局拉伸；内容是居中的单行文字，不会自动截断首字母。
- 只支持文字缩写，不包含图片头像。

---

### DSStateDot

紧凑的状态指示器，`ongoing` 状态会显示旋转加载图标。

#### 枚举

`DSStateDotState`：

| 取值 | 显示 |
| --- | --- |
| `idle`（默认） | 灰色实心圆点（`DSTheme.idle`） |
| `ongoing` | 16px 旋转的 `loader` 图标（`label-tertiary`），每 16ms 旋转 18° |
| `success` | 绿色圆点（`DSTheme.success`） |
| `warning` | 黄色圆点（`DSTheme.warning`） |
| `error` | 红色圆点（`DSTheme.danger`） |

#### 属性

| 属性 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `state` | `DSStateDotState` | `idle` | 状态 |
| `label` | `string` | `""` | 可选的右侧说明文字（13px，`label-secondary`）；为空时不显示 |

#### 示例

```slint
HorizontalLayout {
    alignment: start;
    spacing: 16px;

    DSStateDot { state: DSStateDotState.idle; label: "Queued"; }
    DSStateDot { state: DSStateDotState.ongoing; label: "Running"; }
    DSStateDot { state: DSStateDotState.success; label: "Done"; }
    DSStateDot { state: DSStateDotState.warning; label: "Slow"; }
    DSStateDot { state: DSStateDotState.error; label: "Failed"; }
}
```

#### 说明

- 继承 `HorizontalLayout`，高 20px，`alignment: start`，图标块固定 16px；放在 `VerticalLayout` 中会占满整行但内容靠左，在一行里放多个状态点时用横向 `HorizontalLayout`。
- `ongoing` 状态的 `Timer` 只在该状态下运行；无需自己驱动动画。
- 也可作为顶栏/卡片里的任务状态指示，通常和 `DSButton`、`DSProgressBar` 搭配。

---

### DSKbd

键盘按键提示，等宽字体小键帽。

#### 枚举

`DSKbdTheme`：`outlined`（默认，透明底 + 1px `border-l3` 描边）、`filled`（`kbd-fill` 底、无描边）。

#### 属性

| 属性 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `text` | `string` | `""` | 按键文字，如 `"⌘"`、`"K"`、`"Esc"` |
| `theme` | `DSKbdTheme` | `outlined` | 视觉风格 |

#### 示例

```slint
HorizontalLayout {
    alignment: start;
    spacing: 4px;

    DSKbd { text: "⌘"; }
    DSKbd { text: "K"; }
    DSKbd { text: "Esc"; theme: DSKbdTheme.filled; }
}
```

#### 说明

- 高 20px、`min-width: 20px`、圆角 4px、左右内边距各 6px，字体 `font-mono` 11px；宽度随文字增长，不会被布局拉伸。
- 没有交互行为，只用于展示快捷键。注意按键组合需要自己拆成多个 `DSKbd`。

---

### DSProgressBar

6px 高的细进度条，填充宽度带 180ms 动画。

#### 枚举

`DSProgressBarTheme`：`accent`（默认，强调蓝）、`success`、`warning`、`danger`、`neutral`（`label-tertiary`）。

#### 属性

| 属性 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `value` | `float` | `0.0` | 进度，范围 0.0–1.0；超出范围会被夹紧到 0–1 |
| `theme` | `DSProgressBarTheme` | `accent` | 填充颜色 |

#### 示例

```slint
VerticalLayout {
    spacing: 10px;

    DSProgressBar { value: root.job-progress; }

    DSProgressBar {
        value: 0.72;
        theme: DSProgressBarTheme.success;
        horizontal-stretch: 1;
    }

    DSProgressBar { width: 180px; value: 0.35; theme: DSProgressBarTheme.warning; }
}
```

#### 说明

- 轨道为 `bg-module`，高 6px、全圆角；没有百分比文字，需要时在外部自行放 `Text`。
- 根是 `Rectangle`，没有固有宽度：在 `VerticalLayout` 中自动占满整行，在 `HorizontalLayout` 中请给 `width` 或 `horizontal-stretch: 1`。
- 提供无障碍 `progress-indicator` 角色，`accessible-value` 为 `value` 夹紧后四舍五入的 0–100 整数。

---

## Feedback（反馈）

### DSAlert

行内上下文提示条，高度随内容自适应。

#### 枚举

`DSAlertTheme`：`info`（默认）、`success`、`warning`、`danger`。每种语气决定柔和背景色、1px 半透明描边、图标和图标颜色（`info` → `info`，`success` → `check-circle`，`warning` → `warning`，`danger` → `alert`）。

#### 属性

| 属性 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `title` | `string` | `""` | 可选标题（半粗体）；为空时正文以主文字色、14px 中等字重显示 |
| `text` | `string` | `""` | 正文，自动按词换行 |
| `theme` | `DSAlertTheme` | `info` | 语气 |
| `show-icon` | `bool` | `true` | 是否显示左侧状态图标 |
| `closable` | `bool` | `false` | 是否显示右上角关闭按钮（`sm` 幽灵图标按钮） |

#### 回调

| 回调 | 触发时机 |
| --- | --- |
| `closed()` | 点击关闭按钮时；**不会自动隐藏**，由父级修改 `visible` 或其他状态 |

#### 示例

```slint
VerticalLayout {
    spacing: 10px;

    DSAlert {
        theme: DSAlertTheme.info;
        title: "Update available";
        text: "slint-dsh-ui 1.1 adds the new toast styles.";
        closable: true;
        closed => { root.show-update = false; }
    }

    DSAlert {
        theme: DSAlertTheme.success;
        text: "Copied to clipboard";
    }

    DSAlert {
        theme: DSAlertTheme.warning;
        show-icon: false;
        text: "This action cannot be undone.";
    }

    DSAlert {
        theme: DSAlertTheme.danger;
        title: "Build failed";
        text: "See the terminal output for details.";
    }
}
```

#### 说明

- 根是 `Rectangle`、没有固定高度，内边距 14px（可关闭时右侧 8px）与 12px 上下；在 `VerticalLayout` 中自动占满宽度，在 `HorizontalLayout` 中给 `width` 或 `horizontal-stretch: 1`。
- 关闭按钮只发回调，不改变自身可见性；若希望可关闭，请像示例一样绑定 `visible`。
- 图标与文字顶端对齐，标题/正文在同一个 `VerticalLayout` 中，间距 2px。

---

### DSToast

浮层通知胶囊，固定 380×48，带阴影；两种主题下都保持深色表面。

#### 枚举

`DSToastTheme`：`default`（默认，图标 `sparkles`）、`success`（`check-circle`）、`warning`（`warning`）、`danger`（`alert`）。

#### 属性

| 属性 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `text` | `string` | `""` | 通知正文，单行省略 |
| `action-label` | `string` | `""` | 可选操作按钮文字；非空时在右侧显示可点击文本按钮 |
| `theme` | `DSToastTheme` | `default` | 语气，影响图标和图标颜色（`default` 使用 `toast-action` 强调蓝） |
| `closable` | `bool` | `false` | 是否显示右侧关闭图标按钮 |

#### 回调

| 回调 | 触发时机 |
| --- | --- |
| `action()` | 点击 `action-label` 操作按钮时；不会自动隐藏 |
| `closed()` | 点击关闭按钮时；不会自动隐藏 |

#### 示例

```slint
// 放在 Window 或覆盖容器的最上层，自行定位（这里是底部居中）
if root.show-toast: DSToast {
    x: (parent.width - self.width) / 2;
    y: parent.height - self.height - 24px;
    text: root.toast-text;
    theme: root.toast-theme;
    action-label: "Retry";
    closable: true;
    action => { root.retry(); root.show-toast = false; }
    closed => { root.show-toast = false; }
}
```

#### 说明

- 宽度固定 380px、高 48px、圆角 16px；根背景透明，阴影（`DSShadow`）在胶囊底下。
- 需要在**父容器**中通过 `x` / `y` 定位（例如底部居中）并用 `visible` / `if` 控制显示。它不自带遮罩，也不负责自动消失；展示程序用 3.4 秒 `Timer` 控制 `show-toast`，需要时请自行实现超时。
- 表面固定使用 `bg-toast`，在浅色和深色主题下都是深色；文字固定为 `label-on-toast`（白色）。
- 文案过长会被省略号截断；`action-label` 与关闭按钮会占用右侧空间。

---

### DSEmptyState

空状态占位：图标块 + 标题 + 可选描述 + 可选操作按钮，内容整体居中。

#### 枚举

`DSEmptyStateTheme`：`default`（默认，`bg-module` 图标块、`label-tertiary` 图标）、`accent`（`bg-accent-soft` 图标块、`accent` 图标）。

#### 属性

| 属性 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `title` | `string` | `""` | 标题（16px 半粗体，居中） |
| `description` | `string` | `""` | 可选描述（13px，居中，按词换行，最大宽度 340px） |
| `icon` | `DSIconName` | `folder` | 图标块内的 22px 图标 |
| `action-label` | `string` | `""` | 可选操作按钮文字；非空时显示一个 `outline` + `sm` 的 `DSButton` |
| `theme` | `DSEmptyStateTheme` | `default` | 图标块配色 |

#### 回调

| 回调 | 触发时机 |
| --- | --- |
| `action()` | 点击操作按钮时 |

#### 示例

```slint
DSCard {
    title: "搜索";

    DSEmptyState {
        icon: DSIconName.search;
        theme: DSEmptyStateTheme.accent;
        title: "No results";
        description: "Try a different keyword or clear the current filter.";
        action-label: "Clear filter";
        action => { root.clear-filter(); }
    }
}
```

#### 说明

- 继承 `VerticalLayout`，内边距 24px（左右）/ 28px（上下），内容在主轴和交叉轴都居中；放在卡片或 `VerticalLayout` 中会占满宽度，适合直接充当面板/卡片主体。
- 内容尺寸自适应；例如在 `DSCard` 中会自然铺开，不需要额外的 `width`。
- 图标块 48×48、圆角 14px；标题与描述之间、描述与按钮之间由内部间距和 6px/10px 的占位控制。
- 操作按钮点击只发 `action()`，不会自动隐藏空状态。

---

### DSModal

全区域遮罩 + 居中 28px 圆角面板的模态对话框，支持 `@children` 插槽。

#### 枚举

- `DSModalTheme.default`（默认）：中性信息 / 表单对话框，确认按钮为 `primary`。
- `DSModalTheme.warning`：警告 / 删除确认对话框，标题左侧显示 36px 的警示图标块，确认按钮为 `danger`。

#### 属性

| 属性 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `title` | `string` | `""` | 面板标题（18px 半粗体，自动换行） |
| `description` | `string` | `""` | 可选说明文字（13px，`label-secondary`，自动换行） |
| `theme` | `DSModalTheme` | `default` | 对话框风格 |
| `confirm-label` | `string` | `"Confirm"` | 确认按钮文字 |
| `cancel-label` | `string` | `"Cancel"` | 取消按钮文字 |
| `show-cancel` | `bool` | `true` | 是否显示取消按钮（`ghost` 风格） |
| `visible` | `bool`（标准属性） | `false` | 默认隐藏，必须由父级驱动 |

#### 回调

| 回调 | 触发时机 |
| --- | --- |
| `confirm()` | 点击确认按钮 |
| `cancel()` | 点击取消按钮、右上角关闭按钮、遮罩空白处 |

#### 插槽

`@children` 位于标题区和按钮区之间，可放任意内容（例如表单、输入框）。面板内部是 `VerticalLayout`、间距 16px。

#### 示例

```slint
// 放在覆盖整个窗口的容器最后面；visible 由父级控制
DSModal {
    visible: root.show-delete;
    theme: DSModalTheme.warning;
    title: "Delete workspace?";
    description: "This removes all sessions, files and history for the workspace.";
    confirm-label: "Delete";
    cancel-label: "Keep it";
    confirm => {
        root.delete-workspace();
        root.show-delete = false;
    }
    cancel => { root.show-delete = false; }
}

// 带 @children 表单的信息对话框
DSModal {
    visible: root.show-rename;
    title: "Rename workspace";
    confirm-label: "Save";
    show-cancel: true;
    confirm => { root.save-rename(); root.show-rename = false; }
    cancel => { root.show-rename = false; }

    DSInput {
        text <=> root.draft-name;
        placeholder: "Workspace name";
    }
}
```

#### 说明

- 根是 `Rectangle`，`width: 100%`、`height: 100%`、`background: DSTheme.bg-mask`，默认 `visible: false`。请把它作为 `Window` 或某个覆盖区域的**最后一个子元素**，并写 `visible: ...` 打开；点击面板本身不会穿透到遮罩。
- 面板宽度为 `min(500px, 可用宽度)`，外层留 16px 安全边距；圆角 28px、`bg-layer-2` 底、1px `border-l1` 描边、`DSShadow` 阴影；内容区内边距 24px。
- 标题区右侧始终有一个 `sm` 幽灵关闭按钮，调用 `cancel()`。
- 目前没有内置的 Esc 关闭、焦点陷阱或初始焦点；需要键盘支持时在宿主上补 `FocusScope` / `key-pressed`。
- 打开/关闭完全由 `visible` 控制；组件不会因 `confirm()` / `cancel()` 自动隐藏自己。

---

## Data（数据）

### DSCard

带可选标题/副标题的圆角内容卡片，支持 `@children` 插槽。

#### 枚举

- `DSCardTheme.default`（默认）：独立卡片，`bg-card` 底、20px 圆角、1px `border-l1` 描边。
- `DSCardTheme.inset`：内嵌区域 / 统计块，`bg-module` 底、16px 圆角。
- `DSCardTheme.accent`：品牌浅蓝强调卡片，`bg-accent-soft` 底、20px 圆角、半透明 `accent` 描边。

#### 属性

| 属性 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `title` | `string` | `""` | 可选标题（16px 半粗体） |
| `subtitle` | `string` | `""` | 可选副标题（13px，`label-secondary`） |
| `theme` | `DSCardTheme` | `default` | 卡片风格 |

#### 插槽

`@children` 位于标题/副标题之后，在卡片内边距内按 `VerticalLayout` 排列（间距 10px）。可以放任意组件或手写布局。

#### 示例

```slint
DSCard {
    title: "Workspace";
    subtitle: "Local · 3 sessions";

    HorizontalLayout {
        spacing: 16px;

        DSTag { text: "Active"; theme: DSTagTheme.success; show-dot: true; }
        DSKbd { text: "⌘"; }
        DSKbd { text: "K"; }
    }

    DSProgressBar { value: 0.64; }
}

DSCard {
    theme: DSCardTheme.inset;

    Text {
        text: "24 components";
        color: DSTheme.label-primary;
        font-family: DSTheme.font-sans;
        font-size: DSTheme.font-3xl;
        font-weight: DSTheme.weight-semibold;
    }
}
```

#### 说明

- 高度随内容自适应；内边距为左右 18px、上下 16px。根是 `Rectangle`、没有固有宽度：在 `VerticalLayout` 中自动占满整行，在 `HorizontalLayout` 中给 `width` 或 `horizontal-stretch: 1`。
- `title` 和 `subtitle` 都为空时不渲染头部区，只保留插槽内容。
- `@children` 直接放入卡片内，不需要再包一层 `VerticalLayout`；如果子项需要横向铺开，请自己包 `HorizontalLayout` 等容器。

---

### DSListItem

可交互的列表行 / 菜单项，支持图标块、徽标、尾部文字与图标。

#### 枚举

- `DSListItemTheme.default`（默认）：完整行，左侧 32px 图标块（设置 `icon` 时），主标题 + 副标题，尾部元数据；行高随内容（内边距上下 9px）。
- `DSListItemTheme.menu`：紧凑菜单项（内边距上下 6px、圆角 8px）；`icon` 以 16px 裸图标显示，不显示 `subtitle`，`trailing-text` 改用等宽字体。
- `DSListItemTheme.danger`：危险操作语气；图标、标题、徽标和尾部元素使用 `danger` 色系，悬停/选中/按下为 `bg-danger-soft`。

#### 属性

| 属性 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `title` | `string` | `""` | 主标题（`menu` 为 13px，其余 14px 中等字重；过长省略） |
| `subtitle` | `string` | `""` | 副标题（12px；`menu` 主题下不显示） |
| `icon` | `DSIconName` | `none` | 图标：`default` 放在 32px 圆角图标块中（18px 图标），`menu` 为 16px 裸图标 |
| `badge` | `string` | `""` | 尾部 `DSTag` 徽标：`danger` → danger，选中 → info，否则 neutral |
| `trailing-text` | `string` | `""` | 尾部辅助文字（12px；`menu` 下为等宽字体），如快捷键或时间 |
| `trailing-icon` | `DSIconName` | `none` | 尾部 15px 图标，如 `chevron-right` |
| `selected` | `bool` | `false` | 选中态：背景 `bg-selected`（`danger` 下为 `bg-danger-soft`），标题加粗 |
| `theme` | `DSListItemTheme` | `default` | 视觉风格 |
| `enabled` | `bool` | `true` | 禁用并降到 45% 不透明度 |
| `has-focus` | `bool`（`out`） | — | 是否持有键盘焦点 |

#### 回调

| 回调 | 触发时机 |
| --- | --- |
| `clicked()` | 鼠标点击、键盘 `Enter` / `Space`、无障碍默认动作 |

#### 示例

```slint
VerticalLayout {
    spacing: 2px;

    DSListItem {
        title: "API keys";
        subtitle: "2 active keys";
        icon: DSIconName.file;
        trailing-icon: DSIconName.chevron-right;
        selected: root.section == "keys";
        clicked => { root.section = "keys"; }
    }

    DSListItem {
        title: "Usage report";
        subtitle: "Updated 5 minutes ago";
        icon: DSIconName.layers;
        badge: "New";
        trailing-text: "2m";
        clicked => { root.open-report(); }
    }

    // 菜单风格（通常放在弹出层里，宽度由容器决定）
    DSListItem {
        theme: DSListItemTheme.menu;
        title: "Rename";
        icon: DSIconName.file;
        trailing-text: "F2";
        clicked => { root.rename(); }
    }

    DSListItem {
        theme: DSListItemTheme.menu;
        title: "Delete";
        icon: DSIconName.trash;
        trailing-text: "Del";
        clicked => { root.remove(); }
    }
}
```

#### 说明

- 根是 `Rectangle`、没有固定高度和宽度：在 `VerticalLayout` 中自动占满整行，在 `HorizontalLayout` / 弹出菜单中请给 `width` 或 `horizontal-stretch: 1`。
- 整行可点击（`TouchArea` 覆盖全宽）并支持键盘 `Enter` / `Space`；聚焦时显示 2px 焦点环。
- `danger` 与 `menu` 可以组合成“菜单里的危险操作”风格（此时菜单的所有紧凑规则仍生效）。
- 文字列占满中间剩余空间，徽标、尾部文字、尾部图标依次靠右排列。

---

### DSCodeBlock

代码 / 终端片段卡片，带头部栏和复制按钮。

#### 枚举

- `DSCodeBlockTheme.code`（默认）：代码卡片，头部左侧 `code` 图标 + 语言标签。
- `DSCodeBlockTheme.terminal`：终端卡片，头部左侧三个交通灯圆点 + 标题；正文前显示 `$` 提示符。

#### 属性

| 属性 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `code` | `string` | `""` | 展示的源码/命令文本，等宽字体 12px，`no-wrap` 单行不折行 |
| `language` | `string` | `"slint"` | 头部字幕（未设置 `title` 且非终端时显示） |
| `title` | `string` | `""` | 自定义头部字幕，优先于 `language` 和 `"terminal"` |
| `theme` | `DSCodeBlockTheme` | `code` | 视觉风格 |
| `show-header` | `bool` | `true` | 是否显示头部栏；设为 `false` 时也不显示复制按钮 |
| `show-copy` | `bool` | `true` | 是否在头部右侧显示复制图标按钮 |

#### 回调

| 回调 | 参数 | 触发时机 |
| --- | --- | --- |
| `copy-requested(string)` | 完整的 `code` 文本 | 点击复制按钮时；不直接写系统剪贴板 |

#### 示例

```slint
DSCodeBlock {
    language: "slint";
    code: "DSButton {\n    text: \"Ship it\";\n    theme: DSButtonTheme.primary;\n}";
    copy-requested(code) => {
        root.last-copied = code;   // 由应用写入剪贴板
    }
}

DSCodeBlock {
    theme: DSCodeBlockTheme.terminal;
    title: "slint-dsh-ui";
    code: "slint-viewer --check .\ncargo run --release";
    copy-requested(code) => { root.copy-to-clipboard(code); }
}
```

#### 说明

- 头部字幕优先级：`title`（非空）→ 终端时 `"terminal"` → `language`。复制按钮位于头部栏中，`show-header: false` 时不显示头部，复制回调也不可用，请用 `show-copy: false` 只隐藏按钮。
- 代码文本是纯文本，**不做语法高亮**；`no-wrap` + 根 `clip: true` 意味着超长行会被裁切而不会滚动。需要换行请在 `code` 中手动插入 `\n`。
- 根是 `Rectangle`、没有固有宽度：在 `VerticalLayout` 中自动占满整行，并排两个代码块时用 `horizontal-stretch: 1`。
- 圆角 16px，背景 `bg-code`，头部 `bg-code-header`，1px `border-l1` 描边；终端正文前的 `$` 为强调蓝色。

---

### DSMessageBubble

聊天气泡：短消息收缩到内容宽度，长消息在 460px 处按词换行；`user` 气泡自动靠右。

#### 枚举

- `DSMessageBubbleTheme.assistant`（默认）：左侧，`bg-layer-1` 底 + 1px `border-l1` 描边，`sender` 为 `label-tertiary`。
- `DSMessageBubbleTheme.user`：右侧，`bg-message` 浅蓝底、无描边，`sender` 为 `label-accent`。

#### 属性

| 属性 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `text` | `string` | `""` | 气泡正文（14px，按词换行） |
| `sender` | `string` | `""` | 可选发送者标签（11px 半粗体）；为空时不显示 |
| `theme` | `DSMessageBubbleTheme` | `assistant` | 视觉风格，同时决定左/右对齐 |

#### 示例

```slint
VerticalLayout {
    spacing: 12px;

    DSMessageBubble {
        theme: DSMessageBubbleTheme.user;
        sender: "You";
        text: "How do I switch to dark mode?";
    }

    DSMessageBubble {
        theme: DSMessageBubbleTheme.assistant;
        sender: "Assistant";
        text: "Flip DSTheme.dark, or bind a DSSwitch to it with checked <=> DSTheme.dark.";
    }
}
```

#### 说明

- 继承 `HorizontalLayout`，根根据 `theme` 设置 `alignment` 为 `start`（assistant）或 `end`（user）；在 `VerticalLayout` 中占满整行，从而让 user 气泡靠右、assistant 气泡靠左。
- 气泡最大宽度 460px，内边距左右 14px、上下 9/10px，圆角 16px；内容短时收缩到文字宽度。
- 只支持纯文本，不解析 Markdown、不嵌入代码块或头像；需要更丰富的内容时可用 `DSCard` 自定义。

---

## 常用组合模式

### 1. 带标签的开关 / 主题切换

```slint
HorizontalLayout {
    alignment: start;
    spacing: 10px;

    Text {
        text: DSTheme.dark ? "Dark" : "Light";
        color: DSTheme.label-primary;
        font-family: DSTheme.font-sans;
        font-size: DSTheme.font-base;
        vertical-alignment: center;
    }

    DSSwitch {
        checked <=> DSTheme.dark;
        theme: DSSwitchTheme.accent;
        label: "Dark theme";
    }
}
```

### 2. 可关闭的 Alert（父级管理可见性）

```slint
if root.show-banner: DSAlert {
    theme: DSAlertTheme.info;
    title: "New version";
    text: "Restart to apply the update.";
    closable: true;
    closed => { root.show-banner = false; }
}
```

### 3. 带表单的模态框

```slint
DSModal {
    visible: root.show-invite;
    title: "Invite teammate";
    confirm-label: "Send invite";
    confirm => { root.send-invite(); root.show-invite = false; }
    cancel => { root.show-invite = false; }

    VerticalLayout {
        spacing: 10px;

        DSInput {
            text <=> root.invite-email;
            placeholder: "name@example.com";
            leading-icon: DSIconName.send;
        }

        DSCheckbox {
            text: "Grant admin access";
            theme: DSCheckboxTheme.accent;
            checked <=> root.invite-admin;
        }
    }
}
```

### 4. 底部居中的 Toast + 超时

```slint
if root.show-toast: DSToast {
    x: (parent.width - self.width) / 2;
    y: parent.height - self.height - 24px;
    text: root.toast-text;
    theme: root.toast-theme;
    closable: true;
    closed => { root.show-toast = false; }
}

Timer {
    interval: 3400ms;
    running: root.show-toast;
    triggered => { root.show-toast = false; }
}
```

### 5. 空列表与加载中的切换

```slint
if root.items.length == 0: DSEmptyState {
    icon: DSIconName.folder;
    title: "No sessions yet";
    description: "Start a conversation to see it here.";
    action-label: "New session";
    action => { root.new-session(); }
}

if root.items.length > 0: VerticalLayout {
    spacing: 2px;
    for item in root.items: DSListItem {
        title: item.title;
        subtitle: item.subtitle;
        icon: DSIconName.message;
        clicked => { root.open(item); }
    }
}
```

---

所有组件的完整交互效果可以在 [`example/`](../example/ui/app-window.slint) 中体验：`slint-viewer example/ui/app-window.slint`。

## 许可证

Copyright (C) 2026 CorvusCinereus <kamenrider2024@163.com>

本项目以 GNU General Public License v3.0（`GPL-3.0-only`，仅第 3 版，不含“或更高版本”条款）发布。你可以依据自由软件基金会发布的 GNU 通用公共许可证第 3 版的条款重新分发和/或修改本程序。

本程序的分发是希望其有用，但不提供任何担保，甚至不包括对适销性或特定用途适用性的默示担保。完整条款见 [LICENSE](../LICENSE) 或 <https://www.gnu.org/licenses/gpl-3.0.html>。
