# OlivOS 官方文档

本仓库是 [OlivOS](https://github.com/OlivOS-Team/OlivOS) 的官方文档站源码，使用 MkDocs Material 构建，线上地址为 <https://doc.olivos.wiki/>。

## 本地预览

```bash
pip install -r requirements.txt
python -m mkdocs serve
```

浏览器打开 <http://127.0.0.1:8000>。修改 `docs/` 下的文件后页面会自动重建。

## 构建

```bash
python -m mkdocs build
```

生成的静态站点位于 `site/`。

## 文档结构

- `docs/User/`：使用文档
- `docs/Protocol/`：协议端文档
- `docs/DevPlugin/`：插件开发契约（框架事件、消息格式、插件接口、WebUI 页面）
- `docs/DevGuild/`：核心开发指引（环境、文件结构、组件框架、插件架构、构建）
- `docs/Community/`、`docs/CommunityGuild/`：生态与社区

## 许可证

文档内容与 OlivOS 项目一致，采用 AGPLv3，详见 `LICENSE`。
