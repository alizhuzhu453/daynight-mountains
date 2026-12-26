# 发布状态与待办

公开源码仓库已创建：https://github.com/alizhuzhu453/daynight-mountains

## 已完成

- 公开仓库、`dsh-plugin` Topic、MIT 许可证和 `repository` 地址。
- 在独立 `daynight-mountains-preview` profile 中从 GitHub 实际安装成功。
- JavaScript、语言文件、打包清单、市场变量和隐私文本检查。
- 当前仅有日月山景图标，没有上传真实项目、聊天或账号界面截图。

## 视觉验证与截图

1. 在隔离环境中验证亮色、暗色、System、切换、禁用和卸载，并检查紧凑侧栏、开关命中区及账号区域布局。
2. 使用空白演示项目与虚构内容制作亮色、暗色和市场页面候选截图，不得包含真实项目、路径、账号、会话或聊天。
3. **每张截图必须先由用户确认；确认前不得上传。**
4. 将确认后的截图放入 `assets/`，再新增 `screenshots.json`：

   ```json
   [
     "assets/light-preview.png",
     "assets/dark-preview.png",
     "assets/market-preview.png"
   ]
   ```

   截图由 GitHub 市场直接读取，不要求加入 npm `files`。只有未来发布 npm 且需要随包分发截图时，才需把 `assets` 加入 `files`。

## 市场投稿

仓库公开满一天且安装验证通过后，向 `awesome-dsh-plugin/awesome-dsh-plugin` 提交一个 `data/plugins/alizhuzhu453__daynight-mountains.yml` 文件：

```yaml
url: https://github.com/alizhuzhu453/daynight-mountains
name: alizhuzhu453/daynight-mountains
category: theme
description:
  en: Provides a day-and-night mountain landscape theme with light and dark variants.
  zh: 提供昼夜山景主题，支持亮色与暗色界面。
icon: https://raw.githubusercontent.com/alizhuzhu453/daynight-mountains/main/assets/icon-180.png
```

不要手工修改收录仓库自动生成的 README。
