# 命令行与启动参数

## 启动入口

以下入口使用同一套启动逻辑：

```bash
python main.py
python -m OlivOS
olivos
```

`olivos` 是 `pip install .` 后安装的控制台脚本；`python -m OlivOS` 与 `main.py` 共享参数。

## 参数

| 参数 | 说明 |
| --- | --- |
| `-h` / `--help` | 显示本地化帮助 |
| `--basic-conf PATH` | 基础配置路径，默认 `./conf/basic.json` |
| `--patch-conf PATH` | 覆盖配置路径，默认 `./conf/config.json` |
| `--noblock` | 跳过启动时的多账号登录窗口 |
| `--no-gui` | 跳过登录窗口、原生托盘/终端及所有原生窗口，保留 WebUI 与控制台 |
| `--lang LANGUAGE` | 界面语言，可选 `zh-CN`、`en-US` |
| `--reset-webui-password` | 重置 WebUI 密码，必须单独使用 |
| `--version` | 显示版本 |

示例：

```bash
python main.py
python main.py --no-gui
python main.py --lang en-US
python main.py --reset-webui-password
```

未知参数会被忽略，不会导致启动失败。

`--reset-webui-password` 不能与其它参数组合；需要重置密码时先停止实例，再单独执行该命令。

## 配置文件

- `--basic-conf`：基础配置，默认 `./conf/basic.json`。文件缺失时使用内置默认值，**不会自动生成**该文件。
- `--patch-conf`：覆盖配置，默认 `./conf/config.json`。文件缺失时会创建 `{"system":{"name":"OlivOS"}}`。

合并规则：

- 只有基础配置与覆盖配置中**同时存在且类型相同**的键才会合并（数字类型之间可以互通）。
- 字典做浅层 `update`，其他类型直接覆盖。
- `system.language` 是特例，允许在覆盖配置中新增。

可覆盖的键：

```text
system.name
system.init
system.event
system.type_event
system.control_queue
system.interval
system.proc_mode
system.language
queue
models.<模型名>
```

校验规则：

- `system`、`models` 必须是字典。
- `queue` 必须是字符串列表。
- `system.control_queue` 必须在 `queue` 中。
- `system.init` 引用的模型必须存在，且包含 `name`、`type`、`enable`（`enable` 必须是布尔值）。
- `logger_proc` 必须存在。
- `system.event`、`system.type_event` 的值必须是字符串列表。

完整的默认配置与模型清单见[启动与配置](../DevGuild/Boot.md)。

## 环境变量

| 变量 | 说明 |
| --- | --- |
| `OLIVOS_CLI=1` | 自动追加 `--no-gui`；CLI 发布包已内置该变量 |
| `OLIVOS_LANGUAGE` | 在导入前预选界面语言 |
| `OLIVOS_WEBUI_HOST` | 覆盖 WebUI 监听地址 |
| `OLIVOS_WEBUI_PORT` | 覆盖 WebUI 监听端口 |
| `OLIVOS_WEBUI_STATIC` | 指定外部 WebUI 静态资源目录 |

WebUI 相关变量的优先级高于 `conf/config.json`，但不会写回配置文件。

## 无 GUI 与 CLI 发布包

`--no-gui` 会跳过 Tk 登录管理器、pystray 托盘以及 Tk 终端、二维码、插件管理窗口，保留 WebUI 与控制台。适合服务器、容器和无桌面会话。

Windows CLI 发布包通过 `OLIVOS_CLI=1` 自动使用 `--no-gui`；GUI 发布包则保留原生登录管理器与托盘。

`--noblock` 只跳过启动时的登录窗口，托盘等仍按原逻辑启动。`system.proc_mode` 设为 `webUI` 时也会跳过原生 GUI，效果与 `--no-gui` 类似。

## WebUI 监听

WebUI 默认监听 `127.0.0.1:20480`。修改方式：

- 在 `conf/config.json` 的 `models.OlivOS_webUI.server` 下设置 `host`、`port`；
- 使用 `OLIVOS_WEBUI_HOST`、`OLIVOS_WEBUI_PORT` 环境变量；
- 将 `port` 设为 `0`，由操作系统分配可用端口。

端口被占用时，WebUI 会从指定端口开始顺序尝试后续端口；实际监听端口以日志与托盘中的地址为准。监听地址改为 `0.0.0.0` 或 `::` 会暴露到所有网卡，请同时保护好 WebUI 密码。
