<div align="center">

<img src="https://avatars.githubusercontent.com/u/92805956?v=4" width="120" style="border-radius: 50%;" alt="Tomas Demo"/>

# Claude Skills Collection

### by **Tomas Demo**

*Building with AI — Skills, tools and automations for Claude Code*

[![Instagram](https://img.shields.io/badge/Instagram-%23E4405F.svg?style=for-the-badge&logo=Instagram&logoColor=white)](https://www.instagram.com/tomas.demo.tech/)
[![TikTok](https://img.shields.io/badge/TikTok-%23000000.svg?style=for-the-badge&logo=TikTok&logoColor=white)](https://www.tiktok.com/@tomas.demo.tech)
[![YouTube](https://img.shields.io/badge/YouTube-%23FF0000.svg?style=for-the-badge&logo=YouTube&logoColor=white)](https://www.youtube.com/@tomas.demo1)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?style=for-the-badge&logo=LinkedIn&logoColor=white)](https://www.linkedin.com/in/tomas-demo/)

---

</div>

## What are Claude Skills?

**Claude Skills** are modular, reusable instruction sets that extend Claude Code's capabilities in a specific domain. Each skill lives in its own folder as a `skill.md` file and is automatically loaded by Claude when it detects the relevant context — no manual prompting required.

Think of them as **plugins for Claude Code**: you install them once and Claude activates the right one based on what you're working on.

### How they work

1. A skill folder contains a `skill.md` file with a `description` field in its frontmatter
2. Claude Code reads that description to decide when to trigger the skill
3. When triggered, Claude follows the skill's specialized instructions and uses any helper scripts, templates, or reference docs in the folder
4. The result is a deeply specialized assistant that knows exactly how to handle that task

---

## Skills in this Collection

### 🎨 Creative & Design

| Skill | Trigger | Description |
|-------|---------|-------------|
| [algorithmic-art](algorithmic-art/) | *generative art, flow fields, p5.js, algorithmic art* | Creates computational art using p5.js with seeded randomness and interactive parameter exploration. Produces `.md` philosophy files, `.html` interactive viewers, and `.js` generative algorithm files. |
| [canvas-design](canvas-design/) | *poster, visual design, art, static piece* | Creates beautiful visual art as `.png` and `.pdf` files using a two-step process: first a design philosophy, then expression on canvas. Designed to produce original, non-templated work. |
| [frontend-design](frontend-design/) | *web component, UI, landing page, dashboard, React, HTML/CSS* | Generates distinctive, production-grade frontend interfaces. Avoids generic AI aesthetics by committing to bold design directions — brutalist, luxury, retro-futuristic, editorial, and more. |
| [theme-factory](theme-factory/) | *theme, styling, colors, fonts, slides, artifact* | A toolkit of 10 pre-set professional themes (color palettes + font pairings) that can be applied to any artifact: slides, docs, HTML pages, and more. Can also generate custom themes on-the-fly. |
| [slack-gif-creator](slack-gif-creator/) | *animated GIF, Slack emoji, GIF for Slack* | Creates animated GIFs optimized for Slack's constraints (128x128 emoji or 480x480 messages). Includes validation tools, animation concepts, and file-size guidance. |

---

### 📄 Document & File Processing

| Skill | Trigger | Description |
|-------|---------|-------------|
| [pdf](pdf/) | *PDF, .pdf, extract text, merge PDF, OCR* | Full PDF processing: read/extract text and tables, merge, split, rotate, watermark, create new PDFs, fill forms, encrypt/decrypt, extract images, and OCR scanned documents. Uses `pypdf` and Python tooling. |
| [docx](docx/) | *Word doc, .docx, Word document, memo, letter, report* | Create, edit, and analyze Word documents. Handles tables of contents, headings, page numbers, letterheads, tracked changes, comments, and image insertion. Uses `docx-js` for creation and XML manipulation for editing. |
| [pptx](pptx/) | *deck, slides, presentation, .pptx, pitch deck* | End-to-end PowerPoint support: create from scratch, edit existing decks, read and extract content, work with templates, layouts, speaker notes, and comments. |
| [xlsx](xlsx/) | *spreadsheet, .xlsx, .csv, .tsv, Excel, tabular data* | Create, edit, and transform spreadsheets. Handles formula computation, formatting, charting, data cleaning, and format conversion. Enforces zero formula errors and professional styling standards. |

---

### 🤖 AI & Development

| Skill | Trigger | Description |
|-------|---------|-------------|
| [claude-api](claude-api/) | *Anthropic SDK, `anthropic` import, Claude API, Agent SDK* | Guides building LLM-powered applications with the Claude API. Defaults to Claude Opus 4.6, adaptive thinking, and streaming. Supports Python and TypeScript/Node. |
| [mcp-builder](mcp-builder/) | *MCP server, Model Context Protocol, integrate external API* | Step-by-step guide for creating high-quality MCP servers in Python (FastMCP) or TypeScript (MCP SDK). Covers tool design, error handling, and best practices for LLM-friendly APIs. |
| [webapp-testing](webapp-testing/) | *test local app, Playwright, browser testing, UI behavior, screenshot* | Interacts with and tests local web applications using Playwright. Captures screenshots, reads browser logs, verifies UI behavior, and supports multi-server setups. |

---

### 🎬 Video & Animation

| Skill | Trigger | Description |
|-------|---------|-------------|
| [remotion-best-practices](remotion-best-practices/) | *Remotion, video in React, animation, composition* | Domain-specific best practices for Remotion (video creation in React). Includes specialized rules for captions/subtitles, FFmpeg operations, and audio visualization. |

---

### ✍️ Content & Communication

| Skill | Trigger | Description |
|-------|---------|-------------|
| [doc-coauthoring](doc-coauthoring/) | *write docs, proposal, spec, PRD, design doc, RFC* | A structured three-stage co-authoring workflow: Context Gathering → Refinement & Structure → Reader Testing. Helps users efficiently produce polished technical docs and proposals. |
| [internal-comms](internal-comms/) | *status report, leadership update, newsletter, FAQ, incident report* | Writes internal communications in company-standard formats: 3P updates (Progress/Plans/Problems), newsletters, FAQs, incident reports, and project updates. |
| [brand-guidelines](brand-guidelines/) | *brand colors, Anthropic brand, visual identity, corporate style* | Applies Anthropic's official brand colors, typography, and design standards to any artifact. Use when Anthropic's look-and-feel should be applied to docs, slides, or UI. |

---

### 🛠️ Meta & Tooling

| Skill | Trigger | Description |
|-------|---------|-------------|
| [skill-creator](skill-creator/) | *create a skill, edit skill, optimize skill, eval skill* | Creates new skills from scratch, modifies and improves existing ones, and runs evals to benchmark performance. Includes a full workflow: draft → test → evaluate → iterate. |
| [web-artifacts-builder](web-artifacts-builder/) | *multi-component artifact, React artifact, shadcn/ui, complex HTML artifact* | Builds elaborate multi-component Claude.ai HTML artifacts using React 18 + TypeScript + Vite + Tailwind + shadcn/ui. Handles state management, routing, and bundling into a single HTML file. |

---

## Getting Started

### Install a skill

Clone this repo or copy individual skill folders into your Claude Code skills directory:

```bash
git clone https://github.com/Tomas13d/claude-skills.git
```

Then point Claude Code to the skills directory in your settings, or place skill folders where your Claude Code instance can discover them.

### Use a skill

Just work naturally — Claude will detect the right skill automatically. For example:

- *"Create a generative art piece with a flow field aesthetic"* → triggers `algorithmic-art`
- *"Build me a landing page for my SaaS"* → triggers `frontend-design`
- *"Merge these three PDFs into one"* → triggers `pdf`
- *"Create a pitch deck for my startup"* → triggers `pptx`
- *"Build an MCP server for the Stripe API"* → triggers `mcp-builder`

### Create your own

Use the `skill-creator` skill to build new skills:

```
/skill-creator
```

Claude will guide you through the full process: requirements → draft → testing → iteration.

---

## Skill Structure

Each skill follows this structure:

```
skill-name/
├── skill.md          # Main instructions + frontmatter (name, description, license)
├── README.md         # Optional: additional docs
└── ...               # Helper scripts, templates, reference files
```

The `skill.md` frontmatter:

```yaml
---
name: skill-name
description: One-sentence trigger description — what Claude uses to decide when to activate this skill
license: Complete terms in LICENSE.txt
---
```

---

## Connect with me

I share tutorials, AI workflows, and Claude Code tips across my channels:

| Platform | Handle | Content |
|----------|--------|---------|
| [Instagram](https://www.instagram.com/tomas.demo.tech/) | @tomas.demo.tech | Demos & behind-the-scenes |
| [TikTok](https://www.tiktok.com/@tomas.demo.tech) | @tomas.demo.tech | Short AI tutorials |
| [YouTube](https://www.youtube.com/@tomas.demo1) | @tomas.demo1 | In-depth walkthroughs |
| [LinkedIn](https://www.linkedin.com/in/tomas-demo/) | Tomas Demo | Professional updates |

---

<div align="center">

Made with Claude Code

</div>
