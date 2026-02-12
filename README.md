# pi-skill-browser-use

A [pi](https://github.com/badlogic/pi) skill package for [browser-use](https://github.com/browser-use/browser-use) — AI-powered browser automation from the command line.

## What it does

When pi needs to browse the web, fill forms, click buttons, take screenshots, or extract data from web pages, this skill teaches it to use the `browser-use` CLI. The CLI maintains persistent browser sessions across commands for fast, multi-step workflows.

### Capabilities

| Command | Description |
|---------|-------------|
| `browser-use open <url>` | Navigate to URL (starts browser if needed) |
| `browser-use state` | Get clickable elements with indices |
| `browser-use click <index>` | Click element by index |
| `browser-use type "text"` | Type text into focused element |
| `browser-use input <index> "text"` | Click element, then type |
| `browser-use keys "Enter"` | Send keyboard keys / combos |
| `browser-use screenshot [path]` | Take screenshot |
| `browser-use eval "js"` | Execute JavaScript |
| `browser-use scroll down/up` | Scroll the page |
| `browser-use select <index> "opt"` | Select dropdown option |
| `browser-use hover/dblclick/rightclick` | Additional interactions |
| `browser-use cookies get/set/clear/export/import` | Cookie management |
| `browser-use wait selector/text` | Wait for elements/text |
| `browser-use get title/html/text/value/attributes/bbox` | Info retrieval |
| `browser-use python "code"` | Persistent Python session |
| `browser-use run "task"` | AI agent for complex tasks |
| `browser-use sessions` | List active sessions |
| `browser-use close` | Close browser |

### Browser modes

- **chromium** — fast, isolated, headless by default
- **real** — your Chrome with cookies, logins, extensions
- **remote** — cloud browser with proxy support (requires API key)

## Prerequisites

- Python 3.11+ with [uv](https://docs.astral.sh/uv/)
- `browser-use` CLI installed:
  ```bash
  uv pip install "browser-use[cli]"
  browser-use install   # install Chromium
  ```

## Install

```bash
# From git (global)
pi install https://github.com/picassio/pi-skill-browser-use

# Project-local install
pi install -l https://github.com/picassio/pi-skill-browser-use

# From a local clone
pi install /path/to/pi-skill-browser-use
```

## Usage

Once installed, the skill is auto-discovered. Just ask pi to browse the web:

```
> Open https://news.ycombinator.com and get the top 5 article titles
```

Or invoke explicitly:

```
/skill:browser-use Fill the contact form on https://example.com/contact
```

## Structure

```
pi-skill-browser-use/
├── package.json
├── README.md
├── LICENSE
└── skills/
    └── browser-use/
        └── SKILL.md
```

## Credits

Skill content from [browser-use/browser-use](https://github.com/browser-use/browser-use), repackaged as a pi skill following the [Agent Skills](https://agentskills.io) standard.

## License

MIT
