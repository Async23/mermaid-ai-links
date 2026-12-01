# mermaid-ai-links

[![CI](https://github.com/Async23/mermaid-ai-links/actions/workflows/ci.yml/badge.svg?style=flat-square)](https://github.com/Async23/mermaid-ai-links/actions/workflows/ci.yml)
[![npm](https://img.shields.io/npm/v/mermaid-ai-links?style=flat-square)](https://www.npmjs.com/package/mermaid-ai-links)
[![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat-square&logo=python&logoColor=white)](pyproject.toml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE)

**English** · [简体中文](README_CN.md)

Sync and open local Markdown Mermaid blocks in [Mermaid Chart](https://mermaid.ai/) (`mermaid.ai`) via a shared **CLI**, **signed loopback HTTP bridge**, and **MCP stdio server** over **single-target Chrome CDP** — with zero editor plugins.

Works with any Markdown file at any absolute path in **Typora**, **VS Code**, and **Obsidian**, without tying you to a specific knowledge base or vault. For C4 L1/L2/L3 diagrams, see [`docs/C4.md`](docs/C4.md).

> [!IMPORTANT]
> This is an experimental, unofficial macOS browser automation tool and is not affiliated with or endorsed by Mermaid Chart / Mermaid.ai. Review the [Mermaid Chart Terms of Use](https://mermaid.ai/terms-of-use/) before use and ensure automated access and diagram contents comply with your account, organizational policies, and service terms.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/workflow-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="docs/media/workflow-light.svg" />
  <img alt="mermaid-ai-links split-view workflow: local Markdown Mermaid block synced with a signed loopback link and opened live in Mermaid Chart via single-target Chrome CDP (synthetic demo data)" src="docs/media/workflow-light.svg" width="100%" />
</picture>

## Walkthrough Demo

![End-to-end walkthrough of mermaid-ai-links syncing a local Markdown Mermaid block, opening it via single-target Chrome CDP, and editing without re-syncing (synthetic demo data)](docs/media/demo.gif)

## How It Works

`mermaid-ai-links` inserts and maintains **exactly one** standard loopback HTTP link (default label: `↗ 在 Mermaid.ai 打开`, *"Open in Mermaid.ai"*) directly above each Mermaid fenced code block:

````md
[↗ 在 Mermaid.ai 打开](http://127.0.0.1:38473/v1/open/...)
```mermaid
flowchart TB
    source_node["Current Markdown Source"] --> scratch_node["Shared Mermaid.ai Scratch Diagram"]
```
````

One package exposes three entrypoints backed by a single shared core:

- **CLI**: `mermaid-ai-links` for humans and scripts (`sync`, `list`, `open`, `doctor`, `start`/`status`/`stop`).
- **HTTP**: Plain `http://127.0.0.1:38473` links clicked directly inside Typora, VS Code Markdown Preview, or Obsidian — no editor plugins required.
- **MCP**: `mermaid-ai-links mcp` over stdio for AI coding hosts such as Claude, Codex, and Cursor (`doctor`, `list_diagrams`, `sync_document`, `open_diagram`).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/architecture-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="docs/media/architecture-light.svg" />
  <img alt="mermaid-ai-links architecture and click flow from local Markdown editors, CLI, and MCP through the signed loopback HTTP bridge and single-target Chrome CDP to Mermaid Chart" src="docs/media/architecture-light.svg" width="100%" />
</picture>

Links do **not** embed a snapshot of your Mermaid code. Editing diagram syntax inside an existing block leaves its link untouched; the next click always reads the latest source from disk. Run `mermaid-ai-links sync` again only after adding, deleting, duplicating, or moving whole blocks or files.

> [!NOTE]
> Signed link tokens encode the document's absolute path (authenticated with HMAC-SHA256, not encrypted). Never commit locally generated signed links to public repositories. This repo's [`docs/C4.md`](docs/C4.md) therefore keeps clean Mermaid source only; use a Git-ignored `docs/*.local.md` copy for clickable local links.

## Runtime Boundaries & Guarantees

- **Single shared scratch diagram**: All Mermaid blocks open into one configured `__inject_scratch__` diagram; each new open replaces the previous contents.
- **One link per block**: `sync` replaces stale adjacent App links and removes legacy Mermaid Live links, keeping one managed link per block.
- **Loopback + HMAC-SHA256**: The HTTP bridge binds strictly to `127.0.0.1` and verifies an HMAC signature covering the absolute file path and stable `block_id`.
- **Derived MCP control auth**: `open_diagram` (MCP) and `open` (CLI) talk to the running HTTP bridge with a derived control token; the raw signing secret is never sent over MCP or HTTP requests.
- **Trusted local host permissions**: MCP stdio inherits the launching user's file permissions and only reads/writes `.md` / `.markdown` paths explicitly passed in tool calls; configure it only in trusted local AI hosts.
- **Safe `HEAD` handling**: `HEAD` requests never trigger browser injection, preventing link previewers from causing side effects.
- **Manual service lifecycle**: Supports explicit `start`/`status`/`stop` only — **never creates, loads, or modifies macOS LaunchAgents**.
- **Non-intrusive single-target CDP**: Connects only to the target Mermaid.ai tab's native CDP WebSocket (`127.0.0.1:9222`), never attaches to or initializes other tabs in your daily Chrome, and drives Monaco via CDP focus emulation without bringing Chrome to the foreground.
- **Fail-safe visual masking**: Covers the shared draft with an in-page loading mask during injection and lifts it only after preview verification succeeds. Transient CDP/Monaco failures automatically retry once in the same tab; persistent failure navigates the tab to a local error page with a Retry action instead of leaving the stale chart visible.
- **Typed job supersession**: Newer opens cleanly supersede in-flight jobs via a dedicated `superseded` state rather than surfacing false errors.
- **Persistent diagnostics**: Every attempt, retry, and error is logged with `job_id` and attempt count under `~/.local/state/mermaid-ai-inject/link-server.log`.

## 1. Shared Scratch Diagram & Chrome CDP

Create an editable Code Editor diagram in Mermaid Chart (recommended name: `__inject_scratch__`). Its URL has the form:

```text
https://mermaid.ai/app/projects/<PROJECT_ID>/diagrams/<DIAGRAM_ID>/version/<VERSION>/edit
```

If your daily Chrome already runs with `--remote-debugging-port=9222`, reuse it directly — there is no need to launch a second browser, because the CDP adapter attaches exclusively to the active Mermaid.ai target tab.

Alternatively, launch a dedicated Chrome profile with CDP enabled:

```zsh
CHROME='/Applications/Google Chrome.app/Contents/MacOS/Google Chrome'
PROFILE="$HOME/Library/Application Support/Google/Chrome-Mermaid-AI"
"$CHROME" \
  --remote-debugging-port=9222 \
  --user-data-dir="$PROFILE" \
  --no-first-run \
  --no-default-browser-check
```

Sign in to `mermaid.ai` once in that Chrome instance. External links clicked in Typora, VS Code, or Obsidian must open in the same Chrome instance targeted by `cdp_url` so the bridge can locate the clicked tab. Verify CDP availability:

```zsh
curl -fsS http://127.0.0.1:9222/json/version
```

## 2. Installation & Configuration

### Prerequisites

- macOS
- Python 3.11+
- [`uv`](https://docs.astral.sh/uv/)
- Google Chrome running with CDP enabled (daily instance or dedicated profile)
- An editable Mermaid Chart scratch diagram

`mermaid-ai-links` connects directly to Chrome over native target WebSockets without downloading Playwright or bundling a browser.

Install via `uv`:

```zsh
uv tool install git+https://github.com/Async23/mermaid-ai-links.git@v0.2.3
```

Or run via `npm`/`npx` (uses the same locked Python core; still requires Python 3.11+ and `uv`):

```zsh
npx -y mermaid-ai-links@latest --version
npx -y mermaid-ai-links@latest doctor
```

From source:

```zsh
git clone https://github.com/Async23/mermaid-ai-links.git
cd mermaid-ai-links
uv sync --locked --all-groups
uv tool install --force --editable .
```

Initialize local configuration:

```zsh
mkdir -p ~/.config/mermaid-ai-inject
CONFIG="$HOME/.config/mermaid-ai-inject/config.yaml"
test -e "$CONFIG" || \
  curl -fsSL \
    https://raw.githubusercontent.com/Async23/mermaid-ai-links/v0.2.3/config.example.yaml \
    -o "$CONFIG"
chmod 600 ~/.config/mermaid-ai-inject/config.yaml
```

If developing from source, `cp config.example.yaml "$CONFIG"` works identically. `uv tool install` does **not** create this file automatically; edit `edit_url` to point to your scratch diagram (all other keys have defaults, so a minimal config only needs `edit_url`). Cookies, tokens, signing secrets, and real config files are never committed to Git.

The local HMAC signing secret is generated automatically on first `sync` with mode `0600`:

```text
~/.config/mermaid-ai-inject/link-secret
```

Deleting or rotating this secret invalidates previous links; run `mermaid-ai-links sync` to regenerate them.

To try clickable links against this repository's three C4 diagrams, create a Git-ignored local copy:

```zsh
cp docs/C4.md docs/C4.local.md
mermaid-ai-links sync docs/C4.local.md
```

## 3. Syncing & Listing Markdown Links

```zsh
# Insert or update one signed link above each Mermaid block
mermaid-ai-links sync /absolute/path/to/note.md

# Dry check (exits 1 if updates are needed)
mermaid-ai-links sync --check /absolute/path/to/note.md

# List Mermaid blocks, line ranges, block_id, and link status
mermaid-ai-links list /absolute/path/to/note.md
```

The syncer handles backtick and tilde fences, multiple blocks, Unicode/CJK text, and CRLF line endings while ignoring nested pseudo-Mermaid snippets inside other code fences. Re-running `sync` is idempotent and collapses accidental blank lines between a link and its fence while preserving the existing `block_id`.

At click time, blank lines between a link and its fence are tolerated without modifying the file. If body text separates a link from a unique candidate diagram, the local error page offers an explicit **Auto-repair and open** action; if multiple candidates exist, it halts to avoid opening the wrong diagram.

Because each link carries a stable `block_id`:

- **Editing Mermaid code**: No re-sync required.
- **Inserting another Mermaid block earlier in the file**: Existing links still resolve to their original blocks.
- **Copying, deleting, or moving blocks/links**: Run `mermaid-ai-links sync` once to clean up.
- **Renaming or moving the Markdown file**: Run `mermaid-ai-links sync` to re-sign the new path.

## 4. Running the Local Link Bridge

```zsh
mermaid-ai-links start
mermaid-ai-links status
```

`start` is the explicit background entrypoint; it never installs login items or system daemons. Runtime files live at:

```text
~/.local/state/mermaid-ai-inject/link-server.pid
~/.local/state/mermaid-ai-inject/link-server.log
```

Stop or run in the foreground:

```zsh
mermaid-ai-links stop
mermaid-ai-links serve
```

Check health and run full diagnostics (config, signing secret, bridge, and Chrome/CDP):

```zsh
curl -fsS http://127.0.0.1:38473/healthz
mermaid-ai-links doctor
```

## 5. Using in Typora, VS Code, and Obsidian

With the bridge `RUNNING`, open your synced `.md` file in any editor:

1. **Typora**: Click the managed `[↗ 在 Mermaid.ai 打开]` (*Open in Mermaid.ai*) link directly.
2. **VS Code**: Click in Markdown Preview, or Cmd-click in the source editor.
3. **Obsidian**: Click in Reading view, or open external links per your Obsidian mode in Live Preview / Source view.

All three hand the standard `http://127.0.0.1:38473` link to Chrome. The bridge returns a fast local waiting page, runs CDP preflight, and navigates the same tab to the scratch diagram with a one-time `#mermaid-ai-inject=...` marker. The adapter locates only that tab via `/json/list`, attaches to its WebSocket, covers the stale draft with a loading mask, writes the latest code into Monaco, verifies the SVG preview, enables **Auto-Layout: Adaptive**, collapses the Code panel, and strips the marker with `history.replaceState` so the address bar returns to the exact clean edit URL.

## 6. MCP Server

`mermaid-ai-links mcp` runs a stdio MCP adapter over the same shared application core (without opening another port).

| Tool | Purpose | Parameters |
| --- | --- | --- |
| `doctor` | Check config, signing secret, local bridge, and Chrome/CDP readiness | None |
| `list_diagrams` | List Mermaid blocks and managed-link status in one Markdown file | `document` (required `.md` / `.markdown` path) |
| `sync_document` | Generate or verify one local Mermaid.ai link per Mermaid block | `document` (required); `check_only` (optional, default `false`) |
| `open_diagram` | Open one Mermaid block in the shared scratch diagram (overwrites draft) | `document` (required); provide either `block_id` or 1-based `block_index` |

- `doctor`, `list_diagrams`, and `sync_document` work without the HTTP bridge running.
- `open_diagram` requires `mermaid-ai-links start` and routes through the authenticated loopback control endpoint so a single bridge lock serializes Chrome CDP writes.

MCP configuration using the installed CLI:

```json
{
  "mcpServers": {
    "mermaid-ai-links": {
      "command": "mermaid-ai-links",
      "args": ["mcp"]
    }
  }
}
```

If your AI host does not inherit `~/.local/bin` in `PATH`, use the expanded absolute path to `mermaid-ai-links`.

MCP configuration using `npx`:

```json
{
  "mcpServers": {
    "mermaid-ai-links": {
      "command": "npx",
      "args": ["-y", "mermaid-ai-links@latest", "mcp"]
    }
  }
}
```

The same open flow is also available from the CLI:

```zsh
mermaid-ai-links open /absolute/path/to/note.md --block-index 1
mermaid-ai-links open /absolute/path/to/note.md --block-id <BLOCK_ID>
```

The MCP Python SDK is intentionally pinned to stable `1.x` (`<2`) until v2 stabilizes.

## 7. Direct Injection CLI

For quick scripting or diagnostics without Markdown links:

```zsh
inject-mermaid-ai --code $'flowchart TB\n  Hello-->World'

inject-mermaid-ai \
  --file /absolute/path/to/note.md \
  --block 1

inject-mermaid-ai --file /absolute/path/to/note.md --line 104

# Extract and validate only, without connecting to Chrome
inject-mermaid-ai --file note.md --block 3 --dry-run
```

## 8. Troubleshooting

### Browser cannot connect to `127.0.0.1:38473`

```zsh
mermaid-ai-links status
mermaid-ai-links start
mermaid-ai-links doctor
```

### Invalid signature or detached link

```zsh
mermaid-ai-links sync /absolute/path/to/note.md
```

Do not hand-edit the link URL (you may customize the display text, though keeping the default label is recommended).

### Chrome/CDP unavailable

```zsh
curl -fsS http://127.0.0.1:9222/json/version
lsof -nP -iTCP:9222 -sTCP:LISTEN
```

`launch_if_needed` defaults to `false`, so clicking a link never spawns a surprise Chrome window. Confirm your daily Chrome or dedicated profile was started with `--remote-debugging-port=9222`.

### Mermaid.ai signed out, editor timeout, or preview error

- Verify you are signed in to Mermaid Chart with edit permissions in the Chrome instance matching `cdp_url`.
- Confirm the target page is a Code Editor diagram with Auto-Update enabled.
- Inspect `~/.local/state/mermaid-ai-inject/link-server.log` for `inject attempt FAILED` entries with attempt counts and underlying errors.
- Run `inject-mermaid-ai --dry-run` to confirm the extracted Mermaid source.

Failed opens never leave the previous diagram masquerading as the new result; after retrying once, the tab navigates to the local failure page with a Retry button.

## 9. Automated Tests & E2E Verification

```zsh
# Unit, HTTP integration, and real stdio MCP protocol tests
uv run -m unittest discover -s tests -p 'test_*.py'

# Lint, format check, and package build
uv run ruff check src tests
uv run ruff format --check src tests
uv build

# Real browser E2E (creates background target tabs, verifies latest disk read & preview DOM)
mermaid-ai-links start
uv run tests/e2e_links.py

# Verify failure-page navigation only
uv run tests/e2e_links.py --failure-only
```

The E2E script first simulates two consecutive injection failures to prove the tab leaves the stale draft for the retryable local error page, then edits a temporary Markdown note after `sync` and triggers macOS `open -g` to verify the click reads the updated source from disk, clears the one-time fragment, and restores the exact edit URL without activating foreground windows.

## 10. Project Governance

- Security vulnerabilities: report privately per [`SECURITY.md`](SECURITY.md).
- Contributing: see [`CONTRIBUTING.md`](CONTRIBUTING.md).
- Code of conduct: see [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md).
- Architecture (C4 L1/L2/L3): see [`docs/C4.md`](docs/C4.md).
- License: [MIT](LICENSE).
