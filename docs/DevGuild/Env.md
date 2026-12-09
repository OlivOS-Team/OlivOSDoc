# 开发环境
`OlivOS`的主要开发者是`lunzhiPenxil/仑质`，他的开发习惯倾向于使用更加基础和原生的开发与调试手段，避免过多的依赖集成开发环境，所以提供了必要的调试脚本，他的开发环境如下：  

+ Windows 10
+ Powershell
+ Windows Terminal
+ Visual Studio Code
+ Python 3.11.0（主用）、3.10.8+、3.7.5（历史兼容）
+ Git

除此以外，`OlivOS`开发组的成员也使用其它的方法进行开发，例如：  

+ PyCharm

理论上，OlivOS的开发环境应该是跨平台的，但是由于用户的主要使用环境是Windows，所以对于不同平台的支持力度有所不同，如果你在其他平台上遇到了问题，欢迎提交issue。

## 依赖安装

```bash
pip install .          # 运行依赖
pip install ".[dev]"   # flake8 / black / ruff / pytest
pip install ".[test]"  # pytest / pytest-cov / selenium；Windows 用 ".[test,win]"
```

Python 3.7.5 使用 `pip install ".[py37]"`。构建相关依赖使用 `pip install ".[build]"`。

## 常用命令

```bash
python main.py                 # 启动
python main.py --help          # 启动参数
python -m pytest               # 全量离线测试
python tools/lint/flake8_check.py
python tools/build/embed_webui.py
```

浏览器用例与覆盖率命令见[构建与发布](Build.md)。

## 测试策略

`tests/README.md` 是测试策略、用例映射与覆盖率现状的权威说明；改测试前应先阅读该文件。默认测试离线运行，不需要真实账号。
