└── agent_backends.py            # MultiSdkReviewEngine (Antigravity, Claude, OpenAI, Host Chat)
<p align="center">
  <img width="640" height="360" alt="gg Medium" src="https://github.com/user-attachments/assets/a6648134-8302-4bde-9848-b0859b2706d8" />
</p>

# mobile-ui-galaxy-gass
<img width="1280" height="652" alt="screens" src="https://github.com/user-attachments/assets/51f208d5-cd71-4052-85b2-9d3ea8902818" />

An interactive Android design and preview canvas mounted directly inside your AI side panel.

Building Android UI with an agent usually stalls out on context drift: the model edits Kotlin blind, you wait on a Gradle rebuild, screenshot the result, paste it back into chat, and describe pixel offsets in prose. `mobile-ui-galaxy-gass` closes that loop by embedding your project's live Jetpack Compose `@Preview` screens and a 60 FPS Android device mirror right next to the chat in Google Antigravity, Claude Desktop, and ChatGPT.

Because the panel renders straight from your active Kotlin tree, the UI and the agent never fall out of sync:

- **Live `@Preview` iteration:** Save a Composable and the side panel hot-reloads in place. Compare `Current` vs. `Proposed` states with perceptual pixel diffs (`@zumer/snapdiff` v0.3.1 + `@zumer/snapdom` v3.7.1, dark-mode delta masks + `% Δ`), an interactive curtain wipe, or 2-up side-by-side frames.
- **Direct spatial feedback (`↗` · `T` · `✥` & `DRAW`):** Draw arrows, type inline labels onto the rendered screen (zero `window.prompt()` calls, safe inside sandboxed Electron and MCP iframes), or sketch quick wireframes on the Liquid Glass `DRAW` tab (Pen, Color, Rectangle/Circle, Arrow, Z-order Layering, Erase, Undo). Every mark hit-tests the `--component-tree` via `@zumer/snapdom` and hands the agent exact `File.kt:line` coordinates.
- **60 FPS physical & cloud devices (`REMOTE`):** Test real touch flows, animations, and hardware navigation in the same panel over local USB / Wi-Fi ADB (`android-cli` H.264/AVC WebCodecs with Back/Home/Recents/Power keys, morphing text-entry dock, and base64 frame-RPC fallback) or remote cloud Android 15 instances (cloud emulator support is currently limited to LimRun via `@limrun/ui` WebRTC).
- **Universal MCP App & SDK router:** Ships as one self-contained `~1.2 MB` HTML resource that runs natively in Antigravity (`aux_pane` `sidecar://human-review-panel/panel/` + `mcp_config.json` + `theme-change` sync), Claude Desktop (`.mcpb` or stdio `ui://human-review-panel/app.html`, `text/html;profile=mcp-app`), and ChatGPT (`HTTPS /mcp` + `@modelcontextprotocol/ext-apps` & `window.openai` bridge). Routes spatial feedback through `google-antigravity`, `claude-agent-sdk` (persistent `ClaudeSDKClient`), `openai-agents` (`Runner.run_streamed` + `codex exec` fallback), or zero-key **Host Chat Passthrough** (`ui/update-model-context` + `ui/message` / `window.openai.sendFollowUpMessage`).

## Architecture

```text
Android Repo (@Preview + --component-tree)   USB ADB (H.264) / LimRun (WebRTC)
                    │                                       │
                    ▼                                       ▼
          ┌───────────────────────────────────────────────────────────┐
          │  tools/journey-review/server.py (FastAPI / SSE / WS / MCP)│
          └─────────┬───────────────────┬───────────────────┬─────────┘
                    │                   │                   │
       sidecar:// + mcp_config    stdio / .mcpb    HTTPS /mcp + ext-apps
                    │                   │                   │
                    ▼                   ▼                   ▼
             Antigravity IDE      Claude Desktop      ChatGPT Web/App
                    └───────────────────┼───────────────────┘
                                        ▼
                 ui://human-review-panel/app.html (~1.2 MB bundle)
             [ Diff / Wipe ]  [ ↗ · T · ✥ Hit-Test ]  [ Draw ]  [ Remote ]
                                        │
                                        ▼
            MultiSdkReviewEngine (Antigravity | Claude | OpenAI | Host Chat)
```

## Quick Start

### 1. Build Bundle & Install Dependencies

```bash
uv venv .venv-review --python 3.12
uv pip install --python .venv-review/bin/python \
  fastapi "uvicorn[standard]" websockets playwright pytest \
  "mcp>=2.0.0" google-antigravity claude-agent-sdk openai-agents

# Compile self-contained single-file MCP App HTML bundle (~1.2 MB)
.venv-review/bin/python scripts/build-mcp-app-bundle.py
```

### 2. Attach a Host

**Google Antigravity IDE**
Installed at `~/.gemini/config/plugins/human-review-panel/` (`aux_pane` sidecar + `mcp_config.json`). Launch via the side-pane `+` menu (`sidecar://human-review-panel/panel/`) or prompt: *"Open the Human Review Panel for this Android project."*

**Anthropic Claude Desktop**
Build the `.mcpb` bundle and auto-register in `~/Library/Application Support/Claude/claude_desktop_config.json` (also writes `tools/journey-review/claude_desktop_config.snippet.json`):

```bash
.venv-review/bin/python scripts/build-claude-desktop-mcpb.py --register-local
```

Alternatively, drag `docs/design-review/human-review-panel.mcpb` into **Settings → Extensions**, or add the stdio block manually:

```json
{
  "mcpServers": {
    "human-review-panel": {
      "command": "/path/to/repo/.venv-review/bin/python",
      "args": [
        "/path/to/repo/tools/journey-review/server.py",
        "--mcp-stdio",
        "--project-dir",
        "/path/to/your/android-app"
      ],
      "env": { "REVIEW_AGENT_BACKEND": "auto" }
    }
  }
}
```
Restart Claude Desktop and prompt: *"Open the Human Review Panel."*

**OpenAI ChatGPT (Desktop & Web)**
ChatGPT reaches MCP servers from OpenAI's backend over HTTPS Streamable HTTP (`/mcp`). Launch the server with automatic tunnel detection (`tunnel-client` → `cloudflared` → `tailscale funnel` → `ngrok`):

```bash
export MCP_AUTH_TOKEN="<secret>" # Optional: enforces Authorization: Bearer <secret> on /mcp
./scripts/start-chatgpt-mcp.sh
```
Paste the printed `https://<your-tunnel-host>/mcp` URL into **Settings → Connectors / Developer Mode → Add Custom MCP Server**.

## MCP Surface

| Kind | Identifier | Visibility | Purpose |
| :--- | :--- | :--- | :--- |
| **Resource** | `ui://human-review-panel/app.html` | Host UI (`text/html;profile=mcp-app`) | Single-file bundle inlining `@modelcontextprotocol/ext-apps`, `@zumer/snapdiff`, `@zumer/snapdom`, and `@limrun/ui`. |
| **Tool** | `open_human_review_panel` | `["model", "app"]` | Mounts the panel inline, fullscreen, or in `aux_pane`. |
| **Tool** | `get_review_feedback` | `["model", "app"]` | Returns vector arrows, inline labels, hit-tested `File.kt:line` targets, comments, and DRAW items. |
| **Tool** | `rerender_compose_previews` | `["model", "app"]` | Re-renders `@Preview` screenshots and pushes updated PNGs to active panels. |
| **App RPCs** | `app_get_state`, `app_get_preview_images`, `app_poll_updates`, `app_save_annotations`, `app_save_draw`, `app_submit_comment`, `app_set_agent_backend`, `app_remote_devices`, `app_usb_frame`, `app_usb_input`, `app_limrun_*` | `["app"]` | App-only JSON-RPC transport driving the sandboxed iframe without direct `localhost` HTTP/SSE access. |

## Environment Variables

| Variable | Description |
| :--- | :--- |
| `ANDROID_PROJECT_DIR` | Default Android repository root to scan and render `@Preview` functions from. |
| `REVIEW_AGENT_BACKEND` | Default SDK router target: `auto` (matches host), `antigravity`, `claude`, `openai`, or `host_chat`. |
| `GEMINI_API_KEY` | Optional key for `google-antigravity` (also accepts Vertex AI ADC and `AGY_LITERT_MODEL_PATH`). |
| `ANTHROPIC_API_KEY` | Optional key for `claude-agent-sdk` (reuses local `claude` CLI auth; falls back to `host_chat` if unset). |
| `OPENAI_API_KEY` | Optional key for `openai-agents` (supports `codex` CLI fallback; falls back to `host_chat` if unset). |
| `LIM_API_KEY` | Optional LimRun key enabling one-click Cloud Android 15 streaming in `REMOTE`. |
| `MCP_AUTH_TOKEN` | Optional Bearer token gating `/mcp` when exposed over a public tunnel. |

## Repository Layout

```text
docs/design-review/
├── index.html                   # Source Liquid Glass UI (Views diff/annotate, Draw, Remote, host bridge)
├── mcp-app.html                 # Built single-file MCP App resource (ui://human-review-panel/app.html)
└── human-review-panel.mcpb      # Claude Desktop extension bundle (.mcpb spec v0.3)
tools/journey-review/
├── server.py                    # FastAPI + SSE + 60 FPS USB WebCodecs WS + MCP entrypoint (--sidecar, --mcp-stdio, /mcp)
├── mcp_app_server.py            # MCPServer (SEP-1865) resource and model/app tool definitions
scripts/
├── build-mcp-app-bundle.py      # Bundles vendored ESM deps via esbuild into mcp-app.html
├── build-claude-desktop-mcpb.py # Packages .mcpb and patches claude_desktop_config.json
└── start-chatgpt-mcp.sh         # Starts /mcp Streamable HTTP with auto-detected HTTPS tunnel
```

## Verification

Runs end-to-end Playwright, MCP stdio, Streamable HTTP, `<iframe sandbox="allow-scripts">` isolation, and live multi-SDK suites:

```bash
.venv-review/bin/pytest \
  tools/journey-review/test_journey_webapp_e2e.py \
  tools/journey-review/test_mcp_cross_host_e2e.py -v
```
