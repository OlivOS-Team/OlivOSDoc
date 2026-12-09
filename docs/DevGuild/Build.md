# 构建与发布

## 构建前提

```bash
pip install ".[build]"
```

构建前必须先重新生成 WebUI 资源，否则打包产物中的前端与主题可能是旧版本：

```bash
python tools/build/embed_webui.py
```

该脚本会先调用 `tools/build/bundle_themes.py` 生成 `static/themeData.js`、`static/themes.css`、`static/themeBehaviors.js`，再把前端资源内嵌为 `OlivOS/webUI/staticData.py`。这些生成物不进入 Git 跟踪，源码运行时会直接服务 `OlivOS/webUI/static`。

## 产物形态

| 形态 | 入口 | 说明 |
| --- | --- | --- |
| PyInstaller 单文件 | `OlivOS.spec` | 当前 Release 使用的产物。Windows GUI 带启动 splash；CLI、Linux、macOS 为控制台程序 |
| Nuitka 单文件 | `tools/build/nuitka_build.py` | CI 中的普通 artifact，不进入 Release |
| Pack 目录 | CI 打包步骤 | 复制 `OlivOS/`、`python/`、`main.py`、`run.bat` / `run.sh`，用于完整 Python 目录分发 |

PyInstaller 产物的 `runtime_tmpdir` 在 Windows GUI 下为 `./runtime/`，其他平台为 `./`。打包产物依赖 `staticData.py` 内嵌的 WebUI 资源，因此 `OlivOS.spec` 不需要额外收集 `static/`。

## CI 构建矩阵

| 平台 | Release 产物 | 额外 CI artifact |
| --- | --- | --- |
| Windows x64 | PyInstaller GUI、PyInstaller CLI | Nuitka、Nuitka CLI、Pack |
| Windows ARM64 | PyInstaller GUI、PyInstaller CLI | — |
| Linux x64 / ARM64 | PyInstaller | Nuitka、Pack |
| macOS x64 / ARM64 | PyInstaller | Nuitka / Pack 未启用 |

Release 只下载并打包 PyInstaller 产物；Nuitka 与 Pack 仅用于验证构建或供手动下载。Windows CLI 产物在运行时设置 `OLIVOS_CLI=1`，因此默认使用 `--no-gui`。

## Nuitka 自适应构建

`tools/build/nuitka_build.py` 会根据内存与 CPU 预算选择并行度：

- 非 Windows 默认启用低内存模式；Windows 默认关闭。
- 低内存模式每个 job 预留 5 GiB，普通模式 7 GiB，并保留 3 GiB 给系统。
- `OLIVOS_NUITKA_JOBS` 可以显式覆盖并行度。
- `OLIVOS_NUITKA_LOW_MEMORY` 可以控制低内存模式。

内存不足时（退出码 137 / `-9`、`Killed`、`MemoryError`、cgroup OOM 计数增长等），构建最多重试 3 次，每次递减 `--jobs` 并追加 `--low-memory`；第二次失败后会清理半成品。

Nuitka 使用 `--standalone --onefile`，CLI 模式额外使用 `--windows-console-mode=force` 并强制 `OLIVOS_CLI=1`，同时启用 `tk-inter`、`pywebview`，排除 `pip`、`setuptools`、`wheel`、`nuitka`、`pyinstaller`、`webview`。

Windows CI 显式设置 `OLIVOS_NUITKA_JOBS=NUMBER_OF_PROCESSORS`，因此 Windows 不按内存预算自适应；Linux CI 使用自适应。

## 测试

```bash
python -m pytest
```

浏览器用例（需要真实 Chrome）：

```bash
# Linux / macOS
OLIVOS_WEBUI_BROWSER=1 python -m pytest -m browser

# PowerShell
$env:OLIVOS_WEBUI_BROWSER='1'; python -m pytest -m browser
```

覆盖率：

```bash
python -m pytest --cov=OlivOS --cov-branch --cov-context=test \
  --cov-report=term --cov-report=xml:test-results/coverage.xml \
  --cov-report=html:test-results/html --cov-report=json:test-results/coverage.json \
  --junitxml=test-results/junit.xml
python tools/coverage/coverage_summary.py test-results/coverage.json test-results/junit.xml
```

风格检查：

```bash
python tools/lint/flake8_check.py
```

CI 的具体矩阵与发布步骤以 `.github/workflows/` 中的工作流为准；本文只描述入口与产物差异，避免与 workflow 细节重复维护。
