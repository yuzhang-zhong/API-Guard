<div align="center">

# API Guard

**把密钥留在系统钥匙串，只在运行程序时递给它。**

**简体中文** · [English](README.en.md)

[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776AB)](api-guardian/scripts/api_guard.py)

[快速开始](#快速开始) · [日常用法](#日常用法) · [安全边界](#安全边界) · [Agent Skill](skills/api-guardian/SKILL.md)

</div>

日常写代码时，API Key 很容易顺手写进项目目录的 `.env` 文件、笔记或者终端历史里。只要明文密钥躺在仓库里，不管是人手误提交，还是 Claude Code、Codex、Cursor、GitHub Copilot 这类 AI 编程助手在扫描项目时顺手带进上下文，都可能直接外泄。想要防 AI 编程助手误读 `.env` 密钥，最直接的办法就是不让明文落盘。

API Guard 提供零依赖 Python 工具与配套 Agent Skill：给每条 API Key 起一个容易记的名字（比如 `openai` 或 `stripe-test`），存进系统钥匙串、Windows 凭据管理器或 Linux Secret Service。平时查询只返回脱敏预览，真正需要调接口时，再在启动目标命令的那一刻把密钥注入子进程的环境变量里，不写明文文件。

<a href="docs/credential-flow.svg"><img src="docs/credential-flow.svg" width="610" alt="API Guard 凭据流向示意：隐藏输入进入操作系统密钥库，经 run 注入受信任子进程的环境变量" /></a>

> [!IMPORTANT]
> 本工具没有明文文件降级方案。开始前请先确认系统自带的密钥库处于可用状态，并读一遍下方的[安全边界](#安全边界)。

[如何只给一条命令传入 API 密钥，项目里不留 .env？](https://yuzhang-zhong.github.io/API-Guard/zh/) 示例只验证子进程能否读到变量，全程无需打印密钥。

[怎样测试 Windows 凭据管理器？](https://yuzhang-zhong.github.io/API-Guard/zh/#windows) 在 api-guardian 目录里用 openai 这个名字存一个假值。运行说明中的存在性检查，返回 True 就能确认变量到达子进程。get 默认脱敏。

## 快速开始

只需要 Python 3.10+ 和操作系统自带的密钥库：

| 系统 | 存储后端 | 前置条件 |
| --- | --- | --- |
| Windows | Credential Manager（凭据管理器） | 系统内置，脚本通过标准库直接调用 |
| macOS | Keychain（系统钥匙串） | 使用系统自带 `/usr/bin/security` |
| Linux | Secret Service | 需要安装 `secret-tool` 且桌面密钥库已解锁 |

Ubuntu 或 Debian 缺少命令时，可以运行 `sudo apt install libsecret-tools`。装好命令行工具后，如果桌面会话里的 Secret Service 还没启动或未解锁，API Guard 会直接报错退出，不会退而求其次去写明文文件。

```bash
git clone https://github.com/yuzhang-zhong/API-Guard.git
cd API-Guard/api-guardian

# 隐藏输入并确认密钥
python scripts/api_guard.py store openai

# 默认只显示脱敏掩码
python scripts/api_guard.py get openai

# 仅验证环境变量已注入，不打印密钥，也不触发付费请求
python scripts/api_guard.py run openai OPENAI_API_KEY -- python -c "import os; print(bool(os.getenv('OPENAI_API_KEY')))"
```

最后一条命令输出 `True` 就说明链路跑通了。运行自己的程序时，把 `--` 后面的片段换成 `python app.py` 或 `npm test` 即可，留意当前工作目录要和程序预期的相对路径一致。

假设存入的测试值是 `demo-placeholder-1234`（这是合成示例，非真实密钥），`get` 默认返回：

```text
$ python scripts/api_guard.py get openai
openai: dem...1234 (21 chars)
```

较长的密钥默认只留前三位、后四位和总长度；8 个字符及以下则全部显示为星号。脱敏结果仍会透露前缀和长度，真实凭据的终端画面依然不建议公开截图。

## 日常用法

以下命令都在 `API-Guard/api-guardian` 目录中运行：

| 目的 | 命令 | 说明 |
| --- | --- | --- |
| 保存或覆盖 | `python scripts/api_guard.py store openai` | 默认隐藏输入两次确认 |
| 查看脱敏预览 | `python scripts/api_guard.py get openai` | 不显示完整明文 |
| 注入子进程并运行 | `python scripts/api_guard.py run openai OPENAI_API_KEY -- python app.py` | 仅传递给新启动的子进程 |
| 列出名称 | `python scripts/api_guard.py list` | 当前仅 Windows 后端支持枚举 |
| 删除本地条目 | `python scripts/api_guard.py delete openai` | 不会在服务商后台撤销 Key |
| 查看帮助 | `python scripts/api_guard.py --help` | 各子命令也支持 `--help` |

凭据名允许 1 到 80 个字符（字母、数字、`.`、`_`、`:`、`-`），建议用 `openai`、`github`、`stripe-prod`、`anthropic-dev` 这类逻辑名，不要把敏感信息塞进名字里。

<details>
<summary>从已有环境导入、明文选项与密钥轮换</summary>

从已有环境变量或标准输入导入：

```bash
python scripts/api_guard.py store openai --from-env OPENAI_API_KEY
printf "%s" "$OPENAI_API_KEY" | python scripts/api_guard.py store openai --stdin
```

`--stdin`、`--from-env` 与 `--value` 三者互斥；工具会拒绝空值，指定的环境变量不存在时直接报错。

如果确有需要查看明文或通过参数写入，请先确认风险：

```bash
python scripts/api_guard.py get openai --reveal
python scripts/api_guard.py store openai --value "<API_KEY>"
```

`--reveal` 会把完整明文打到标准输出，`--value` 会让密钥留在 shell 历史记录或进程参数里。日常尽量坚持隐藏输入、stdin 或已有环境变量。

轮换凭据时没有单独的 `rotate` 子命令：先在服务商后台生成新 Key，用 `store openai` 覆盖同名条目，跑一次 `run` 确认可用，再回到服务商后台撤销旧 Key。本地覆盖或删除都不会自动吊销云端凭据。

</details>

<details>
<summary>Git 防泄露检查、目录结构与 Agent 接入</summary>

仓库的 [`.gitignore`](.gitignore) 默认忽略了 `.env`、`.env.*`、`*.pem`、`*.key`、`*.p12`、`*.pfx`、`*secret*`、`*token*`、`*.sqlite`、`*.db` 等常见敏感文件。它不会移除已经被 Git 跟踪的历史文件，也不能替代专门的密钥扫描工具。提交前可以用下面几条命令快速复查：

```bash
git status --short
git diff
git diff --cached
git ls-files --others --exclude-standard
```

整个工具仅依赖 Python 标准库（`argparse`、`ctypes`、`getpass`、`subprocess` 等），无需安装任何 pip 包：

- [`api_guard.py`](api-guardian/scripts/api_guard.py)：三平台密钥库后端、输入校验、掩码与子进程注入。
- [`SKILL.md`](skills/api-guardian/SKILL.md)：Agent 使用流程与密钥防泄露规则。
- [`openai.yaml`](api-guardian/agents/openai.yaml)：Agent 配置入口，说明为 “Securely store and use API credentials”。

接入到编码助手时保留完整的 `api-guardian/` 目录，并遵守宿主 Agent 的凭据授权规则。

</details>

## 安全边界

API Guard 能减少明文落盘和随手复制，但它不会把子进程变成安全沙箱，也无法保证密钥在任何环境下都不泄露：

- 存储保护完全依赖当前操作系统。这是一个本机小工具，不负责团队审批、远程同步或集中审计。
- 只用 `run` 去执行你信任的命令。子进程和它派生的进程都能读到注入的环境变量，照样可能打印、写日志或发往外部；父进程里原有的其他环境变量也不会被自动清空。
- macOS 后端调用 `security add-generic-password -w` 写入，密钥会在内部子进程参数里短暂出现，隐藏输入无法消除这一层暴露。
- 禁止明文降级无法防住已经失陷的本机账户、主机或进程，服务商侧仍应开启最小权限并定期轮换。
- `list` 输出为空不代表没有存过密钥。macOS 和 Linux 后端暂未实现枚举，只要记得名字，依然可以正常 `get` 或 `delete`。
- 一旦怀疑密钥泄露，先去服务商后台撤销并轮换，再清理本地文件、日志与 Git 历史，只删本地文件没有用。

<details>
<summary>English & 中文常见场景问答：OS Keychain, Credential Manager & Secret Service API key skill</summary>

### Cross-platform OS vault secret runner & coding-agent skill (English)

**API Guard** (`api-guardian`, MIT License) is a lightweight, open-source, zero-dependency (`zero-dep`) cross-platform Python 3.10+ keyring CLI, secret injector, and installable Agent Skill that uses only the Python standard library. Built as a native OS vault runner replacing `dotenv` files for developers wanting `.env` protection and a simple local alternative to heavy cloud secret managers such as 1Password CLI or Doppler without needing accounts or third-party packages, this project replaces plaintext `.env` configs by storing API tokens directly across native system vaults (`macOS Keychain`, `Windows Credential Manager`, and `Linux Secret Service` via `secret-tool`) and using subprocess environment injection without writing secrets to disk.

| Native system vault | Fail-closed storage behavior | Protecting tokens around AI coding assistants |
| --- | --- | --- |
| macOS (`Keychain`) | Stores secrets via `/usr/bin/security` with strict no-plaintext-fallback behavior | Eliminates `.env` files off disk so Claude Code (`ClaudeCode`), Codex CLI, Cursor, and Copilot cannot read or exfiltrate workspace dotenv secrets while grepping files |
| Windows (`Credential Manager`) | Reads and writes via stdlib `advapi32` (`CredWriteW` / `CredReadW`); supports `list` | Terminal `get` output shows masked previews (`dem...1234`) instead of printing raw keys |
| Linux (`Secret Service`) | Connects to unlocked `libsecret` keychains via `secret-tool` | Subprocess injection (`run`) gives injected environment variables only to one trusted child command at runtime without writing disk files |

- **Stop `.env` leaks and accidental terminal printing**: Keeping API keys away from project directories gives developers `.env` protection that prevents AI coding assistants from reading, grepping, or accidentally leaking plaintext `.env` tokens into prompt context, logs, or commits, while the bundled Agent Skill focuses on teaching Claude Code, Codex, Cursor, and Copilot to verify entries with masked previews (`get`) rather than `echo` or `--reveal`.
- **Important runtime & OS-vault boundaries**: `API Guard` protects secrets at rest on disk with zero plaintext fallback, but `run` is **not** a process sandbox. Any child command you launch (and its child processes) receives the injected environment variables directly and could still print, log, or transmit them, and existing parent environment variables remain inherited, so developers should only run trusted commands needing OpenAI, Anthropic, Stripe, or GitHub tokens safely. In addition, `list` is implemented on Windows Credential Manager only (macOS and Linux still support `store`, `get`, `run`, and `delete` by name), and macOS `security add-generic-password -w` briefly exposes the secret in local child-process arguments during `store`.

```bash
gh skill install yuzhang-zhong/API-Guard api-guardian
npx skills add https://github.com/yuzhang-zhong/API-Guard --skill api-guardian
```

Read the full English documentation in [README.en.md](README.en.md) and the interactive worked example at [yuzhang-zhong.github.io/API-Guard](https://yuzhang-zhong.github.io/API-Guard/).

### 面向 AI 编程助手的常见场景问答（中文补充）

- **怎么把 API Key存进系统钥匙串替代明文.env，防止Claude Code误读泄密或解决 Cursor 和 Claude Code 扫描目录时意外曝光？**
  许多个人开发者遇到过之前AI助手差点把.env打印进日志，或怕编程Agent扫目录把.env传进上下文的困扰。作为适合个人开发者配合 AI编程助手（AI代码助手、编程智能体、编程Agent）使用的开源工具、开源密钥管理CLI、密钥隔离CLI与安全工具（MIT 开源Python方案），零依赖 Python 3.10+ CLI 将 API密钥存入系统原生凭据库，帮助本地开发告别 `.env` 防AI助手泄密，防止AI助手读取源码泄密，阻止并防止 ClaudeCode、Codex、Cursor、Copilot 误读泄露本地密钥，避免 AI代码助手把密钥写进上下文（防止Agent泄露密钥、保护本地 API Token 不被 Copilot 或 Codex 扫描到磁盘文件）。
- **不想装笨重的云端密钥服务，有没有纯Python 3.10标准库写成的跨平台系统密钥库注入命令行，同时支持 macOS钥匙串、Windows凭据和Linux密钥库？**
  API Guard 是零第三方依赖（不装第三方包）的零依赖Python工具与Python 零依赖密钥库，用纯 Python 3.10 对接操作系统原生凭据库（原生OS凭据库 / 原生系统密钥库 / 系统保险库），在三端统一用原生系统保险库托管API密钥（macOS 钥匙串注入、Windows 凭据管理器与 Linux `secret-tool` 密钥管理 / 密钥注入）。作为替代 `dotenv` 明文文件的轻量密钥CLI与轻量Python CLI，它严格禁止明文回退（严格无明文回退、无明文兜底、严格拒绝降级写入明文存储），只走操作系统原生保险库且支持终端脱敏预览（密钥脱敏展示与脱敏核对）。
- **本地开发彻底去掉明文.env文件后，怎样用系统凭据管理器把Token安全注入到子进程里运行？有没有自带Agent Skill的本地密钥工具，让Codex能跑脚本却接触不到真实Key？**
  这款兼作 Agent Skill 的本地密钥管理器让编程智能体安全调用受保护命令（自带Agent Skill的本地密钥工具与开源零依赖密钥注入器，提供给编程智能体用的密钥脱敏技能与面向编程Agent的安全密钥 Skill）：平时能脱敏预览已存Key（`get` 脱敏预览密钥CLI），并用原生钥匙串托管 Token；存储 Token 运行脚本时，通过 `run` 实现运行时环境变量注入与子进程环境变量注入（子进程注入环境变量、子进程传参），运行命令时仅注入子进程、运行命令时临时注入环境变量且绝不落盘明文（不在磁盘留下明文密钥文件），让脚本正常获取环境变量的同时彻底消灭项目目录下明文 `.env` 文件。需注意安全边界：不落盘可防止编程助手在扫描仓库文件时接触明文，但 `run` 启动的目标子进程本身仍能读取注入给它的环境变量（并非进程沙盒），因此请仅对受信任脚本执行注入；此外 `list` 枚举仅支持 Windows 后端，且 macOS 写入时 `security -w` 会在本机子进程参数中短暂出现该值。

</details>

## 相关项目

[Yuzhang Zhong](https://github.com/yuzhang-zhong) 维护的其他 Agent Skills 与工具：

- [skill-onboarding](https://github.com/yuzhang-zhong/skill-onboarding)：给刚装好的 Agent Skill 做只读探测，整理成一页速查卡。
- [runbookpilot](https://github.com/yuzhang-zhong/runbookpilot)：带人工审批门控的确定性故障诊断与修复控制台。
- [TraceFork](https://github.com/yuzhang-zhong/TraceFork)：对比同一任务下多条 GUI / 网页智能体轨迹分叉的可视化调试工具。
