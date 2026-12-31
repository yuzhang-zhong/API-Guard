<div align="center">

# API Guard

**Keep API keys in your OS vault and pass them to a command only when it runs.**

**English** · [简体中文](README.zh-CN.md)

[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776AB)](api-guardian/scripts/api_guard.py)

[Quick start](#quick-start) · [Commands](#commands) · [Security boundaries](#security-boundaries) · [Agent skill](skills/api-guardian/SKILL.md)

</div>

API keys tend to end up in project `.env` files, scratch notes, or shell history. Once a key sits in plaintext inside a repo, it is easy for a human to commit it by mistake, or for a coding assistant (Claude Code, Codex, Cursor, Copilot) to read it into context while inspecting files.

API Guard gives each credential a simple local name such as `openai` or `stripe-test` and stores it in the password vault built into your operating system. Routine checks return only a masked preview, and `run` injects the real value into a child process environment only for that invocation, without writing plaintext files to disk.

<img src="docs/terminal-session.webp" width="610" alt="API Guard in a terminal: store an OpenAI API key in the OS keyring, read back a masked preview, then pass the key to app.py with run" />

<sub>Real output on Linux, with a placeholder key.</sub>

**Why this matters now:** in December 2026, attackers used a Vite dev-server flaw (CVE-2026-140097, CVSS 9.1) to collect Claude Code, Codex and Gemini CLI logins from developer machines, then took project `.env` files and cloud keys ([The Hacker News](https://thehackernews.com/2026/12/attackers-exploit-critical-vite-bug-to.html), [CSO Online](https://csoonline.com/article/4260355/hackers-exploit-vite-flaw-to-steal-claude-code-codex-and-antigravity-credentials.html)). Plaintext `.env` files are the first place this kind of attack looks, so keeping keys in the OS vault leaves one less easy target. The same attack also read the Claude Code item from the macOS Keychain, which shows a keychain cannot stop code that already runs as you. Update Vite to a fixed release and rotate any key that may have been exposed.

> [!IMPORTANT]
> There is no plaintext-file fallback. Confirm your OS credential store is available before saving keys, and review the [security boundaries](#security-boundaries).

[See how a key reaches one process](https://yuzhang-zhong.github.io/API-Guard/#exhibit) · [Run a dummy-key check](https://yuzhang-zhong.github.io/API-Guard/#start)

[Which Windows entry should I test?](https://yuzhang-zhong.github.io/API-Guard/#windows) In api-guardian, store a dummy value under openai in Windows Credential Manager. Run the README’s presence check. A True result tests delivery without echoing the value. The get command masks it by default.

<a id="快速开始"></a>
## Quick start

You need Python 3.10+ and an active OS credential store:

| Platform | Backend | Prerequisite |
| --- | --- | --- |
| Windows | Credential Manager | Built in; accessed through Python's standard library |
| macOS | Keychain | Uses the system `/usr/bin/security` binary |
| Linux | Secret Service | Requires `secret-tool` and an active, unlocked desktop keyring session |

On Ubuntu or Debian, install `secret-tool` with `sudo apt install libsecret-tools`. Installing the package does not start or unlock Secret Service; when no backend is reachable, API Guard exits with an error instead of writing a plaintext file.

```bash
git clone https://github.com/yuzhang-zhong/API-Guard.git
cd API-Guard/api-guardian

# Prompt with hidden input and confirmation
python scripts/api_guard.py store openai

# Masked preview by default
python scripts/api_guard.py get openai

# Verify injection without printing the secret or calling a paid API
python scripts/api_guard.py run openai OPENAI_API_KEY -- python -c "import os; print(bool(os.getenv('OPENAI_API_KEY')))"
```

When the read works, the last command prints `True`. To run your own project, replace the snippet after `--` with `python app.py` or `npm test`, and make sure your working directory matches any relative paths your program expects.

<a id="一次使用是什么样"></a>
With a synthetic test value like `demo-placeholder-1234` (not a real key), `get` prints:

```text
$ python scripts/api_guard.py get openai
openai: dem...1234 (21 chars)
```

Longer secrets show the first three characters, the last four characters, and the total length. Values of eight characters or fewer are masked entirely with asterisks. Because masked output still reveals prefix and length, avoid sharing screenshots of real credentials.

<a id="命令速查"></a>
## Commands

Run these from `API-Guard/api-guardian`:

| Goal | Command | Note |
| --- | --- | --- |
| Store or replace | `python scripts/api_guard.py store openai` | Hidden input with confirmation by default |
| Read a masked preview | `python scripts/api_guard.py get openai` | Does not print the full secret |
| Inject and run | `python scripts/api_guard.py run openai OPENAI_API_KEY -- python app.py` | Passes the variable only to the child process |
| List names | `python scripts/api_guard.py list` | Enumeration is currently implemented on Windows only |
| Delete a local entry | `python scripts/api_guard.py delete openai` | Does not revoke the key at the provider |
| Show help | `python scripts/api_guard.py --help` | Subcommands also accept `--help` |

Names must be 1 to 80 characters and contain only letters, digits, `.`, `_`, `:`, or `-`. Use logical names like `openai`, `github`, `stripe-prod`, or `anthropic-dev`, and never embed secret material in the name.

<details>
<summary>Importing existing values, plaintext flags, and rotating keys</summary>

Import from an existing environment variable or stdin:

```bash
python scripts/api_guard.py store openai --from-env OPENAI_API_KEY
printf "%s" "$OPENAI_API_KEY" | python scripts/api_guard.py store openai --stdin
```

Use only one of `--stdin`, `--from-env`, or `--value`. Empty values are rejected, and a missing environment variable raises an error.

If you ever need raw output or direct argument input, note the exposure risks first:

```bash
python scripts/api_guard.py get openai --reveal
python scripts/api_guard.py store openai --value "<API_KEY>"
```

`--reveal` prints the full secret to stdout, and `--value` can leave the key in shell history or process arguments. Stick to hidden input, stdin, or an existing environment variable whenever possible.

There is no separate `rotate` command. Create a new key in your provider console, overwrite the local entry with `store openai`, verify it with `run`, and then revoke the old key at the provider. Overwriting or deleting a local entry never revokes the remote credential.

</details>

<details>
<summary>Git safety checks, files, and agent setup</summary>

[`.gitignore`](.gitignore) excludes common sensitive patterns such as `.env`, `.env.*`, `*.pem`, `*.key`, `*.p12`, `*.pfx`, `*secret*`, `*token*`, `*.sqlite`, and `*.db`. Ignore rules do not untrack files already in Git and do not replace a secrets scanner. Before committing, you can double-check with:

```bash
git status --short
git diff
git diff --cached
git ls-files --others --exclude-standard
```

The CLI uses only the Python standard library (`argparse`, `ctypes`, `getpass`, `subprocess`) with zero pip dependencies:

- [`api_guard.py`](api-guardian/scripts/api_guard.py): OS storage backends, input validation, masking, and subprocess injection.
- [`SKILL.md`](skills/api-guardian/SKILL.md): agent workflow and secret-handling rules.
- [`openai.yaml`](api-guardian/agents/openai.yaml): agent configuration entry ("Securely store and use API credentials").

Keep the full `api-guardian/` directory intact when integrating with an agent, and follow your host's credential authorization rules.

</details>

<a id="安全边界"></a>
## Security boundaries

<a href="docs/credential-flow.svg"><img src="docs/credential-flow.svg" width="610" alt="Credential flow: hidden input goes to the OS vault, then run injects the credential into a trusted subprocess environment" /></a>

API Guard cuts down on manual copying and plaintext files, but it does not turn child processes into a sandbox or guarantee that a secret can never leak:

- Storage protection depends on your operating system. This is a local utility, not a team secrets service with approvals, remote sync, or central audit logs.
- Run only commands you trust. Child processes and their descendants can read the injected environment variable and can still print, log, or transmit it. Other inherited environment variables remain intact.
- The macOS backend writes through `security add-generic-password -w`, so the secret briefly appears in internal subprocess arguments. Hidden input does not eliminate that exposure.
- An empty `list` does not mean no keys are stored. macOS and Linux do not implement enumeration yet, though known names can still be read or deleted.
- If a key leaks, rotate and revoke it at the provider first, then scrub local files, logs, and Git history. Deleting a local file alone is not enough.

### Can a coding agent still get a key out of the vault?

Yes, if it can run commands under your account. API Guard keeps the key out of project files and masks it in normal output, so an agent that searches your code won't come across it. But the vault opens for your account, and the agent is using your account. It could run `get openai --reveal`, or use `run` to start a command that prints the variable. Malware running as you can do the same.

GitGuardian made the same point about AWS's new credential daemon in December 2026: [without a sandbox, an agent running as you can still ask for credentials](https://blog.gitguardian.com/what-the-aws-credential-daemon-means-for-ai-agent-secrets/).

Two things limit the damage:

- Run the agent in a container, a virtual machine or a separate OS account that can't reach your vault, and start the commands that need the key yourself.
- Store a key with narrow permissions and a low spending limit, and rotate it regularly.

## Related projects

More Agent Skills and tools by [Yuzhang Zhong](https://github.com/yuzhang-zhong):

- [skill-onboarding](https://github.com/yuzhang-zhong/skill-onboarding): read-only probe for newly installed Agent Skills that builds a one-page cheat sheet.
- [runbookpilot](https://github.com/yuzhang-zhong/runbookpilot): deterministic incident diagnosis and remediation console with human approval gates.
- [TraceFork](https://github.com/yuzhang-zhong/TraceFork): branching-tree inspector for comparing same-task GUI and web agent trajectories.
