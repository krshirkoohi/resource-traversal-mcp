<img width="1200" height="896" alt="image" src="https://github.com/user-attachments/assets/5970123c-5114-4e28-937c-646da1131106" />

# Resource Traversal MCP

AI assistants cannot always read the pages you use in your browser, especially
when those pages require a login.

Resource Traversal MCP is a TypeScript server that gives an MCP-compatible AI
assistant a way to retrieve web content and return it as Markdown. It uses a
local Chromium session that you set up by signing in yourself.

For example, you can ask an assistant to read and summarise a Notion page that
you have permission to access, without copying the page into the chat.

## Features

- Reads public pages and pages available through your saved browser session.
- Uses site-specific extractors for services including Notion, Slack and ChatGPT.
- Provides a general-purpose extractor for other pages.
- Exposes tools to retrieve a page and check for a local authentication profile.

## Limitations

- Extraction depends on the site’s layout and may break when the site changes.
- Saved sessions expire and may need a fresh login.
- Some content, including Google Docs, may not extract reliably.
- Use the server only with content you are authorised to access.

**Developer:** Kavia Shirkoohi ([shirkoohi.com](https://shirkoohi.com))

---

## Architecture & Data Flow

```mermaid
flowchart LR
    A[AI Agent / MCP Client] -->|traverse_resource| B[Resource Traversal MCP]
    B --> C{Service Detector}
    C -->|Notion| D[Notion Block Parser]
    C -->|AI Chats| E[Chat History Scroller]
    C -->|Slack / Discord| F[Thread & Message Extractor]
    C -->|Generic / Public Web| G[Universal Readability Extractor]
    
    H[(.auth/ Master Profile)] -.->|Hardware-Locked Session| I[Native Chromium Headless]
    I --> D & E & F & G
    D & E & F & G --> J[Clean Markdown Document]
    J --> A
```

---

## Prerequisites

Before starting, ensure you have the following installed:
- **[Bun](https://bun.sh):** Fast JavaScript runtime (`curl -fsSL https://bun.sh/install | bash`).
- **Google Chrome:** Required for the native headless engine and hardware encryption profile.

---

## Quick Start

### 1. Install Dependencies
```bash
bun install
```

### 2. The Universal Auth Key (One-Time Login)
Unlock any service for your AI in seconds:
```bash
bun run auth [URL]
```
*Examples:*
* Notion: `bun run auth https://app.notion.com`
* ChatGPT: `bun run auth https://chatgpt.com`
* Slack: `bun run auth https://app.slack.com`

Log in manually in the browser window that opens, then close the browser. Your session cookies and localStorage are securely stored in `.auth/` using OS-level hardware encryption.

### 3. Run the Automated Test Suite
Verify that all extractors, service detection rules, and headless browser engines are healthy:
```bash
bun run test
```

---

## MCP Client Configuration

Add the server to your MCP client configuration (e.g. `claude_desktop_config.json`, Antigravity `settings.json`, Cursor `.cursor/mcp.json`, or Windsurf):

```json
{
  "mcpServers": {
    "resource-traversal": {
      "command": "bun",
      "args": ["run", "/path/to/resource-traversal-mcp/index.ts"]
    }
  }
}
```

---

## Available Tools

| Tool | Parameters | Description |
|:---|:---|:---|
| **`traverse_resource`** | `url` *(string, required)*<br>`raw` *(boolean, optional)* | Traverses any authenticated or public URL, applies domain-specific extraction, and returns clean Markdown. Set `raw: true` to bypass specialized extractors. |
| **`check_auth`** | *(none)* | Checks whether a valid local `.auth/` master profile session exists. |

---

## Supported Portals & Extraction Capabilities

| Category | Supported Platforms | Features & Handling |
|:---|:---|:---|
| **Workspaces & Notes** | ✅ **Notion** (`notion.so`, `notion.site`, `app.notion.com`), Google Docs, NotebookLM | Structural block hierarchy (`#` headings, `- [x]` checklists, toggles, callouts, code blocks, quote blocks) |
| **AI Conversations** | ✅ **Gemini**, **ChatGPT**, **Grok** | Automatic scroll-back to load full conversation history and message roles (`**User:**` vs `**Assistant:**`) |
| **Messaging & Communities** | ✅ **Slack**, **Discord** | Channel archives, message threads, direct messages, and timestamped author labels |
| **Repositories & Bookmarks** | ✅ **GitHub**, 🧪 **Raindrop.io** | Repository code/issue inspection, bookmark lists |
| **Universal Fallback** | ✅ **Any Arbitrary URL / Documentation / Article** | Semantic content isolation (`<main>`, `<article>`), stripping cookie banners, popups, headers, and footer noise |

---

## 🏗️ Modular Extensibility & Self-Healing

The project is structured as a **Modular Ecosystem**:
- **Custom Adapters:** Add new site extractors to [`lib/extractors.ts`](./lib/extractors.ts) in just a few lines of code.
- **Universal Fallback:** When a site changes its layout or an unsupported URL is supplied, the tool automatically uses `extractGeneric` to ensure no link is a dead end.
- **Self-Healing Strategy:** System prompts in [`SYSTEM_PROMPTS.md`](./SYSTEM_PROMPTS.md) instruct AI agents to detect DOM drift and dynamically adapt or suggest selector patches.

---

## 🔒 Privacy & Security

- **Local-First:** Your credentials, tokens, and cookies never leave your local machine.
- **Zero-Cloud:** No intermediary proxies or servers. Traffic flows directly between Chromium and the target service.
- **Consensual Observation:** The AI only enters portals you explicitly unlock via `bun run auth`.

---

## ⚠️ Honest Limitations & Edge Cases

1. **No Dedicated Linear or Jira Extractors:** `SERVICE_PATTERNS` only routes Notion, Gemini, ChatGPT, Grok, Slack, Discord, Google Docs, NotebookLM, and Raindrop.io. Other apps (such as Linear or Jira) have no custom DOM extractors and fall back to `extractGeneric`.
2. **Google Docs Canvas Rendering:** Text in Google Docs is rendered to a `<canvas>` element rather than standard DOM nodes, making DOM text extraction unreliable. Use a dedicated Google Drive/Docs API MCP server where character-level fidelity is required.
3. **Session Lifespans:** Local `.auth/` cookies eventually expire. When a login wall is encountered, run `bun run auth [URL]` to refresh the session.
4. **SPA Hydration Delay:** Heavy Single Page Applications (Notion, Slack, Discord) may take 15–30 seconds during initial cold-start hydration while client bundles load.

---
