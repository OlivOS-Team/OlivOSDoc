# 主题开发

OlivOS WebUI 的主题系统由 `OlivOS/webUI/themes/` 下的主题包组成。主题源目录是唯一管理入口：新增或修改主题都要在这里进行，再通过构建脚本生成前端使用的 bundle。

> 当前主题只能随 OlivOS 仓库或发布包提供。插件 iframe 运行在独立的不透明源（opaque origin）中，无法访问宿主页面的 `window.OlivOSThemes`，后端也没有插件主题注册路由。**插件扩展主题尚未实现**，详见文末“未来方向”。

## 主题包结构

一个主题是 `OlivOS/webUI/themes/<id>/` 下的一个目录：

```
OlivOS/webUI/themes/<id>/
│  theme.json     # 必需，主题清单
│  theme.css      # 可选，主题样式
└─ theme.js       # 可选，主题行为
```

`theme.json` 示例：

```json
{
    "id": "example-theme",
    "apiVersion": 1,
    "order": 120,
    "scheme": "dark",
    "name": {
        "zh-CN": "示例主题",
        "en-US": "Example Theme"
    },
    "description": {
        "zh-CN": "用于说明主题包结构的示例",
        "en-US": "A sample theme for documentation"
    },
    "tokens": {
        "shared": {
            "--olivos-accent": "#4f8cff"
        },
        "dark": {
            "--olivos-bg": "#101216",
            "--olivos-fg": "#e8eaed"
        },
        "light": {
            "--olivos-bg": "#f7f8fa",
            "--olivos-fg": "#1f2329"
        }
    },
    "preview": {
        "background": "#101216",
        "foreground": "#e8eaed",
        "accent": "#4f8cff"
    }
}
```

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `id` | string | 必须与目录名一致，匹配 `^[a-z0-9][a-z0-9-]{1,31}$` |
| `apiVersion` | int | 预留字段，当前不参与校验 |
| `order` | int | 排序值，越小越靠前；排序键为 `(order, id)` |
| `scheme` | string | `both`、`light` 或 `dark` |
| `name` | object | 至少包含 `zh-CN`；可同时提供 `en-US` |
| `description` | object | 可选，语言键与 `name` 相同 |
| `tokens` | object | 可选的 CSS 变量，分为 `shared`、`light`、`dark` |
| `preview` | object | 可选的主题预览色，用于主题选择页 |

清单缺失或字段非法时，该主题会被跳过并记录错误；`id` 与目录名不一致也会被拒绝。

## 样式作用域

`theme.css` 中的选择器必须限定在对应主题下，避免污染其它主题和宿主页面：

```css
[data-theme-id='example-theme'] .sidebar {
    background: var(--olivos-bg);
}

[data-theme-preview='example-theme'] .preview-card {
    background: var(--olivos-bg);
}
```

`data-theme-id` 用于实际应用的主题，`data-theme-preview` 用于主题选择页的预览。构建测试会检查每个选择器是否带有这两个前缀之一。

`tokens` 只接受合法的 CSS 自定义属性名（`--token`）和普通值；包含 `url()`、`@import`、`expression()` 的值会被拒绝。生成的主题变量通过 `CSSStyleSheet.insertRule` 注入，以符合页面的 CSP 限制。

## 行为模块

需要额外布局或交互的主题可以提供 `theme.js`，把行为对象挂到 `window.OlivOSThemeBehaviors[id]`：

```javascript
window.OlivOSThemeBehaviors['example-theme'] = {
    mount(context) {
        // 主题启用时执行
    },
    update(context) {
        // 主题保持启用、页面或语言变化时执行
    },
    unmount() {
        // 切换离开主题时执行，必须清理自己创建的节点和监听器
    }
};
```

行为对象的方法均为可选；具体上下文参数以 `OlivOS/webUI/static/theme.js` 的实现为准。不要在 `theme.js` 中读取或改写宿主业务状态，也不要依赖插件页面的 DOM。

## 前端接口与事件

宿主页面提供 `window.OlivOSThemes`：

| 方法 | 说明 |
| --- | --- |
| `list()` | 返回已注册主题列表 |
| `get(id)` | 返回指定主题定义 |
| `apply(id)` | 应用主题 |
| `current()` | 返回当前主题 |
| `setMode(mode)` | 设置 `light` / `dark` / `system` |
| `modes()` | 返回支持的模式 |
| `register(definition)` | 注册主题定义 |
| `unregister(id)` | 注销主题 |

主题相关事件：

| 事件 | 触发时机 |
| --- | --- |
| `olivos:themes-changed` | 主题注册或注销 |
| `olivos:theme-applied` | 主题被应用 |
| `olivos:page-changed` | 页面切换，主题行为需要更新 |
| `olivos:language-changed` | 语言切换，主题需要重新应用 |

主题选择保存在浏览器 `localStorage` 的 `olivos.webui.theme` 与 `olivos.webui.theme.id` 中，并通过 `storage` 事件在多个标签页之间同步。

## 内置主题

当前内置 11 套主题：

| id | 中文名 | scheme | order |
| --- | --- | --- | --- |
| `classic` | 经典 | both | 10 |
| `olivos-avant-garde` | 青果先锋 | light | 20 |
| `fluent` | Fluent | both | 30 |
| `olivos-tech` | 青果科技 | both | 40 |
| `olivos-neo-brutalism` | 青果新粗野派 | light | 50 |
| `dashboard` | 仪表 | dark | 60 |
| `console` | 终端 | dark | 70 |
| `dense-ai` | 浓郁智能 | dark | 80 |
| `dense-ai-plus` | 真·浓郁智能 | both | 90 |
| `tactical-terminal` | 战术终端 | dark | 100 |
| `prts` | PRTS 终端 | dark | 110 |

其中 `dense-ai-plus`、`tactical-terminal`、`prts` 带 `theme.js` 行为模块，其余主题以 `theme.css` 为主。

## 构建与验收

源码运行时，WebUI 直接服务 `OlivOS/webUI/static`，主题按源目录的 `mtime` 与文件大小动态渲染，修改后刷新页面即可看到变化。

打包或发布前需要重新生成主题 bundle：

```bash
python tools/build/bundle_themes.py
python tools/build/embed_webui.py
```

`bundle_themes.py` 会生成 `static/themeData.js`、`static/themes.css`、`static/themeBehaviors.js`；`embed_webui.py` 会先调用主题打包，再把前端资源内嵌为 `staticData.py`。这些生成物不进入 Git 跟踪。

`tests/test_theme_bundle.py` 会检查内置主题列表、排序、CSS 作用域和宿主页面是否混入主题专属内容；提交主题前应确保该测试通过。

## 未来方向：插件主题扩展

插件主题扩展目前没有代码入口：

- `window.OlivOSThemes.register()` 只存在于宿主页面，插件 iframe 的 origin 为 `null`，无法访问宿主全局对象。
- 后端只有静态主题资源路由，没有插件主题的安装、发现或注册接口。
- `theme.json` 的 `apiVersion` 尚未参与校验。

因此，现阶段不要把“插件自带主题”作为可用能力写入插件文档或示例。后续若增加插件主题包目录、注册协议与隔离规则，应在本页补充对应的安装、权限与卸载说明。
