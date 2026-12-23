# 论如何将你的 OlivOS 的插件挂上插件市场

插件在自己骰娘上跑通以后，如果要发布的话，挂到 OlivOS 官方插件市场（主站 `https://plugin.olivos.run/`，面向大陆用户的备用站 `https://plugins.olivos.run/`）绝对是一个好选择——这样别人点一下就能安装，不用再到处去翻论坛。

不过真点进市场源仓库 `https://github.com/OlivOS-Team/OlivOSPluginHub`，满屏的 Manifest、Release、SHA-256、Fork、Pull Request，以前没怎么用过 GitHub 的人看两眼多半就关网页直接往论坛上一丢~~两眼无神四肢发白头脑发昏插件论坛一丢自己下载去吧~~。但其实真的不复杂，就是要一步一步来，哪怕刚注册账号也能~~一方通行~~。这篇文档分为三个部分：第一部分教你手动上架的全流程；如果你太懒了就直接看第二部分，让 AI 帮你代劳；最后还有第三部分，教你配置 GitHub 的 CI 用于自动发版提 Pull Request —— ~~当然你懒的话 AI 也可以全程代劳~~。

---

## 第一部分：手动上架

### 一、简述

把插件挂到市场上，总共做以下四件事：

1. 挂梯子以供于访问 GitHub （我相信都会写插件了应该知道梯子是什么吧（）。
2. 在你自己的 GitHub 插件仓库里放一份给市场读的清单文件 `olivos-plugin.json`。
3. 在这个插件仓库里发一个 Release，把打好的 `<namespace>.opk` 传成附件。
4. 去官方市场仓库 `OlivOS-Team/OlivOSPluginHub` 提一个 Pull Request（简称 PR），里面只新增一个文件 `plugins/<namespace>/entry.json`。

很多人第一次传几十 KB 的小插件，会觉得还得走这么半天有点多此一举，想把 `.opk` 直接丢到市场仓库省事。但这一点很关键—— `OlivOSPluginHub` 只管登记，只负责审核你交上来的信息、把全站插件聚合成索引、给每个版本的安装包记下 SHA-256 指纹防止过审后被偷换，而源码和 `.opk` 安装包都不会存进市场仓库（所以按理来说就算你上传混淆的闭源插件都是没问题的，闭源可以用 Proprietary 申报，不过混淆和二进制会进人工审核）。安装包始终留在你自己仓库的 Release 里，市场那边只记录下载地址和哈希指纹。另外要注意跟论坛发帖的区别：论坛发帖传附件要求 `.opk` 外面再套一层 `.zip`，市场 Release 里要传裸 `<namespace>.opk`，这一点一定要注意别弄混了。

---

### 二、注册 GitHub 账号

已经有 GitHub 账号的话直接看下一节就行，没有的话按下面的流程走一遍就行：

1. 挂梯子以供于访问 GitHub （诶嘿梅开二度）。
2. 浏览器打开 `https://github.com/`，点右上角的 `Sign up`。
3. 依次填常用邮箱（Email）、密码（Password）、用户名（Username），选好所在国家/地区，点继续并做完页面上的人机验证。（我想应该都知道邮箱是什么吧——没有邮箱的话你就填 `你的 QQ 号@qq.com` ，然后去 QQ 邮箱收验证码就行）。
4. 去邮箱找 GitHub 发来的验证邮件，把里面的 8 位数字验证码填回网页，账号就建好了。

注册这步有两个问题很常见——一个是邮箱还没验证完就把页面关了，未验证邮箱的账号连建仓库、提 PR 都会被拦住，一定要把 8 位验证码填进去；国内邮箱偶尔收信慢或者被扔进垃圾邮件箱，等两分钟去垃圾箱翻一翻，实在收不到就换个稳定收国际邮件的邮箱（例如 Gmail，Outlook）。另一个是用户名随手乱敲一通，你的用户名以后会出现在所有仓库网址里（比如 `https://github.com/你的用户名/MyPlugin`），后面写 `olivos-plugin.json` 和 `entry.json` 也都要填它，起个纯英文字母加数字的短名字最好，注册完记清楚拼写和大小写。

还有一件事趁注册完一起做了：开 2FA（双因素认证）。GitHub 现在对发代码的账号管得比较严，用着用着往往会强制要求补开。点右上角头像进 `Settings`，左侧找 `Password and authentication`，进 `Two-factor authentication`，绑一个手机验证器（比如 Microsoft Authenticator 或 Google Authenticator），再把页面给的恢复码（Recovery codes）下载存好。提前开完，省得哪天~~对着登录页面大眼瞪小眼不知道这是啥该如何是好~~。

---

### 三、建一个插件仓库

登录 GitHub 后，先给插件建个公开仓库：

1. 点网页右上角的 `+` 号，选 `New repository`。
2. `Repository name` 填仓库名。最简单的做法是直接跟你的插件 `namespace` 保持一致，下面全程拿 `MyPlugin` 当例子，这里就写 `MyPlugin`。
3. `Description` 选填，简单写一句插件是干嘛的就行。
4. 可见性这一栏一定要选 **`Public`（公开）**。
5. 往下找到初始化 README 的选项（`Add a README file` 或对应开关，GitHub 网页隔段时间会微调布局，认准 README 字样），把它勾上。这样仓库建出来就自带默认分支 `main`，后面直接在网页传文件不会卡在空仓库状态。
6. 点最底部的绿色按钮 `Create repository`。

建仓库最容易出问题很正常的地方就是把可见性选成了 `Private`（私有）。市场的自动化审核脚本（CI）是匿名公开去拉你的 `olivos-plugin.json` 和 `.opk` 的，仓库一私有，它进不去就会直接报 404。如果不小心建成了私有的，进仓库顶部的 `Settings`，一直滚到最下面的 `Danger Zone`，点 `Change repository visibility` 改成 `Public`。另外，目前市场的拉取和校验链路只看 GitHub 公开仓库（`https://github.com/...`），放到 Gitee、GitLab 或自建 Git 站都过不了校验，别注册错了。

---

### 四、上传插件文件，顺便核对 `app.json` 和 `namespace`

往仓库传文件之前，先对照看一下你本地插件目录的结构。建立单插件仓库的最简单的做法是在**根目录**直接平铺插件文件（下面还是以 `MyPlugin` 为例）：

```text
MyPlugin/                    <-- 你的 GitHub 仓库根目录
├── README.md                <-- 仓库说明文档
├── olivos-plugin.json       <-- 下一节要写的市场清单
├── app.json                 <-- 插件本体元数据
├── __init__.py              <-- 包初始化文件
├── main.py                  <-- 插件入口文件
└── assets/                  <-- 可选，你的静态资源或子模块目录
```

> 如果你打算在一个仓库里同时维护多个插件（多插件仓库），可以把每个插件放进各自的子目录，例如 `plugins/MyPlugin/`，后面填 `entry.json` 时把 `manifest_path` 改成对应相对路径即可。刚上手的话，一个插件单独建一个仓库会少很多路径上的麻烦。

#### 方式 A：直接在网页上传

没装 Git 或者不想碰命令行，用网页一样能传完：

1. 打开刚建好的仓库主页，点文件列表右上角的 `Add file` → `Upload files`。
2. 打开本地的插件文件夹，选中里面的 `app.json`、`main.py`、`__init__.py` 以及需要用到的子目录，直接拖进网页虚线框。
3. 等进度条全部跑完，在底部 `Commit changes` 框里填一句提交说明（比如 `Upload plugin files`），确认选中 `Commit directly to the main branch`，点绿色按钮 `Commit changes`。

拖文件时留意一件事：一定要先点进 `MyPlugin` 目录里，全选里面的文件再拖。如果站在上一级目录把整个 `MyPlugin` 文件夹拖进网页，仓库根目录里就会多套出一层 `MyPlugin/app.json`，后面写路径很容易绕晕。

#### 方式 B：用本地 Git 推送（推荐）

如果你不知道什么是 Git 的话，可以看看这篇文档：https://git-scm.com/book/zh/v2/%E8%B5%B7%E6%AD%A5-Git-%E6%98%AF%E4%BB%80%E4%B9%88%EF%BC%9F

你也可以在这里下载 Git：https://git-scm.com/install/

本地装了 Git 的话，因为前面建仓库时勾了 `Add a README file`，远端已经有一个初始提交了。最不容易撞提交冲突的办法，是先把它克隆到本地，把插件文件复制进去再推：

```bash
git clone https://github.com/你的用户名/MyPlugin.git
cd MyPlugin
# 把你的 app.json、main.py、__init__.py 等文件复制到当前目录
git add .
# 这个 commit 就是提交文本，引号里面的内容你可以自己进行更改
git commit -m "Add initial plugin files"
git push -u origin main
```

如果建仓库时没勾 README、本地又已经写好了现成目录，直接在插件目录里初始化并推送就行：

```bash
git init
git add .
git commit -m "Add initial plugin files"
git branch -M main
git remote add origin https://github.com/你的用户名/MyPlugin.git
git push -u origin main
```

推送时如果弹登录提示，跟着跳出来的 GitHub 浏览器授权窗口确认即可。GitHub 命令行早就不再支持账号密码明文推送，平时要么走浏览器 OAuth 登录，要么自己配 SSH 密钥或 PAT。

#### 检查 `app.json` 和 `namespace`

市场审核脚本会解开你的 `.opk`，逐字检查里面的 `app.json`。下面这份示例包含了必填字段和常见写法：

```json
{
  "name": "示例问候插件",
  "author": "ExampleAuthor",
  "namespace": "MyPlugin",
  "info": "群聊和私聊输入指定命令时回复问候语的小工具",
  "version": "1.0.0",
  "svn": 1,
  "compatible_svn": 190,
  "priority": 30000,
  "message_mode": "olivos_string",
  "support": [
    {
      "sdk": "all",
      "platform": "all",
      "model": "all"
    }
  ]
}
```

里面有 **6 个必填字段**，少一个都过不了审：

| 字段               | 类型  | 含义与要求                          |
| :--------------- | :-- | :----------------------------- |
| `namespace`      | 字符串 | 插件的唯一英文标识，下面细说规则               |
| `name`           | 字符串 | 插件展示名，可以用中文                    |
| `author`         | 字符串 | 作者名                            |
| `version`        | 字符串 | 给人看的版本号，如 `"1.0.0"`            |
| `svn`            | 整数  | 给程序比大小用的内部版本序号，如 `1`（发新版必须递增）  |
| `compatible_svn` | 整数  | 最低兼容的 OlivOS 核心 SVN 号，例如 `190` |

检查 `app.json` 和 `namespace` 时，下面三件事一定要注意，提前检查完毕之后就不会抓耳挠腮了（猜猜我为什么知道.jpg）：

1. 六处 `namespace` 必须逐字符一致、大小写完全相同。整个 OlivOS 生态都靠 `namespace` 认你的插件，`MyPlugin` 只要在下面任意一处写成 `myplugin` 或 `My_Plugin`，审核就会直接进行一个报错啊：
   - 本地插件目录名（例如 `MyPlugin/`）
   - 打包好的 OPK 文件名去掉 `.opk`（`MyPlugin.opk`）
   - `app.json` 里的 `namespace`
   - `olivos-plugin.json` 里的 `namespace`（以及 `release.asset_name` 里的 `MyPlugin.opk`）
   - 市场仓库里的目录名 `plugins/MyPlugin/`
   - `entry.json` 里的 `namespace`
2. `namespace` 本身有几条硬限制：
   - 必须是合法的 Python 标识符，也就是以英文字母或下划线开头，后面只能跟英文字母、数字、下划线，长度不超过 128。数字开头、带空格、带连字符 `-` 都不行。
   - 不能撞 Python 关键字，像 `class`、`import`、`def`、`return`、`global`、`lambda` 这类都得避开。
   - 不能用 Windows 保留设备名（`CON`、`PRN`、`AUX`、`NUL`、`COM1` 到 `COM9`、`LPT1` 到 `LPT9`，不区分大小写，起了这种名字在 Windows 上连目录都建不出来）。
   - 不能带中文或其他非 ASCII 字符。市场虽然为了极少数老插件留了历史兼容开关，不过新上架插件完全建议用纯英文。
3. `app.json` 必须是 **UTF-8 无 BOM 的严格 JSON**。
   严格 JSON 意味着不能写 `//` 或 `/* */` 注释，不能留尾逗号，数值里不能出现 `NaN` 或 `Infinity`。而 **UTF-8 无 BOM** 则是 Windows 上特别隐蔽的坑：有些编辑器，还有 Windows PowerShell 5.1 自带的 `Set-Content -Encoding UTF8` 和 `Out-File -Encoding UTF8`，保存文件时会在开头偷偷塞三个不可见字节 `EF BB BF`（也就是 BOM）。打开看长得跟正常文件一模一样，一跑校验就报错。用 VS Code 打开 `app.json`，扫一眼右下角状态栏，必须显示 `UTF-8`；如果写着 `UTF-8 with BOM`，点一下它，选「通过编码保存」→ `UTF-8`。想再确认一下，可以在终端跑一行 Python，看看开头字节是不是 `{`（十六进制 `7b`）：

```bash
python -c "raw = open('app.json', 'rb').read(3); print(raw.hex(), 'OK' if not raw.startswith(b'\xef\xbb\xbf') else 'HAS_BOM')"
```

输出 `OK` 才算没带 BOM。

---

### 五、写 `olivos-plugin.json`

`app.json` 是给 OlivOS 本体加载器读的，字段偏精简；市场网页上显示的分类、标签、开源协议、详细介绍和依赖声明，全都靠放在插件仓库根目录的 `olivos-plugin.json` 提供。

你可以在插件仓库网页点 `Add file` → `Create new file`，文件名填 `olivos-plugin.json`，也可以在本地写完再推上去。下面是一份完整的合法示例：

```json
{
  "$schema": "https://plugin.olivos.run/api/v1/feed/schemas/plugin-manifest.schema.json",
  "schema_version": 1,
  "namespace": "MyPlugin",
  "summary": "群聊与私聊关键词自动问候插件，支持自定义回复语与冷却时间",
  "description": "当群聊或私聊收到指定命令时自动回复自定义问候内容，内置基础频率限制，不依赖 OlivaDiceCore。",
  "category": "utility",
  "tags": ["工具", "问候", "olivos"],
  "license": "MIT",
  "homepage": "https://github.com/ExampleAuthor/MyPlugin",
  "repository": "https://github.com/ExampleAuthor/MyPlugin",
  "docs": "https://github.com/ExampleAuthor/MyPlugin#readme",
  "issues": "https://github.com/ExampleAuthor/MyPlugin/issues",
  "compatibility": {
    "min_olivos_svn": 190,
    "min_olivos_version": "0.11.0"
  },
  "dependencies": {
    "plugins": [],
    "optional_plugins": [],
    "conflicts": [],
    "python": [
      {
        "package": "requests"
      }
    ]
  },
  "release": {
    "asset_name": "MyPlugin.opk"
  }
}
```

#### 必填字段

- `schema_version`：固定填整数 `1`。
- `namespace`：和 `app.json` 逐字符保持一致。
- `summary`：一句话简介，长度必须在 **10 到 120 个字符**之间，且只能是单行纯文本，不能混进回车换行。
- `category`：插件分类，只能从下面这 9 个分类里挑一个：

| 分类              | 适用插件类型             |
| :-------------- | :----------------- |
| `core`          | 核心基础框架或底层扩展（如规则核心） |
| `trpg`          | 跑团、规则书、人物卡、车卡检定类   |
| `utility`       | 实用工具、查询、提醒、日常辅助    |
| `entertainment` | 娱乐互动、抽签、小游戏、整活     |
| `admin`         | 群管、审核、权限与风控        |
| `adapter`       | 平台适配器、消息桥接         |
| `protocol`      | 协议层扩展              |
| `webui`         | 偏向 WebUI 界面扩展或面板增强 |
| `other`         | 归不进上面任何一类的放这里      |

- `license`：开源协议的 SPDX 标识符，比如 `MIT`、`AGPL-3.0-only`、`Apache-2.0`、`GPL-3.0-or-later`；闭源免费分发写 `Proprietary`。字段里只允许英文字母、数字、点、加号和连字符，不能带空格。
- `repository`：你插件仓库的 `https://` 地址，必须是公开的 GitHub 仓库。
- `release.asset_name`：发 Release 时上传的安装包文件名，必须严格等于 `<namespace>.opk`（比如 `MyPlugin.opk`）。

#### 可选字段

- `$schema`：建议留着，VS Code 这类编辑器会根据这份 Schema 自动标出字段拼写或格式问题。
- `description`：详细说明，上限 8000 字符，没什么可展开的可以省略，或者写两三句。
- `tags`：标签数组，最多 8 个、不能重复。每个标签最长 24 字符，只允许小写英文字母、数字、中文和连字符 `-`，且不能以连字符开头（`my-tag` 可以，`MyTag` 带大写不行，`-tag` 也不行）。
- `homepage` / `docs` / `issues` / `forum_url`：主页、文档、问题反馈、论坛帖链接。全部只允许 `https://` 开头，没单独写文档页面直接指到仓库 `#readme` 就行，用不上的字段干脆删掉不写。
- `compatibility`：兼容声明，常用 `min_olivos_svn`（整数）和 `min_olivos_version`（字符串）。
- `dependencies`：依赖关系声明，分四块：
  - `plugins`：必需前置插件列表，每项是个对象，比如 `{"namespace": "OlivaDiceCore"}`，还可以附带 `min_svn`、`min_version`、`reason`。注意写在这里的必需前置插件必须已经在市场仓库登记过，不然依赖图检查会直接报错。
  - `optional_plugins`：可选联动插件列表，格式和上面一样，没装也不影响插件运行。
  - `conflicts`：冲突插件列表，每项必须包含 `namespace` 和 `reason`，例如 `{"namespace": "OtherPlugin", "reason": "共用相同命令前缀导致冲突"}`。
  - `python`：第三方 Python 库依赖声明，这一项挺重要，详细看下文。

#### `dependencies.python` 怎么填才不会被打回

OlivOS 打包版自带一套固定的 Python 运行环境，普通用户从市场装插件时，后台不会，也不能帮着跑 `pip install`。所以市场一期准入有一个硬规矩：**只允许使用 Python 标准库 + OlivOS 内置第三方库白名单**。

> 不过这是一期的规矩，以后随着 OlivOS 开发的进展，会有其他方法允许填非白名单的第三方库

完整白名单实时维护在市场仓库的 `config/runtime-packages.json` 里，以仓库里的最新文件为准。常见的内置白名单库大概有这些：

- 网络与通信：`requests`、`urllib3`、`certifi`、`requests-toolbelt`、`aiohttp`、`httpx`、`websocket-client`、`websockets`
- Web 与调度：`Flask`、`Werkzeug`、`gevent`、`APScheduler`、`pytz`、`tzlocal`、`tzdata`
- 图片与办公解析：`Pillow`（代码里写 `import PIL`）、`qrcode`、`lxml`、`pyyaml`（代码里写 `import yaml`）、`openpyxl`
- 系统与加密杂项：`psutil`、`pystray`、`cryptography`、`rsa`、`brotli`、`filetype`、`regex`、`rich`、`pywebview`

如果插件代码只用了 Python 标准库（比如 `json`、`os`、`re`、`datetime`、`sqlite3`、`urllib`），`dependencies.python` 留空数组 `[]` 就好，标准库不用往里写。

只要源码里 `import` 了白名单里的第三方库，CI 会用 Python `ast` 静态扫一遍包里的 `.py` 文件，把用到的库都写进 `dependencies.python` 最稳妥。数组里每项都必须是对象，最简写法是 `{"package": "requests"}`；遇到包名和代码里 `import` 名称不一样的情况（典型的比如 `Pillow` 对 `PIL`、`pyyaml` 对 `yaml`），补一个 `import_name` 字段，扫描器对上号就不会报警告：

```json
{
  "dependencies": {
    "python": [
      {
        "package": "requests"
      },
      {
        "package": "Pillow",
        "import_name": "PIL"
      }
    ]
  }
}
```

要是源码里用到了白名单之外的第三方库（比如 `numpy`、`pandas`、`playwright`），得看它是不是核心必选依赖：

- 如果是顶层直接 `import` 的必选依赖，一期 CI 会直接拒绝，写进 `dependencies.python` 也过不了，只能改用标准库或白名单里的库替代。
- 如果它只是可选功能，在源码里用 `try ... except ImportError:` 把它包起来，缺库时自动回退到基础功能，然后在 `dependencies.python` 里加上 `"optional": true`：

```json
{
  "package": "some_optional_lib",
  "optional": true,
  "reason": "用于可选的高级导出功能，未安装时自动回退为纯文本输出"
}
```

这样写的话，CI 只会打一条提示警告，不会卡住上架。

写完 `olivos-plugin.json` 后，交出去之前还需要核对几处细节：

- `summary` 别写得太短（比如「我的插件」只有 4 个字，凑不够 10 个字符），复制粘贴时也别带进换行符。
- 所有链接（`repository`、`homepage`、`docs`、`issues` 等）都必须是 `https://`，写成 `http://` 会报错。
- `license` 不能带空格，写 `"MIT License"` 或 `"Apache 2.0"` 都会挂，按 SPDX 写成 `"MIT"` 或 `"Apache-2.0"`。
- 别往里面塞未定义的字段。这份 Schema 开了 `additionalProperties: false`，像 `name`、`author`、`version`、`svn` 市场会自动从 `.opk` 里的 `app.json` 读取，把它们抄进 `olivos-plugin.json` 反而过不了校验。
- 文件位置要和后面的配置对得上：单插件仓库放根目录；如果放进了子目录，后面 `entry.json` 里的 `manifest_path` 要同步改成实际路径，不然 CI 去根目录找会扑空。

---

### 六、打包 `.opk`

打包 `.opk` 是整套操作里最容易出错的地方。**`.opk` 就是改了后缀名的 `.zip`，里面必须平铺，打开压缩包第一层就得看见 `app.json` 和 `main.py`，不能再套一层外框文件夹。**

看一眼正确结构和套娃结构的区别：

```text
正确（平铺结构，直接过审）：
MyPlugin.opk
├── app.json
├── __init__.py
├── main.py
└── assets/
    └── bg.png

错误（套娃结构，直接打回）：
MyPlugin.opk
└── MyPlugin/          <-- 多了这一层外框，不行！
    ├── app.json
    ├── __init__.py
    └── main.py
```

除了禁止套娃，OPK 安全扫描器还会一并查下面几类问题：

- 缓存和杂项文件：`.git/`、`__pycache__/`、`*.pyc`、`.pytest_cache/`、`.DS_Store` 打包前先清掉，更不要把旧 `.opk` 或 `.zip` 混进包里，**嵌套 ZIP/OPK 会被直接拦截**。
- 畸形或高风险成员：符号链接（symlink）、加密压缩成员、路径穿越（`../`）、成员路径里带反斜杠 `\`、同一目录下出现仅大小写不同的同名文件（比如同时放着 `Config.json` 和 `config.json`）。
- 体积限制：单个 `.opk` 文件不能超过 **100 MiB**。
- 二进制与脚本告警：包里一旦出现 `.exe`、`.dll`、`.pyd`、`.bat`、`.ps1` 这类文件，CI 会给出告警，用户通过市场安装时也会弹二次确认。没有硬需求别往插件里塞可执行文件。

#### 如何打包 opk

Windows 用资源管理器打包：

1. 先把资源管理器的文件扩展名显示打开。Win11 点顶部「查看」→「显示」→ 勾选「文件扩展名」；Win10 点「查看」选项卡 → 勾选「文件扩展名」。不勾这一项，后面改后缀非常容易出错！
2. 双击进入你的插件文件夹，确认地址栏已经进了 `MyPlugin` 内部。把 `__pycache__`、`.git`、`.pytest_cache` 和旧压缩包清干净（稳妥起见单独复制一份干净目录出来打，别误删了本地 `.git` 仓库）。
3. 按 `Ctrl + A` 全选里面的文件和子目录，确保 `app.json`、`main.py`、`__init__.py` 都在选区里。
4. 在选中文件上右键：Win11 点「压缩为 ZIP 文件」，Win10 点「发送到」→「压缩(zipped)文件夹」。
5. 把打出来的压缩包重命名为 `MyPlugin.opk`，系统弹窗提示「如果改变文件扩展名，可能会导致文件不可用」时点「是」。

嫌排查麻烦，可以换下面两种方式：

- 用 7-Zip：进入干净插件目录，全选里面的文件和子目录，右键 `7-Zip` → `添加到压缩包...`，**压缩格式务必改成 `zip`**（它默认经常是 `7z`），压缩文件名直接填 `MyPlugin.opk`，点确定。
- 用 Python 打包脚本：后文第二部分会提到现成的 `package_opk.py`，跨平台且自动保证路径全用正斜杠 `/`。

Mac 用户基本上是一样的，在此便不多说了

**至于 Linux 用户…… 我相信也没必要看这个了吧（笑）**

#### 打完包先验一遍

压缩包打完别急着传，在 `.opk` 所在目录敲一行 Python 自带命令看清内部结构：

```bash
python -m zipfile -l MyPlugin.opk
```

扫一眼列表确认三件事：

1. 第一层直接就是 `app.json`、`main.py`、`__init__.py`，前面没有 `MyPlugin/` 前缀。
2. 子目录路径全是正斜杠（比如 `assets/bg.png`），没有反斜杠 `\`。
3. 列表里没有 `__pycache__`、`.git`、旧 `.opk` 或旧 `.zip`。

有空再把它拖进空文件夹解压一眼，确认 `app.json` 和代码都在，包就能拿去发版了。

如果出问题了**基本上就是这五种情况之一了，可以自行进行排查**：

- Windows 没开扩展名显示，看着叫 `MyPlugin.opk`，实际全名叫 `MyPlugin.opk.zip`（终端里敲 `dir` 或 `Get-ChildItem` 一眼就能揪出来）。
- 站在目录外面右键压缩了整个文件夹，压成套娃包 `MyPlugin/app.json`，CI 报错找不到根目录 `app.json`。
- 把 `__pycache__` 甚至 `.git` 一并压了进去，体积暴涨不说，还可能把本地测试脏数据甚至敏感配置发到网上。
- 文件名大小写没对齐，`namespace` 是 `MyPlugin` 却打成了 `myplugin.opk`，触发文件名不匹配。
- 用 WinRAR 压了 `.rar` 或用 7-Zip 压了 `.7z`，再强行把后缀改成 `.opk`。`.opk` 内核必须是标准 ZIP，换别的格式连解压都解不开。

---

### 七、去插件仓库发一个 Release

安装包验过以后，把它挂到你插件仓库的 Release 上，让市场能拿到公开直链：

1. 先确认前面写好的 `olivos-plugin.json` 和最新代码都已经推到插件仓库的 `main` 分支了。
2. 打开插件仓库主页，在右侧边栏点 `Releases`。之前没发过版点 `Create a new release`，发过的话点右上角 `Draft a new release`。
3. 点左上角 `Choose a tag` 下拉框，输版本号标签（推荐格式 `v1.0.0`），然后点下面弹出来的 `Create new tag: v1.0.0 on publish`。
4. 旁边的 `Target` 保持默认 `main`。
5. `Release title` 填个直观的标题，比如 `v1.0.0 首次发布`；下面正文框写本次更新内容。
6. 往下滚到附件区（框里写着 `Attach binaries by dropping them here or selecting them`），把刚验过的 `MyPlugin.opk` 拖进去，等进度条走完、文件名稳稳出现在列表里。
7. 拉到最底下，确认**不要**勾选 `Set as a pre-release`（除非你要发 `beta` 测试版），点绿色的 `Publish release`，别误点旁边灰色的 `Save draft`。

发布完成后，右键页面上刚挂上去的 `MyPlugin.opk` 复制链接地址，正常情况下长这样：

```text
https://github.com/你的用户名/MyPlugin/releases/download/v1.0.0/MyPlugin.opk
```

不少人第一次用 GitHub 会把 Releases 页面和 Tags 页面混为一谈。Git Tag 只是贴在某次提交上的书签，不能挂载安装包；Release 才是基于 Tag 建出来的正式发布页，`.opk` 资产（Asset）必须传到 Release 底下。本地只推了 `git tag` 没在网页发 Release，上面那个 `/releases/download/...` 链接是根本不存在的。

发 Release 时还容易踩四个小坑。附件传上去后别改名字，原名必须严格等于 `<namespace>.opk`（比如 `MyPlugin.opk`），改成 `MyPlugin-v1.0.0.opk` CI 就会报错；市场只要裸 `.opk`，不要把论坛那套 `.opk.zip` 传上来。点发布按钮时看清别按成 `Save draft`，草稿 Release 只有登录你自己的账号才看得见，市场 CI 匿名访问就是 404。另外，网页上显示的文件大小比如 `14.2 KB` 是四舍五入的约数，下一节 `entry.json` 要的是精确到个位数的字节整数，别抄成这种网页上的小数了。

---

### 八、在市场仓库 Fork 里写 `entry.json`

插件仓库已经准备完全了，接着去官方市场仓库登记条目。

#### 计算最终 OPK 的 `sha256` 和 `size`

市场靠这两个值校验文件有没有被改过，**必须对你最终传上 Release 的那一份 `.opk` 重新计算**。哪怕代码一个字没动，只要重新打了一次包，ZIP 里的时间戳变了，SHA-256 就会整串变掉。

按你当前的系统，在 `.opk` 所在目录跑对应命令：

**Windows（用PowerShell，最省事）：**

```powershell
(Get-FileHash .\MyPlugin.opk -Algorithm SHA256).Hash.ToLower()
(Get-Item .\MyPlugin.opk).Length
```

> 单独跑 `Get-FileHash .\MyPlugin.opk -Algorithm SHA256` 时，PowerShell 默认吐出来的是大写十六进制，但市场 Schema 强制要求 64 位小写，所以上面拼了 `.Hash.ToLower()`。

**Windows（传统 CMD 备用）：**

```cmd
certutil -hashfile MyPlugin.opk SHA256
```

（CMD 吐出来的哈希带大写字母或空格的话，记得全部转成纯小写并删掉空格；看精确字节数可以在资源管理器右键文件点「属性」，看「大小」后面括号里那个纯数字字节数，别看成「占用空间」。）

**macOS：**

```bash
shasum -a 256 MyPlugin.opk
stat -f%z MyPlugin.opk
```

**Linux：**

```bash
sha256sum MyPlugin.opk
stat -c %s MyPlugin.opk
```

**AI（好吧这个其实也省事）**

```text
请告诉我 `MyPlugin.opk` 这个文件的 64 位全小写 SHA256 是多少，精确到字节 byte 的大小 size 是多少。
```

> 仅限本机 AI，网络 AI 很容易给你编一个出来

如果不确定本地这份文件是不是和刚才传上 GitHub Release 的一模一样，还可以用浏览器打开 GitHub Release API `https://api.github.com/repos/你的用户名/MyPlugin/releases/tags/v1.0.0`，在返回的 JSON 里核对对应资产的 `size`（以及接口如有返回时的 `digest`）。

#### Fork 市场仓库并创建 `plugins/<namespace>/entry.json`

1. 打开市场源仓库：`https://github.com/OlivOS-Team/OlivOSPluginHub`。
2. 点右上角 `Fork` → 在跳转页点 `Create fork`。等几秒，GitHub 就会把市场仓库复刻一份到你账号名下，此时地址栏变成 `https://github.com/你的用户名/OlivOSPluginHub`。
3. 在你自己这份 Fork 里，点文件列表右上角的 `Add file` → `Create new file`。
4. 在顶部 `Name your file...` 输入框里直接敲：
   `plugins/MyPlugin/entry.json`
   敲出斜杠 `/` 后网页会自动把它拆成目录层级。核对一下 `MyPlugin` 的拼写和大小写，必须跟 `namespace` 一字不差。
5. 在编辑框里填入你的 `entry.json`。下面是完整的合法示例，实操时把 `ExampleAuthor`、`MyPlugin`、`size`、`sha256` 等都换成你自己的真实值：

```json
{
  "$schema": "../../schemas/registry-entry.schema.json",
  "schema_version": 1,
  "namespace": "MyPlugin",
  "repository": "https://github.com/ExampleAuthor/MyPlugin",
  "manifest_path": "olivos-plugin.json",
  "manifest_ref": "v1.0.0",
  "trust_tier": "community",
  "sync_policy": "pinned",
  "status": "active",
  "default_channel": "stable",
  "releases": [
    {
      "channel": "stable",
      "tag": "v1.0.0",
      "version": "1.0.0",
      "svn": 1,
      "asset_name": "MyPlugin.opk",
      "download_url": "https://github.com/ExampleAuthor/MyPlugin/releases/download/v1.0.0/MyPlugin.opk",
      "size": 12345,
      "sha256": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
      "changelog": "初始版本"
    }
  ],
  "override": {
    "direct_mirrors": []
  },
  "review_note": ""
}
```

#### `entry.json` 字段说明

- `$schema`：固定写 `"../../schemas/registry-entry.schema.json"`，别把相对路径层级写错。
- `schema_version`：固定填 `1`。
- `namespace`：和所在目录名 `plugins/<namespace>/` 逐字符相同。
- `repository`：你插件的 GitHub 公开仓库地址（`https://github.com/<owner>/<repo>`）。
- `manifest_path`：插件仓库里 `olivos-plugin.json` 的相对路径。放仓库根目录就写 `"olivos-plugin.json"`，多插件仓库填实际路径，比如 `"plugins/MyPlugin/olivos-plugin.json"`。
- `manifest_ref`：拉取 `olivos-plugin.json` 时锁定的版本引用，**填本次 Release 的 tag（如 `"v1.0.0"`）或对应 commit SHA，不要填 `"main"`**。社区插件走 `pinned`（锁定）模式，如果写了 `main`，你往后往默认分支推一次新提交，市场拉到的清单就跟审核时的版本对不上了，审核看到写 `main` 很可能就会打回来让你重新改。
- `trust_tier`：社区作者一律填 `"community"`。`"official"` 和 `"verified"` 由市场维护者评定，自己填上去不仅拿不到徽章，还会被打回。
- `sync_policy`：社区投稿一律填 `"pinned"`。`"auto_release"` 自动跟踪只开放给官方或受信任仓库。
- `status`：正常上架填 `"active"`。
- `default_channel`：默认渠道填 `"stable"`（如果你还发测试版，可在对应 release 里把 `channel` 设为 `"beta"`）。
- `releases`：版本发布数组，**至少 1 条、最新版本排在最前面（倒序排列）、最多 20 条**。每条里面的字段要求如下：
  - `channel`（必填）：`"stable"` 或 `"beta"`。
  - `tag`（必填）：对应 GitHub Release tag，比如 `"v1.0.0"`，数组里不能重复。
  - `version`（必填）：必须和 `.opk` 里 `app.json` 的 `version` 完全一致。
  - `svn`（必填）：非负整数，必须和 `.opk` 里 `app.json` 的 `svn` 完全一致。
  - `asset_name`（必填）：必须严格等于 `<namespace>.opk`。
  - `download_url`（必填）：必须 `https://` 开头，格式为 `https://github.com/<owner>/<repo>/releases/download/<tag>/<namespace>.opk`。
  - `sha256`（必填）：64 位**小写**十六进制字符串，对应最终上传的 `.opk`。
  - `size`（可选，建议填上）：精确字节数，纯整数，不要加引号也不要带单位。
  - `published_at`（可选）：ISO 8601 UTC 发布时间，比如 `"2026-12-23T12:00:00Z"`。
  - `changelog`（可选）：本次更新日志，纯文本，上限 4000 字符。
- `override.direct_mirrors`：留空数组 `[]`。
- `review_note`：留空字符串 `""`，给维护者记审核备注用。

确认没填错后点右上角 `Commit changes...`，写句说明（如 `Add MyPlugin entry.json`），提交到你自己 fork 的 `main` 分支。

填这份文件时，有几类低级失误特别容易混进去：

- 目录名大小写写歪，`namespace` 是 `MyPlugin` 却建成了 `plugins/myplugin/entry.json`。
- 偷懒删掉或拼错了第一行 `$schema`。
- 发了多个版本时把新版放到了 `releases` 末尾，没排在下标 `0`（最上面）。
- 从聊天记录里粘了半小时前旧包的 `sha256`，或者贴了 PowerShell 默认吐出来的大写哈希。
- 把 `size` 写成了 `"12 KB"` 或带引号的 `"12345"`，忘了它必须是纯整数 `12345`。
- 把 `.opk` 安装包也传进了 `OlivOSPluginHub`。市场仓库里只放 `entry.json`，不要往里传 `.opk`。

---

### 九、提 PR 前先在本地跑一遍自检

直接盲提 PR 等 CI 跑红了再改也不是不行，但来回补提交既耽误工夫又容易把自己搞得头晕眼花，不过有一点很不错，市场仓库自带一套校验脚本，**本地跑的和 GitHub PR 上 CI 跑的是完全同一套检查**，本地跑通了，PR 上的机器检查按理来说就能一次过。

这套脚本基本是随装随跑：**Python 3.10 及以上，全套纯标准库，不用 `pip install` 任何第三方依赖。**

#### 1. 把市场仓库拉到本地

装了 Git 就直接克隆你自己的 fork（里面已经带着刚建好的 `entry.json`）：

```bash
git clone https://github.com/你的用户名/OlivOSPluginHub.git
cd OlivOSPluginHub
```

没装 Git 也能用 GitHub Desktop 拉，或者在自己 fork 主页点 `Code` → `Download ZIP` 解压出来，在仓库根目录开终端（Windows 在文件夹空白处按住 `Shift` 右键选「在终端中打开」）。如果下的是官方仓库 ZIP，自己把 `entry.json` 放进 `plugins/MyPlugin/entry.json` 就行。

#### 2. 跑验证脚本

在市场仓库**根目录**执行：

```bash
python scripts/validate_entry.py plugins/MyPlugin/entry.json
```

Windows 上敲 `python` 报错、或者默认 `python` 指向旧版本的话，换 Python 启动器指定版本（按本机实际装的版本改，比如 `3.11` 或 `3.12`）：

```powershell
py -3.12 scripts/validate_entry.py plugins/MyPlugin/entry.json
```

脚本会联网去拉你插件仓库的 `olivos-plugin.json`，再把 Release 里的 `.opk` 下下来，把 Schema、SHA-256、体积、OPK 结构、BOM、代码 AST 导入白名单、依赖图一口气全查一遍。

看到下面这种输出就没问题了：

```text
OK [MyPlugin] plugins/MyPlugin/entry.json
  AUDIT: sha256=e3b0c442... size=12345 binaries=0 clues=0
共校验 1 个条目，错误 0 个
```

要是冒出 `FAIL` 和 `ERROR:`，照着报错行改完重跑，直到变成 `错误 0 个`。有 `WARN:`（警告）也扫一眼，像漏声明白名单内置库这种，一并补上就行。

自然——也有最简单的 AI 大人排查法

```text
请跑一下 `scripts/validate_entry.py` 这个脚本，帮忙排查一下是否能正确拉取插件，如果有错误就告诉我是什么。
```

> 这个也是仅限本机 AI，网络 AI 做不了这个

#### 3. 两个排查参数

- 想看完整的机器可读报告（包括导入分析结果和安全线索详情），加 `--json`：
  ```bash
  python scripts/validate_entry.py --json plugins/MyPlugin/entry.json
  ```
- 网络抽风下不动 `.opk`、想先验文本格式时，加 `--skip-asset` 跳过下载安装包，先查 `entry.json`、`olivos-plugin.json` 和依赖图有没有毛病：
  ```bash
  python scripts/validate_entry.py --skip-asset plugins/MyPlugin/entry.json
  ```
  `--skip-asset` 只拿来临时排错，正式提 PR 之前还是得完整跑一次不带参数的检查。

---

### 十、正式提交 Pull Request 并等待上架

本地检查全绿后，就可以开 PR 了：

1. 打开你名下的市场仓库 Fork：`https://github.com/你的用户名/OlivOSPluginHub`。
2. 页面上方会出现一行提示 `This branch is 1 commit ahead of OlivOS-Team/OlivOSPluginHub:main`，点旁边的 `Contribute` → `Open pull request`（有时顶部也会直接冒出绿色按钮 `Compare & pull request`，点哪个都一样）。
3. 进到新建 PR 页面，核对一下顶部的四个下拉框：
   - 左边 `base repository`：`OlivOS-Team/OlivOSPluginHub`
   - 左边 `base`：`main`
   - 右边 `head repository`：`你的用户名/OlivOSPluginHub`
   - 右边 `compare`：`main`（如果专门开了分支，就选那个分支）
4. 往下拉一点点开 `Files changed`，确认改动清单里**只有** `plugins/MyPlugin/entry.json` 这一个新增文件，没混进多余文件。
5. 填 PR 标题，直白写清就行，比如 `Add MyPlugin to plugin market`。正文可以顺带交代两句插件用途，说明本地已经跑过 `validate_entry.py`。
6. 点绿色按钮 `Create pull request`。

#### 提完 PR 之后会发生什么

1. 自动检查（Checks）：PR 建完几秒就会触发 `PR Check` 工作流，核心检查项叫 `validate`。等一两分钟看到 `validate` 旁边亮绿色对勾，说明自动校验通过。仓库如果开了 AI 审阅开关，评论区还可能会出现一个机器人账号贴出来的只读初审报告，那是给维护者看的。
2. 人工审核与合并：自动检查过完，等市场维护者人工进行合并（Merge）。一般来说，普通提交者是没有上游仓库的合并权限的，页面上看不到或者点不动 Merge 按钮很正常。如果维护者留言要求改点东西，**千万别关掉 PR 重开一个**，那样讨论记录会断掉、维护者还得重头看一遍；直接回你自己 fork 的同一个分支改完 `entry.json` 提交，现有 PR 会自动同步改动并重跑检查。
3. 验证上线：合并以后，仓库会自动触发索引重建和发布，就算偶尔碰到同步延迟，每天北京时间 **04:00** 还有一次定时刷新兜底。等构建跑完，浏览器打开详情接口看一眼：
   ```text
   https://plugin.olivos.run/api/v1/feed/plugins/<namespace>.json
   ```
   把 `<namespace>` 换成你插件的实际名字（注意大小写）。能刷出包含你插件信息的 JSON，或者在 `https://plugin.olivos.run/`（备用站 `https://plugins.olivos.run/`）能搜到插件，就已经正式上架了。

提 PR 时被维护者打回的常见原因之一，就是改动里夹带了无关文件，比如把 `.opk`、本地临时文件或别人插件目录的误操作一块提交了上来。发之前盯一眼 `Files changed`，确认只有自己的 `entry.json` 就能避开。

---

### 十一、后续怎么更新插件版本

以后修 Bug 或加新功能要发新版，流程比第一次短得多，照下面五步走：

1. **同时调大 `app.json` 里的 `version` 和 `svn`**：
   比如上一版是 `"version": "1.0.0"`、`"svn": 1`，新版就改成 `"version": "1.1.0"`、`"svn": 2`。
   OlivOS 插件市场客户端判断用户本地需不需要更新，**只按 `svn` 数值有没有变大来算**。很多人把 `version` 从 `1.0.0` 改成 `2.0.0`，唯独忘了给 `svn` 加 1，结果新版合并上去了，用户客户端死活不提示更新。
2. **改完代码重新打包 `.opk`**：一样平铺打包，用 `python -m zipfile -l MyPlugin.opk` 查一遍内部路径。
3. **在插件仓库发新 Release**：
   每次发版都建议开一个**新的 tag**（比如 `v1.1.0`），把新版 `MyPlugin.opk` 传上去。别图省事去旧 tag 里删掉旧附件覆盖新包：原地覆盖的瞬间，市场里现有 `entry.json` 记的旧 `sha256` 和 `size` 会立刻对不上，在你的新 PR 合并之前，用户从市场下载会直接校验失败。非覆盖不可的话，改完必须马上重算 `sha256` 和 `size` 去更新 `entry.json`。
4. **更新市场仓库里的 `plugins/<namespace>/entry.json`**：
   先把自己 fork 同步到上游最新 `main`（在自己 fork 主页点 `Sync fork` → `Update branch`），省得撞合并冲突。接着把 `manifest_ref` 改成新 tag（如 `"v1.1.0"`），再往 `releases` 数组的**最顶部**插一条新版本对象，历史版本留着即可。`releases` 数组上限是 **20 条**，发到第 21 个版本时把最底下最老那条删掉就行。
5. **本地跑一遍 `validate_entry.py`，再提一个 PR**：标题写 `更新 MyPlugin 插件为版本 v1.1.0`，或者类似的其他标题也可以。

---

### 十二、常见错误速查表

CI 报红时，90% 的问题都能在这张表里按报错关键词找到原因和改法：

| 报错 / 现象 | 实际原因 | 修法 |
| :--- | :--- | :--- |
| `OPK SHA-256 与声明不一致` / `体积与声明不一致` | 算完哈希后又重打过包；填了大写 SHA-256；抄了 GitHub 网页显示的大约 KB 数；或者原地替换了旧 tag 附件 | 对最终传上 Release 的那份 `.opk` 重新算 64 位小写 SHA-256 和精确字节整数，更新 `entry.json` |
| `namespace 与所在目录名 / manifest / app.json 不一致` | 六处 `namespace` 中有某处拼错或大小写没对齐（如目录是 `myplugin`，代码里是 `MyPlugin`） | 逐字核对目录名、OPK 文件名、`app.json`、`olivos-plugin.json`、`plugins/<namespace>/`、`entry.json` 六处完全一致 |
| `OPK 缺少根目录 app.json` 或 `缺少 main.py` | 站在目录外右键压了整个插件文件夹（套娃包），第一层是 `MyPlugin/app.json` 而非 `app.json` | 点进插件目录全选内部文件再压缩，用 `python -m zipfile -l MyPlugin.opk` 确认第一层直接出现 `app.json` 和 `main.py` |
| `ZIP 成员名包含反斜杠` 或 `不允许套娃/嵌套 ZIP` | Windows PowerShell 旧版 `Compress-Archive` 把反斜杠 `\` 写进了 ZIP 路径；或包里混进了旧 `.opk` / `.zip` | 清掉旧包，换 7-Zip（选 `zip` 格式）或后文的 `package_opk.py` 重打 |
| `app.json 含 UTF-8 BOM` 或 `非严格 JSON` | 编辑器或 PowerShell 保存 `app.json` 时写入了 UTF-8 BOM；或 JSON 里写了注释、尾逗号、`NaN`/`Infinity` | 用 VS Code 将 `app.json` 转存为「UTF-8（无 BOM）」，删掉注释和尾逗号，跑 `python -m json.tool app.json` 验通 |
| `存在未列入内置白名单的必需三方库导入` | 代码顶层 `import` 了不在 `config/runtime-packages.json` 里的第三方库 | 改用 Python 标准库或白名单内置库；若为非核心功能，用 `try ... except ImportError:` 包住并在 `dependencies.python` 标 `"optional": true` |
| `第三方库导入 xxx 未在 dependencies.python 中声明`（告警） | 代码用了白名单内的内置库，但没填进 `olivos-plugin.json` 的 `dependencies.python`，或包名与导入名不同（如 `Pillow` 与 `PIL`） | 在 `dependencies.python` 补上 `{"package": "..."}`；包名与导入名不同时顺带写上 `"import_name"` |
| `必需前置插件 xxx 未在市场仓库中登记` / `检测到循环依赖` | `dependencies.plugins` 里写的插件还没上架市场、拼错了 `namespace`，或两个插件互相把对方填成了必需前置 | 核对前置插件在市场仓库里的真实 `namespace`；未上架插件不能写进必需前置；解开循环依赖 |
| `manifest schema: summary` 校验失败 | `summary` 少于 10 个字符、超过 120 个字符，或文本里混进了换行符 | 改成 10 到 120 字符的单行纯文本 |
| `repository / download_url / homepage 非法` | 链接写了 `http://`，或含空格，或 `repository` 填了 Gitee/GitLab/自建仓库 | 全部改用 `https://`，插件仓库必须托管在公开的 GitHub 仓库 |
| 审核打回要求修改 `manifest_ref` | 社区 `pinned` 条目把 `manifest_ref` 写成了 `main` 这类浮动分支名 | 改成对应 Release 的固定 tag（如 `v1.0.0`）或具体 commit SHA |
| `entry.json` 根本没触发条目校验，或提示路径不对 | 文件没放在 `plugins/<namespace>/entry.json`（比如直接丢仓库根目录，或拼成 `plugin/` 漏了 `s`） | 把文件移到正确的 `plugins/<namespace>/entry.json` 路径下 |
| `下载 OPK 失败`（HTTP 404） | 插件仓库是私有的；Release 存成了草稿（Draft）；或附件名不是 `<namespace>.opk`（比如多套了 `.zip`） | 把仓库改 `Public`、点 `Publish release` 正式发布、确认附件原名等于 `<namespace>.opk` |
| PR 审核要求清理无关改动 | PR 里把 `.opk` 安装包传进了市场仓库，或改动了别人插件的文件 / 仓库脚本 | 回自己 fork 删掉多余文件并还原无关改动，确保 `Files changed` 里只有你的 `entry.json` |
| 新版合并上线了，但用户客户端不提示更新 | 升版本时只改了 `app.json` 里的 `version`，忘了把 `svn` 整数加 1 | `app.json` 和 `entry.json` 里的 `svn` 同步递增，重新打包发版并更新条目 |

---

## 第二部分：我看不懂！太麻烦了！AI 大人救救我！

每次发版都要核对一堆字段、手算哈希、提防大小写写歪确实太麻烦，太磨人了——那么你可以把活交给 AI 大人。市场的所有校验规矩都写在了 `OlivOSPluginHub` 的 `README.md`、`schemas/` 目录和 `scripts/validate_entry.py` 里，没有藏着掖着的暗门。你只要把**你的插件仓库地址**和**市场仓库地址 `https://github.com/OlivOS-Team/OlivOSPluginHub`** 一起扔给 AI，让它先通读最新规则再动手，脏活累活它都能照着现行标准替你干完。

唯一要注意的是，别光丢一句「帮我写个 OlivOS 市场配置文件」就完事。不让它先去读仓库里的最新 Schema 和校验脚本，它八成会凭旧印象瞎编字段，最后改错那只能是一个头比两个大。

### 一、按手头工具选路线

#### 路线 A：能直接操作本机的 AI 客户端（我甚至强烈推荐你这么做）

如果你平时用的是 **Claude Code、Codex、Antigravity、WorkBuddy、omp、Grok Build、DeepSeek Harness、OpenCode 等** 这类可以直接读本地目录、跑终端命令的 AI 工具，基本能做到半自动甚至一条龙：翻你的插件源码、去掉 `app.json` 里的 BOM、生成 `olivos-plugin.json`、打包并算哈希、克隆市场仓库跑 `validate_entry.py`，甚至调 `gh` 命令行直接把 PR 开出来。

用这类客户端的话，建议装一下专用技能包 **`olivos-plugin-developer`**（仓库地址：`https://github.com/Desom-fu/OlivOS-Plugin-Skill`，论坛说明帖 `#917`）。里面收了 OlivOS 官方文档快照、官方原生 / 轻量 / 规则三套现成插件模板，还附带打包脚本 `scripts/package_opk.py`。装好之后不管写完新插件还是日常发版，敲一行命令就能打包：

```bash
python scripts/package_opk.py <你的插件目录> -o dist --sha256
```

它会自动检查 `app.json` 无 BOM、`namespace` 和目录名一致、排除 `.git` 和 `__pycache__`、生成平铺且全正斜杠路径的标准 `.opk`，同时把 `.sha256` 校验文件也一并吐出来，比手工在资源管理器里压 ZIP 简单且省心一万倍。

#### 路线 B：纯网页 AI（ChatGPT / Claude / Gemini / DeepSeek 网页版等）

没装命令行工具也行，打开任意支持联网读网页的网页版 AI（记得先开联网开关），把下面第二节的提示词贴进去。让它读完两个仓库的 README 和 Schema，把完整的 `olivos-plugin.json`、`entry.json` 文件内容，加上本地打包、算哈希、自检、提 PR 的命令一步步列出来，你复制粘贴照着执行就行。

---

### 二、可直接复制的上架提示词

把代码块里的 `<你的用户名>`、`<插件仓库>`、`<Namespace>`、`<发布标签，如 v1.0.0>` 替换成你的实际信息，整段粘给 AI：

```text
请帮我把我的 OlivOS 插件上架到 OlivOS 官方插件市场。

相关仓库地址：
- 我的插件仓库：https://github.com/<你的用户名>/<插件仓库>
- 插件市场仓库：https://github.com/OlivOS-Team/OlivOSPluginHub
- 插件 Namespace：<Namespace>
- 计划发布的 Release Tag：<发布标签，如 v1.0.0>

请严格按以下步骤执行，禁止凭记忆编造任何字段或命令：
1. 先阅读两个仓库的 README.md，以及市场仓库的：
   - schemas/plugin-manifest.schema.json
   - schemas/registry-entry.schema.json
   - config/runtime-packages.json
   - scripts/validate_entry.py
   - plugins/ 目录下 2 到 3 个现有的 entry.json 示例
2. 检查我插件的 app.json：确认是 UTF-8 无 BOM 的严格 JSON，核对必填字段（namespace/name/author/version/svn/compatible_svn），确认 namespace 合法且与插件目录名逐字符一致；扫描插件 Python 源码里的第三方库 import，对照 runtime-packages.json 核查是否有未在白名单的必需依赖或漏声明项。
3. 为我的插件仓库生成合法的 olivos-plugin.json（如为多插件仓库请说明 manifest_path）。
4. 给出当前系统可直接复制执行的平铺 .opk 打包命令与校验命令（确认无外层套娃目录、无反斜杠路径、无 __pycache__/.git/旧压缩包），以及计算最终 .opk 精确字节大小（size）和 64 位小写 sha256 的命令。
5. 生成市场仓库用的 plugins/<Namespace>/entry.json：
   - 使用 trust_tier: "community"、sync_policy: "pinned"、status: "active"、default_channel: "stable"
   - manifest_ref 固定为本次 Release Tag（不要写 main）
   - releases 按发布倒序排列，版本号、svn、asset_name 与 app.json 完全一致
6. 如果你能操作本地终端：在本地克隆市场仓库并运行 `python scripts/validate_entry.py plugins/<Namespace>/entry.json`，把完整原始终端输出贴给我看，有报错请修复到 0 错误为止。
7. 最后只列出需要新增或修改的文件清单和建议的 PR 标题/正文；不要自动 merge，不要改动除我插件之外的任何文件。
```

---

### 三、让本机 AI 直接开 PR 的补充指令

用本机 AI 客户端、电脑上又装了 GitHub CLI（`gh`）的话，在上面那段提示词后面补上下面这几条授权和限制，它就能连 Fork、提交、开 PR 一块跑完：

```text
补充要求（自动提 PR 模式）：
- 允许你使用 gh CLI 为我的账号创建或同步 OlivOS-Team/OlivOSPluginHub 的 fork、提交改动并发起 Pull Request。
- 执行任何推送（git push）和开 PR（gh pr create）前，必须先 dry-run：把将要改动的文件路径、完整内容以及 git status / git diff 列给我确认后再继续。
- 硬性限制：
  1. 只在 fork 的 main 分支操作，严禁改动 main 以外的其他分支。
  2. 严禁碰市场仓库中除 plugins/<Namespace>/entry.json 以外的任何文件（绝不碰别人的插件条目，绝不提交 .opk 或临时文件）。
  3. 绝不要尝试合并 PR。
```

跑这套模式前，先自己在终端执行一次 `gh auth login` 完成登录授权。通过本机 `gh` 开出去的 PR 挂的是你自己的 GitHub 账号，出了问题维护者找的也是你，dry-run 让你确认文件改动那一关一定看仔细了再放行，别闭着眼睛一路回车。

---

### 四、还没写插件？让 AI 从零写完再上架

连插件代码都还没开工的话，给本机 AI 客户端装好前面说的 `olivos-plugin-developer` 技能，直接提需求就能起项目，比如：

```text
使用 olivos-plugin-developer 写一个 OlivOS 插件：群聊输入 .hello 回复你好，私聊也能用，不依赖 OlivaDiceCore
```

等它照着官方模板生成目录、你自己跑通功能并用 `scripts/package_opk.py` 打出干净的 `.opk` 后，直接把第二节那段上架提示词接着发给它，噗咚！写插件到发布一条龙！

---

### 五、点提交前要进行 8 项人工核对——AI 大人也会出错

AI 写 JSON 确实快，但它经常有两个问题：偷懒编造假数据，或者改完代码忘了重算哈希，嘴上还客客气气回复你「已全部验证通过」。AI 口头说通过不算数，你必须亲眼看到 `validate_entry.py` 的真实终端输出才算过关。

不管 AI 帮你干了多少，点确认之前一定要好好验证这 8 点：

1. `namespace` 六处一致：本地目录、`.opk` 文件名、`app.json`、`olivos-plugin.json`、市场目录 `plugins/<namespace>/`、`entry.json` 大小写逐字相同。
2. `summary` 长度与单行：字数落在 10 到 120 之间，中间没有换行符。
3. `sha256` 和 `size` 属于最终包：确认不是 AI 凭空捏造的 64 位假字符串，也不是改包前算出来的旧值。
4. 发新版时 `svn` 确实涨了：确认 `app.json` 和 `entry.json` 里的 `svn` 都比上一版大。
5. `dependencies.python` 没漏填：代码里用了 `requests`、`PIL` 这类白名单库时已经写进去，也没有藏着非白名单的必选库。
6. `manifest_ref` 锁死在 tag：确认写的是 `v1.0.0` 这种固定标签（或 commit SHA），别写成 `main`。
7. PR 只有那一个文件：没有夹带 `.opk`，没有改别人目录，没有改动无关的仓库配置。
8. 亲眼看到 `validate_entry.py` 输出 `OK` 且 `错误 0 个`：别只听 AI 转述结果，看它贴出来的原始终端日志。

---

## 第三部分：全自动 CI 模板（可选，新手先别折腾）

如果你的插件一年也就发一两次版，用前面手动流程或者让 AI 跑命令已经很快了，就没必要配下面这套 CI了。获取令牌、排权限报错需要投入的精力那可比你更新十次包还要多。这套工作流只适合高频更新、每次一发 Release 就想自动算哈希并开 PR 的作者。自然，做这件事情最简单的方法——~~AI 救我！~~

市场仓库自带了一套给插件作者复用的自动化工作流模板，具体细节若有更新以市场仓库 `templates/plugin-repo/README.md` 为准，大致分三步配：

1. 把市场仓库的 `templates/plugin-repo/.github/workflows/market-sync.yml` 复制到你自己插件仓库的 `.github/workflows/market-sync.yml`。
2. 在插件仓库进 `Settings` → `Secrets and variables` → `Actions` → `New repository secret`，新建名为 `MARKET_TOKEN` 的 Secret，值填你本人的 GitHub Personal Access Token（PAT）：
   - 经典 PAT（Classic）：勾选 `public_repo` 权限（按需访问私有仓时才是 `repo`，但上架市场的插件仓本身必须公开）。
   - 细粒度 PAT（Fine-grained）：授予你自己名下 `OlivOSPluginHub` fork 的 `Contents` 和 `Pull requests` 读写权限，并允许向上游 `OlivOS-Team/OlivOSPluginHub` 提交 PR。部分只授权了 fork 的 fine-grained PAT 跨仓开 PR 时容易撞 403 或 422，碰上不用硬磕，直接换经典 PAT 就好。
   - 不要用仓库自带的 `GITHUB_TOKEN`，它的权限锁死在当前仓库里，跨仓给 `OlivOSPluginHub` 开 PR 会直接失败。
3. 如果你的插件仓库平时本来就是靠 GitHub Actions 配合默认 `GITHUB_TOKEN` 自动发 Release 的，还得避开 GitHub 的一个隐蔽限制：为了防止工作流无限递归，**由默认 `GITHUB_TOKEN` 创建的 Release 不会触发其他工作流的 `release: published` 事件**。碰到这种情况，别干等 `market-sync.yml` 自动跑，直接把市场的可复用工作流接在你自己发布 job 后面：

```yaml
jobs:
  market-sync:
    needs: release
    uses: OlivOS-Team/OlivOSPluginHub/.github/workflows/author-market-sync.yml@main
    with:
      tag: ${{ needs.release.outputs.tag }}
      manifest_path: olivos-plugin.json
      # namespace: MyPlugin   # 多插件仓库才需要填这一行
    secrets:
      MARKET_TOKEN: ${{ secrets.MARKET_TOKEN }}
```

配完之后，先去插件仓库的 `Actions` 页面手动跑一次 `Sync plugin to OlivOS Plugin Market`，填上已经发布的 `tag` 并勾上 `dry_run`，看一遍预生成的 `entry.json` 对不对，没问题再让它正式开 PR。

---

## 插件自检清单

点 `Create pull request` 之前花三分钟过一遍，下面 11 项都勾上再提交：

- [ ] 插件仓库托管在 GitHub，且可见性为 `Public`（不是 `Private`）。
- [ ] `namespace` 是纯 ASCII 合法 Python 标识符，非关键字、非 Windows 保留名，且以下六处大小写逐字一致：本地目录名、`.opk` 文件名、`app.json`、`olivos-plugin.json`、`plugins/<namespace>/`、`entry.json`。
- [ ] `app.json` 为 UTF-8 无 BOM 的严格 JSON，6 个必填字段（`namespace`/`name`/`author`/`version`/`svn`/`compatible_svn`）齐全；发新版本时 `version` 和 `svn` 均已递增。
- [ ] `olivos-plugin.json` 放在正确路径，必填字段齐全，`summary` 为 10 到 120 字符单行纯文本，`license` 是无空格 SPDX 标识（或 `Proprietary`），所有外链均为 `https://`。
- [ ] 用到的 OlivOS 内置白名单库已声明进 `dependencies.python`，未使用未入白名单的必需第三方库；可选非白名单库已用 `try ... except ImportError:` 保护并标 `"optional": true`。
- [ ] `.opk` 为标准 ZIP 平铺结构（根目录直接含 `app.json` 和 `main.py`，无外层套娃文件夹、无反斜杠路径、无 `__pycache__`/`.git`/旧压缩包），体积不超过 100 MiB，且用 `python -m zipfile -l <namespace>.opk` 亲眼验过。
- [ ] 插件仓库已正式发布 Release（不是草稿），附件原名为裸 `<namespace>.opk`（不是 `.opk.zip`）。
- [ ] `entry.json` 中 `trust_tier` 为 `community`、`sync_policy` 为 `pinned`、`status` 为 `active`、`manifest_ref` 固定为本次 Release tag 或 commit SHA（不是 `main`）、`releases` 倒序排列且总数不超过 20 条。
- [ ] `sha256`（64 位小写）与 `size`（精确字节整数）是对最终上传到 Release 的那份 `.opk` 重新算出来的。
- [ ] 已在市场仓库根目录亲自跑过 `python scripts/validate_entry.py plugins/<namespace>/entry.json` 且输出 `OK`、错误 0 个。
- [ ] PR 的 `Files changed` 里只有 `plugins/<namespace>/entry.json` 这一个文件，没有夹带 `.opk` 或其他无关改动。
