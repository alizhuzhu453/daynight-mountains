# 昼夜山景 · Daynight Mountains

昼夜山景为 DeepSeek Harness 提供亮色与暗色山景界面。山峦、日月、星空等矢量素材全部内嵌，无需下载远程图片。

Daynight Mountains adds paired light and dark mountain landscapes to DeepSeek Harness. All vector artwork is embedded; no remote images are downloaded.

## 功能

- 会话、侧栏、设置与弹窗使用统一的昼夜山景配色。
- 在展开的侧栏账号区域右侧切换浅色与深色模式。
- 支持减少动态效果与系统高对比度模式。
- 适配插件市场的面板、按钮与状态颜色。
- 不读取项目或聊天内容，不自行存储数据；仅通过 DSH 保存主题偏好。
- 不发起远程素材请求。

## 安装

### 本地目录

在 DeepSeek Harness Desktop 中打开 **插件 → 添加插件**，选择本主题目录。

### GitHub

仓库发布后，在 **插件 → 添加插件** 中输入：

```text
github:alizhuzhu453/daynight-mountains
```

对于命令行启动的 `dsh web`，可使用：

```sh
dsh plugin --profile web add github:alizhuzhu453/daynight-mountains
```

Desktop 请使用应用内的添加入口，不要把包装进其他 profile。

## 使用

安装并启用后主题自动生效，无需额外配置。点击展开侧栏中账号区域右侧的昼夜开关，可切换浅色或深色模式。紧凑侧栏不显示此开关，可使用 DSH 自带的主题设置切换。

在 **插件** 页面禁用或卸载本主题，即可移除其配色、背景与切换按钮。

## English

Install and enable the bundle to apply the theme. Use the day/night switch beside the account area in the sidebar to change the color scheme.

The theme adds no configuration and requires no remote artwork. It does not read project or chat content and stores no data of its own; only DSH's theme service persists the color-scheme preference. Disable or uninstall it from **Plugins** to remove its palettes, landscapes, and switch.

## 许可

MIT，详见 [LICENSE](LICENSE)。
