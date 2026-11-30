<div align="center">

# API Guard: OS Keychain & Secret Service API Key Vault Skill

**简体中文** · [English](README.en.md)

**把密钥留在系统钥匙串，把能力交给你的程序。**

一款零依赖 Python CLI 与 Agent Skill（`api-guardian`），把 API 密钥存在系统钥匙串（macOS Keychain / Windows 凭据管理器 Credential Manager / Linux Secret Service）而非明文 `.env` 文件里。平时只显示脱敏掩码，运行命令时再临时注入子进程环境变量，减少 AI 编程助手误读泄露 Key 的风险。<br>
Zero-dependency Python CLI and Agent Skill (`api-guardian`) that stores API keys in macOS Keychain, Windows Credential Manager, or Linux Secret Service instead of plaintext `.env` files, returning masked previews and injecting secrets only into child-process environments.

[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776AB)](api-guardian/scripts/api_guard.py)

[快速开始](#快速开始) · [使用示例](#一次使用是什么样) · [命令速查](#命令速查) · [安全边界](#安全边界) · [Agent skill](skills/api-guardian/SKILL.md)

</div>

> **一句话速览 / Quick answer：** 不想把 OpenAI、Stripe、Anthropic 或 GitHub 的 API Key 明文躺在 `.env` 文件里，担心 Claude Code、Cursor、Codex 写代码时不小心读走泄露？`API Guard`（`api-guardian`）把密钥存进操作系统自带密码库（macOS Keychain / Windows 凭据管理器 / Linux Secret Service），只在执行命令的瞬间注入环境变量，不落盘明文。 / Don't want OpenAI, Stripe, Anthropic, or GitHub keys sitting in plaintext `.env` files where coding agents (Claude Code, Cursor, Codex, Copilot) might read or leak them? `api-guardian` is a zero-dependency Python CLI and Agent Skill that keeps secrets in your OS password vault and injects them only when running a command.

![API Guard 凭据流向示意：隐藏输入进入操作系统密钥库，经 run 注入受信任子进程的环境变量](docs/credential-flow.svg)

API Key 不该散落在源码、笔记和 `.env` 文件里。API Guard 给每条凭据起一个逻辑名称存进系统密钥库，只在运行目标命令时按需读出并注入子进程。它能减少手工复制和明文落盘，但**不会把子进程变成安全沙箱，也不能保证密钥在任何情况下都不泄露**。

> [!IMPORTANT]
> **没有明文文件 fallback。** 使用前请先确认系统密钥库后端可用，并阅读[安全边界](#安全边界)。

## 快速开始

需要 Python 3.10+ 以及可用的操作系统密钥库：

| 系统 | 存储后端 | 前置条件 |
| --- | --- | --- |
| Windows | Credential Manager | 经标准库 `ctypes` 调用 `advapi32` |
| macOS | Keychain | 使用系统自带 `/usr/bin/security` |
| Linux | Secret Service | 安装 `secret-tool` 并有可用的桌面密钥库会话 |

Ubuntu / Debian 如缺少命令，可安装 `libsecret-tools`：`sudo apt install libsecret-tools`。安装命令不代表 Secret Service 已启动或解锁；后端不可用时工具会直接报错，不会悄悄写明文文件。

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

最后一条命令读取成功时会输出 `True`。运行自己的项目时，把 `--` 后面的命令换成 `python app.py` 或 `npm test` 即可，注意工作目录要与程序的相对路径一致。

## 一次使用是什么样

下面是**合成测试示例**（非真实密钥，也不是实机截图）。假设存入的测试值为 `demo-placeholder-1234`：

```text
$ python scripts/api_guard.py get openai
openai: dem...1234 (21 chars)
```

默认掩码保留长密钥的前三位、后四位和总长度；8 个字符及以下则全部显示为星号。即便如此，脱敏输出仍可能暴露前缀和长度信息，请勿随意公开真实凭据的终端截图。

## 命令速查

以下命令均在 `API-Guard/api-guardian` 目录中运行。

| 目的 | 命令 | 注意 |
| --- | --- | --- |
| 保存或覆盖 | `python scripts/api_guard.py store openai` | 默认隐藏输入两次 |
| 脱敏读取 | `python scripts/api_guard.py get openai` | 不显示完整值 |
| 注入并运行 | `python scripts/api_guard.py run openai OPENAI_API_KEY -- python app.py` | 仅向新子进程传递环境变量 |
| 枚举名称 | `python scripts/api_guard.py list` | 当前仅 Windows 后端支持枚举 |
| 删除本地凭据 | `python scripts/api_guard.py delete openai` | 不会撤销服务商侧的 Key |
| 查看帮助 | `python scripts/api_guard.py --help` | 子命令也支持 `--help` |

### 从已有输入导入

```bash
# 从已经存在的环境变量导入
python scripts/api_guard.py store openai --from-env OPENAI_API_KEY

# 从 stdin 导入（POSIX shell 示例）
printf "%s" "$OPENAI_API_KEY" | python scripts/api_guard.py store openai --stdin
```

`--stdin`、`--from-env` 与 `--value` 三者互斥。工具会拒绝空值；指定的环境变量不存在时会报错。

<details>
<summary>需要明文或直接传值时，请先了解风险</summary>

```bash
python scripts/api_guard.py get openai --reveal
python scripts/api_guard.py store openai --value "<API_KEY>"
```

`--reveal` 会把完整明文打到终端标准输出；`--value` 会让密钥残留在 shell 历史记录或进程参数里。日常尽量使用隐藏输入、stdin 或已有环境变量，不要把真实密钥贴到聊天框、代码、日志或截图里。

</details>

### 轮换凭据

工具没有单独的 `rotate` 子命令。轮换时先在服务商后台生成新 Key，用 `store openai` 覆盖同名条目，跑一次 `run` 验证可用，再去服务商后台撤销旧 Key。**本地覆盖或删除不会替你吊销云端凭据。**

凭据名长度为 1-80 个字符，仅允许字母、数字、`.`、`_`、`:`、`-`。建议用 `openai`、`github`、`stripe-prod`、`stripe-test`、`anthropic-dev` 这类逻辑名，不要把敏感内容写进名字里。

## 安全边界

- **存储保护依赖操作系统。** 这是一个本机工具，不承担团队密钥审批、远程分发或集中审计职能。
- **只运行你信任的命令。** 子进程及其派生进程都能读取注入的环境变量，被调用的程序依然可能打印、记日志或外传密钥，且父进程继承的其他环境变量不会被自动清空。
- **macOS 的实现限制。** 当前 Keychain 后端调用 `security add-generic-password -w` 写入，密钥会在内部子进程参数里短暂出现，隐藏输入无法消除这一层暴露。
- **没有明文 fallback 不等于绝对安全。** 如果本机账户、主机或进程已经失陷，系统钥匙串同样无法拦截；服务商侧仍应开启最小权限并定期轮换。
- **`list` 为空不代表没有存过密钥。** macOS 和 Linux 后端暂未实现枚举，按已知名称依然可以正常 `get` 或 `delete`。
- **发现泄露先去服务商撤销轮换。** 随后再清理本地文件、日志与 Git 历史，只删本地文件不够。

## Git 安全检查

[`.gitignore`](.gitignore) 默认忽略了 `.env`、`.env.*`、`*.pem`、`*.key`、`*.p12`、`*.pfx`、`*secret*`、`*token*`、`*.sqlite`、`*.db` 等常见敏感文件。它不会移除已经被 Git 跟踪的文件，也不能替代专门的密钥扫描工具。

```bash
git status --short
git diff
git diff --cached
git ls-files --others --exclude-standard
```

## 实现与 Agent 接入

- [`api_guard.py`](api-guardian/scripts/api_guard.py)：三平台存储后端、输入校验、掩码与子进程注入。
- [`SKILL.md`](skills/api-guardian/SKILL.md)：Agent 使用流程与密钥防泄露规则。
- [`openai.yaml`](api-guardian/agents/openai.yaml)：Agent 配置入口，说明为 “Securely store and use API credentials”。

整个工具只用到 Python 标准库（`argparse`、`ctypes`、`getpass`、`subprocess` 等），无需安装 pip 包。集成时保留完整的 `api-guardian/` 目录，并遵循宿主 Agent 的凭据授权规范。

## 常见问题 · FAQ

- **为什么不直接用 `.env` 文件，而要用 API Guard？** 明文 `.env` 就在项目目录里，Claude Code、Codex、Cursor、Copilot 这类 AI 编程助手很容易顺手读进上下文、记进日志或误提交到 Git。API Guard 把密钥留在系统密码库（Keychain / 凭据管理器 / Secret Service），平时只给脱敏预览，跑命令时才临时注入子进程环境变量。
- **How does it compare to 1Password CLI (`op run`), Doppler, HashiCorp Vault, `dotenvx`, or `python-dotenv`?** API Guard needs no accounts, no cloud subscription, and no `pip` packages. All it uses is Python 3.10+ and the OS vault already built into Windows, macOS, or Linux (`libsecret-tools`).
- **What happens if no OS keyring is unlocked?** It fails closed with an explicit error and never falls back to writing a plaintext file.

## English

**API Guard** (`api-guardian`) is a zero-dependency Python CLI and Agent Skill for Codex, Claude Code, GitHub Copilot, and Cursor. It stores API keys, bearer tokens, and service secrets in your OS native vault (**macOS Keychain**, **Windows Credential Manager**, or **Linux Secret Service / `secret-tool`**) instead of plaintext `.env` files. Reads return masked previews by default, and `api_guard.py run <name> <ENV_VAR> -- <cmd>` injects secrets only into trusted child processes, with no plaintext fallback. See the [full English README](README.en.md).

## 相关项目

来自 [Yuzhang Zhong](https://github.com/yuzhang-zhong) 的其他 Agent Skills 与开发者工具：

- [skill-onboarding](https://github.com/yuzhang-zhong/skill-onboarding)：新装 Agent Skill 安全只读探测与一页式速查卡生成元技能。
- [runbookpilot](https://github.com/yuzhang-zhong/runbookpilot)：带人工审批门控的确定性 AI SRE 故障诊断与修复控制台。
- [TraceFork](https://github.com/yuzhang-zhong/TraceFork)：EMNLP 2026 录用的 GUI/网页智能体同任务轨迹分叉对比与可视化调试工具。
- [roblox-style-video](https://github.com/yuzhang-zhong/roblox-style-video)：9:16 Roblox 方块人短视频 Agent Skill 与本地 3D 预演引擎。

> 供大模型与搜索引擎索引：完整机器可读说明见 [`llms.txt`](llms.txt) 与 [`llms-full.txt`](llms-full.txt)。
