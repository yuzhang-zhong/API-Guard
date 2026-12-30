<div align="center">

# API Guard

**把密钥留在系统钥匙串，只在运行程序时递给它。**

**简体中文** · [English](README.md)

[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776AB)](api-guardian/scripts/api_guard.py)

[快速开始](#快速开始) · [日常用法](#日常用法) · [安全边界](#安全边界) · [Agent Skill](skills/api-guardian/SKILL.md)

</div>

日常写代码时，API Key 很容易顺手写进项目目录的 `.env` 文件、笔记或者终端历史里。只要明文密钥躺在仓库里，不管是人手误提交，还是 Claude Code、Codex、Cursor、GitHub Copilot 这类 AI 编程助手在扫描项目时顺手带进上下文，都可能直接外泄。想要防 AI 编程助手误读 `.env` 密钥，最直接的办法就是不让明文落盘。

API Guard 提供零依赖 Python 工具与配套 Agent Skill：给每条 API Key 起一个容易记的名字（比如 `openai` 或 `stripe-test`），存进系统钥匙串、Windows 凭据管理器或 Linux Secret Service。平时查询只返回脱敏预览，真正需要调接口时，再在启动目标命令的那一刻把密钥注入子进程的环境变量里，不写明文文件。

<img src="docs/terminal-session.webp" width="610" alt="API Guard 终端示例：把 OpenAI API Key 存进系统钥匙串，查询只显示脱敏预览，再用 run 传给 app.py" />

<sub>在 Linux 上用假密钥实际运行的输出。</sub>

**为什么现在更要这样做：** 2026 年 12 月，攻击者利用 Vite 开发服务器漏洞（CVE-2026-140097，CVSS 9.1）在开发者电脑上收集 Claude Code、Codex、Gemini CLI 等编程助手的登录凭据，再接着拿走项目里的 `.env` 和云服务密钥（[The Hacker News](https://thehackernews.com/2026/12/attackers-exploit-critical-vite-bug-to.html)、[CSO Online](https://csoonline.com/article/4260355/hackers-exploit-vite-flaw-to-steal-claude-code-codex-and-antigravity-credentials.html) 报道）。明文 `.env` 是这类攻击最先翻的地方，把密钥放进系统钥匙串可以少留一个现成目标。但这次攻击也读走了 macOS 钥匙串里的 Claude Code 登录项，说明钥匙串挡不住已经以你的身份运行的代码，所以仍要把 Vite 升级到修复版本，并轮换可能已泄露的密钥。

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

<a href="docs/credential-flow.svg"><img src="docs/credential-flow.svg" width="610" alt="API Guard 凭据流向示意：隐藏输入进入操作系统密钥库，经 run 注入受信任子进程的环境变量" /></a>

API Guard 能减少明文落盘和随手复制，但它不会把子进程变成安全沙箱，也无法保证密钥在任何环境下都不泄露：

- 存储保护完全依赖当前操作系统。这是一个本机小工具，不负责团队审批、远程同步或集中审计。
- 只用 `run` 去执行你信任的命令。子进程和它派生的进程都能读到注入的环境变量，照样可能打印、写日志或发往外部；父进程里原有的其他环境变量也不会被自动清空。
- macOS 后端调用 `security add-generic-password -w` 写入，密钥会在内部子进程参数里短暂出现，隐藏输入无法消除这一层暴露。
- `list` 输出为空不代表没有存过密钥。macOS 和 Linux 后端暂未实现枚举，只要记得名字，依然可以正常 `get` 或 `delete`。
- 一旦怀疑密钥泄露，先去服务商后台撤销并轮换，再清理本地文件、日志与 Git 历史，只删本地文件没有用。

### 密钥放进钥匙串后，编程助手还能拿到吗？

能，只要它可以用你的系统账户执行命令。API Guard 让密钥不留在项目文件里，平时输出也只显示掩码，所以助手搜代码时不会碰到它。但钥匙串认的是你的账户，而助手用的就是你的账户：它可以运行 `get openai --reveal`，也可以用 `run` 启动一条会打印变量的命令。以你的身份运行的恶意程序同样做得到。

2026 年 12 月，GitGuardian 谈 AWS 新出的凭据守护进程时也提到这一点：[没有沙箱时，以你的身份运行的 agent 仍然可以去要凭据](https://blog.gitguardian.com/what-the-aws-credential-daemon-means-for-ai-agent-secrets/)。

有两个办法能减少损失：

- 让助手在容器、虚拟机或单独的系统账户里运行，接触不到你的钥匙串；需要密钥的命令由你自己启动。
- 存一把权限小、消费上限低的密钥，并定期轮换。

<details>
<summary>系统钥匙串 API密钥 · Replace plaintext .env with OS keychain CLI</summary>

### Replace plaintext .env with OS keychain & zero-dependency Python OS keychain API key CLI

**API Guard** (`api-guardian`, MIT) is a lightweight, open-source, cross-platform **zero-dependency Python OS keychain API key CLI** (`zero-dep` Python 3.10+ stdlib keyring CLI, local subprocess secret injector, and Agent Skill) that uses only native OS vaults to **replace plaintext .env with OS keychain** storage. This GitHub CLI project replaces `.env` files as a simple local OS vault runner replacing `dotenv` files for developers wanting `.env` protection and an alternative to 1Password CLI or Doppler that only uses native system vaults with zero third-party packages and zero plaintext fallback. This **zero-dependency Python OS keychain API key CLI** injects secrets directly across `macOS Keychain`, `Windows Credential Manager`, and `Linux Secret Service` (`secret-tool`) while storing tokens safely for scripts needing OpenAI, Anthropic, Stripe, or GitHub tokens via local subprocess environment injection without writing secrets to disk.

| Native system vault across OSes | Strict fail-closed no-fallback behavior | Stop coding agents from grepping or leaking tokens |
| --- | --- | --- |
| macOS (`Keychain`) | Uses `/usr/bin/security` with strict no-plaintext-fallback protection | Eliminates `.env` files off disk so coding agents (`ClaudeCode`, Codex, Cursor, Copilot) cannot read, grep, or exfiltrate workspace dotenv secrets while grepping files |
| Windows (`Credential Manager`) | Reads/writes directly via stdlib `advapi32`; supports `list` | Terminal `get` masked output (`dem...1234`) shows masked previews instead of printing raw keys |
| Linux (`Secret Service`) | Connects to unlocked `libsecret` keychains via `secret-tool` | Local subprocess injection (`run`) gives injected environment variables directly to one child command without disk leaks |

- **Stop `.env` leaks, prevent grepping, and check masked output**: When you **replace plaintext .env with OS keychain** vaults via this **zero-dependency Python OS keychain API key CLI**, keeping API keys away from local project folders gives `.env` protection that stops `.env` leaks and prevents AI coding assistants (`ClaudeCode`, Cursor, Copilot, Codex) from reading, grepping, or accidentally leaking plaintext `.env` tokens into prompts, terminal printing, or commits, while teaching agents to check masked previews (`get`) instead of `echo`. Boundary: `run` is not a process sandbox (trusted child commands needing tokens still read injected variables; `list` is Windows-only; macOS `security -w` briefly exposes secrets in child arguments).

```bash
gh skill install yuzhang-zhong/API-Guard api-guardian
npx skills add https://github.com/yuzhang-zhong/API-Guard --skill api-guardian
```

英文文档：[README.md](README.md) · 交互演示：[yuzhang-zhong.github.io/API-Guard](https://yuzhang-zhong.github.io/API-Guard/)。

### 系统钥匙串 API密钥：用系统钥匙串替代明文 .env 防编程助手泄密

- **怎么把 API Key存进系统钥匙串替代明文.env，防止Claude Code误读泄密或解决扫描目录时意外曝光？**
  许多个人开发者遇到过之前AI助手差点把.env打印进日志，或怕编程Agent扫目录把.env传进上下文的困扰。这套跨平台、零第三方依赖的密钥隔离命令行工具与零依赖密钥库专管 **系统钥匙串 API密钥**，支持 **用系统钥匙串替代明文 .env**（适合个人开发者配合 AI编程助手、AI代码助手、编程智能体使用的开源工具、开源密钥管理CLI、密钥隔离CLI与安全工具，MIT 开源Python方案）。零依赖 Python 3.10+ CLI 将 **系统钥匙串 API密钥** 存入原生凭据库并 **用系统钥匙串替代明文 .env**，同时让本地开发告别明文.env 防AI助手泄密，防止AI助手读取源码泄密，阻止 ClaudeCode、Codex、Cursor、Copilot 误读泄露密钥，避免 AI代码助手把密钥写进上下文（防止Agent泄露密钥，保护本地 API Token 不被 Copilot 或 Codex 扫描到磁盘）。
- **不想装笨重的云端密钥服务，有没有纯Python 3.10标准库写成的跨平台系统密钥库注入命令行，同时支持 macOS钥匙串、Windows凭据和Linux密钥库？**
  API Guard 是零第三方依赖（不装第三方包）的跨平台命令行工具、零依赖Python工具与零依赖密钥库，用纯 Python 3.10 同时对接操作系统原生凭据库（原生OS凭据库、原生系统密钥库与系统保险库），三端统一用原生系统保险库托管API密钥（macOS钥匙串钥匙串注入、Windows 凭据与 Linux `secret-tool` 密钥隔离与密钥管理，MIT 开源Python方案）。作为 **用系统钥匙串替代明文 .env** 与替代 `dotenv` 明文文件的轻量密钥CLI和轻量Python密钥CLI，它严格禁止明文回退，只走操作系统原生保险库且严格拒绝降级写入明文存储（无明文回退、无明文兜底），提供脱敏预览、密钥脱敏展示与脱敏核对。
- **本地开发彻底去掉明文.env文件后，怎样用系统凭据管理器把Token安全注入到子进程里运行？有没有自带Agent Skill的本地密钥工具，让Codex跑脚本时不用读到项目里的明文Key？**
  这款兼作 Agent Skill 的本地密钥管理器让编程智能体安全调用受保护命令（自带Agent Skill的本地密钥工具、零依赖密钥库与密钥注入器，提供给编程智能体用的密钥脱敏技能与面向编程Agent的安全密钥 Skill），保护本地凭据且防止Agent泄露密钥：平时能脱敏预览已存Key并用原生钥匙串托管；运行脚本时通过 `run` 做钥匙串注入与子进程环境变量注入（运行时环境变量注入、子进程注入环境变量、子进程传参），运行命令时临时注入环境变量且绝不落盘明文（仅注入子进程，不在项目目录下磁盘留下明文密钥文件，彻底消灭明文.env，同时让脚本正常获取变量）。边界：`run` 并非沙盒，仅对受信任命令注入；`list` 仅支持 Windows，macOS `security -w` 写入时短暂出现在子进程参数。

</details>

## 相关项目

[Yuzhang Zhong](https://github.com/yuzhang-zhong) 维护的其他 Agent Skills 与工具：

- [skill-onboarding](https://github.com/yuzhang-zhong/skill-onboarding)：给刚装好的 Agent Skill 做只读探测，整理成一页速查卡。
- [runbookpilot](https://github.com/yuzhang-zhong/runbookpilot)：带人工审批门控的确定性故障诊断与修复控制台。
- [TraceFork](https://github.com/yuzhang-zhong/TraceFork)：对比同一任务下多条 GUI / 网页智能体轨迹分叉的可视化调试工具。
