# agent-transcripts

[English](README.md) | [Русский](README.ru.md)

CLI scripts for exporting local AI agent sessions (`pi`, `pi` subagents, and `bb-ide`) into compact JSON files ready for analysis in web chats (Gemini / AI Studio).

## Why
- **Web-chat friendly:** converts `.jsonl` / `.jsonl.zst` into a single-line valid `.json` (`jq -sc '.'`), stripping whitespace and newlines without losing data.
- **Clean `$HOME`:** saves exports into `~/.cache/transcripts` (configurable via `TRANSCRIPT_OUT_DIR`).
- **Ready to paste:** automatically copies the exported file path to the X11 clipboard (`xclip`) and prints it to stdout.

## Commands
Argument `N` (defaults to `1`) works like `HEAD~N`: `1` is the current/latest session, `2` is the previous one, etc.

- `pi-last [N]` — export a terminal **Pi Agent** session (`~/.pi/agent/sessions`).
- `pi-sub-last [N]` — export a **Pi** subagent session (`~/.pi/agent/subagent-sessions`).
- `bb-last [N]` — export a **bb-ide** thread (`bb thread list` -> sorted by `updated_at` -> `bb thread export`).

## Configuration (Environment Variables)
- `TRANSCRIPT_OUT_DIR` — output directory (default: `~/.cache/transcripts`).
- `PI_CODING_AGENT_SESSION_DIR` — path to Pi sessions (default: `~/.pi/agent/sessions`).
- `PI_SUBAGENT_SESSION_DIR` — path to Pi subagent sessions (default: `~/.pi/agent/subagent-sessions`).

## Dependencies
`bash`, `jq`, `zstd`, `bb`, `xclip` (optional, for clipboard copy).

## Installation
```bash
mkdir -p ~/.local/bin
cp pi-last pi-sub-last bb-last ~/.local/bin/
chmod +x ~/.local/bin/{pi-last,pi-sub-last,bb-last}
```
