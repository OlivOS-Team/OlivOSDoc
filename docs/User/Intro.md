# 开始使用

## 发布版本

发布产物按平台与形态区分：

| 平台 | 产物 |
| --- | --- |
| Windows | GUI 版、CLI 版，以及对应的 ARM64 版本 |
| Linux | 命令行运行，使用 WebUI 管理 |
| macOS | 命令行运行，使用 WebUI 管理 |

### Windows

我们推荐`Windows`用户直接使用经过二进制编译的发布版本，你可以在这里获取最新版本：[releases](https://github.com/OlivOS-Team/OlivOS/releases)

- **GUI 版**：包含原生登录管理器与托盘。
- **CLI 版**：不启动原生 GUI，保留 WebUI 与控制台，启动时自动使用 `--no-gui`。
- **ARM64 版**：用于 Windows ARM64 设备，另有对应的 CLI 版本。

### Linux 与 macOS

发布包同样可以在 [releases](https://github.com/OlivOS-Team/OlivOS/releases) 获取，按架构区分为 Linux x64 / ARM64 与 macOS x64 / ARM64。发布包以命令行方式运行，使用 WebUI 管理账号与插件。原生 Tk 登录管理器与托盘仅在 Windows 提供。

## 源码版本

请确保已经安装 Python 3 以及 git。当前主要使用 `3.11.0`，理论上支持 `>=3.10.8` 的版本；`3.7.5` 作为历史兼容版本，需要安装 `py37` 附加依赖。

+ 首先，克隆本项目的源码
```bash
git clone https://github.com/OlivOS-Team/OlivOS
cd OlivOS
```
+ 安装依赖环境
```bash
pip install .
```
对于 `3.7.5` 版本的 Python，使用兼容依赖：
```bash
pip install ".[py37]"
```
+ 启动
```bash
python main.py
```

启动参数、配置文件与 `--no-gui` 等选项见 [命令行与启动参数](CLI.md)。

## PyPI 版本

OlivOS 的核心组件部分已经被充分集成，并作为 PyPI 库进行了发布，你同样也可以使用 `pip` 获取这个版本并将 OlivOS 作为库加以使用。

要获取最新版本的 OlivOS 库，你需要：
```bash
pip install olivos
```

以下是一个简单的 OlivOS 启动示例代码：
```python
import OlivOS

if __name__ == '__main__':
    OlivOSTarget = OlivOS.bootAPI.Entity()
    OlivOSTarget.start()
```

安装后也可以使用 `python -m OlivOS` 或 `olivos` 命令启动。
