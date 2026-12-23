# 开发手册

本页是 OlivOS 开发文档的入口，按“先能跑、再能写、最后能扩展”的顺序组织。文档基线跟随 OlivOS `main` 分支（当前版本 1.0.7）。

## 从哪里开始

| 目标 | 阅读顺序 |
| --- | --- |
| 运行 OlivOS | [开始使用](User/Intro.md) → [命令行与启动参数](User/CLI.md) |
| 配置账号与协议端 | [账号管理](User/Account.md) → [WebUI](User/WebUI.md) |
| 写第一个插件 | [插件模板](DevPlugin/Template.md) → [框架事件](DevPlugin/Event.md) → [消息格式](DevPlugin/Message.md) → [插件接口](DevPlugin/API.md) |
| 给插件加 WebUI 页面 | [WebUI 页面开发](DevPlugin/WebUI.md) |
| 给插件加定时任务 | [插件定时任务](DevPlugin/Schedule.md) |
| 使用主动调用与用户配置 | [开发技巧](DevPlugin/Note.md) → [用户模块接口](DevPlugin/UserModule.md) |
| 开发或修改主题 | [主题开发](DevPlugin/Theme.md) |
| 理解核心架构 | [文件结构](DevGuild/File.md) → [组件框架](DevGuild/Framework.md) → [插件架构](DevGuild/Plugin.md) → [启动与配置](DevGuild/Boot.md) |
| 参与构建与发布 | [开发环境](DevGuild/Env.md) → [构建与发布](DevGuild/Build.md) |

## 插件契约的权威性

以下页面是插件生态的公开契约，OlivOS 核心仓库的 `AGENTS.md` 也指向这里：

- [插件模板](DevPlugin/Template.md)：`app.json`、加载流程、优先级、OPK
- [框架事件](DevPlugin/Event.md)：全部事件与字段
- [消息格式](DevPlugin/Message.md)：CQ/OP/消息段
- [插件接口](DevPlugin/API.md)：`plugin_event` 与平台扩展接口
- [WebUI 页面开发](DevPlugin/WebUI.md)：页面注册、消息桥、沙箱
- [插件定时任务](DevPlugin/Schedule.md)：`scheduleAPI`
- [用户模块接口](DevPlugin/UserModule.md)：`Proc.database` 与 IO 流

修改这些接口时，应在 OlivOS 代码变更的同一个 PR 或紧随其后的 PR 中更新对应文档，避免插件作者按旧契约开发。

## 兼容性说明

- `compatible_svn` 当前阈值为 190；低于该值的插件会走旧兼容路径（消息事件的 `at` 段会被移除 `name`）。
- 通用接口普遍接受 `flag_log`、`remote` 尾部参数，文档不再逐接口重复。
- 平台专属能力通过 `indeAPI.hasAPI(name)` 判断，调用前应先检查。
- 文档不承诺所有协议端实现同一接口的全部可选参数；以“支持平台/协议”标注和实际调用结果为准。

## 文档约定

- 代码块使用 `python`、`json`、`bash` 等语言标记。
- 事件与接口字段使用反引号标识。
- 版本门槛写在对应章节内，不再使用“最新版/旧版”这类相对表述。
- 已弃用页面在顶部标注，并链接到现行替代方案。
