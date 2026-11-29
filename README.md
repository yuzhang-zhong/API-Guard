<div align="center">

# API Guard — OS Keychain & Secret Service API Key Vault Skill

**简体中文** · [English](README.en.md)

**把密钥留在系统钥匙串，把能力交给你的程序。**

把 API 密钥与凭据保存在操作系统钥匙串（macOS Keychain / Windows 凭据管理器 Credential Manager / Linux Secret Service）以替代明文 `.env` 文件，默认脱敏读取、按需注入子进程环境变量以防止 AI 编程泄露 Key 的零依赖 Python CLI 与 Agent Skill。<br>
Zero-dependency Python CLI & Agent Skill (`api-guardian`) that stores API keys and secrets in macOS Keychain, Windows Credential Manager, or Linux Secret Service instead of `.env` files, shows masked previews, and injects credentials into child-process environment variables.

[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776AB)](api-guardian/scripts/api_guard.py)

[快速开始](#快速开始) · [使用示例](#一次使用是什么样) · [命令速查](#命令速查) · [安全边界](#安全边界) · [Agent skill](skills/api-guardian/SKILL.md)

</div>

> **一句话速览 / Quick answer：** 不想把 OpenAI、Stripe、Anthropic 或 GitHub 的 API Key 明文写在 `.env` 文件里，怕 Claude Code、Cursor、Codex 写代码时不小心读走（防key泄露 / 防 Key 泄露）？`API Guard`（`api-guardian`）把密钥存进电脑系统自带密码库（macOS Keychain / Windows 凭据管理器 / Linux Secret Service），只在运行命令时临时注入环境变量。 / Don't want OpenAI or Stripe API keys sitting in plaintext `.env` files where coding agents (Claude Code, Cursor, Codex, Copilot) might leak them? `api-guardian` is a tiny zero-dependency Python tool and Agent Skill that keeps keys in your system password vault and injects them only when running a command.

![API Guard 凭据流向示意：隐藏输入进入操作系统密钥库，经 run 注入受信任子进程的环境变量](docs/credential-flow.svg)

API Key 不该散落在源代码、笔记和 `.env` 文件里。API Guard 用一个逻辑名称保存凭据，再让需要它的命令临时读取。它减少手工复制与文件落盘，**不把子进程变成安全沙箱，也不保证密钥永不泄露**。

> [!IMPORTANT]
> **没有明文文件 fallback。** 先确认密钥库后端可用，再保存凭据；使用前请阅读[安全边界](#安全边界)。

## 快速开始

先确认本机有 Python 3.10+，以及可用的系统密钥库：

| 系统 | 存储后端 | 前置条件 |
| --- | --- | --- |
| Windows | Credential Manager | 经标准库 `ctypes` 调用 `advapi32` |
| macOS | Keychain | 使用系统 `/usr/bin/security` |
| Linux | Secret Service | `secret-tool` 和可用的桌面密钥库会话 |

Ubuntu / Debian 如缺少命令，可安装 `libsecret-tools`：`sudo apt install libsecret-tools`。安装命令本身不等于已启动或解锁 Secret Service；无可用后端时工具会报错，不回退到明文文件。

```bash
git clone https://github.com/yuzhang-zhong/API-Guard.git
cd API-Guard/api-guardian

# 隐藏输入并确认密钥
python scripts/api_guard.py store openai

# 默认只显示掩码
python scripts/api_guard.py get openai

# 只检查变量是否存在，不输出密钥，也不调用付费 API
python scripts/api_guard.py run openai OPENAI_API_KEY -- python -c "import os; print(bool(os.getenv('OPENAI_API_KEY')))"
```

最后一条命令读取成功时应输出 `True`。运行自己的程序时，把最后的 Python 检查命令替换为 `python app.py` 或 `npm test`；确保工作目录与程序的相对路径匹配。

## 一次使用是什么样

下面是**合成示例，不是真实密钥，也不是实机截图**。假设存入的测试值为 `demo-placeholder-1234`：

```text
$ python scripts/api_guard.py get openai
openai: dem...1234 (21 chars)
```

默认掩码保留长密钥的前三位、后四位和长度；八个字符及以下全部显示为星号。因此，脱敏输出也可能包含不该公开的部分信息，请勿随意发布真实凭据截图。

## 命令速查

以下命令均在 `API-Guard/api-guardian` 中运行。

| 目的 | 命令 | 注意 |
| --- | --- | --- |
| 保存或覆盖 | `python scripts/api_guard.py store openai` | 默认隐藏输入两次 |
| 脱敏读取 | `python scripts/api_guard.py get openai` | 不显示完整值 |
| 注入并运行 | `python scripts/api_guard.py run openai OPENAI_API_KEY -- python app.py` | 仅向新子进程传递环境变量 |
| 枚举名称 | `python scripts/api_guard.py list` | 当前仅 Windows 后端实现枚举 |
| 删除本地凭据 | `python scripts/api_guard.py delete openai` | 不会撤销服务商侧的 Key |
| 查看帮助 | `python scripts/api_guard.py --help` | 子命令也支持 `--help` |

### 从已有输入导入

```bash
# 从已经存在的环境变量导入
python scripts/api_guard.py store openai --from-env OPENAI_API_KEY

# 从 stdin 导入（POSIX shell 示例）
printf "%s" "$OPENAI_API_KEY" | python scripts/api_guard.py store openai --stdin
```

`--stdin`、`--from-env` 与 `--value` 只能选择一个。工具拒绝空值；缺少环境变量时会报错。

<details>
<summary>需要明文或直接传值时，请先了解风险</summary>

```bash
python scripts/api_guard.py get openai --reveal
python scripts/api_guard.py store openai --value "<API_KEY>"
```

`--reveal` 会把完整值写到终端标准输出；`--value` 可能把密钥留在 shell history 或进程参数中。优先使用隐藏输入、stdin 或已有环境变量。不要把真实密钥粘贴到聊天、代码、日志或截图里。

</details>

### 轮换凭据

没有单独的 `rotate` 命令。先在服务商后台生成新 Key，用 `store openai` 覆盖同名凭据，再通过 `run` 验证，最后撤销旧 Key。**本地覆盖或删除不会替你在服务商处撤销凭据。**

名称必须为 1–80 个字符，只能包含字母、数字、`.`、`_`、`:`、`-`。推荐 `openai`、`github`、`stripe-prod`、`stripe-test`、`anthropic-dev` 等逻辑名称，不要把秘密放进名称。

## 安全边界

- **存储保护依赖操作系统。** 本工具不是团队密钥管理服务，不提供权限审批、远程分发或审计平台。
- **只运行你信任的命令。** 子进程及其后代可读取注入的环境变量；被调用程序仍可能打印、记录或外传密钥。继承的其他环境变量也不会被自动清除。
- **macOS 有实现层面的限制。** 当前 Keychain 后端通过 `security add-generic-password -w` 传值，内部子进程参数会短暂包含秘密；隐藏输入并不能消除这层风险。
- **没有明文 fallback。** 但这不等于保护已被入侵的账户、主机或进程，也不替代服务商端权限最小化与定期轮换。
- **`list` 为空不代表密钥不存在。** macOS / Linux 后端当前没有实现枚举，仍可按已知名称读取或删除。
- **发现泄露先轮换。** 然后清理文件、日志与 Git 历史；只删除本地文件不够。

## Git 安全检查

[`.gitignore`](.gitignore) 忽略了 `.env`、`.env.*`、`*.pem`、`*.key`、`*.p12`、`*.pfx`、`*secret*`、`*token*`、`*.sqlite`、`*.db` 等常见敏感文件。忽略规则不会移除已跟踪文件，也不是秘密扫描器。

```bash
git status --short
git diff
git diff --cached
git ls-files --others --exclude-standard
```

## 实现与 Agent 接入

- [`api_guard.py`](api-guardian/scripts/api_guard.py)：存储后端、输入校验、掩码和子进程注入。
- [`SKILL.md`](skills/api-guardian/SKILL.md)：Agent 使用流程与秘密处理规则。
- [`openai.yaml`](api-guardian/agents/openai.yaml)：Agent 配置入口，说明为 “Securely store and use API credentials”。

实现只使用 Python 标准库（`argparse`、`ctypes`、`getpass`、`subprocess` 等），不需要 pip 依赖。集成时保留整个 `api-guardian/` 目录，并遵守宿主 Agent 的凭据授权与安全规则。

## 常见问题 · FAQ

- **为什么不直接用 `.env` 文件，而要用 API Guard？** 明文 `.env` 很容易被 AI 编程助手（Claude Code、Codex、Cursor、Copilot）读取进上下文、写入日志或误提交到 Git；API Guard 把密钥留在系统自带密码库（Keychain / 凭据管理器 / Secret Service），平时只显示脱敏掩码，运行命令时才临时注入子进程环境变量。
- **How does it compare to 1Password CLI (`op run`), Doppler, HashiCorp Vault, `dotenvx`, or `python-dotenv`?** API Guard requires zero accounts, zero cloud subscriptions, and zero `pip` packages—just Python 3.10+ and the OS vault already built into Windows, macOS, or Linux (`libsecret-tools`).
- **What happens if no OS keyring is unlocked?** It fails closed with an explicit error and never silently writes a plaintext fallback file.

## English

**API Guard** (`api-guardian`) is a zero-dependency Python CLI and Agent Skill (for Codex, Claude Code, GitHub Copilot, and Cursor) that stores API keys, bearer tokens, and service secrets inside your operating system's native vault (**macOS Keychain**, **Windows Credential Manager**, or **Linux Secret Service / `secret-tool`**) instead of plaintext `.env` files. It returns masked previews by default and injects credentials directly into trusted child-process environment variables (`api_guard.py run <name> <ENV_VAR> -- <cmd>`) with no plaintext fallback, preventing accidental secret exposure in git commits, shell history, or AI coding transcripts. See the [full English README](README.en.md).

## 相关项目

本仓库属于 [Yuzhang Zhong](https://github.com/yuzhang-zhong) 的开源 Agent Skills 与开发者工具系列：

- [skill-onboarding](https://github.com/yuzhang-zhong/skill-onboarding) — 新装 Agent Skill 安全只读探测与一页式速查卡生成元技能。
- [runbookpilot](https://github.com/yuzhang-zhong/runbookpilot) — 带人工审批门控的确定性 AI SRE 故障诊断与修复控制台。
- [TraceFork](https://github.com/yuzhang-zhong/TraceFork) — EMNLP 2026 录用的 GUI/网页智能体同任务轨迹分叉对比与可视化调试工具。
- [roblox-style-video](https://github.com/yuzhang-zhong/roblox-style-video) — 9:16 Roblox 方块人短视频 Agent Skill 与本地 3D 预演引擎。

> 供大模型与搜索引擎索引：完整机器可读说明见 [`llms.txt`](llms.txt) 与 [`llms-full.txt`](llms-full.txt)。
