# dsh-wsl-playwright

> **DSH 0.4.0-alpha.1:** verified against DeepSeek Harness `0.4.0-alpha.1` (`engines.dsh: ^0.4.0-alpha.1`).

> **Languages:** [中文（首页）](./README.md) · **English** (this file)

Headless Playwright fetch (title + body text) in WSL.

| | |
|---|---|
| Version | **0.1.0** |
| Kit | Optional companion to [dsh-wsl-kit](https://github.com/173787247/dsh-wsl-kit); not in `install.sh` |

## Install

```sh
dsh plugin --profile web add github:173787247/dsh-wsl-playwright
```

Batch link (optional): `bash dsh-wsl-kit/scripts/link-linux-plugins.sh`

## Tools

| Tool | Role |
|------|------|
| `pw_status` | npx/node available |
| `pw_fetch` | headless fetch URL |

## Config

`timeoutMs / maxChars`

Prefer `dsh-wsl-browser` for interactive Windows browsing. Do not dual-drive. First run may download browsers via npx.

## Compatibility

| Field | Value |
|-------|-------|
| **Plugin** | `dsh-wsl-playwright` **0.1.1** |
| **Minimum dsh** | ≥ **0.4.0-alpha.1** (web UI one-shot `?token=` on Windows relay `:3081`) |
| **Latest verified** | See [dsh-wsl-kit Compatibility](https://github.com/173787247/dsh-wsl-kit#compatibility-2026-09) (currently **`0.4.0-alpha.1`**) — single source of truth for the suite |
| **Kit set** | optional (not in `install.sh` / `KIT_SET=daily` by default) |

## License

MIT
