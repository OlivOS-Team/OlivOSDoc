# 插件接口

## 基础类型

### RES | 返回值

当你调用一个插件接口时，如果这个插件接口存在返回值，则会返回这个类，否则则为`None`  
当返回该类时，`data`将是该接口返回的具体业务数据，根据接口不同将会有所查别，以下的文档中各插件接口的`返回值`条目将会只列出其返回值分别对应的`data`条目的内容，但实际返回将是该类  
`active`将在必要时表示返回值是否可信，可以理解为对于插件接口调用成功性的标志  
其本身为`dict`类型  

| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| active | bool | 插件接口调用成功性的标志 | False |
| data | - | 该函数的具体返回值 | - |

### ID | 身份索引

独立的直接类型，可能为`int`或者`str`

<a id="type-user"></a>

### USER | 用户

`dict`类型，键值如下

| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| name | str | 用户昵称 | None |
| nickname | str | 用户昵称，部分平台与 `name` 相同 | None |
| id | ID | 用户ID | -1 |

<a id="type-group"></a>

### GROUP | 群组

`dict`类型，键值如下

| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| name | str | 群组名称 | None |
| id | ID | 群组ID | -1 |
| memo | str | 群组描述 | None |
| max_member_count | ID | 群组人数上限 | -1 |
| member_count | ID | 当前成员数，部分平台提供 | -1 |

<a id="type-groupuser"></a>

### GROUPUSER | 群组用户

`dict`类型，键值如下

| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| name | str | 用户名称 | None |
| id | ID | 用户ID | -1 |
| user_id | ID | 用户ID，部分平台与 `id` 同时提供 | -1 |
| group_id | ID | 群组ID | -1 |
| role | str | 成员角色（`owner`/`admin`/`member`），部分平台提供 | None |
| card | str | 群名片，部分平台提供 | None |
| title | str | 专属头衔，部分平台提供 | None |
| times | dict | 加群、最后发言、禁言时间，部分平台提供 | {} |

<a id="process-api"></a>

## 进程接口

### 重载插件
```python
Proc.set_restart()
```
`Proc.set_restart()`接口可以重启整个插件加载器，并重新加载整个插件。

### 插件列表
```python
Proc.get_plugin_list()
```
`Proc.get_plugin_list()`接口可以获得一个由插件的`namespace`填充的`list`，这可以让你知道当前的`OlivOS`上存在哪些插件。

### 用户配置数据库
```python
Proc.database
```
`Proc.database`是一个内置的配置数据库，具体内容详见[用户配置数据库](UserModule.md#database-api)

### 检查更新
```python
Proc.set_check_update()
```
请求插件加载器执行一次更新检查。

### 获取运行目录
```python
Proc.get_main_root()
```
返回 OlivOS 的运行根目录。

<a id="process-theme-api"></a>

### 插件主题

```python
Proc.theme
```

`Proc.theme` 是插件主题库的薄封装，用于为宿主 WebUI 安装、更新、卸载和查询外部主题。主题会写入当前运行目录下的 `./themes/`，并在 WebUI 主题页中与内置主题一并展示；主题包格式、来源判定与排序规则详见[主题开发](Theme.md#plugin-and-user-themes)。

模块级接口 `OlivOS.themeAPI` 提供同名方法，并额外接受 `proc` 关键字参数用于发送 WebUI 变更通知；`Proc.theme` 会自动把当前 `Proc` 作为通知通道。旧版本 OlivOS 可能没有 `Proc.theme` / `OlivOS.themeAPI`，调用前应使用 `getattr(Proc, 'theme', None)` 或 `getattr(OlivOS, 'themeAPI', None)` 判断。

#### 方法

| 方法 | 说明 |
|:--:|:---|
| `Proc.theme.install(source, *, namespace=None, plugin_event=None, replace=True)` | 安装主题。`source` 可为主题目录路径或主题包字典 `{'manifest': dict, 'css': str, 'behavior': str}`；目标已存在且来源一致时，`replace=True` 会覆盖更新（`status` 为 `updated`），`replace=False` 时报错。 |
| `Proc.theme.update(source, *, namespace=None, plugin_event=None)` | 更新当前插件已安装的主题；未安装或来源不一致时抛出 `ThemeAPIError`。 |
| `Proc.theme.uninstall(theme_id, *, namespace=None, plugin_event=None)` | 卸载当前插件安装的主题；不能卸载内置主题、用户手动放置的主题或其他插件安装的主题。 |
| `Proc.theme.list(namespace=None)` | 列出主题库中的有效外部主题；传入 `namespace` 时只返回当前插件安装的主题。 |
| `Proc.theme.get(theme_id)` | 查询单个外部主题的信息；不存在、不合法或与当前 OlivOS 版本不兼容时抛出 `ThemeAPIError`。 |

模块级 `OlivOS.themeAPI` 的对应方法还接受 `proc=None`（传入 `Proc` 后会向 WebUI 发送 `themes_changed` 通知）；`uninstall` 另有 `force=False` 参数，`force=True` 会跳过来源校验并在主题不存在时幂等返回成功（仅供 WebUI 删除接口与内部管理使用，插件不应依赖）。`OlivOS.themeAPI.list` 与 `OlivOS.themeAPI.list_themes` 等价。

#### 参数与返回

| 参数 / 返回 | 类型 | 说明 |
|:--:|:--:|:---|
| source | str / dict | 主题源目录或主题包字典；目录需包含 `theme.json`，可包含 `theme.css`、`theme.js` |
| namespace | str | 调用方插件 `namespace`，与 `plugin_event` 至少提供一个；`install` 时写入 `install.json` 的来源 |
| plugin_event | Event | 提供时自动从 `plugin_event.plugin_info['namespace']` 解析 `namespace`，并用插件名作为来源显示名 |
| theme_id | str | 主题 ID，须匹配 `^[a-z0-9][a-z0-9-]{1,31}$`，且不能与内置主题冲突 |
| replace | bool | `install` 时是否允许覆盖当前插件已安装的同名主题，缺省 `True` |
| install / update 返回值 | dict | `theme_id`、`status`（`installed` 或 `updated`）、`namespace`、`apiVersion`；主题声明了 `version` 时附带 `version` |
| uninstall 返回值 | dict | `theme_id`、`status`（`uninstalled`） |
| list / get 返回值 | list / dict | 每项包含 `theme_id`、`name`、`description`、`order`、`scheme`、`origin`（`plugin` 或 `user`）；插件安装的主题还包含 `source`、`installed_at`、`updated_at`，有版本时包含 `version` |

失败时抛出 `OlivOS.themeAPI.ThemeAPIError`（`ValueError` 的子类），错误信息说明具体原因，例如 ID 非法、与内置主题冲突、已被用户或其他插件占用、未安装、来源不一致或版本不兼容。

#### 规则与注意事项

- 插件接口只操作带同来源 `install.json` 的主题；目标主题已被用户手动放置（无 `install.json`）或其他插件安装时，`install` / `update` / `uninstall` 均拒绝并报错。内置主题不可被占用、修改或卸载。
- 主题生命周期与插件解绑：插件卸载、禁用或重载不会自动删除或修改 `./themes/` 中已安装的主题；如需清理，插件可在自身的事件钩子中调用 `Proc.theme.uninstall(...)`。
- **OPK 插件注意事项**：OPK 解包目录在加载结束、`init_after` 执行前会被清理。请在 `Event.init` 中读取插件自带的主题目录并调用 `install`，或把主题源放到插件 `data/` 目录长期读取，或直接以字典形式传入主题内容。
- 主题应自包含，不要依赖 `/plugin/<namespace>/...` 资源路径；外部主题的 `theme.css` / `theme.js` 没有运行时沙箱，仅安装可信主题。完整规则与安全边界见[主题开发](Theme.md#plugin-and-user-themes)。
- 安装、更新、卸载后接口会通过控制总线向 WebUI 发送 `themes_changed`，已打开的主题页会显示“主题库已变更”提示与刷新按钮；当前不做无刷新热重载，刷新页面即可看到变化。

```python
import os

THEME_SOURCE = os.path.join(os.path.dirname(__file__), 'themes', 'my-theme')


class Event(object):
    def init(plugin_event, Proc):
        if getattr(Proc, 'theme', None) is None:
            return
        Proc.theme.install(THEME_SOURCE, namespace='MyPlugin')

    def menu(plugin_event, Proc):
        if (
            plugin_event.data.namespace == 'MyPlugin'
            and plugin_event.data.event == 'MyPlugin_Update_Theme'
        ):
            Proc.theme.update(THEME_SOURCE, plugin_event=plugin_event)
```

## 插件接口

以下接口普遍还接受尾部参数 `flag_log=True`、`remote=False`：`flag_log` 控制是否记录调用日志，`remote` 用于远端转发场景。各接口的参数表只列出业务参数，不再逐一重复这两个参数。

### 发送消息

```python
plugin_event.send(send_type, target_id, message)
```
用于发送基本消息

#### 函数原型

| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| send_type | str | 用于指定发送目标的类型 | - |
| target_id | ID | 发送目标的ID | - |
| message | MSG | 所需要发送的消息 | - |
| host_id  | ID | 发送目标的所属HOST ID | None |

#### 参数规范
- send_type

| 内容 | 解释 |
|:--:|:--:|
| private | 私聊消息 |
| group | 群聊消息 |
| webui | 对当前 WebUI 插件页面请求回包，参数语义见下文 |

### WebUI 页面回包

```python
context = getattr(plugin_event.data, 'webui', None)
if isinstance(context, dict):
    plugin_event.send('webui', context['request_id'], {'ok': True, 'text': '处理完成'})
```

该调用只能在属于当前插件的 WebUI `menu` 事件上下文中使用。

| 参数 | 类型 | 说明 |
|:--:|:--:|:---|
| send_type | str | 固定为 `webui` |
| target_id | str | 必须使用当前请求的 `plugin_event.data.webui['request_id']` |
| message | JSON 可序列化数据 | 业务回包，例如字典、列表、字符串；不是机器人消息段 |

返回 `True` 表示已将回包投入控制队列，不代表浏览器已经收到。缺少 WebUI 上下文、命名空间或请求 ID 不匹配、没有控制队列时返回 `None`。

宿主按浏览器会话、插件命名空间和请求 ID 路由回包，只将结果交给发出该请求的页面。不要自行复制 `session`、伪造事件或使用此接口广播给所有浏览器。完整前后端用法见 [WebUI 页面开发](WebUI.md)。


### 回复消息
```python
plugin_event.reply(message)
```
用于快速原路回复消息

#### 函数原型

| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| message | MSG | 所需要发送的消息 | - |


### 阻塞后续插件
```python
plugin_event.set_block()
```
用于就此阻塞丢弃该消息事件而不传递给后续插件处理

#### 函数原型

| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| enable | bool | 阻塞状态 | True |


### 撤回消息
```python
plugin_event.delete_msg(message_id)
```
用于撤回指定消息（以管理员权限）

#### 函数原型

| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| message_id | ID | 需要撤回的消息ID | - |


### 获取消息
```python
plugin_event.get_msg(message_id)
```
用于获取指定消息详情

#### 函数原型

| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| message_id | ID | 需要查询的消息ID | - |

#### 返回值
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| message_id | ID | 所查询的消息ID | None |
| id | ID | 所查询的消息的实际ID | -1 |
| sender | USER | 发送者信息 | - |
| time | int | 消息时间戳 | -1 |
| message | MSG | 消息内容 | None |
| raw_message | MSG | 消息原生内容 | None |

> 注：`message`与`raw_message`后续将会修改为`MSG`，当前为`str`


### 发送赞
```python
plugin_event.send_like(user_id)
```
用于发送赞

#### 函数原型

| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| user_id | ID | 点赞对象ID | - |
| times | int | 点赞次数 | 1 |


### 踢出群成员
```python
plugin_event.set_group_kick(group_id, user_id)
```
用于踢出群成员

#### 函数原型

| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| group_id | ID | 群对象ID | - |
| user_id | ID | 群成员对象ID | - |
| reject_add_request | bool | 是否拉黑对象 | False |


### 禁言群成员
```python
plugin_event.set_group_ban(group_id, user_id)
```
用于禁言群成员

#### 函数原型

| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| group_id | ID | 群对象ID | - |
| user_id | ID | 群成员对象ID | - |
| duration | int | 禁言时长/秒 | 1800 |

> 注：`duration`为`0`时表示解除禁言


### 禁言本群
```python
plugin_event.set_group_whole_ban(group_id, enable)
```
用于禁言本群

#### 函数原型

| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| group_id | ID | 群对象ID | - |
| enable | bool | 禁言状态 | - |


### 设置匿名状态
```python
plugin_event.set_group_anonymous(group_id, enable)
```
用于开启或关闭群匿名聊天

#### 函数原型

| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| group_id | ID | 群对象ID | - |
| enable | bool | 是否允许匿名 | - |
| host_id | ID | 上层容器 ID（频道等） | None |


### 匿名禁言
```python
plugin_event.set_group_anonymous_ban(group_id, anonymous, anonymous_flag, duration=1800)
```
用于禁言匿名成员

#### 函数原型

| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| group_id | ID | 群对象ID | - |
| anonymous | dict | 匿名用户对象，来自消息事件的匿名信息 | - |
| anonymous_flag | str | 匿名标识 | - |
| host_id | ID | 上层容器 ID（频道等） | None |
| duration | int | 禁言时长/秒 | 1800 |


### 设置群管理员
```python
plugin_event.set_group_admin(group_id, user_id, enable)
```
用于设置群管理员

#### 函数原型

| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| group_id | ID | 群对象ID | - |
| user_id | ID | 群成员对象ID | - |
| enable | bool | 管理员状态 | - |


### 设置群成员名片
```python
plugin_event.set_group_card(group_id, user_id, card)
```
用于设置群成员名片

#### 函数原型

| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| group_id | ID | 群对象ID | - |
| user_id | ID | 群成员对象ID | - |
| card | str | 新的群名片 | - |


### 设置群名
```python
plugin_event.set_group_name(group_id, group_name)
```
用于设置群名

#### 函数原型

| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| group_id | ID | 群对象ID | - |
| group_name | str | 新的群名 | - |


### 退出群
```python
plugin_event.set_group_leave(group_id)
```
用于退出群

#### 函数原型

| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| group_id | ID | 群对象ID | - |
| is_dismiss | bool | 当为群主时是否解散该群 | False |


### 设置群成员特殊头衔
```python
plugin_event.set_group_special_title(group_id, user_id, special_title, duration)
```
用于设置群成员特殊头衔

#### 函数原型

| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| group_id | ID | 群对象ID | - |
| user_id | ID | 群成员对象ID | - |
| special_title | str | 专属头衔，不填或空字符串表示删除专属头衔 | - |
| duration | int | 专属头衔有效期/秒，`-1`表示永久 | - |


### 处理好友请求
```python
plugin_event.set_friend_add_request(flag, approve, remark)
```
用于处理好友请求

#### 函数原型

| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| flag | ID | 加好友请求的`flag`（需从事件的数据中获得） | - |
| approve | bool | 是否同意请求 | - |
| remark | str | 添加后的好友备注（仅在同意时有效） | - |


### 处理群请求
```python
plugin_event.set_group_add_request(flag, sub_type, approve, reason)
```
用于处理群请求

#### 函数原型

| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| flag | ID | 加群请求的`flag`（需从事件的数据中获得） | - |
| sub_type | str | 请求类型（需要和事件中的`sub_type`字段相符） | - |
| approve | bool | 是否同意请求／邀请 | - |
| reason | str | 拒绝理由（仅在拒绝时有效） | - |

#### 参数规范
- sub_type

| 内容 | 解释 |
|:--:|:--:|
| add | 加群请求 |
| invite | 加群邀请 |


### 获取登录账号信息
```python
plugin_event.get_login_info()
```
用于获取登录账号信息

#### 返回值
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| - | USER | 整个返回值为单个[USER](#type-user)类型 | - |


### 获取陌生人信息
```python
plugin_event.get_stranger_info(user_id)
```
用于获取陌生人信息

#### 函数原型

| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| user_id | ID | 陌生人对象ID | - |

#### 返回值
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| - | USER | 整个返回值为单个[USER](#type-user)类型 | - |


### 获取好友列表
```python
plugin_event.get_friend_list()
```
用于获取好友列表

#### 返回值
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| - | list | 整个返回值为[USER](#type-user)类型的列表 | [] |


### 获取群信息
```python
plugin_event.get_group_info(group_id, host_id=None, no_cache=False)
```
用于获取群信息

#### 参数
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| group_id | str/int | 群号 | - |
| host_id | ID | 上层容器 ID（频道等） | None |
| no_cache | bool | 是否跳过缓存直接请求 | False |

#### 返回值
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| - | GROUP | 整个返回值为[GROUP](#type-group)类型 | - |


### 获取群列表
```python
plugin_event.get_group_list()
```
用于获取群列表

#### 返回值
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| - | list | 整个返回值为[GROUP](#type-group)类型的列表 | [] |


### 获取群成员信息
```python
plugin_event.get_group_member_info(group_id, user_id, host_id=None, no_cache=False)
```
用于获取群成员信息

#### 参数
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| group_id | str/int | 群号 | - |
| user_id | str/int | 要查询的成员账号 | - |
| host_id | ID | 上层容器 ID（频道等） | None |
| no_cache | bool | 是否跳过缓存直接请求 | False |

#### 返回值
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| - | GROUPUSER | 整个返回值为[GROUPUSER](#type-groupuser)类型 | - |


### 获取群成员列表
```python
plugin_event.get_group_member_list(group_id, host_id=None)
```
用于获取群成员列表

#### 参数
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| group_id | str/int | 群号 | - |
| host_id | ID | 上层容器 ID（频道等） | None |

#### 返回值
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| - | list | 整个返回值为[GROUPUSER](#type-groupuser)类型的列表 | [] |


### 检查是否可以发送图片
```python
plugin_event.can_send_image()
```
用于检查是否可以发送图片

#### 返回值
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| yes | bool | 是否可以发送图片 | - |


### 检查是否可以发送语音
```python
plugin_event.can_send_record()
```
用于检查是否可以发送语音

#### 返回值
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| yes | bool | 是否可以发送语音 | - |


### 获取运行状态
```python
plugin_event.get_status()
```
用于获取OneBot运行状态

#### 返回值
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| online | bool | 当前QQ在线状态 | - |
| good | bool | 状态符合预期 | - |


### 获取版本信息
```python
plugin_event.get_version_info()
```
用于获取OneBot版本信息

#### 返回值
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| app_name | str | 应用标识 | - |
| app_version | str | 应用版本 | - |
| protocol_version | str | OneBot协议版本 | - |

---

> **注意：以下接口自 `OlivOS 0.11.71 优美的陇烟双剑` 起提供（当前文档基线为 1.0.7），且并非所有协议所有平台都支持，请注意兼容。**

## 消息相关接口

> **协议支持说明**：以下接口主要面向 OneBotV11 系协议端（go-cqhttp、Lagrange、NapCat、LLOneBot）。各接口只标注差异化的支持平台或协议；未单独标注协议的 OneBotV11 接口默认支持上述实现，具体可用性仍以实际调用结果为准。

### 获取频道列表
```python
plugin_event.get_host_list()
```
用于获取频道列表

#### 返回值
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| - | list | 频道列表 | [] |

> 支持平台：KOOK/黑盒语音


### 获取频道信息
```python
plugin_event.get_host_info(host_id)
```
用于获取频道信息

#### 函数原型
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| host_id | ID | 频道ID | - |

#### 返回值
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| - | - | 频道信息 | - |

> 支持平台：KOOK/黑盒语音

### 获取合并转发消息
```python
plugin_event.get_forward_msg(message_id)
```
用于获取合并转发消息内容

> 支持平台：OneBotV11

#### 函数原型
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| message_id | ID | 合并转发消息ID | - |

#### 返回值
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| messages | list | 消息列表 | [] |


### 发送群合并转发消息
```python
plugin_event.send_group_forward_msg(group_id, messages)
```
用于发送群合并转发消息

> 支持平台：OneBotV11

#### 函数原型
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| group_id | ID | 群ID | - |
| messages | list | 消息节点列表 | - |


### 发送私聊合并转发消息
```python
plugin_event.send_private_forward_msg(user_id, messages)
```
用于发送私聊合并转发消息

> 支持平台：OneBotV11

#### 函数原型
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| user_id | ID | 用户ID | - |
| messages | list | 消息节点列表 | - |


### 获取精华消息列表
```python
plugin_event.get_essence_msg_list(group_id)
```
用于获取群精华消息列表

> 支持平台：OneBotV11
> 
> 支持协议：Lagrange、NapCat、LLOneBot

#### 函数原型
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| group_id | ID | 群ID | - |

#### 返回值
返回值为列表，列表中每项包含以下字段：

| 字段 | 类型 | 解释 |
|:--:|:--:|:---|
| sender_id | int | 发送者QQ号 |
| sender_nick | str | 发送者昵称 |
| sender_time | int | 发送时间戳 |
| operator_id | int | 操作者QQ号 |
| operator_nick | str | 操作者昵称 |
| operator_time | int | 操作时间戳 |
| message_id | int | 消息ID |
| message | str | 消息内容 |
| wording | str | 精华消息说明 |
| extra | dict | 平台特有扩展数据 |

**extra 字段说明：**

extra 字段包含平台特有的扩展数据，不同平台返回的字段不同：

| 平台 | 字段 | 类型 | 解释 |
|:--:|:--:|:--:|:---|
| NapCat | msg_seq | int | 消息序号 |
| NapCat | msg_random | int | 消息随机数 |
| NapCat | content | list | 消息内容列表 |
| Lagrange | content | list | 消息内容列表 |


### 设置精华消息
```python
plugin_event.set_essence_msg(message_id)
```
用于设置精华消息

> 支持平台：OneBotV11

#### 函数原型
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| message_id | ID | 消息ID | - |


### 移出精华消息
```python
plugin_event.delete_essence_msg(message_id)
```
用于移出精华消息

> 支持平台：OneBotV11

#### 函数原型
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| message_id | ID | 消息ID | - |


### 消息表情回应
```python
plugin_event.set_msg_emoji_like(message_id, emoji_id, is_set=True, group_id=None)
```
用于给消息添加或取消表情回应，统合了所有主流协议的接口实现

> 支持平台：OneBotV11
> 
> 支持协议：Lagrange、NapCat、LLOneBot

#### 函数原型
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| message_id | ID | 消息ID | - |
| emoji_id | ID | 表情ID（Lagrange使用字符串code，NapCat和LLOneBot使用整数ID） | - |
| is_set | bool | True为添加，False为取消 | True |
| group_id | ID | 群ID（Lagrange必需） | None |

> 注：  
> - Lagrange 平台必须提供 group_id 参数，使用 set_group_reaction 接口  
> - NapCat 使用 set_msg_emoji_like 接口，emoji_id为整数  
> - LLOneBot 根据is_set使用 set_msg_emoji_like 或 unset_msg_emoji_like 接口  

### 群戳一戳
```python
plugin_event.group_poke(group_id, user_id)
```
用于在群内戳一戳某人

> 支持平台：OneBotV11
> 
> 支持协议：Lagrange、NapCat、LLOneBot

#### 函数原型
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| group_id | ID | 群ID | - |
| user_id | ID | 用户ID | - |


### 好友戳一戳
```python
plugin_event.friend_poke(user_id)
```
用于戳一戳好友

> 支持平台：OneBotV11
> 
> 支持协议：Lagrange、NapCat、LLOneBot

#### 函数原型
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| user_id | ID | 用户ID | - |


### 群打卡
```python
plugin_event.send_group_sign(group_id)
```
用于群打卡

> 支持平台：OneBotV11
> 
> 支持协议：NapCat、LLOneBot

#### 函数原型
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| group_id | ID | 群ID | - |


### 获取群公告
```python
plugin_event.get_group_notice(group_id)
```
用于获取群公告列表

> 支持平台：OneBotV11

#### 函数原型
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| group_id | ID | 群ID | - |

#### 返回值
返回值为列表，列表中每项包含以下字段：

| 字段 | 类型 | 解释 |
|:--:|:--:|:---|
| sender_id | int | 发送者QQ号 |
| publish_time | int | 发布时间戳 |
| message | dict | 公告内容(字典格式) |
| notice_id | str/int | 公告ID |
| extra | dict | 扩展信息 |

**平台差异说明：**  
- **NapCat/Lagrange**: `notice_id` 为字符串类型，`extra.notice_id_type` = `'string'`  
- **其他平台**: `notice_id` 为整数类型，`extra.notice_id_type` = `'int'`  


### 发送群公告
```python
plugin_event.send_group_notice(group_id, content, image=None, **kwargs)
```
用于发送群公告

> 支持平台：OneBotV11

#### 函数原型
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| group_id | ID | 群ID | - |
| content | str | 公告内容 | - |
| image | str | 公告图片URL | None |
| **kwargs | dict | NapCat 额外参数 | - |

**NapCat 额外参数 (kwargs)：**

| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| pinned | int | 是否置顶(0-不置顶, 1-置顶) | - |
| type | int | 公告类型 | - |
| confirm_required | int | 是否需要确认(0-不需要, 1-需要) | - |
| is_show_edit_card | int | 是否显示编辑卡片 | - |
| tip_window_type | int | 提示窗口类型 | - |


### 删除群公告
```python
plugin_event.del_group_notice(group_id, notice_id)
```
用于删除群公告

> 支持平台：OneBotV11
> 
> 支持协议：Lagrange、NapCat、LLOneBot

#### 函数原型
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| group_id | ID | 群ID | - |
| notice_id | str | 公告ID | - |


### 上传群文件
```python
plugin_event.upload_group_file(group_id, file, name='', folder_id=None)
```
用于上传群文件

> 支持平台：OneBotV11

#### 函数原型
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| group_id | ID | 群ID | - |
| file | str | 本地文件路径 | - |
| name | str | 储存名称 | '' |
| folder_id | str | 父目录ID | None |


### 删除群文件
```python
plugin_event.delete_group_file(group_id, file_id, name=None)
```
用于删除群文件

> 支持平台：OneBotV11

#### 函数原型
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| group_id | ID | 群ID | - |
| file_id | str | 文件ID | - |
| name | str | 文件名（未使用） | None |


### 创建群文件夹
```python
plugin_event.create_group_file_folder(group_id, name, parent_id='/')
```
用于创建群文件夹

> 支持平台：OneBotV11

#### 函数原型
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| group_id | ID | 群ID | - |
| name | str | 文件夹名称 | - |
| parent_id | str | 父目录ID | '/' |


### 删除群文件夹
```python
plugin_event.delete_group_folder(group_id, folder_id)
```
用于删除群文件夹

> 支持平台：OneBotV11

#### 函数原型
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| group_id | ID | 群ID | - |
| folder_id | str | 文件夹ID | - |


### 获取群文件系统信息
```python
plugin_event.get_group_file_system_info(group_id)
```
用于获取群文件系统信息

> 支持平台：OneBotV11

#### 函数原型
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| group_id | ID | 群ID | - |

#### 返回值
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| file_count | int | 文件数量 | 0 |
| limit_count | int | 文件数量限制 | 0 |
| used_space | int | 已使用空间 | 0 |
| total_space | int | 总空间 | 0 |


### 获取群根目录文件列表
```python
plugin_event.get_group_root_files(group_id, file_count=None)
```
用于获取群根目录文件列表

> 支持平台：OneBotV11（file_count参数仅NapCat支持）

#### 函数原型
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| group_id | ID | 群ID | - |
| file_count | int | 获取文件数量（NapCat支持） | None |

#### 返回值
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| files | list | 文件列表 | [] |
| folders | list | 文件夹列表 | [] |


### 获取群子目录文件列表
```python
plugin_event.get_group_files_by_folder(group_id, folder_id, file_count=None)
```
用于获取群子目录文件列表

> 支持平台：OneBotV11（file_count参数仅NapCat支持）

#### 函数原型
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| group_id | ID | 群ID | - |
| folder_id | str | 文件夹ID | - |
| file_count | int | 获取文件数量（NapCat支持） | None |

#### 返回值
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| files | list | 文件列表 | [] |
| folders | list | 文件夹列表 | [] |


### 获取群文件下载链接
```python
plugin_event.get_group_file_url(group_id, file_id, busid)
```
用于获取群文件下载链接

> 支持平台：OneBotV11

#### 函数原型
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| group_id | ID | 群ID | - |
| file_id | str | 文件ID | - |
| busid | int | 文件类型 | - |

#### 返回值
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| url | str | 文件下载URL | '' |


### 上传私聊文件
```python
plugin_event.upload_private_file(user_id, file, name)
```
用于上传私聊文件

> 支持平台：OneBotV11

#### 函数原型
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| user_id | ID | 用户ID | - |
| file | str | 本地文件路径 | - |
| name | str | 文件名称 | - |


### 重命名群文件夹
```python
plugin_event.rename_group_file_folder(group_id, folder_id, new_folder_name)
```
用于重命名群文件夹

> 支持平台：OneBotV11
> 
> 支持协议：LLOneBot、Lagrange

#### 函数原型
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| group_id | ID | 群ID | - |
| folder_id | str | 文件夹ID | - |
| new_folder_name | str | 新文件夹名称 | - |


### 重命名群文件
```python
plugin_event.rename_group_file(group_id, file_id, current_parent_directory, new_name)
```
用于重命名群文件

> 支持平台：OneBotV11
> 
> 支持协议：NapCat

#### 函数原型
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| group_id | ID | 群ID | - |
| file_id | str | 文件ID | - |
| current_parent_directory | str | 当前父目录路径 | - |
| new_name | str | 新文件名 | - |


### 群文件转永久
```python
plugin_event.set_group_file_forever(group_id, file_id)
```
用于将群文件转为永久保存

> 支持平台：OneBotV11
> 
> 支持协议：NapCat、LLOneBot

#### 函数原型
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| group_id | ID | 群ID | - |
| file_id | str | 文件ID | - |


### 获取已过滤的加群请求
```python
plugin_event.get_group_ignore_add_request(group_id=None)
```
用于获取已过滤的加群通知

> 支持平台：OneBotV11
> 
> 支持协议：NapCat（LLOneBot请使用`get_group_system_msg`）

#### 函数原型
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| group_id | ID | 群ID（可选，用于筛选特定群） | None |

#### 返回值
返回值为列表，列表中每项包含以下字段：

| 字段 | 类型 | 解释 |
|:--:|:--:|:---|
| request_id | int | 请求ID |
| invitor_uin | int | 邀请者QQ号 |
| invitor_nick | str | 邀请者昵称 |
| group_id | int | 群号 |
| group_name | str | 群名称 |
| checked | bool | 是否已处理 |
| actor | int | 操作者QQ号 |
| requester_nick | str | 请求者昵称 |
| message | str | 请求消息 |


### 获取被过滤的好友请求
```python
plugin_event.get_doubt_friends_add_request(count=50)
```
用于获取被过滤的好友请求

> 支持平台：OneBotV11
> 
> 支持协议：NapCat、LLOneBot

#### 函数原型
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| count | int | 获取数量 | 50 |

#### 返回值
返回值为列表，列表中每项包含以下字段：

| 字段 | 类型 | 解释 |
|:--:|:--:|:---|
| flag | str | 请求标识 |
| uin | str | 请求者QQ号 |
| nick | str | 请求者昵称 |
| source | str | 请求来源 |
| reason | str | 验证消息 |
| msg | str | 附加消息 |
| group_code | str | 来源群号 |
| time | str | 请求时间 |
| type | str | 请求类型 |
| extra | dict | 平台特有扩展数据 |


### 处理被过滤的好友请求
```python
plugin_event.set_doubt_friends_add_request(flag, approve=True)
```
用于处理被过滤的好友请求

> 支持平台：OneBotV11
> 
> 支持协议：NapCat、LLOneBot

#### 函数原型
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| flag | str | 请求标识 | - |
| approve | bool | 是否同意（仅NapCat使用） | True |

> 注：LLOneBot 不使用 approve 参数


### 获取群系统消息
```python
plugin_event.get_group_system_msg(count=50)
```
用于获取群系统消息（包括加群申请和邀请）

> 支持平台：OneBotV11
> 
> 支持协议：NapCat、LLOneBot

#### 函数原型
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| count | int | 获取数量（仅NapCat支持） | 50 |

#### 返回值
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| invited_requests | list | 邀请加群申请列表 | [] |
| join_requests | list | 加群申请列表 | [] |

> 注：  
> - LLOneBot 使用 GET 方法，不支持 count 参数  
> - NapCat 使用 POST 方法，支持 count 参数  
> - LLOneBot 的已过滤请求也在此接口查看  


### KOOK 平台发送 KMarkdown
```python
plugin_event.indeAPI.create_message(chat_type, chat_id, content_type, content)
```
用于在 KOOK 平台直接发送 KMarkdown，通过`content_type`指定消息类型，`content`为未经转换的原始内容

> 支持平台：KOOK
> 
> 该接口位于`plugin_event.indeAPI`，非通用接口，请在对应平台事件中调用

#### 函数原型
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| chat_type | str | 发送目标的类型 | - |
| chat_id | ID | 发送目标的ID | - |
| content_type | int | 消息类型 | - |
| content | str | 消息原始内容 | - |

#### 参数规范
- chat_type

| 内容 | 解释 |
|:--:|:--:|
| group | 频道消息 |
| private | 私聊消息 |

- content_type

| 内容 | 解释 | content 格式 |
|:--:|:--:|:---|
| 1 | 文本消息 | 纯文本 |
| 2 | 图片消息 | 图片资源地址 |
| 3 | 视频消息 | 视频资源地址 |
| 8 | 语音消息 | 音频资源地址 |
| 9 | KMarkdown 消息 | KMarkdown 原文 |
| 10 | 卡片消息 | 卡片结构 JSON 序列化后的字符串（顶层为数组） |

#### 返回值
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| chat_type | str | 发送目标的类型 | None |
| chat_id | str | 发送目标的ID | None |
| content_type | int | 实际使用的消息类型 | None |
| content | str | 发送的内容 | None |

#### 举例
```python
#main.py
class Event(object):
    def group_message(plugin_event, Proc):
        if plugin_event.platform['sdk'] == 'kaiheila_link':
            # 发送一条 KMarkdown 消息
            plugin_event.indeAPI.create_message(
                chat_type='group',
                chat_id=plugin_event.data.group_id,
                content_type=9,
                content='**加粗文本** 与 `(met)123456(met)`'
            )
```

> 注：  
> - 消息类型的具体定义请参考[KOOK 官方文档-消息类型](https://developer.kookapp.cn/doc/http/message)，KMarkdown 语法请参考[KOOK 官方文档-KMarkdown](https://developer.kookapp.cn/doc/kmarkdown)  
> - 收到的 KMarkdown 消息原文（`raw_content`）可通过`OlivOS.kaiheilaSDK.get_kmarkdown_message_raw`获取  
> - 日常文本回复使用`plugin_event.send`时，KOOK 的文本模式底层即以消息类型`9`发送，卡片模式以消息类型`10`发送

<a id="qqguildv2-send-message"></a>

### QQ 官方机器人发送消息

```python
plugin_event.indeAPI.send_message(
    chat_type, chat_id, message, reply_msg_id=None, quote_msg_id=None,
    flag_log=True, remote=False, event_id=None
)
```

支持平台为 QQ 官方机器人（`qqGuildv2_link`）。此接口可在消息事件和
[按钮点击事件](Event.md#button-click) 中发送普通文本及平台支持的消息段，
通过 `plugin_event.indeAPI.hasAPI('send_message')` 判断接口是否存在。

| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| chat_type | str | `qq_group`（QQ 群）、`qq_private`（QQ 单聊）、`guild_channel`（子频道）或 `guild_private`（频道私信） | - |
| chat_id | ID | 与 `chat_type` 对应的群、用户、子频道或频道私信会话 ID | - |
| message | MSG | 按插件 `message_mode` 解析的消息；也可传入 `Message_templet` 或 `PARA` 消息段列表 | - |
| reply_msg_id | ID | 被动回复使用的消息 ID，与 `event_id` 互斥 | None |
| quote_msg_id | ID | 可见引用所使用的消息 ID | None |
| flag_log | bool | 是否记录接口调用日志 | True |
| remote | bool | 远程调用占位参数；True 时返回 None，不执行发送 | False |
| event_id | ID | QQ 群/单聊被动回复使用的事件 ID，与 `reply_msg_id` 互斥 | None |

QQ 群/单聊未显式传入 `reply_msg_id` 或 `event_id` 时，会从同一会话的事件上下文中尝试获取被动回复标识。
按钮点击事件使用完整外层 `payload.id` 发送被动消息，不使用互动应答所需的 `d.id`；无法获取发信标识时按主动消息发送。
当 QQ 群/单聊消息同时包含文字（含@）和图片时，框架会将整条消息转换为 Markdown 发送；纯文字、纯图片及频道消息仍沿用原有发送路径。Markdown 图片上传失败或图片超过素材接口的 10 MB 限制时，会记录降级日志并回退到原有图文发送流程。频道按原来的频道发送路径处理，不使用 `event_id`。
接口返回包含 `active` 和 `data` 的结果字典；`active` 表示发送结果，错误信息位于 `data.error`。
手动发送 Markdown 和按钮组件仍使用下面的 `create_markdown_message` 接口。
群聊/单聊图文卡片使用下面的 `create_card_message` 接口。

### 发送 Markdown 消息
```python
plugin_event.indeAPI.create_markdown_message(chat_type, chat_id, markdown, msg_id=None, event_id=None, keyboard=None, quote_msg_id=None, force_verify_image_resource=None, local_images=None, force_active=False, image_sizes=None)
```
用于发送 QQ 官方机器人 Markdown 消息，支持原生 Markdown 与模板 Markdown 两种形式

> 支持平台：QQ 官方机器人（`qqGuildv2_link`）
> 
> 该接口位于`plugin_event.indeAPI`，非通用接口，请在对应平台事件中调用；发送 Markdown 需要 QQ 官方授予的 Markdown 权限（现已全面开放）
> 
> Markdown 消息与按钮的官方规范请参考[QQ 机器人官方文档-Markdown 消息](https://bot.q.qq.com/wiki/develop/api-v2/server-inter/message/type/markdown.html)

#### 函数原型
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| chat_type | str | 发送目标的类型 | - |
| chat_id | ID | 发送目标的ID | - |
| markdown | dict | Markdown 消息结构，见下方`markdown`规范 | - |
| msg_id | ID | 被动回复的消息ID，与`event_id`互斥 | None |
| event_id | ID | 被动回复的事件ID，与`msg_id`互斥 | None |
| keyboard | dict | 消息按钮结构 | None |
| quote_msg_id | ID | 需要引用回复的消息ID | None |
| force_verify_image_resource | bool | 强制校验 Markdown 中的图片资源可用性，仅`qq_group`与`qq_private`支持 | None |
| local_images | dict | 本地图片映射，键为 Markdown 中的图片名称，值为 OlivOS 图片资源路径；仅`qq_group`与`qq_private`支持 | None |
| force_active | bool | 强制按主动消息发送，不可与`msg_id`或`event_id`同时传入 | False |
| image_sizes | dict | 可选显示尺寸覆盖，键必须存在于`local_images`中，值为`(width, height)`正整数二元组或列表；未指定的图片沿用真实像素尺寸 | None |

使用本地图片时，在原生 Markdown 的 `content` 中以 `{{名称}}` 标记插入位置，并在 `local_images` 中提供同名路径。框架读取图片尺寸、上传图片素材并将标记替换为带宽高的 QQ Markdown 图片引用；如需指定缩放后的显示宽高，可通过可选参数 `image_sizes` 覆盖对应图片的像素尺寸。相对路径遵循 OlivOS 资源规则，从运行目录的 `data/images/` 下解析；也支持绝对路径以及框架支持的 `file://`、`base64://` 和 `data:` 资源。

显示尺寸有两个互相独立的来源，分别属于两条发送路径，不会在同一次调用里同时出现：直接调用本接口时，用 `image_sizes` 指定，未指定的图片按原图像素；通过 `reply` / `send` 发送含图片段的消息、由框架自动转换为 QQ 群/私聊 Markdown 图文混排时，用图片段的 `width`/`height` 指定，语法见[图片](Message.md#message-image)。本接口的 `local_images` 仍为图片名称到资源路径的映射，不接受消息段。`image_sizes` 的每个值仍必须为完整的正整数二元 `tuple`/`list`，不能只提供一边；图片段的单边补齐与非法值忽略规则不适用于 `image_sizes`。

```python
plugin_event.indeAPI.create_markdown_message(
    chat_type='qq_group',
    chat_id=plugin_event.data.group_id,
    markdown={'content': '# 今日结果\n\n{{封面}}'},
    local_images={'封面': 'reports/today.png'},
    image_sizes={'封面': (300, 300)}
)
```

#### 参数规范
- chat_type

| 内容 | 解释 |
|:--:|:--:|
| qq_group | QQ群消息 |
| qq_private | QQ私聊消息 |
| guild_channel | 频道消息 |
| guild_private | 频道私聊消息 |

- markdown

QQ 官方 Markdown 消息结构提供了三个默认字段，各自对应：

| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| content | str | 对应**原生 Markdown**：原生 Markdown 消息内容，与`custom_template_id`二选一 | None |
| custom_template_id | str | 对应**模板 Markdown**：模板消息的模板ID，与`content`二选一 | None |
| params | list | 对应**模板 Markdown**：模板消息的模板参数列表，每项形如`{'key': '键名', 'values': ['值', ...]}` | None |
| force_verify_image_resource | bool | OlivOS 扩展字段（非官方）：同函数参数`force_verify_image_resource`，可在此处传入 | None |

> 注：原生 Markdown 仅使用`content`，模板 Markdown 使用`custom_template_id`加`params`，三种字段的详细格式请参考[QQ 机器人官方文档](https://bot.q.qq.com/wiki/develop/api-v2/server-inter/message/type/markdown.html)

- keyboard

`keyboard`为 QQ 机器人官方按钮组件结构，形如`{'content': {'rows': [{'buttons': [...]}]}}`，其中按钮`action.permission.type`仅支持`0`（指定用户）、`1`（仅管理员）、`2`（所有人），不符合规范时会直接返回错误而不会发起请求；按钮的具体结构请参考[QQ 机器人官方文档-消息按钮](https://bot.q.qq.com/wiki/develop/api-v2/server-inter/message/trans/msg-btn.html)

回调按钮（`action.type=1`）通过 [按钮点击事件](Event.md#button-click) 的 `Event.button_click`
交给插件处理，框架在后台安排 `code=0` 应答请求，不保证请求发出或成功；
网络失败、超时或应答任务被丢弃时仍可能未应答。指令按钮（`action.type=2`）仍走普通消息事件。

#### 内置字段工具
为方便拼接 Markdown 内容，OlivOS 在`OlivOS.qqGuildv2SDK.markdown_tag`中内置了三个字段生成工具，返回值可直接拼入`markdown`的`content`中：

```python
OlivOS.qqGuildv2SDK.markdown_tag.at_user(user_id)
```
生成@指定用户的标签`<qqbot-at-user id="user_id" />`；发送到频道（`guild_channel`/`guild_private`）时框架会自动将其转换为频道格式的`<@!user_id>`

```python
OlivOS.qqGuildv2SDK.markdown_tag.cmd_enter(text)
```
生成进入指令的标签`<qqbot-cmd-enter text="..." />`，用户点击后自动发送指令`text`（`text`会被 URL 转义）

```python
OlivOS.qqGuildv2SDK.markdown_tag.cmd_input(text, show=None, reference=False)
```
生成输入指令的标签`<qqbot-cmd-input text="..." show="..." reference="..." />`，用户点击后在输入框填入指令`text`（会被 URL 转义）；`show`为按钮展示的自定义文案，`reference`为是否以引用消息的形式展示，缺省时分别省略或取`false`

#### 行为说明
- `markdown`必须提供`content`或`custom_template_id`其中之一，且二者互斥
- `local_images`仅适用于原生 Markdown `content`；每个字典键都必须在内容中有对应的 `{{名称}}` 标记。单张图片最大 10 MB，支持 PNG、JPEG、GIF 和 WebP，文件扩展名必须与图片格式一致
- `image_sizes`需配合`local_images`使用；每个键都必须存在于`local_images`中，值必须为正整数`(width, height)`二元组或二元列表，未传入或未指定的键默认沿用图片真实像素尺寸。若仅需自定义单次发送的展示尺寸，建议优先使用`local_images`配合`image_sizes`，由框架自动托管上传、重试与发送后清理
- 同一次发送中内容相同的本地图片只上传一次；即使同一张图在`local_images`中绑定了多个名称并配置了不同`image_sizes`，也只占用一次上传与清理。Markdown 发送成功后立即删除临时素材；明确发送失败时清理素材；发送结果因超时或服务端错误无法确认时保留素材，避免已发送消息中的图片引用失效
- 本地图片读取或上传失败、图片超过 10 MB，或 Markdown 请求收到明确拒绝响应时，框架会记录原因并将整条消息回退为原有图文发送；回退失败时返回发送失败，不会静默丢弃图片。网络超时或服务端错误导致发送结果不确定时不会重发，并保留临时素材
- 当`chat_type`为`qq_group`或`qq_private`时，若未显式传入`msg_id`或`event_id`，框架会尝试从当前事件上下文中自动解析被动回复标识，失败后按主动消息发送
- 当`chat_type`为`guild_channel`或`guild_private`时，框架会自动将消息内容与模板参数中的`<qqbot-at-user id="xx" />`转换为频道格式的`<@!xx>`，`<qqbot-at-everyone />`转换为`@everyone`；频道私聊中不允许@全员，对应标签会被移除
- 发送失败时会通过日志输出 QQ 开放平台的原始响应（`OlivOS qqGuildv2SDK Markdown message response: HTTP ...`），便于排查权限或内容格式问题

#### 返回值
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| active | bool | 发送是否成功 | False |
| chat_type | str | 发送目标的类型 | None |
| chat_id | str | 发送目标的ID | None |
| error | str | 发送失败时的错误原因 | None |

#### 举例
```python
#main.py
import OlivOS
class Event(object):
    def group_message(plugin_event, Proc):
        if (
            plugin_event.platform['sdk'] == 'qqGuildv2_link'
            and plugin_event.indeAPI.hasAPI('create_markdown_message')
        ):
            content = (
                '# 标题\n**加粗** 与 '
                + OlivOS.qqGuildv2SDK.markdown_tag.at_user('123456')
            )
            plugin_event.indeAPI.create_markdown_message(
                chat_type='qq_group',
                chat_id=plugin_event.data.group_id,
                markdown={'content': content},
                msg_id=plugin_event.data.message_id
            )
```

> 注：  
> - 可通过`plugin_event.indeAPI.hasAPI('create_markdown_message')`判断当前平台是否支持该接口  
> - 模板 Markdown 的模板ID与参数格式由 QQ 开放平台的模板内容决定

<a id="qqguildv2-markdown-media-images"></a>

### Markdown 图片素材管理
```python
plugin_event.indeAPI.upload_markdown_image(resource, flag_log=True, remote=False)
plugin_event.indeAPI.delete_markdown_image(image_id, flag_log=True, remote=False)
plugin_event.indeAPI.get_markdown_images(cursor=None, flag_log=True, remote=False)
```
用于在 QQ 官方机器人平台手动上传、查询与删除 Markdown 图片素材（对应官方 `/v2/media-images` 接口）。

> 支持平台：QQ 官方机器人（`qqGuildv2_link`）
>
> 这三个接口位于`plugin_event.indeAPI`，非通用接口，可通过 `plugin_event.indeAPI.hasAPI('upload_markdown_image')`、`delete_markdown_image`、`get_markdown_images` 分别判断是否存在。
>
> 如仅需单次发送本地图片或控制显示宽高，请优先使用 `create_markdown_message` 的 `local_images` 与 `image_sizes` 参数（发送后自动清理临时素材）；仅在需要跨消息复用 `qqbot-media://` 链接或排查清理残留素材时再手动调用本组接口。

#### 配额与生命周期
- **数量上限**：单个机器人默认最多保留 **100 张**有效图片素材；超限时上传会失败并触发平台错误码 `40035007`（位于返回值的 `data.error_code`）
- **单张限制**：单张图片不超过 **10 MB**，支持 PNG、JPEG、GIF 与 WebP，文件扩展名必须与图片实际格式一致
- **任务与素材有效期**：内部预签名直传任务 4 小时内有效（三步申请、直传、完成与可重试故障的重试均由框架自动封装，插件无需直接处理）；已完成的图片素材按最后一次被消息引用起 **90 天滑动过期**
- **成对清理原则**：通过 `upload_markdown_image` 手动上传的素材**不会**由框架自动删除，插件应与 `delete_markdown_image` 成对使用并在不再复用时主动释放；删除素材会立即释放配额并使对应 `qqbot-media://` 链接无法再用于新消息，但**不影响**已发送的历史消息
- **配额排查**：遇到 `40035007` 配额上限，或自动发送因超时/服务端错误结果不确定而保留了临时素材时，可调用 `get_markdown_images` 分页查看有效素材并配合 `delete_markdown_image` 释放

#### 上传图片素材（`upload_markdown_image`）
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| resource | str / PathLike | OlivOS 图片资源路径（`data/images/` 相对路径、绝对路径、`file://`、`base64://`、`data:` 或公网 `http(s)://` 链接） | - |
| flag_log | bool | 是否记录接口调用日志 | True |
| remote | bool | 远程调用占位参数；True 时返回 None，不执行上传 | False |

返回值（`universal_result`）：

| 字段 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| active | bool | 上传是否成功 | False |
| data.image_id | str | 平台生成的素材 ID，用于后续删除 | None |
| data.url | str | 可直接拼入 Markdown 的 `qqbot-media://` 图片链接 | None |
| data.width | int | 图片解码后的真实像素宽度 | None |
| data.height | int | 图片解码后的真实像素高度 | None |
| data.http_status | int | 平台最后一次 HTTP 响应状态码；本地校验或读取失败时为 None | None |
| data.error_code | int | 平台错误码（如配额满为 `40035007`）；成功或本地失败时为 None | None |
| data.error | str | 失败时的错误原因；成功时为 None | None |

#### 删除图片素材（`delete_markdown_image`）
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| image_id | str | 要删除的素材 ID（来自 `upload_markdown_image` 或 `get_markdown_images`） | - |
| flag_log | bool | 是否记录接口调用日志 | True |
| remote | bool | 远程调用占位参数；True 时返回 None，不执行删除 | False |

返回值（`universal_result`）：

| 字段 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| active | bool | 删除是否成功 | False |
| data.image_id | str | 目标素材 ID | None |
| data.http_status | int | HTTP 响应状态码 | None |
| data.error_code | int | 平台错误码；成功或本地校验失败时为 None | None |
| data.error | str | 失败时的错误原因；成功时为 None | None |
| data.response | dict / str | 平台原始响应体 | None |

#### 分页查询有效素材（`get_markdown_images`）
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| cursor | str | 分页游标；首页留空或传 `None`，翻页传入上一页返回的 `next_cursor` | None |
| flag_log | bool | 是否记录接口调用日志 | True |
| remote | bool | 远程调用占位参数；True 时返回 None，不发起查询 | False |

返回值（`universal_result`）：

| 字段 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| active | bool | 查询是否成功 | False |
| data.images | list | 当前页的有效图片列表（按上传时间倒序），每项含 `image_id`、`url`、`file_name`、`preview_url`、`created_at`、`expires_at` 等字段 | [] |
| data.next_cursor | str | 下一页游标；为空字符串 `""` 时表示已到末页 | "" |
| data.total | int | 平台返回的当前有效素材总数；未返回时为 None | None |
| data.http_status | int | HTTP 响应状态码 | None |
| data.error_code | int | 平台错误码；成功或本地校验失败时为 None | None |
| data.error | str | 失败时的错误原因；成功时为 None | None |
| data.response | dict / str | 平台原始响应体 | None |

> 注：`images` 中的 `preview_url` 为短时效外网预览链接，仅供临时自查预览，切勿持久化存储。

#### 举例
```python
#main.py
class Event(object):
    def group_message(plugin_event, Proc):
        if (
            plugin_event.platform['sdk'] == 'qqGuildv2_link'
            and plugin_event.indeAPI.hasAPI('upload_markdown_image')
        ):
            uploaded = plugin_event.indeAPI.upload_markdown_image('reports/cover.png')
            if not uploaded['active']:
                # 触达 100 张配额上限（40035007）时可先分页查素材再清理
                if uploaded['data'].get('error_code') == 40035007:
                    listing = plugin_event.indeAPI.get_markdown_images()
                    Proc.log(3, '素材配额已满，当前总数: %s' % listing['data'].get('total'))
                return
            img = uploaded['data']
            send_res = None
            try:
                content = '# 封面\n\n![封面 #300px #300px](%s)' % img['url']
                send_res = plugin_event.indeAPI.create_markdown_message(
                    chat_type='qq_group',
                    chat_id=plugin_event.data.group_id,
                    markdown={'content': content},
                    msg_id=plugin_event.data.message_id
                )
            finally:
                # 仅用于一次性发送且确认不再复用时，释放素材配额
                if send_res and send_res.get('active'):
                    plugin_event.indeAPI.delete_markdown_image(img['image_id'])
```

<a id="qqguildv2-create-card-message"></a>

### 发送图文卡片消息
```python
plugin_event.indeAPI.create_card_message(chat_type, chat_id, card, msg_id=None, event_id=None, keyboard=None, quote_msg_id=None, force_active=False)
```
用于在 QQ 官方机器人的群聊、单聊场景发送图文卡片（官方 `msg_type=8`）

> 支持平台：QQ 官方机器人（`qqGuildv2_link`）
>
> 该接口位于`plugin_event.indeAPI`，非通用接口，请在对应平台事件中调用
>
> 官方于 2026-10-28 开放群聊/单聊图文卡片。当前卡片类型仅支持`tuwen`。频道场景不支持此接口。
>
> 官方请求体请参考[发送群聊消息](https://bot.q.qq.com/wiki/develop/api-v2/autogen/api/v2_groups_group_openid_messages.post.html)与[发送单聊消息](https://bot.q.qq.com/wiki/develop/api-v2/autogen/api/v2_users_user_openid_messages.post.html)

#### 函数原型
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| chat_type | str | 发送目标的类型 | - |
| chat_id | ID | 发送目标的ID | - |
| card | dict | 图文卡片结构，见下方`card`规范 | - |
| msg_id | ID | 被动回复的消息ID，与`event_id`互斥 | None |
| event_id | ID | 被动回复的事件ID，与`msg_id`互斥 | None |
| keyboard | dict | 消息按钮结构，规范同`create_markdown_message` | None |
| quote_msg_id | ID | 需要引用回复的消息ID | None |
| force_active | bool | 强制按主动消息发送，不可与`msg_id`或`event_id`同时传入 | False |

#### 参数规范
- chat_type

| 内容 | 解释 |
|:--:|:--:|
| qq_group | QQ群消息 |
| qq_private | QQ私聊消息 |

- card

| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| type | str | 卡片类型，当前仅`tuwen`（图文卡片）；省略时框架补为`tuwen` | tuwen |
| content | dict | 卡片内容，`type=tuwen`时必须包含下列字段 | - |

`content`在`type=tuwen`时的字段：

| 参数 | 类型 | 解释 |
|:--:|:--:|:---|
| title | str | 标题，1-50 个字符 |
| description | str | 描述，1-200 个字符 |
| url | str | 点击跳转链接，必须为`https`，长度不超过 1024 个字符 |
| pic_url | str | 封面图链接，必须为`https`，长度不超过 1024 个字符 |

#### 行为说明
- 仅`qq_group`与`qq_private`可用；`guild_channel`/`guild_private`会直接返回错误，不会发起请求
- `card`会在发送前深拷贝，调用方随后修改原字典不会影响已发出的请求体
- 字段长度、`https` 链接或未知`type`不符合规范时，会在本地返回错误，不会发起请求
- 未显式传入`msg_id`或`event_id`时，框架会尝试从当前事件上下文中自动解析被动回复标识，失败后按主动消息发送
- `force_active=True`时不会携带被动回复标识，适用于主动触达
- 被动回复被平台判定为过期或无效时，框架会按既有规则清除`msg_id`/`event_id`后尝试主动发送
- 可通过`plugin_event.indeAPI.hasAPI('create_card_message')`判断当前平台是否支持该接口

#### 返回值
| 参数 | 类型 | 解释 | 缺省 |
|:--:|:--:|:---|:--:|
| active | bool | 发送是否成功 | False |
| chat_type | str | 发送目标的类型 | None |
| chat_id | str | 发送目标的ID | None |
| message_id | ID | 发送成功时的消息ID | None |
| error | str | 发送失败时的错误原因 | None |

#### 举例
```python
#main.py
class Event(object):
    def group_message(plugin_event, Proc):
        if (
            plugin_event.platform['sdk'] == 'qqGuildv2_link'
            and plugin_event.indeAPI.hasAPI('create_card_message')
        ):
            plugin_event.indeAPI.create_card_message(
                chat_type='qq_group',
                chat_id=plugin_event.data.group_id,
                card={
                    'type': 'tuwen',
                    'content': {
                        'title': '今日天气预报',
                        'description': '深圳 多云转晴 24°C~32°C，紫外线强，注意防晒',
                        'url': 'https://example.com/weather',
                        'pic_url': 'https://example.com/weather.png'
                    }
                },
                msg_id=plugin_event.data.message_id
            )
```

<a id="qqguildv2-other-apis"></a>

### 其它 QQ 官方机器人接口

以下接口由 `qqGuildv2` 适配器的 `indeAPI` 提供，使用前先用 `plugin_event.indeAPI.hasAPI(name)` 判断当前账号是否可用。参数与返回结构遵循官方接口，具体签名以 `OlivOS/adapter/qqGuild/qqGuildv2SDKCommon.py` 为准。

| 方法 | 用途 |
| --- | --- |
| `send_qq_message(chat_type, chat_id, ...)` | 发送 QQ 群/单聊消息（底层发送入口） |
| `delete_message(chat_type, chat_id, message_id)` | 撤回消息 |
| `get_qq_group_restrict_chat_setting(chat_type, chat_id)` | 读取群聊发言限制设置 |
| `set_qq_group_restrict_chat_setting(chat_type, chat_id, ...)` | 设置群聊发言限制 |
| `get_qq_group_member_cache(group_id, ...)` | 读取群成员缓存 |
| `refresh_qq_group_member_list(group_id)` | 刷新群成员列表 |
| `get_qq_group_join_request_list(group_id, ...)` | 获取加群申请列表 |
| `approve_qq_group_join_request(group_id, ...)` | 审批加群申请 |
| `get_qq_join_approval_strategy_list(group_id)` | 获取加群审批策略列表 |
| `create_qq_join_approval_strategy(group_id, ...)` | 创建加群审批策略 |
| `patch_qq_join_approval_strategy(group_id, strategy_id, ...)` | 修改加群审批策略 |
| `delete_qq_join_approval_strategy(group_id, strategy_id)` | 删除加群审批策略 |
| `execute_qq_join_approval_strategy(group_id, strategy_id)` | 执行加群审批策略 |
| `update_qq_join_approval_strategy_whitelist(group_id, strategy_id, ...)` | 更新审批策略白名单 |
| `generate_url_link(url)` | 生成官方 URL 链接 |
| `get_qq_global_menu()` | 获取全局菜单 |
| `set_qq_global_menu(...)` | 设置全局菜单 |
| `get_qq_command_panel_list()` | 获取指令面板列表 |
| `create_qq_command_panel(...)` | 创建指令面板 |
| `get_qq_command_panel(panel_id)` | 获取指令面板 |
| `set_qq_command_panel(panel_id, ...)` | 修改指令面板 |
| `delete_qq_command_panel(panel_id)` | 删除指令面板 |
| `set_qq_command_panel_target(panel_id, ...)` | 设置指令面板目标 |

### 其它平台扩展接口

- `kaiheila_link`（KOOK）的 `indeAPI` 提供 `set_playgame_activity_game(...)`、`set_playgame_activity_music(...)`、`set_playgame_delete_activity_all(...)`，用于设置或清除“正在玩/正在听”活动状态。
- `mhyVila_link`（大别野）的 `indeAPI` 提供 `create_message(chat_type, chat_id, object_name, content, host_id=None, flag_log=True, remote=False)`。

## 举例
以下为一则在`私聊消息`事件中调用`获取陌生人信息`接口的例子
```python
#main.py
class Event(object):
    def private_message(plugin_event, Proc):
        res = plugin_event.get_stranger_info(114514)
        Proc.log(2, str(res))
```
则将会有如下日志输出
```python
[2021-12-22 01:28:12] - [INFO] - {'active': True, 'data': {'name': '野兽前辈', 'id': 114514}}
```
即为，返回值内容为：
```python
{
    'active': True,
    'data': {
        'name': '野兽前辈',
        'id': 114514
    }
}
```
