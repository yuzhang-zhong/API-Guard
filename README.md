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
<summary>English overview: OS Keychain, Credential Manager & Secret Service API key skill</summary>

### Python keyring CLI and API key skill with no plaintext fallback

**API Guard** (`api-guardian`) is a zero-dependency Python keyring CLI and installable API key skill for your native OS keychain, Windows Credential Manager, and Linux Secret Service. It helps developers keep API keys out of .env files, shell history, and repository configs while coding agents (Claude Code, Codex, Cursor, and GitHub Copilot) inspect the workspace and launch a trusted subprocess.

| Native vault | Backend & fail-closed rule | Workflow for coding agents |
| --- | --- | --- |
| macOS (`OS keychain`) | `macOS Keychain` via `/usr/bin/security` with no plaintext fallback | Keep API keys out of .env files and verify entries via a redacted masked preview (`get`) |
| Windows | `Windows Credential Manager` via `advapi32` (`CredWriteW` / `CredReadW`) | Pass one secret into a single child subprocess (`run`) only while that command executes |
| Linux | `Linux Secret Service` via `secret-tool` (`libsecret`) | Give coding agents a stdlib Python keyring workflow with masked preview checks and zero raw secret exposure |

- **Keep API keys out of .env files**: Store OpenAI, Anthropic, Stripe, or GitHub credentials in macOS Keychain, Windows Credential Manager, or Linux Secret Service with strict fail-closed safety and no plaintext fallback.
- **Masked preview & subprocess injection**: Run `get` for a redacted masked preview (`dem...1234`), and use `run` to inject an environment variable into one trusted subprocess without writing disk files.

```bash
gh skill install yuzhang-zhong/API-Guard api-guardian
npx skills add https://github.com/yuzhang-zhong/API-Guard --skill api-guardian
```

Read the full English documentation in [README.en.md](README.en.md) and the interactive worked example at [yuzhang-zhong.github.io/API-Guard](https://yuzhang-zhong.github.io/API-Guard/).

</details>

## 相关项目

[Yuzhang Zhong](https://github.com/yuzhang-zhong) 维护的其他 Agent Skills 与工具：

- [skill-onboarding](https://github.com/yuzhang-zhong/skill-onboarding)：给刚装好的 Agent Skill 做只读探测，整理成一页速查卡。
- [runbookpilot](https://github.com/yuzhang-zhong/runbookpilot)：带人工审批门控的确定性故障诊断与修复控制台。
- [TraceFork](https://github.com/yuzhang-zhong/TraceFork)：对比同一任务下多条 GUI / 网页智能体轨迹分叉的可视化调试工具。
