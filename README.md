# slint-dsh-ui

受 **DeepSeek Harness (DSH)** 视觉风格启发的 Slint 组件库：中性单色主操作、DeepSeek 蓝点缀、胶囊式控件与柔和圆角表面。所有组件只读取一套语义化设计令牌，因此**一个全局布尔值 `DSTheme.dark`** 就能让整个界面在浅色与深色主题之间切换。

- Slint 1.19
- 24 个公开组件、37 个内置 SVG 图标、1 个全局主题
- 全部组件以 `DS` 为前缀并按类别分目录组织
- 同一组件的不同视觉风格通过各自 `theme` 属性（组件级枚举）选择
- 根目录 `index.slint` 作为唯一导入入口
- `example/` 是完整的交互式展示程序（Rust + Slint）

![Overview — light](docs/screenshots/overview-light.png)

## 目录结构

```text
.
├── index.slint                     # 组件库入口：统一重新导出 DSTheme、全部组件与枚举
├── theme/
│   └── tokens.slint                # DSTheme 全局：浅/深强调色板、字体、间距、圆角、动效、组件令牌
├── components/
│   ├── icons/
│   │   ├── DSIcon.slint            # DSIcon + DSIconName 枚举
│   │   └── assets/*.svg            # 37 个单色线性图标
│   ├── buttons/                    # DSButton, DSIconButton
│   ├── inputs/                     # DSInput, DSTextArea, DSCheckbox, DSSwitch
│   ├── navigation/                 # DSSegmentedControl, DSTabs, DSBreadcrumb, DSSidebarItem
│   ├── display/                    # DSTag, DSAvatar, DSStateDot, DSKbd, DSProgressBar
│   ├── feedback/                   # DSAlert, DSToast, DSEmptyState, DSModal
│   ├── data/                       # DSCard, DSListItem, DSCodeBlock, DSMessageBubble
│   └── internal/
│       └── DSShadow.slint          # 内部阴影辅助组件（分层柔和阴影）
├── example/                        # 交互式组件展示程序（Rust + Slint）
└── docs/screenshots/               # README 使用的浅色/深色截图
```

## 快速开始

### 1. 在 `.slint` 中导入

从根目录 `index.slint` 一次导入所需内容（路径按你的项目位置调整）：

```slint
import { DSTheme, DSButton, DSButtonTheme, DSInput, DSTag, DSIconName } from "../slint-dsh-ui/index.slint";

export component App inherits Window {
    width: 480px;
    height: 240px;
    background: DSTheme.bg-base;

    VerticalLayout {
        padding: 24px;
        spacing: 12px;

        DSInput {
            placeholder: "搜索组件…";
            leading-icon: DSIconName.search;
        }

        DSTag {
            text: "DeepSeek Harness";
            theme: DSTagTheme.info;
            show-dot: true;
        }

        DSButton {
            text: "保存";
            icon: DSIconName.check;
            clicked => { /* ... */ }
        }

        DSButton {
            text: "删除";
            theme: DSButtonTheme.danger;
        }
    }
}
```

可以先用查看器预览任意 `.slint` 文件：

```sh
slint-viewer example/ui/app-window.slint
```

### 2. 切换浅色 / 深色主题

主题完全由全局变量 `DSTheme.dark` 控制（它是普通的 `bool`，不自动跟随系统），默认 `false` 即浅色：

```slint
// 在 Slint 中直接赋值
DSButton {
    text: DSTheme.dark ? "切换到浅色" : "切换到深色";
    clicked => { DSTheme.dark = !DSTheme.dark; }
}

// 或双向绑定到开关
DSSwitch {
    checked <=> DSTheme.dark;
    label: "深色主题";
}
```

从 Rust 切换时，需要宿主 `.slint` 文件把 `DSTheme` 重新导出（`example/ui/app-window.slint` 已经这样做了）：

```slint
import { DSTheme } from "../../index.slint";
export { DSTheme }
```

```rust
use slint::ComponentHandle;

ui.global::<DSTheme>().set_dark(true);
let is_dark = ui.global::<DSTheme>().get_dark();
```

`set_dark` 后所有绑定到 `DSTheme` 令牌的组件立即重绘，无需逐个组件设置。

### 3. 按组件选择风格

每个组件的不同外观由**组件自己的 `theme` 属性**决定，枚举同样以 `DS` 为前缀。例如：

```slint
DSButton { text: "Primary"; }                                    // DSButtonTheme.primary（默认）
DSButton { text: "Accent"; theme: DSButtonTheme.accent; }        // 品牌蓝
DSButton { text: "Danger"; theme: DSButtonTheme.danger; }
DSTag { text: "Info"; theme: DSTagTheme.info; show-dot: true; }
DSCard { title: "标题"; theme: DSCardTheme.inset; }
```

## 组件一览

所有组件与枚举都可以从 `index.slint` 导入。未列出的属性为继承的标准属性（如 `x`、`y`、`width`、`visible`、`enabled` 等）。

> 每个组件的完整属性表、枚举取值、回调和可直接复制的示例见 [`docs/components.md`](docs/components.md)，下表仅为速查。

### Buttons

| 组件 | 主题枚举 | 主要属性 / 回调 | 说明 |
| --- | --- | --- | --- |
| `DSButton` | `DSButtonTheme`: `primary` `accent` `secondary` `outline` `ghost` `danger` | `text`, `icon`, `trailing-icon`(DSIconName), `size`(`DSButtonSize.sm`/`md`), `enabled`, `clicked()` | 文本按钮，支持前置/后置图标；`primary` 为单色反色填充 |
| `DSIconButton` | `DSIconButtonTheme`: `ghost` `outline` `primary` `danger` | `icon`(DSIconName), `label`(无障碍标签), `size`(`DSIconButtonSize.sm`/`md`), `selected`(in-out), `show-dot`, `enabled`, `clicked()` | 方形图标按钮（36px / 28px） |

### Inputs

| 组件 | 主题枚举 | 主要属性 / 回调 | 说明 |
| --- | --- | --- | --- |
| `DSInput` | `DSInputTheme`: `outline` `filled` | `text`(in-out), `placeholder`, `leading-icon`, `trailing-icon`, `enabled`, `read-only`, `has-focus`, `edited(string)`, `accepted()` | 单行输入框，占位符在空值时显示；`accepted` 在回车时触发 |
| `DSTextArea` | `DSTextAreaTheme`: `outline` `filled` | `text`(in-out), `placeholder`, `enabled`, `read-only`, `has-focus`, `edited(string)` | 多行文本输入，需自行设置高度或 `vertical-stretch` |
| `DSCheckbox` | `DSCheckboxTheme`: `default` `accent` | `checked`(in-out), `indeterminate`(in-out), `text`, `enabled`, `has-focus`, `toggled(bool)` | 支持半选状态与焦点环 |
| `DSSwitch` | `DSSwitchTheme`: `default` `accent` | `checked`(in-out), `label`, `enabled`, `has-focus`, `toggled(bool)` | 36×20px 胶囊开关，`label` 同时作为无障碍名称 |

### Navigation

| 组件 | 主题枚举 | 主要属性 / 回调 | 说明 |
| --- | --- | --- | --- |
| `DSSegmentedControl` | `DSSegmentedControlTheme`: `track` `pill` | `items`([string]), `current`(in-out int), `enabled`, `changed(int)` | 分段切换器；`track` 为轨道+滑块，`pill` 为蓝色胶囊 |
| `DSTabs` | `DSTabsTheme`: `underline` `pill` | `items`([string]), `current`(in-out int), `changed(int)` | 下划线标签页 / 胶囊标签页 |
| `DSBreadcrumb` | — | `items`([string]), `item-clicked(int)` | 面包屑；最后一项为当前页 |
| `DSSidebarItem` | `DSSidebarItemTheme`: `neutral` `accent` | `text`, `icon`(DSIconName), `badge`, `selected`, `enabled`, `has-focus`, `clicked()` | 侧边栏行；`accent` 选中为蓝色底，`neutral` 为中性底 |

### Display

| 组件 | 主题枚举 | 主要属性 / 回调 | 说明 |
| --- | --- | --- | --- |
| `DSTag` | `DSTagTheme`: `neutral` `outline` `solid` `quiet` `success` `info` `warning` `danger` | `text`, `show-dot` | 胶囊标签；`show-dot` 在文字前显示状态圆点 |
| `DSAvatar` | `DSAvatarTheme`: `neutral` `accent` `success` `warning` `violet` | `initials`, `avatar-size`(length，默认 36px) | 首字母头像 |
| `DSStateDot` | `DSStateDotState`: `idle` `ongoing` `success` `warning` `error` | `state`, `label` | 状态点；`ongoing` 带旋转加载样式 |
| `DSKbd` | `DSKbdTheme`: `outlined` `filled` | `text` | 键盘按键提示 |
| `DSProgressBar` | `DSProgressBarTheme`: `accent` `success` `warning` `danger` `neutral` | `value`(float 0.0–1.0) | 细条进度条 |

### Feedback

| 组件 | 主题枚举 | 主要属性 / 回调 | 说明 |
| --- | --- | --- | --- |
| `DSAlert` | `DSAlertTheme`: `info` `success` `warning` `danger` | `title`, `text`, `show-icon`, `closable`, `closed()` | 行内提示条，高度随内容自适应 |
| `DSToast` | `DSToastTheme`: `default` `success` `warning` `danger` | `text`, `action-label`, `closable`, `action()`, `closed()` | 固定 380×48 的深色胶囊，带阴影；显示/隐藏由父级控制 |
| `DSEmptyState` | `DSEmptyStateTheme`: `default` `accent` | `title`, `description`, `icon`, `action-label`, `action()` | 空状态占位；内容水平居中 |
| `DSModal` | `DSModalTheme`: `default` `warning` | `title`, `description`, `confirm-label`, `cancel-label`, `show-cancel`, `confirm()`, `cancel()`，默认 `visible: false`，支持 `@children` 放入表单等内容 | 全区域遮罩 + 居中 28px 圆角面板；`warning` 带警示图标块与危险确认按钮；点击遮罩触发 `cancel()` |

### Data

| 组件 | 主题枚举 | 主要属性 / 回调 | 说明 |
| --- | --- | --- | --- |
| `DSCard` | `DSCardTheme`: `default` `inset` `accent` | `title`, `subtitle`，支持 `@children` 放入任意内容 | 内容卡片，高度随内容自适应 |
| `DSListItem` | `DSListItemTheme`: `default` `menu` `danger` | `title`, `subtitle`, `icon`, `badge`, `trailing-text`, `trailing-icon`, `selected`, `enabled`, `has-focus`, `clicked()` | 默认行（图标块 + 标题/副标题）或紧凑菜单行 |
| `DSCodeBlock` | `DSCodeBlockTheme`: `code` `terminal` | `code`, `language`, `title`, `show-header`, `show-copy`, `copy-requested(string)` | 代码块 / 终端块；点击复制按钮发出 `copy-requested`（由应用写入剪贴板） |
| `DSMessageBubble` | `DSMessageBubbleTheme`: `assistant` `user` | `text`, `sender` | 聊天气泡：短消息自适应宽度，长消息自动换行（最大宽度 460px） |

### 图标

`DSIcon` 通过 `icon: DSIconName.<name>` 选择图标，并用 `colorize` 按 `tint` 着色：

```slint
DSIcon {
    icon: DSIconName.sparkles;
    size: 18px;
    tint: DSTheme.accent;
}
```

内置 `DSIconName`：`none`, `alert`, `arrow-left`, `arrow-right`, `check`, `check-circle`, `chevron-down`, `chevron-left`, `chevron-right`, `close`, `code`, `command`, `copy`, `download`, `external-link`, `eye`, `eye-off`, `file`, `folder`, `info`, `layers`, `loader`, `menu`, `message`, `moon`, `more`, `palette`, `paperclip`, `plus`, `refresh`, `search`, `send`, `settings`, `sparkles`, `sun`, `terminal`, `trash`, `warning`。

## 设计令牌（`DSTheme`）

`theme/tokens.slint` 导出全局 `DSTheme`，所有令牌均为 `out property`（`dark` 为 `in-out`）。主要分组：

- **主题开关**：`dark`
- **字体**：`font-sans`（`Noto Sans`）、`font-mono`（`JetBrains Mono`），字号 `font-xs` 11px → `font-3xl` 34px，字重 `weight-regular` 400 → `weight-bold` 700
- **间距**：`space-1` 4px → `space-12` 48px
- **圆角**：`radius-xs` 4px、`radius-sm` 8px、`radius-md` 12px、`radius-lg` 16px、`radius-xl` 20px、`radius-panel` 28px、`radius-full` 999px
- **动效**：`duration-fast` 120ms、`duration-normal` 180ms
- **表面**：`bg-base`, `bg-sidebar`, `bg-card`, `bg-card-hover`, `bg-layer-1..3`, `bg-elevated`, `bg-module`, `bg-hover`, `bg-active`, `bg-selected`, `bg-selected-hover`, `bg-accent-soft`, `bg-accent-soft-hover`, `bg-input`, `bg-code`, `bg-code-header`, `bg-inline-code`, `bg-message`, `bg-toast`, `bg-tooltip`, `bg-mask`, `bg-skeleton`, `bg-info-soft`, `bg-success-soft`, `bg-warning-soft`, `bg-danger-soft`
- **文字 / 图标**：`label-primary`, `label-secondary`, `label-tertiary`, `label-caption`, `label-disabled`, `label-on-primary`, `label-on-accent`, `label-on-danger`, `label-on-toast`, `label-accent`
- **边框与选中**：`border-l1` … `border-l4`, `border-selected`, `selection`
- **品牌与动作**：`accent`, `accent-hover`, `accent-fill`, `accent-fill-hover`, `accent-fill-active`, `accent-status`, `primary-fill`, `primary-fill-hover`, `primary-fill-active`, `secondary-fill`, `secondary-fill-hover`, `secondary-fill-active`, `danger-fill`, `danger-fill-hover`, `danger-fill-active`, `danger-soft-hover`, `focus-ring`
- **语义状态**：`info`, `success`, `warning`, `danger`, `done`, `idle`, `switch-thumb`, `kbd-fill`, `toast-action`, `scrim-glaze`, `brand-gradient-start`, `brand-gradient-end`

两个主题都定义在同一个 `DSTheme` 全局中，组件里只引用语义令牌（例如 `DSTheme.bg-card`、`DSTheme.label-primary`），不直接写死颜色。

## 展示程序（`example/`）

`example/` 是一个完整的 DSH 风格外壳：左侧边栏（品牌、搜索、分类导航、全局外观开关）、顶栏（面包屑、任务状态、主题标签、主题切换按钮、头像）以及自定义 `Flickable` 滚动内容区。七个页面覆盖全部 24 个组件，并演示：

- 侧边栏切换页面、按钮计数、关注按钮、输入框 / 文本域 / 复选框 / 开关 / 分段控件 / 标签页 / 侧边栏选中
- 顶部栏与侧边栏卡片均可切换 `DSTheme.dark`
- 后台任务进度（180ms 计时器驱动）与状态点，完成后弹出成功 Toast
- 信息对话框、删除确认（`DSModalTheme.warning`）、可关闭 Alert、Toast（3.4 秒自动消失）
- 代码块复制按钮触发 Toast 反馈

### 运行

```sh
# 方式一：直接用 slint-viewer 预览
slint-viewer example/ui/app-window.slint

# 方式二：编译并运行 Rust 应用（需要能访问 crates.io 拉取依赖）
cd example
cargo run

# 以深色主题启动
cargo run -- --dark
```

`example/src/main.rs` 展示了最小 Rust 集成：`slint::include_modules!()` 生成 `AppWindow`，`DSTheme` 被 `app-window.slint` 重新导出，因此可以直接 `ui.global::<DSTheme>().set_dark(true)`。

### 截图

| 概览（浅色） | 概览（深色） |
| --- | --- |
| ![Overview light](docs/screenshots/overview-light.png) | ![Overview dark](docs/screenshots/overview-dark.png) |

| Buttons | Inputs（深色） |
| --- | --- |
| ![Buttons](docs/screenshots/buttons-light.png) | ![Inputs dark](docs/screenshots/inputs-dark.png) |

| Navigation | Display（深色） |
| --- | --- |
| ![Navigation](docs/screenshots/navigation-light.png) | ![Display dark](docs/screenshots/display-dark.png) |

| Feedback | Data |
| --- | --- |
| ![Feedback](docs/screenshots/feedback-light.png) | ![Data](docs/screenshots/data-light.png) |

| 警告对话框（深色） |
| --- |
| ![Modal dark](docs/screenshots/modal-dark.png) |

## 实现说明与注意事项

- **主题切换**：`DSTheme.dark` 是纯布尔值；如果希望跟随系统主题，可在应用层把系统偏好写入 `DSTheme.dark`。
- **Rust 访问全局**：Slint 只为主 `.slint` 文件导出的内容生成 Rust 绑定。使用本库时，请在宿主 `.slint` 文件中 `export { DSTheme }`（参见 `example/ui/app-window.slint`）。
- **`slint-viewer --load-data` 与主题**：`--load-data` 在 `init` 之后写入根属性，所以展示程序同时监听 `changed initial-dark` 来同步 `DSTheme.dark`，这样 `--load-data '{"initial-dark": true}'` 也能得到深色截图。
- **布局伸缩**：Slint 的布局以 `alignment: stretch` 为默认主轴对齐；包含可伸缩子项（`horizontal-stretch: 1`）的行保持默认，纯内容行（按钮组、标签组等）可写 `alignment: start` 让子项保持各自首选宽度。`DSTag` 的状态圆点采用叠加绘制，使其在水平布局中始终保持内容宽度。
- **模态框与 Toast**：`DSModal` 自身 `visible: false` 且占满父容器，需要放在 `Window` 或覆盖区域的最上层并用 `visible: ...` 驱动；`DSToast` 固定宽高，建议像展示程序那样定位在底部居中。
- **字体**：令牌默认使用 `Noto Sans` 与 `JetBrains Mono`；如果系统缺失，由 Slint 回退到可用字体，布局不受影响。
- **剪贴板**：`DSCodeBlock` 的复制按钮只发出 `copy-requested(string)` 回调，不直接操作剪贴板，复制逻辑交由应用实现。

## 验证

本仓库已完成以下检查：

- `slint-viewer --check example/ui/app-window.slint`（以及在 `example/` 中执行 `slint-viewer --check .`）通过
- 使用 `slint-viewer --screenshot` 逐页渲染浅色与深色两套主题（7 个页面 + 信息/警告对话框 + Toast），并人工检查对齐、留白、对比度与溢出
- 所有 `.slint` 文件已用 `slint-lsp format -i` 格式化
- `example/` 中 `cargo check` / `cargo build` 通过（见提交时的构建结果）

## 许可证

Copyright (C) 2026 CorvusCinereus <kamenrider2024@163.com>

本项目以 GNU General Public License v3.0（`GPL-3.0-only`，仅第 3 版，不含“或更高版本”条款）发布。你可以依据自由软件基金会发布的 GNU 通用公共许可证第 3 版的条款重新分发和/或修改本程序。

本程序的分发是希望其有用，但不提供任何担保，甚至不包括对适销性或特定用途适用性的默示担保。完整条款见 [LICENSE](LICENSE) 或 <https://www.gnu.org/licenses/gpl-3.0.html>。
