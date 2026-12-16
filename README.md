# LocalExport LLM Chat — Export Claude, Gemini, ChatGPT & DeepSeek to Clean Vector PDF & Markdown

> **100% Local Processing · ~40KB Manifest V3 · Zero Cloud Upload · Zero Subscription**

- **Install Free on Chrome / Edge / Brave:** [Chrome Web Store — LocalExport LLM Chat](https://chromewebstore.google.com/detail/ijaaokhjipfnbmckfpjfcihfllnimnlh)
- **Optional Lifetime Pro ($9 One-Time):** [Gumroad — LocalExport LLM Chat Pro](https://hungspark35.gumroad.com/l/LocalExportLLMChat)
- **Privacy Policy:** [Zero-Cloud Privacy Policy](https://obtainable-cone-638.notion.site/Privacy-Policy-LocalExport-LLM-Chat-43353fa34679800982b6c25e0bfdd0c4)

---

## Why Not Just Press `Cmd+P`?

Native browser printing on AI chat apps hits fixed scroll containers (clipping long conversations to 1–2 pages), leaves sidebars and UI clutter in the margins, and slices code blocks and tables across page breaks.

Meanwhile, many third-party chat exporters upload your private work conversations to remote servers to render PDFs, rasterize text into blurry `html2canvas` images, or lock basic exports behind a monthly subscription.

**LocalExport LLM Chat** solves this cleanly inside your browser:

| Feature | Browser `Cmd+P` | Cloud PDF Exporters | **LocalExport LLM Chat** |
|---|---|---|---|
| **Privacy** | Local | Uploads chats to server | **100% Local in browser** |
| **PDF Output** | Clipped / broken code blocks | Often blurry image PDF | **Crisp selectable vector PDF** |
| **Markdown & LaTeX** | None | Varies | **Clean `.md` + KaTeX `$...$` math** |
| **Supported Chats** | Any (broken layout) | Often single-platform | **Claude (+ Artifacts), Gemini, ChatGPT, DeepSeek** |
| **Pricing** | Free | $5–$15/month | **Free Markdown + 3 PDFs/day ($9 once for Pro)** |

---

## Key Features

- **100% Local & On-Demand:** Zero background tracking scripts. The reader runs strictly when you click the extension icon on a supported chat tab.
- **Selectable Vector PDF:** Opens a sanitized local print-preview workspace using clean print CSS (`@page`, `break-inside: avoid` on `<pre>` code blocks and tables) powered by Chrome's native vector PDF engine.
- **Unlimited Free Markdown:** Download `.md` files or copy formatted Markdown in one click — preserves headings, tables, fenced code blocks, and KaTeX `<annotation encoding="application/x-tex">` math expressions.
- **Claude Artifacts & Full Unicode:** Captures open Claude Artifacts alongside conversation turns and supports full Unicode / CJK / Vietnamese typography.
- **Optional One-Time Pro ($9 once, no subscription):** Unlimited vector PDF exports without footer, selective message picker (export only the turns you want), **Warm Paper** & **Slate Dark** PDF themes, and clean **Word (`.doc`)** export.

---

## Supported Platforms

- **Claude** (`claude.ai` — including open Artifacts)
- **Google Gemini** (`gemini.google.com`)
- **ChatGPT** (`chatgpt.com` — logged-in & shared/logged-out conversations)
- **DeepSeek** (`chat.deepseek.com`)

---

## Permissions Transparency

- `storage`: Stores your local theme/paper preferences, daily free PDF counter, and optional Pro license status.
- `tabs` + `scripting`: Detects whether the active tab is a supported AI chat and injects the extractor **only on click**.
- `host_permissions`: Scoped strictly to `claude.ai`, `gemini.google.com`, `chatgpt.com`, `chat.deepseek.com`, and `api.gumroad.com` (called only if you manually activate a Pro license key).

---

## Bug Reports & Feature Requests

AI chat platforms update their DOM layouts frequently. If you run into a layout quirk, missing selector, or want to request a format (e.g., Obsidian YAML frontmatter, Perplexity, Firefox), please **[open an Issue](./issues)** in this repository or email `hungvu0907@gmail.com`.