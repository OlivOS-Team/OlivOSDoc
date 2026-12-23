# 启动与配置

## 启动链路

```text
main.py
  → OlivOS.bootCLIAPI.run(argv)
  → OlivOS.bootAPI.Entity(basic_conf=..., patch_conf=..., noblock=...).start()
  → 读取/合并配置 → 创建队列 → Control 主循环
      init 包交给 bootModelAPI.dispatch
      其他控制包交给 bootControlAPI.dispatch
```

`main.py` 只负责引导和冻结包兜底；`python -m OlivOS` 与 `olivos` 命令走同一套 `bootCLIAPI`。参数与环境变量见[命令行与启动参数](../User/CLI.md)。

## boot 模块

| 文件 | 职责 |
| --- | --- |
| `bootAPI.py` | `Entity`、主循环、`proc_mode` 判定 |
| `bootCLIAPI.py` | 参数解析、入口、WebUI 密码重置 |
| `bootConfigAPI.py` | 配置装载、合并与校验 |
| `bootControlAPI.py` | 控制包路由、原生 webview 页面转发 |
| `bootDataAPI.py` | 内置默认配置、`init` 组件、队列与 `models` 默认值 |
| `bootEventAPI.py` | 账号与配置事件表 |
| `bootModelAPI.py` | 模型处理器注册表与组件启动 |
| `bootRuntimeAPI.py` | 运行期上下文 |

启动生命周期中，`BootContext` 接管队列与监控；`bootModelAPI` 通过模型处理器注册表启动组件，不再使用大量内联分支。组件几乎都继承 `OlivOS.API.Proc_templet`，以线程或子进程方式运行，通过 `multiprocessing.Queue` 传递 `OlivOS.API.Control.packet`。

## 默认配置

`bootDataAPI` 内置的默认配置包含：

- `system.name = 'OlivOS'`
- `system.init`：约 40 个初始组件
- `system.event`、`system.type_event`：账号相关事件表
- `system.control_queue = 'OlivOS_control_queue'`
- `system.interval = 0.2`
- `system.proc_mode = 'auto'`
- `queue`：约 22 个队列

`models.OlivOS_plugin` 的默认值：

| 字段 | 默认值 |
| --- | --- |
| `treading_mode` | `full`（同一插件的回调可能并发执行） |
| `restart_gate` | `10000` |
| `enable_auto_restart` | `True` |
| `restart_at` | `[]` |
| `restart_interval_minutes` | `0` |

`models.OlivOS_webUI` 的默认值见[WebUI](../User/WebUI.md#webui-configuration)。

## 配置合并与校验

`basic.json` 与 `config.json` 的合并规则、可覆盖键和校验条件见[命令行与启动参数](../User/CLI.md)。这里只强调实现约束：

- 只有两边同时存在且类型相同的键才会合并；字典浅层 `update`，其他类型直接覆盖。
- `system.language` 允许在覆盖配置中新增。
- `system.init` 引用的模型必须存在并包含 `name`、`type`、`enable`。
- `logger_proc` 必须存在；`system.control_queue` 必须在 `queue` 列表中。

配置不合法时启动会失败并输出具体原因，而不是静默使用部分配置。

## 插件生命周期

插件加载器与其他组件一样由 `bootModelAPI` 启动。插件侧的加载顺序：

1. 扫描 `plugin/app` 与 `.opk`，读取 `app.json`；
2. 统一 `import`，要求存在 `main.Event`；
3. 调用 `init`；
4. 释放插件 `data/` 到 `plugin/data/<namespace>/data`；
5. 全部插件加载后调用 `init_after`，再启动定时任务；
6. 重载、更新或停止时先停止定时任务，再调用 `save`，最后关闭数据库。

事件按 `(生效优先级, namespace)` 升序分发；优先级覆盖只改变调用顺序，不改变 `import` / `init` 顺序。详见[插件模板](../DevPlugin/Template.md)与[插件架构](Plugin.md)。

## 日志

`OlivOS.diagnoseAPI.logger` 的接收队列就是公共日志队列；它的日志接口被重写为直接写入，不经过日志队列，避免日志组件被自身消息阻塞。其他组件通过公共控制队列发送日志，最终由主循环路由到日志组件。
