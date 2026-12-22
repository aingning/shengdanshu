# shengdanshu

## GitHub Pages 部署步骤

1. 在当前仓库打开 `Settings`，在左侧菜单找到 **Pages**（在 Code, planning, and automation 分组下面）。
2. 在 `Build and deployment` 中：
   - Source：选 `Deploy from a branch`
   - Branch：选 `main`（默认分支）
   - 文件夹：选 `/ (root)`（如果网页放在 docs 文件夹就选 `/docs`）
3. 点 `Save`，等待部署，一般几分钟。
4. 部署成功后页面会出现 `Visit site` 按钮，点它就能拿到公开网址。

地址格式：`https://你的用户名.github.io/仓库名/`

如果是别的 html 文件（不是 index.html），就在后面继续拼路径，例如 `https://xxx.github.io/shengdanshu/demo.html`。

参考：https://github.blog/developer-skills/github/github-for-beginners-getting-started-with-github-pages/
