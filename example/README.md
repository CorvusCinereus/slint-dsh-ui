# slint-dsh-ui 展示程序

这是 [slint-dsh-ui](../index.slint) 组件库的交互式展示程序：一个 DeepSeek Harness 风格的完整界面外壳，用于逐页体验全部 24 个组件、37 个图标以及浅色 / 深色主题切换。

![Overview — light](../docs/screenshots/overview-light.png)

## 内容

- `ui/app-window.slint`：唯一的 UI 源文件。导入 `../../index.slint` 中的组件，并重新导出 `DSTheme` 供 Rust 访问。
- `src/main.rs`：最小 Rust 入口。`slint::include_modules!()` 生成 `AppWindow`，`--dark` 参数演示从 Rust 切换全局主题。
- 左侧边栏：品牌区、搜索框、分类导航（Overview / Buttons / Inputs / Navigation / Display / Feedback / Data）、底部外观卡片。
- 顶栏：面包屑、后台任务状态点、当前主题标签、主题切换图标按钮、头像。
- 内容区：自定义 `Flickable` + 细滚动条，按页面展示组件。

七个页面依次覆盖：

| 页面 | 覆盖组件与交互 |
| --- | --- |
| Overview | 主题横幅、统计卡片、后台任务进度（180ms 计时器）、状态点、标签、`DSCard`、`DSMessageBubble`、主题切换按钮 |
| Buttons | `DSButton` 六种主题与两种尺寸、禁用 / 计数 / 关注状态；`DSIconButton` 四种主题、`sm`/`md`、`selected`、`show-dot`、禁用 |
| Inputs | `DSInput`（outline / filled / 禁用）、`DSTextArea`、`DSCheckbox`（默认 / 强调 / 半选 / 禁用）、`DSSwitch`（默认 / 强调 / 禁用）、`DSSegmentedControl`（track / pill） |
| Navigation | `DSTabs`（underline / pill）、`DSBreadcrumb`、`DSSidebarItem`（accent / neutral）、`DSListItem` 菜单与危险行 |
| Display | `DSTag` 八种主题与圆点、`DSAvatar` 五种配色、`DSKbd` 两种主题、`DSStateDot` 五种状态、`DSProgressBar` 五种主题 |
| Feedback | `DSAlert` 四种语气与可关闭状态、`DSModal` 信息与警告对话框、`DSToast`、`DSEmptyState` 两种主题 |
| Data | `DSCard` 三种主题、`DSCodeBlock`（code / terminal，复制触发 Toast）、`DSListItem`、`DSMessageBubble` |

浅色与深色两套主题的更多截图见 [`docs/screenshots/`](../docs/screenshots/)，每个组件的属性、枚举与使用示例见 [`docs/components.md`](../docs/components.md)。

## 运行

需要事先安装 [Rust](https://www.rust-lang.org/learn/get-started) 工具链（以及可访问 crates.io 的网络来拉取 Slint 依赖）。

```sh
# 直接运行（自动编译 UI 与 Rust）
cargo run

# 深色主题启动
cargo run -- --dark
```

只预览 UI（不编译 Rust，热重载 `.slint` 改动）：

```sh
# 在仓库根目录执行
slint-viewer example/ui/app-window.slint

# 或在 example/ 目录执行
slint-viewer .
```

开发时也可以使用 Slint 的 live-preview 模式：

```sh
SLINT_LIVE_PREVIEW=1 cargo run --features slint/live-preview
```

## 开发提示

- 检查 `.slint` 语法与绑定：`slint-viewer --check .`
- 渲染指定页面 / 主题截图（`--load-data` 写入根属性，`initial-dark` 会被监听并同步到 `DSTheme.dark`）：

  ```sh
  echo '{"active-page": 5, "show-warning-modal": true, "initial-dark": true}' > /tmp/data.json
  slint-viewer --screenshot modal.png --load-data /tmp/data.json ui/app-window.slint
  ```

- 修改 `.slint` 后格式化：`slint-lsp format -i ui/app-window.slint`
- `initial-dark`、`active-page`、`show-warning-modal`、`show-info-modal`、`show-toast` 等均为根组件的 `in-out` 属性，方便用 `--load-data` 驱动到任意演示状态。
- 将本库集成到自己的 Rust + Slint 项目时，请在主 `.slint` 文件里 `export { DSTheme }`，之后即可通过 `ui.global::<DSTheme>().set_dark(true)` 从 Rust 切换主题。

## 许可证

Copyright (C) 2026 CorvusCinereus <kamenrider2024@163.com>

本项目以 GNU General Public License v3.0（`GPL-3.0-only`，仅第 3 版，不含“或更高版本”条款）发布。你可以依据自由软件基金会发布的 GNU 通用公共许可证第 3 版的条款重新分发和/或修改本程序。

本程序的分发是希望其有用，但不提供任何担保，甚至不包括对适销性或特定用途适用性的默示担保。完整条款见 [LICENSE](LICENSE) 或 <https://www.gnu.org/licenses/gpl-3.0.html>。
