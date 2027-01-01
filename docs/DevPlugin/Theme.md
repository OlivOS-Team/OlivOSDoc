# 主题开发

OlivOS WebUI 的主题系统由两部分组成：**内置主题**位于 `OlivOS/webUI/themes/`（源码目录是唯一管理入口，通过构建脚本生成前端使用的 bundle）；**外部主题库**位于当前工作目录下的 `./themes/`（运行期目录，可由插件通过 `OlivOS.themeAPI` 安装，也可由用户手动放置）。两部分主题合并后由 WebUI 提供主题页展示与切换。

> 插件可以为宿主安装主题（见文末[插件与用户主题](#plugin-and-user-themes)）。插件 iframe 运行在独立的不透明源（opaque origin）中，无法访问宿主页面的 `window.OlivOSThemes`；插件页面本身仍使用自己的网页样式，不跟随宿主主题。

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
        "tokens": {
            "--preview-bg": "#101216",
            "--preview-text": "#e8eaed",
            "--preview-accent": "#4f8cff"
        }
    }
}
```

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `id` | string | 必须与目录名一致，匹配 `^[a-z0-9][a-z0-9-]{1,31}$` |
| `apiVersion` | int | 主题契约版本；内置主题当前为 `1`，外部主题必填且当前仅支持 `1` |
| `order` | int | 排序值，越小越靠前；排序键为 `(order, id)` |
| `scheme` | string | `both`、`light` 或 `dark` |
| `name` | object | 至少包含 `zh-CN`；可同时提供 `en-US` |
| `description` | object | 必填，至少包含 `zh-CN`；语言键与 `name` 相同（前端据此展示主题说明） |
| `tokens` | object | 可选的 CSS 变量，分为 `shared`、`light`、`dark` |
| `preview` | object | 可选的预览令牌，分为 `tokens`、`light`、`dark`，用于主题选择页缩略图 |

外部主题（`./themes/`）沿用同一契约，并额外要求/支持：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `apiVersion` | int | 必填，当前仅支持 `1`；不支持或缺失会被拒绝/跳过 |
| `version` | string / number | 可选，主题自身版本，记录在 `install.json` 并可供插件比较/展示 |
| `min_olivos_svn` | int | 可选，要求的最低 OlivOS SVN；当前版本不满足时拒绝安装/跳过加载 |
| `max_olivos_svn` | int | 可选，要求的最高 OlivOS SVN |

`theme.json` 的 `id` 必须等于所在主题目录名，且不能与内置主题或其他主题冲突。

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

`tokens` 只接受合法的 CSS 自定义属性名（`--token`，匹配 `^--[a-z0-9-]+$`）和普通值；包含 `url()`、`@import`、`expression()` 的值会被拒绝。生成的主题变量通过 `CSSStyleSheet.insertRule` 注入，以符合页面的 CSP 限制。

以上作用域检查只对内置主题（`OlivOS/webUI/themes/`）强制；外部主题库（`./themes/`）的 `theme.css` 不做运行时作用域或 URL 限制，安全把关依赖插件市场 AI 审查与主题页来源标识。由于外部主题的样式会合并进同一份 `themes.css`，**仍强烈建议**把全部选择器限定在 `[data-theme-id='<id>']` / `[data-theme-preview='<id>']` 下，未限定作用域的规则会影响其它主题与宿主页面。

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

外部主题（完整档）同样可以提供 `theme.js` 行为模块，并随 `themeBehaviors.js` 一并加载；行为模块运行在宿主 WebUI 页面上下文中，可以访问宿主 DOM、`localStorage` 与 Web API。插件/用户主题允许包含行为模块（不做沙箱隔离），请仅安装可信主题；安全把关依赖插件市场 AI 审查与主题页来源标识。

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

`list()`/`get()` 返回的主题对象包含 `origin`（`builtin`、`plugin`、`user`）与 `source`（插件安装的主题为 `{namespace, name}`）；主题页据此显示来源徽标。非内置主题可以通过 `unregister(id)` 注销；排序时内置主题始终在前，外部主题排在其后并在组内按 `order` 排序。

主题相关事件：

| 事件 | 触发时机 |
| --- | --- |
| `olivos:themes-changed` | 主题注册或注销 |
| `olivos:theme-applied` | 主题被应用 |
| `olivos:page-changed` | 页面切换，主题行为需要更新 |
| `olivos:language-changed` | 语言切换，主题需要重新应用 |

主题选择保存在浏览器 `localStorage` 的 `olivos.webui.theme` 与 `olivos.webui.theme.id` 中，并通过 `storage` 事件在多个标签页之间同步。

## 内置主题

当前内置 15 套主题：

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
| `metro` | Metro 磁贴 | both | 120 |
| `golden-strawberry` | 金草莓 | both | 130 |
| `delicious-fruit` | 美味水果 | both | 140 |
| `lanota` | 调律诗篇 | both | 150 |

其中 `prts`、`dense-ai-plus`、`tactical-terminal`、`golden-strawberry`、`delicious-fruit`、`lanota` 带 `theme.js` 行为模块，其余主题以 `theme.css` 为主。

## 构建与验收

源码运行时，WebUI 直接服务 `OlivOS/webUI/static`，主题按源目录的 `mtime` 与文件大小动态渲染，修改后刷新页面即可看到变化。

打包或发布前需要重新生成主题 bundle：

```bash
python tools/build/bundle_themes.py
python tools/build/embed_webui.py
```

`bundle_themes.py` 会生成 `static/themeData.js`、`static/themes.css`、`static/themeBehaviors.js`；`embed_webui.py` 会先调用主题打包，再把前端资源内嵌为 `staticData.py`。这些生成物不进入 Git 跟踪。

`tests/test_theme_bundle.py` 会检查内置主题列表、排序、CSS 作用域和宿主页面是否混入主题专属内容；提交主题前应确保该测试通过。运行期主题库 `./themes/` 不参与 `bundle_themes.py` 与 `embed_webui.py` 的生成/校验；插件主题库接口与合并逻辑的测试见 `tests/test_theme_api.py`，主题页外部主题交互的浏览器用例见 `tests/test_webui_navigation.py`。

## 插件与用户主题 {: #plugin-and-user-themes }

除内置主题外，WebUI 还会加载当前工作目录下的外部主题库 `./themes/`（不存在时自动创建）。主题库可以同时包含**插件安装的主题**和**用户手动放置的主题**；主题生命周期与插件解绑：插件卸载、禁用或重载不会自动删除或改动已安装的主题。

### 目录与来源

主题库中每个主题占一个目录 `./themes/<主题ID>/`：

```text
themes/
└─ <主题ID>/
   ├─ theme.json      # 必需，字段与内置主题相同，另见下方外部主题字段
   ├─ theme.css       # 可选
   ├─ theme.js        # 可选，行为模块
   └─ install.json    # 仅插件安装时由接口写入的来源元数据
```

- 目录名必须等于 `theme.json` 中的 `id`，且不能与内置主题或其他主题重复。
- **有 `install.json`**：由插件通过 `OlivOS.themeAPI` 安装，记录来源插件、`apiVersion`、主题版本与安装/更新时间。
- **没有 `install.json`**：视为用户手动放置的主题；插件接口不能更新或卸载这类主题。

外部主题的 `theme.json` 额外规则：`apiVersion` 必填且当前仅支持 `1`；可选 `version`（主题自身版本）、`min_olivos_svn` / `max_olivos_svn`（当前 OlivOS SVN 不满足时拒绝安装或跳过加载）。主题应自包含：图片、字体等资源请用 data URI 或外链 URL，不要依赖 `/plugin/<namespace>/...` 插件资源路径（OPK 插件资源是临时缓存代际，且主题不随插件存在）。

### 插件安装：`OlivOS.themeAPI` 与 `Proc.theme`

插件通过 Python 侧标准化接口安装、更新、卸载和查询主题：

```python
import os
import OlivOS


class Event(object):
    def init(plugin_event, Proc):
        # OPK 插件解包目录在 init 阶段仍存在；主题源也可放到插件 data/ 目录长期读取。
        OlivOS.themeAPI.install(
            os.path.join(os.path.dirname(__file__), 'themes', 'my-theme'),
            namespace='MyPlugin',
        )

    def menu(plugin_event, Proc):
        # 事件回调中可由 plugin_event 自动取来源 namespace；Proc.theme 会自动附加 Proc 通知 WebUI。
        if plugin_event.data.namespace == 'MyPlugin' and plugin_event.data.event == 'MyPlugin_Install_Theme':
            Proc.theme.update(
                os.path.join(os.path.dirname(__file__), 'themes', 'my-theme'),
                plugin_event=plugin_event,
            )
```

| 方法 | 说明 |
| --- | --- |
| `install(source, *, namespace=None, plugin_event=None, proc=None, replace=True)` | 安装主题；`source` 为主题目录路径或 `{'manifest': dict, 'css': str, 'behavior': str}` 主题包字典。`namespace` 与 `plugin_event` 至少提供一个（有 `plugin_event` 时自动取 `plugin_event.plugin_info['namespace']`）。 |
| `update(source, *, namespace=None, plugin_event=None, proc=None)` | 更新已安装且来源一致的主题；未安装或来源不符时报错。 |
| `uninstall(theme_id, *, namespace=None, plugin_event=None, proc=None)` | 卸载主题；需来源一致，且只能卸载带当前插件来源 `install.json` 的主题。 |
| `list(namespace=None)` | 列出主题库中的主题；传入 `namespace` 时只返回该插件安装的主题，不传时返回全部有效外部主题。 |
| `get(theme_id)` | 查询单个主题的信息。 |

`pluginAPI.shallow` 上还提供薄封装 `Proc.theme`（`install`/`update`/`uninstall`/`list`/`get`，方法名与参数同上，自动把 `Proc` 作为通知通道）。`install` 返回字典：`theme_id`、`status`（`installed` 或 `updated`）、`namespace`、`apiVersion`，可选 `version`。校验或 IO 失败抛出 `OlivOS.themeAPI.ThemeAPIError`，消息给出具体原因（如 ID 非法、与内置主题冲突、已被用户或其他插件占用、版本不兼容等）。

规则与保证：

- **操作边界**：插件接口只操作带同来源 `install.json` 的主题。目标 ID 已存在且是用户手动放置（无 `install.json`）或其他插件安装的主题时，`install`/`update` 拒绝并报错；内置主题 ID 不可占用，内置主题不可修改或卸载。
- **原子性**：写入先落到临时目录，校验通过后原子替换；更新失败保留旧版本；同一主题库内的写入用文件锁互斥，避免并发损坏。
- **校验**：`theme.json` 结构与字段、`id`、`order`、`scheme`、`name`/`description`、`apiVersion`、`tokens`/`preview`（`tokens` 不允许 `url(`、`@import`、`expression()`）、可选 `version`/`min_olivos_svn`/`max_olivos_svn`、`theme.css`/`theme.js` 体积上限；`theme.css` 不做运行时作用域或 URL 限制（见下文“安全边界”）。
- **生命周期解绑**：主题安装后独立存在。插件卸载、禁用、重载不会自动删除或改动 `./themes/` 中的主题；是否在插件卸载前清理、何时更新主题，由插件自行决定（通过接口调用）。
- **OPK 插件注意事项**：OPK 解包目录（`plugin/tmp/<namespace>`）在加载结束、`init_after` 执行前会被清理。请在 `Event.init` 中读取自带主题源并调用 `install`，或把主题源放在插件包的 `data/` 目录（加载器会复制到 `plugin/data/<namespace>/data/`，可长期读取），或直接把主题内容以字典传给接口。
- **旧版本兼容**：旧版 OlivOS 没有 `OlivOS.themeAPI`，插件应先用 `getattr(OlivOS, 'themeAPI', None)` 判断后再调用。

安装、更新、卸载后，接口会通过 Control 总线向 WebUI 进程发送 `themes_changed` 通知：

- WebUI 进程广播 `themes` 事件，已打开的浏览器页面显示“主题库已变更”提示条与**刷新按钮**；
- 即使没有收到通知（例如未传 `proc` 或 WebUI 未运行），刷新页面后 WebUI 也会按主题库目录签名重新生成主题资源，主题页同样会反映变化；
- 本版本不做无刷新热重载。

### 用户手动放置

用户也可以直接把主题目录放到 `./themes/<主题ID>/`（包含 `theme.json` + 可选 `theme.css`/`theme.js`，**不要附带 `install.json`**）：

- 目录名必须等于主题 `id`；V1 只识别解压后的目录，不自动解压 `.zip`。
- 刷新 WebUI 后主题页出现；无需重启 OlivOS。
- 放置错误（多套一层目录、缺少 `theme.json`、`id` 与目录名不一致、字段或 tokens 非法、SVN 范围不满足等）时，该主题会被跳过并在日志记录原因（`Skipped theme library entry [...]`）；建议同时关注主题页/日志中的失败提示，避免静默缺失。
- 删除当前正在使用的主题目录后，刷新 WebUI 会自动回退到经典主题（`classic`）。

### 排序、来源标识与删除

- **排序**：内置主题始终在前（保持内置清单顺序）；`./themes/` 的主题排在其后，组内按 `order` 排序（再按 `id`）。
- **来源标识**：主题页卡片显示来源徽标——插件安装显示“来自插件：<插件名>”；用户手动放置显示“用户添加”；内置主题不显示来源徽标。
- **删除**：外部主题卡片提供“删除”按钮；`DELETE /api/themes/<theme_id>` 只允许删除 `./themes/` 下的外部主题并拒绝内置主题；插件安装的主题也可由用户在主题页删除（删除后插件若再次调用 `install` 会重新安装）。用户的删除是一次用户操作，不受插件来源校验限制；插件接口的 `uninstall` 仍只允许来源插件调用。
- 主题 ID 全局唯一，内置主题 ID 不可被占用。

### 安全边界

当前版本采用**完整档**策略：

- 允许外部主题提供完整的 `theme.css` 与 `theme.js` 行为模块；行为模块运行在宿主 WebUI 页面上下文中，可以访问宿主 DOM、`localStorage` 与 Web API。
- 不做运行时 CSS 作用域限制与 URL 黑名单（`theme.css` 可包含任意选择器与 `url()`/`@import`）；**安全把关依赖插件市场的 AI 审查与主题页的来源标识**。
- 安装/更新主题不需要用户确认；用户安装插件并允许其安装主题，等同于信任该插件。
- 主题作者仍应将 `theme.css` 规则限定在 `[data-theme-id='<id>']` / `[data-theme-preview='<id>']` 下，因为外部主题会合并进同一份 `themes.css`，未限定作用域的规则会影响其他主题与宿主页面。
- `theme.json` 的 `tokens`/`preview` 仍不接受 `url(`、`@import`、`expression()`；需要背景图/字体等请写在 `theme.css`。
