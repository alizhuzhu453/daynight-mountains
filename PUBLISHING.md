# 发布前待办

发布副本已完成静态整理。公开上传前仍需完成以下事项。

## 需要你确认

- 创建公开仓库 `alizhuzhu453/daynight-mountains`。
- 代码、图标及内嵌山景素材可以按 MIT 许可证公开再分发。
- 若要改用其他许可证，同步更新 `LICENSE`、`package.json` 和 README。

## 创建远程仓库后

1. 在 `package.json` 中加入实际的 `repository` 地址：

   ```json
   "repository": {
     "type": "git",
   "url": "https://github.com/alizhuzhu453/daynight-mountains.git"
   }
   ```

2. 给 GitHub 仓库添加 `dsh-plugin` Topic。
3. 从公开 GitHub 地址在干净 profile 中安装，验证亮色、暗色、切换、禁用和卸载。
4. 在实际主题界面中截取亮色、暗色和市场页面效果图，放入 `assets/`，再新增 `screenshots.json`：

   ```json
   [
     "assets/light-preview.png",
     "assets/dark-preview.png",
     "assets/market-preview.png"
   ]
   ```

5. 将截图文件名加入 `package.json` 的 `files`，或直接用 `assets` 替代单独的图标条目。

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
