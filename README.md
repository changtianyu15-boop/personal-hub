# Personal Website

一个可直接部署到 Netlify 的静态个人网站模板，已根据简历内容定制。

## 本地预览

你可以直接双击 `index.html` 打开，或者使用任意本地静态服务器。

例如（已安装 Python）：

```bash
python -m http.server 8080
```

然后访问 `http://localhost:8080`。

## 部署到 Netlify

1. 把项目推送到 GitHub。
2. 在 Netlify 选择 `Add new site` -> `Import an existing project`。
3. 选择这个仓库。
4. 因为是静态站，构建设置可留空：
   - Build command: 留空
   - Publish directory: `.`
5. 点击 Deploy 即可。

## 站点结构

- `index.html`：页面结构与内容
- `styles.css`：样式
- `script.js`：主题切换和年份脚本
