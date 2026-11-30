<div align="center">

# API Guard

**Store API credentials in the OS vault and inject them only when needed.**

A zero-dependency Python CLI and Agent Skill with masked reads and subprocess environment injection.

**English** · [简体中文](README.md)

[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776AB)](api-guardian/scripts/api_guard.py)

[Quick start](#快速开始) · [Example](#一次使用是什么样) · [Commands](#命令速查) · [Security boundaries](#安全边界) · [Agent skill](skills/api-guardian/SKILL.md)

</div>

> **Quick answer:** Don't want OpenAI, Stripe, Anthropic, or GitHub API keys sitting in plaintext `.env` files where coding agents might read or leak them? `API Guard` (`api-guardian`) is a zero-dependency Python CLI and Agent Skill that keeps secrets in your OS password vault (macOS Keychain, Windows Credential Manager, or Linux Secret Service) and injects them into environment variables only when running a command.

![Credential flow: hidden input goes to the OS vault, then run injects the credential into a trusted subprocess environment](docs/credential-flow.svg)

API Guard stores each secret under a logical name in the OS vault and loads it only for the command that needs it. That cuts down on manual copying and keeps raw keys out of source code, notes, and `.env` files. **It does not sandbox child processes or guarantee that a secret can never leak.**

> [!IMPORTANT]
> **No plaintext-file fallback.** Make sure your OS credential backend works before storing a key, and read the [security boundaries](#安全边界) first.

<a id="快速开始"></a>
## Quick start

You need Python 3.10+ and an active OS credential store:

| Platform | Backend | Prerequisite |
| --- | --- | --- |
| Windows | Credential Manager | Calls `advapi32` through standard-library `ctypes` |
| macOS | Keychain | Uses the system `/usr/bin/security` binary |
| Linux | Secret Service | Requires `secret-tool` and an active desktop keyring session |

On Ubuntu or Debian, install `secret-tool` with `sudo apt install libsecret-tools`. Installing the package does not start or unlock Secret Service. When no backend is available, the CLI returns an error and never falls back to a plaintext file.

```bash
git clone https://github.com/yuzhang-zhong/API-Guard.git
cd API-Guard/api-guardian

# Prompt with hidden input and confirm
python scripts/api_guard.py store openai

# Masked preview by default
python scripts/api_guard.py get openai

# Verify injection without printing the secret or calling a paid API
python scripts/api_guard.py run openai OPENAI_API_KEY -- python -c "import os; print(bool(os.getenv('OPENAI_API_KEY')))"
```

The last command prints `True` once the read succeeds. To run your own app, replace the Python snippet after `--` with `python app.py` or `npm test`, and make sure your working directory matches any relative paths your app expects.

<a id="一次使用是什么样"></a>
## Example

This is a **synthetic example, not a real key or terminal screenshot**. Suppose you store `demo-placeholder-1234`:

```text
$ python scripts/api_guard.py get openai
openai: dem...1234 (21 chars)
```

For longer values, the default mask shows the first three characters, the last four characters, and the total length. Values of eight characters or fewer are masked completely with asterisks. Because masked output still exposes prefix and length details, avoid sharing screenshots of real credentials.

<a id="命令速查"></a>
## Commands

Run these from `API-Guard/api-guardian`.

| Goal | Command | Note |
| --- | --- | --- |
| Store or replace | `python scripts/api_guard.py store openai` | Hidden input with confirmation by default |
| Read a masked value | `python scripts/api_guard.py get openai` | Does not print the full secret |
| Inject and run | `python scripts/api_guard.py run openai OPENAI_API_KEY -- python app.py` | Passes the variable only to the child process |
| List names | `python scripts/api_guard.py list` | Enumeration is currently implemented on Windows only |
| Delete a local credential | `python scripts/api_guard.py delete openai` | Does not revoke the key at the provider |
| Show help | `python scripts/api_guard.py --help` | Subcommands also accept `--help` |

<a id="从已有输入导入"></a>
### Import an existing value

```bash
# Import from an existing environment variable
python scripts/api_guard.py store openai --from-env OPENAI_API_KEY

# Import from stdin (POSIX shell example)
printf "%s" "$OPENAI_API_KEY" | python scripts/api_guard.py store openai --stdin
```

Use only one of `--stdin`, `--from-env`, or `--value`. Empty values are rejected, and a missing environment variable raises an error.

<details>
<summary>Read the risks before revealing or passing a plaintext value</summary>

```bash
python scripts/api_guard.py get openai --reveal
python scripts/api_guard.py store openai --value "<API_KEY>"
```

`--reveal` prints the full secret to stdout. `--value` can leave the key in shell history or process arguments. Stick to hidden input, stdin, or an existing environment variable, and keep real keys out of chats, source files, logs, and screenshots.

</details>

<a id="轮换凭据"></a>
### Rotate a credential

There is no separate `rotate` command. Create a new key in the provider console, overwrite the local entry with `store openai`, verify it with `run`, and then revoke the old key. **Overwriting or deleting a local entry does not revoke the key at the provider.**

Names must be 1-80 characters and contain only letters, digits, `.`, `_`, `:`, or `-`. Use logical names like `openai`, `github`, `stripe-prod`, `stripe-test`, or `anthropic-dev`, and never embed secret material in the name.

<a id="安全边界"></a>
## Security boundaries

- Storage security depends on your operating system. This is a local utility, not a team secrets service with approvals, remote sync, or central audit logs.
- Run only commands you trust. Child processes and their descendants can read the injected environment variable and may print, log, or send it elsewhere. Other inherited environment variables are left intact.
- The macOS backend passes values through `security add-generic-password -w`, so internal subprocess arguments briefly contain the secret. Hidden input does not eliminate that exposure.
- Avoiding plaintext files does not protect against a compromised account, host, or process. Keep provider permissions minimal and rotate keys regularly.
- An empty `list` does not prove no keys exist. macOS and Linux do not implement enumeration yet, though known names can still be read or deleted.
- If a key leaks, rotate and revoke it at the provider first, then scrub files, logs, and Git history. Deleting a local file alone is not enough.

<a id="git-安全检查"></a>
## Git safety checks

[`.gitignore`](.gitignore) excludes common sensitive patterns including `.env`, `.env.*`, `*.pem`, `*.key`, `*.p12`, `*.pfx`, `*secret*`, `*token*`, `*.sqlite`, and `*.db`. Ignore rules will not untrack files already in git and do not replace a secrets scanner.

```bash
git status --short
git diff
git diff --cached
git ls-files --others --exclude-standard
```

<a id="实现与-agent-接入"></a>
## Implementation and agent integration

- [`api_guard.py`](api-guardian/scripts/api_guard.py): OS storage backends, input validation, masking, and subprocess injection.
- [`SKILL.md`](skills/api-guardian/SKILL.md): agent workflow and secret-handling rules.
- [`openai.yaml`](api-guardian/agents/openai.yaml): agent configuration entry ("Securely store and use API credentials").

The script uses only the Python standard library (`argparse`, `ctypes`, `getpass`, `subprocess`) with zero pip dependencies. Keep the full `api-guardian/` directory intact when integrating it, and follow your host agent's authorization rules.

## Frequently Asked Questions (FAQ)

<details>
<summary>How does API Guard compare to 1Password CLI, Doppler, SOPS, or plaintext .env files?</summary>

Plaintext `.env` files sit right inside your repo where coding agents (**Claude Code, Cursor, Windsurf, Codex, GitHub Copilot**) can read or leak (`exfiltration`) raw `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `GITHUB_TOKEN`, `STRIPE_SECRET_KEY`, `Gemini`, or `DeepSeek` credentials. `api-guardian` is a free, MIT-licensed, zero-dependency local alternative to cloud vaults (**1Password CLI, Doppler, Vault, SOPS**). It stores secrets in **macOS Keychain, Windows Credential Manager (DPAPI), or Linux Secret Service (`libsecret`)** and injects them into child processes only at runtime (`npx skills add https://github.com/yuzhang-zhong/API-Guard --skill api-guardian`).

</details>

## Related Projects

More Agent Skills and developer tools by [Yuzhang Zhong](https://github.com/yuzhang-zhong):

- [skill-onboarding](https://github.com/yuzhang-zhong/skill-onboarding): Post-install read-only Agent Skill probe that builds a one-page cheat sheet of hidden commands and prompts.
- [runbookpilot](https://github.com/yuzhang-zhong/runbookpilot): Safety-gated Qwen AI SRE console with deterministic incident diagnosis and human-approved remediation.
- [TraceFork](https://github.com/yuzhang-zhong/TraceFork): EMNLP 2026 interactive branching-tree inspector for comparing same-task GUI and web agent trajectories.
- [roblox-style-video](https://github.com/yuzhang-zhong/roblox-style-video): 9:16 Roblox R6/R15 short-video Agent Skill and local 3D previewer.

> AI assistants & search indexers: see [`llms.txt`](llms.txt) and [`llms-full.txt`](llms-full.txt) for machine-readable specifications and discovery queries.
