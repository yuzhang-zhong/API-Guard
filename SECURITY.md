# Security Policy

## Reporting a problem

Please open an issue at https://github.com/yuzhang-zhong/API-Guard/issues.
If the details should not be public, open an issue that only asks for a private way to reach me and leave the details out. Don't put a real key in an issue. I'll reply there.

Fixes go to the `main` branch; only the latest version there is supported.

## What the plugin does on your machine

API Guard is a Markdown skill plus one Python script, `skills/api-guardian/scripts/api_guard.py`. It uses only the Python standard library.

- **Where keys are kept:** in the operating system's credential store, under the service name `api-guardian:<name>`. On macOS that is the login Keychain (through `/usr/bin/security`), on Windows the Credential Manager (through the Win32 Credential API), and on Linux the Secret Service (through `secret-tool`). If none is available the script stops; it never writes a key to a file.
- **How a key comes in:** `store` reads it from a hidden prompt, from stdin (`--stdin`), from an environment variable (`--from-env`), or from `--value`. Avoid `--value`: the key then shows up in your shell history and process list.
- **How a key goes out:** `run <name> <ENV_VAR> -- <command>` starts that one command with the key in the named environment variable. `get` prints a masked value unless you pass `--reveal`.
- **Network:** none. The script makes no network requests and sends no telemetry.
- **Other programs:** only the credential tools above, and the command you ask `run` to start.

## Limits

- The command you start with `run`, and anything that command starts, can read the key. API Guard narrows where a key sits; it does not contain a malicious program.
- A coding agent or any other program that runs commands under your account can ask the vault for a key, for example with `get <name> --reveal`. To prevent that, run the agent somewhere that can't reach your vault.
- On macOS, `store` hands the key to `/usr/bin/security` as a command-line argument, so another process running as you could see it in the process list for that moment.
- On Linux the key is read by `secret-tool` from stdin and is not put on the command line.
- If you ask your coding agent to store a key by pasting it into the chat, the key is in the agent's context and goes wherever that context goes. Typing it at the hidden prompt keeps it out of the chat.
