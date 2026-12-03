<html><body>
<!--StartFragment--><html><head></head><body><h1>AlphaCode: Free Open-Source AI Coding Agent for Your Terminal (Rust, No API Key Needed)</h1>
<blockquote>
<p><strong>AlphaCode is a free, MIT-licensed AI coding agent and Claude Code alternative written in Rust.</strong> It runs in your terminal, edits your code, runs commands and tests, drives a real Firefox browser, controls desktop apps, and works with Claude, GPT, Gemini, GitHub Copilot, DeepSeek, OpenRouter, Ollama, LM Studio and 50+ more models. A built-in free model means <strong>you can start without an API key</strong>.</p>
</blockquote>
<p><a href="https://github.com/dragonked2/alphacode/stargazers">GitHub stars</a>
<a href="https://github.com/dragonked2/alphacode/releases">Latest release</a>
<a href="https://github.com/dragonked2/alphacode/blob/main/LICENSE">MIT license</a></p>
<p><strong>Quick links:</strong> <a href="#install-alphacode-in-30-seconds">Install</a> · <a href="#what-is-alphacode">What is AlphaCode?</a> · <a href="#key-features">Features</a> · <a href="#free-ai-coding-agent-no-api-key-required">Free AI, no API key</a> · <a href="#supported-ai-models-and-providers">Supported models</a> · <a href="#firefox-browser-automation-agent">Firefox automation</a> · <a href="#desktop-automation-agent">Desktop automation</a> · <a href="#swarm-mode-multi-agent-ai-coding">Swarm mode</a> · <a href="#alphacode-vs-claude-code-codex-cli-aider-and-opencode">Comparison</a> · <a href="#frequently-asked-questions">FAQ</a> · <a href="https://alphacli.github.io/">Website</a> · <a href="https://github.com/dragonked2/alphacode">Source code</a></p>
<hr>
<h2>What is AlphaCode?</h2>
<p><strong>AlphaCode is an open-source, terminal-based AI coding agent built in Rust.</strong> Instead of only suggesting snippets in a chat window, it works directly inside your development environment. Give it a goal in plain English and it will:</p>
<ol>
<li><strong>Understand</strong> your project and codebase</li>
<li><strong>Plan</strong> the work</li>
<li><strong>Act</strong>: edit files, run shell commands, run tests, search the web, operate a browser or desktop app</li>
<li><strong>Verify</strong> results with tests and evidence</li>
<li><strong>Report</strong> what changed, what was checked, and what remains</li>
</ol>
<p>AlphaCode belongs to the same category as terminal AI coding assistants such as Claude Code, Codex CLI, Aider, and OpenCode. Its focus is a <strong>small memory footprint, real-browser and desktop automation, and model freedom</strong>.</p>
<pre><code class="language-mermaid">flowchart LR
    A["Describe a goal"] --&gt; B["Understand the project"]
    B --&gt; C["Plan the work"]
    C --&gt; D["Act: code, web, browser, desktop"]
    D --&gt; E["Verify with tests and evidence"]
    E --&gt; F["Report what changed"]
</code></pre>
<h3>Why developers choose AlphaCode</h3>

Benefit | Details
-- | --
Free to start | Built-in free AI lane. No API key required to begin
Open source | MIT license, free for personal and commercial use
Lightweight | Native Rust binary with a small memory footprint
Model-agnostic | Claude, GPT, Gemini, Copilot, Cursor, Bedrock, Azure, OpenRouter, Ollama, LM Studio, any OpenAI-compatible endpoint
Beyond the editor | Drives real Firefox sessions and native desktop apps
Verifies its own work | Runs tests, reviews its diff, reports evidence
Resumable sessions | Survives terminal restarts, crashes, and dropped SSH connections
Extensible | Skills, MCP servers, hooks, and multi-agent swarms
Cross-platform | Windows, macOS, and Linux


<p>Still stuck? <a href="https://github.com/dragonked2/alphacode/issues">Open an issue</a> with reproducible steps. Remove secrets and tokens from logs first.</p>
<hr>
<h2>Frequently Asked Questions</h2>
<h3>Is AlphaCode free?</h3>
<p>Yes. AlphaCode is open source under the MIT License and includes a built-in free AI lane. Third-party providers you connect may have their own limits or charges.</p>
<h3>Do I need an API key to use AlphaCode?</h3>
<p>Not to get started. The built-in free AI lane works without one. Other providers may require sign-in or an API key.</p>
<h3>What is the best free alternative to Claude Code?</h3>
<p>AlphaCode is a free, open-source terminal AI coding agent in the same category as Claude Code, Codex CLI, Aider, and OpenCode. It can also use Claude models if you connect your own account or key.</p>
<h3>Can AlphaCode run local LLMs with Ollama or LM Studio?</h3>
<p>Yes. Use <code>alphacode --provider ollama</code> or <code>alphacode --provider lmstudio</code>. Any OpenAI-compatible server also works through <code>alphacode provider add &lt;name&gt;</code>.</p>
<h3>Which AI models does AlphaCode support?</h3>
<p>Claude, GPT, Gemini, GitHub Copilot, Cursor, AWS Bedrock, Azure, OpenRouter, OrcaRouter, DeepSeek, Ollama, LM Studio, and any OpenAI-compatible endpoint (50+ models).</p>
<h3>Which operating systems are supported?</h3>
<p>Windows, macOS, and Linux. Some features, such as desktop automation, depend on OS permissions and accessibility backends.</p>
<h3>Can AlphaCode automate websites and browsers?</h3>
<p>Yes, with the Firefox Browser Agent extension and <code>alphacode browser setup</code>.</p>
<h3>Can AlphaCode control desktop applications?</h3>
<p>Yes, through UI Automation (Windows), Accessibility API (macOS), and AT-SPI2 (Linux).</p>
<h3>Can I use AlphaCode for bug bounty and security testing?</h3>
<p>Yes, for authorized testing only. Test systems you own or have explicit permission to assess.</p>
<h3>Does AlphaCode remember previous work?</h3>
<p>Yes. Persistent sessions and project memory let you continue work with <code>alphacode --resume</code>.</p>
<h3>Is AlphaCode written in Rust?</h3>
<p>Yes. It is a native Rust binary, which keeps its memory footprint small.</p>
<h3>How do I uninstall AlphaCode?</h3>
<pre><code class="language-bash"># macOS / Linux
curl -fsSL https://raw.githubusercontent.com/dragonked2/alphacode/main/scripts/uninstall.sh | bash
</code></pre>
<pre><code class="language-powershell"># Windows
irm https://raw.githubusercontent.com/dragonked2/alphacode/main/scripts/uninstall.ps1 | iex
</code></pre>
<p>The scripts keep your config and sessions by default. Add <code>--purge</code> (macOS/Linux) or <code>-Purge</code> (Windows) to remove all local data permanently.</p>
<hr>
<h2>Contribute and Support</h2>
<p>AlphaCode is open source and welcomes issues, bug reports, docs, and pull requests.</p>
<pre><code class="language-bash">git clone https://github.com/dragonked2/alphacode.git
cd alphacode
cargo build --release
cargo test --lib
cargo clippy --lib -- -D warnings
</code></pre>
<p>Read <a href="https://github.com/dragonked2/alphacode/blob/main/CONTRIBUTING.md">CONTRIBUTING.md</a> before submitting a pull request.</p>
<p>If AlphaCode saves you time: <strong><a href="https://github.com/dragonked2/alphacode">star the repository</a></strong>, report reproducible bugs, improve the docs, or share it with a teammate.</p>
<h2>Official Links</h2>
<ul>
<li><a href="https://github.com/dragonked2/alphacode">GitHub repository</a></li>
<li><a href="https://alphacli.github.io/">Official website</a></li>
<li><a href="https://github.com/dragonked2/alphacode/releases">Releases</a></li>
<li><a href="https://github.com/dragonked2/alphacode/tree/main/docs">Documentation</a></li>
<li><a href="https://github.com/dragonked2/alphacode/blob/main/docs/configuration.md">Configuration reference</a></li>
<li><a href="https://github.com/dragonked2/alphacode/blob/main/CHANGELOG.md">Changelog</a></li>
<li><a href="https://addons.mozilla.org/en-US/firefox/addon/alphacode-browser-agent/">Firefox Browser Agent</a></li>
<li><a href="https://github.com/dragonked2/alphacode/issues">Report a bug</a></li>
<li><a href="https://github.com/dragonked2/alphacode/blob/main/SECURITY.md">Security policy</a></li>
</ul>
<hr>
<p><strong>Related searches:</strong> free AI coding agent, open source AI coding assistant, Claude Code alternative, Codex CLI alternative, Aider alternative, OpenCode alternative, terminal AI coding agent, CLI AI pair programmer, AI coding agent no API key, free AI coding assistant for terminal, Rust AI agent, local LLM coding agent, Ollama coding agent, LM Studio coding assistant, OpenAI-compatible coding agent, AI browser automation Firefox, desktop automation AI agent, multi-agent coding swarm, MCP coding agent, agentic AI developer tools, AI bug bounty assistant, autonomous coding agent.</p>
<p><em>AlphaCode is MIT licensed and built with Rust by <a href="https://github.com/dragonked2">Ali Essam</a>.</em></p></body></html><!--EndFragment-->
</body>
</html># AlphaCode: Free Open-Source AI Coding Agent for Your Terminal (Rust, No API Key Needed)

> **AlphaCode is a free, MIT-licensed AI coding agent and Claude Code alternative written in Rust.** It runs in your terminal, edits your code, runs commands and tests, drives a real Firefox browser, controls desktop apps, and works with Claude, GPT, Gemini, GitHub Copilot, DeepSeek, OpenRouter, Ollama, LM Studio and 50+ more models. A built-in free model means **you can start without an API key**.

[![[GitHub stars](https://github.com/dragonked2/alphacode/stargazers)](https://img.shields.io/github/stars/dragonked2/alphacode?style=for-the-badge&label=Stars&color=FFD34E)](https://github.com/dragonked2/alphacode/stargazers)
[![[Latest release](https://github.com/dragonked2/alphacode/releases)](https://img.shields.io/github/v/release/dragonked2/alphacode?style=for-the-badge&label=Release&color=D7A93F)](https://github.com/dragonked2/alphacode/releases)
[![[MIT license](https://github.com/dragonked2/alphacode/blob/main/LICENSE)](https://img.shields.io/github/license/dragonked2/alphacode?style=for-the-badge&label=License&color=F5A623)](https://github.com/dragonked2/alphacode/blob/main/LICENSE)

**Quick links:** [[Install](https://github.com/dragonked2/alphacode/wiki/_new#install-alphacode-in-30-seconds)](#install-alphacode-in-30-seconds) · [[What is AlphaCode?](https://github.com/dragonked2/alphacode/wiki/_new#what-is-alphacode)](#what-is-alphacode) · [[Features](https://github.com/dragonked2/alphacode/wiki/_new#key-features)](#key-features) · [[Free AI, no API key](https://github.com/dragonked2/alphacode/wiki/_new#free-ai-coding-agent-no-api-key-required)](#free-ai-coding-agent-no-api-key-required) · [[Supported models](https://github.com/dragonked2/alphacode/wiki/_new#supported-ai-models-and-providers)](#supported-ai-models-and-providers) · [[Firefox automation](https://github.com/dragonked2/alphacode/wiki/_new#firefox-browser-automation-agent)](#firefox-browser-automation-agent) · [[Desktop automation](https://github.com/dragonked2/alphacode/wiki/_new#desktop-automation-agent)](#desktop-automation-agent) · [[Swarm mode](https://github.com/dragonked2/alphacode/wiki/_new#swarm-mode-multi-agent-ai-coding)](#swarm-mode-multi-agent-ai-coding) · [[Comparison](https://github.com/dragonked2/alphacode/wiki/_new#alphacode-vs-claude-code-codex-cli-aider-and-opencode)](#alphacode-vs-claude-code-codex-cli-aider-and-opencode) · [[FAQ](https://github.com/dragonked2/alphacode/wiki/_new#frequently-asked-questions)](#frequently-asked-questions) · [[Website](https://alphacli.github.io/)](https://alphacli.github.io/) · [[Source code](https://github.com/dragonked2/alphacode)](https://github.com/dragonked2/alphacode)

---

## What is AlphaCode?

**AlphaCode is an open-source, terminal-based AI coding agent built in Rust.** Instead of only suggesting snippets in a chat window, it works directly inside your development environment. Give it a goal in plain English and it will:

1. **Understand** your project and codebase
2. **Plan** the work
3. **Act**: edit files, run shell commands, run tests, search the web, operate a browser or desktop app
4. **Verify** results with tests and evidence
5. **Report** what changed, what was checked, and what remains

AlphaCode belongs to the same category as terminal AI coding assistants such as Claude Code, Codex CLI, Aider, and OpenCode. Its focus is a **small memory footprint, real-browser and desktop automation, and model freedom**.

```mermaid
flowchart LR
    A["Describe a goal"] --> B["Understand the project"]
    B --> C["Plan the work"]
    C --> D["Act: code, web, browser, desktop"]
    D --> E["Verify with tests and evidence"]
    E --> F["Report what changed"]
```

### Why developers choose AlphaCode

| Benefit | Details |
|---|---|
| **Free to start** | Built-in free AI lane. No API key required to begin |
| **Open source** | MIT license, free for personal and commercial use |
| **Lightweight** | Native Rust binary with a small memory footprint |
| **Model-agnostic** | Claude, GPT, Gemini, Copilot, Cursor, Bedrock, Azure, OpenRouter, Ollama, LM Studio, any OpenAI-compatible endpoint |
| **Beyond the editor** | Drives real Firefox sessions and native desktop apps |
| **Verifies its own work** | Runs tests, reviews its diff, reports evidence |
| **Resumable sessions** | Survives terminal restarts, crashes, and dropped SSH connections |
| **Extensible** | Skills, MCP servers, hooks, and multi-agent swarms |
| **Cross-platform** | Windows, macOS, and Linux |

---

## Install AlphaCode in 30 Seconds

**macOS and Linux**

```bash
curl -fsSL https://raw.githubusercontent.com/dragonked2/alphacode/main/scripts/install.sh | bash
```

**Windows (PowerShell)**

```powershell
irm https://raw.githubusercontent.com/dragonked2/alphacode/main/scripts/install.ps1 | iex
```

Then check your setup and launch:

```bash
alphacode doctor
alphacode
```

On Windows, `alphacode --gui` opens the desktop interface. Run AlphaCode from **Windows Terminal or PowerShell**, not by double-clicking the `.exe`.

> **Security tip:** In security-conscious environments, download and inspect the installer script before running it. Both installers verify the release's SHA-256 checksum.

**Build from source (Rust):**

```bash
git clone https://github.com/dragonked2/alphacode.git
cd alphacode
cargo build --release
./target/release/alphacode --version
```

**Update:** `alphacode update`

---

## Free AI Coding Agent: No API Key Required

Most AI coding agents require a paid subscription or an API key before the first prompt. AlphaCode includes a **built-in free AI lane** so you can try an AI coding agent in your terminal immediately:

```bash
alphacode doctor
alphacode
```

When you want more power, connect your own provider (Claude, GPT, Gemini, GitHub Copilot, OpenRouter, a local model, and more). Third-party providers may require their own sign-in or API key and may impose their own limits or charges.

---

## Your First Task in 2 Minutes

Launch `alphacode` in any project folder and try:

```text
Explain this project and identify its main entry points.
```

Fix a bug with tests:

```text
Find why the app crashes when users upload a PDF.
Fix the root cause, add a regression test, run the relevant tests, and review the final diff.
```

Run a task without the interactive UI (great for scripts and automation):

```bash
alphacode run "fix the failing test"
```

---

## Key Features

| Capability | What it does |
|---|---|
| **AI coding agent** | Understands natural-language tasks, plans multi-step work, edits code, checks results |
| **40+ built-in tools** | Read, write, edit, patch, search, shell, batch, background jobs, web fetch and search |
| **Terminal execution** | Runs commands and tests with safety controls |
| **Firefox browser automation** | Pages, DOM, forms, tabs, frames, screenshots, downloads, existing sessions |
| **Desktop automation** | Native apps via Windows UI Automation, macOS Accessibility API, Linux AT-SPI2 |
| **Swarm mode** | Coordinates multiple AI agents on parallel tasks |
| **Persistent sessions** | Resume work after restarts, crashes, or SSH drops |
| **Project memory** | Continuity across longer workflows |
| **Skills and MCP** | Reusable workflows and Model Context Protocol integrations |
| **Model choice** | 50+ models across hosted providers and local servers |

### Coding and repository work
Explore unfamiliar codebases, trace bugs, refactor modules, add features, run builds, generate regression tests, review diffs, and investigate failures.

### Web testing and QA
Combine web tools with a real browser to inspect dynamic JavaScript pages, fill forms, validate user flows, capture screenshots, and support web application QA.

---

## Supported AI Models and Providers

AlphaCode is **model-agnostic**: use the model you already pay for, or run everything locally.

| Provider | Authentication |
|---|---|
| **Built-in free AI lane** | None (works without an API key) |
| **Anthropic Claude** | OAuth or API key |
| **OpenAI GPT and o-series** | OAuth, API key, or supported sign-in flow |
| **Google Gemini** | OAuth or API key |
| **GitHub Copilot** | OAuth (eligible account required) |
| **Cursor** | OAuth |
| **AWS Bedrock** | AWS credentials (`--features bedrock`) |
| **Azure** | Azure AD or API key (`--features azure-auth`) |
| **OpenRouter** | API key |
| **OrcaRouter** | API key or browser login |
| **DeepSeek and other OpenAI-compatible endpoints** | Endpoint-specific key |
| **Ollama and LM Studio (local models)** | None, runs on your machine |

### Useful provider commands

```bash
alphacode login                     # Provider sign-in flow
alphacode provider list             # List configured providers
alphacode provider add <name>       # Add an OpenAI-compatible endpoint
alphacode model list                # List available models
alphacode model use <model>         # Select a model
```

### Run a local AI coding agent with Ollama or LM Studio

```bash
# Ollama
alphacode --provider ollama --model <model-id>

# LM Studio (start Local Server on port 1234 first)
alphacode --provider lmstudio
```

Set the context length in the model server itself, and leave room for output. For local models with up to 32K context, AlphaCode uses a shorter task prompt and a bounded set of relevant tool schemas.

---

## Firefox Browser Automation Agent

The **AlphaCode Browser Agent** is a Firefox extension that connects AlphaCode to a real Firefox session through native messaging. AlphaCode handles reasoning; Firefox provides the live browser.

**What it handles:** JavaScript-heavy sites, DOM inspection, form entry, tabs and frames, existing logged-in sessions, scrolling, screenshots, downloads, browser-based testing, and QA.

```bash
alphacode browser setup
alphacode browser status
```

Install the extension: [[AlphaCode Browser Agent on Mozilla Add-ons](https://addons.mozilla.org/en-US/firefox/addon/alphacode-browser-agent/)](https://addons.mozilla.org/en-US/firefox/addon/alphacode-browser-agent/)

Example prompt:

```text
Open the application, test the login flow, navigate to the dashboard,
check the form validation, and report reproducible problems.
```

> **Privacy note:** Browser automation acts inside a real browser session. Review requested actions carefully and treat page content as untrusted input.

---

## Desktop Automation Agent

AlphaCode interacts with native applications through platform accessibility APIs instead of relying only on fixed screen coordinates.

| Platform | Backend |
|---|---|
| Windows | UI Automation |
| macOS | Accessibility API |
| Linux | AT-SPI2 |

**Actions:** `list_windows`, `snapshot`, `find`, `click`, `type`, `press`, `scroll`, `focus`, `screenshot`, `toggle`, `expand`, `collapse`

Example: *"Open Calculator, calculate 123 × 456, and read the result."*

On macOS, grant Accessibility and Screen Recording permissions in System Settings. On Linux, make sure AT-SPI2 is available.

---

## Swarm Mode: Multi-Agent AI Coding

Swarm mode splits a large goal into parallel tasks handled by multiple AI agents, then coordinates and reviews the results.

```text
/swarm "Analyze this application from architecture, security, testing, and performance perspectives."
```

```mermaid
flowchart TD
    G["Large goal"] --> P["Planner"]
    P --> A["Agent A: code analysis"]
    P --> B["Agent B: security review"]
    P --> C["Agent C: tests"]
    P --> D["Agent D: documentation"]
    A --> M["Coordinator"]
    B --> M
    C --> M
    D --> M
    M --> R["Review"]
    R --> F["Final result"]
```

Swarm mode works best when tasks can be divided so agents do not edit the same files at the same time.

---

## Sessions, Memory, Skills, and MCP

**Persistent sessions**

```bash
alphacode sessions list        # List saved sessions
alphacode --resume             # Resume the latest session
alphacode --resume <id>        # Resume a specific session
```

**Project memory:** use `/memory` inside AlphaCode.

**Skills:** reusable, specialized workflows. Browse with `/skills`. Examples include `/bugbounty`, `/meme-coin-audit`, and `/frontend-design`.

**MCP (Model Context Protocol):** connect external tools, services, and custom integrations. See the [[project docs](https://github.com/dragonked2/alphacode/tree/main/docs)](https://github.com/dragonked2/alphacode/tree/main/docs) for per-server configuration.

---

## Commands and Shortcuts Cheat Sheet

| Command | Purpose |
|---|---|
| `alphacode` | Launch the interactive terminal UI |
| `alphacode doctor` | Diagnose setup problems |
| `alphacode run "<task>"` | Run a task non-interactively |
| `alphacode login` | Authenticate with a provider |
| `alphacode --resume` | Resume the latest session |
| `alphacode update` | Update AlphaCode |
| `/model` | Open model and provider picker |
| `/swarm "<goal>"` | Split a goal across multiple agents |
| `/diff` | Review changes |
| `/compact` | Compact context |
| `/memory` | Manage project memory |
| `/skills` | Browse skills |
| `/exit` | Exit and keep the session |

Press `F1` in the TUI for the full shortcut reference.

---

## AlphaCode vs Claude Code, Codex CLI, Aider, and OpenCode

All of these are terminal AI coding agents. Here is how AlphaCode positions itself:

| | AlphaCode | Typical terminal AI coding agents |
|---|---|---|
| License | MIT, open source | Varies |
| Starting cost | Free built-in AI lane, no API key | Often requires a subscription or API key |
| Language | Rust (native binary) | Varies (often Node.js or Python) |
| Model choice | Claude, GPT, Gemini, Copilot, local models, 50+ more | Varies by tool |
| Real Firefox automation | Yes (extension + native messaging) | Varies |
| Desktop app automation | Yes (accessibility APIs) | Varies |
| Multi-agent swarm | Yes | Varies |

### Memory footprint

The project's own historical measurements for one active session show AlphaCode at about **27.8 MB of RAM**, compared with roughly 140 MB to 387 MB for other terminal agents it tested. With ten concurrent sessions, AlphaCode used about 117 MB. These are historical measurements from the project, not a guarantee for every machine or workload. Competing tools change quickly, so re-measure before drawing conclusions. See the [[README benchmarks](https://github.com/dragonked2/alphacode#benchmarks)](https://github.com/dragonked2/alphacode#benchmarks) for the full tables and method.

---

## Use Cases

| Area | Examples |
|---|---|
| **Software development** | Debugging, refactoring, feature work, test generation, code review, documentation |
| **Web development** | Frontend and backend changes, API testing, UI validation |
| **QA and testing** | Regression tests, form validation, browser-based verification |
| **Application security** | Authorized penetration testing, bug bounty work, code audits, HTTP analysis |
| **Automation** | Browser workflows, desktop apps, repetitive tasks |

> **Authorization required.** Use security-testing workflows only on systems you own or are explicitly authorized to assess.

---

## Safety and Reliability

An agent that edits files and runs commands needs oversight. AlphaCode describes these safeguards:

- Blocks certain destructive filesystem and device targets
- Permission prompts for risky actions
- Safety controls for shell execution
- SSRF and credential-leak heuristics for network operations
- Tracks interrupted sessions instead of silently losing them
- Timeouts and emergency-stop handling for desktop automation
- Treats browser and desktop content as potentially untrusted

These safeguards reduce risk but do not guarantee every action is safe or correct. **Always review important diffs (`/diff`) before merging or deploying.**

---

## Troubleshooting

Start with `alphacode doctor`.

| Problem | Fix |
|---|---|
| `alphacode: command not found` | Open a **new** terminal. On bash/zsh add `export PATH="$HOME/.local/bin:$PATH"` to your profile. On Windows re-run the installer or add `%LOCALAPPDATA%\Programs\alphacode\bin` to your user PATH |
| Firefox agent not responding | Run `alphacode browser status` then `alphacode browser setup`, and confirm the extension is enabled |
| Desktop automation unavailable | macOS: grant Accessibility and Screen Recording. Linux: check AT-SPI2. Windows: elevated apps may need elevated privileges |
| OpenAI login times out | Port `1455` may be in use. Free it and retry `/login` |

Still stuck? [[Open an issue](https://github.com/dragonked2/alphacode/issues)](https://github.com/dragonked2/alphacode/issues) with reproducible steps. Remove secrets and tokens from logs first.

---

## Frequently Asked Questions

### Is AlphaCode free?
Yes. AlphaCode is open source under the MIT License and includes a built-in free AI lane. Third-party providers you connect may have their own limits or charges.

### Do I need an API key to use AlphaCode?
Not to get started. The built-in free AI lane works without one. Other providers may require sign-in or an API key.

### What is the best free alternative to Claude Code?
AlphaCode is a free, open-source terminal AI coding agent in the same category as Claude Code, Codex CLI, Aider, and OpenCode. It can also use Claude models if you connect your own account or key.

### Can AlphaCode run local LLMs with Ollama or LM Studio?
Yes. Use `alphacode --provider ollama` or `alphacode --provider lmstudio`. Any OpenAI-compatible server also works through `alphacode provider add <name>`.

### Which AI models does AlphaCode support?
Claude, GPT, Gemini, GitHub Copilot, Cursor, AWS Bedrock, Azure, OpenRouter, OrcaRouter, DeepSeek, Ollama, LM Studio, and any OpenAI-compatible endpoint (50+ models).

### Which operating systems are supported?
Windows, macOS, and Linux. Some features, such as desktop automation, depend on OS permissions and accessibility backends.

### Can AlphaCode automate websites and browsers?
Yes, with the Firefox Browser Agent extension and `alphacode browser setup`.

### Can AlphaCode control desktop applications?
Yes, through UI Automation (Windows), Accessibility API (macOS), and AT-SPI2 (Linux).

### Can I use AlphaCode for bug bounty and security testing?
Yes, for authorized testing only. Test systems you own or have explicit permission to assess.

### Does AlphaCode remember previous work?
Yes. Persistent sessions and project memory let you continue work with `alphacode --resume`.

### Is AlphaCode written in Rust?
Yes. It is a native Rust binary, which keeps its memory footprint small.

### How do I uninstall AlphaCode?
```bash
# macOS / Linux
curl -fsSL https://raw.githubusercontent.com/dragonked2/alphacode/main/scripts/uninstall.sh | bash
```
```powershell
# Windows
irm https://raw.githubusercontent.com/dragonked2/alphacode/main/scripts/uninstall.ps1 | iex
```
The scripts keep your config and sessions by default. Add `--purge` (macOS/Linux) or `-Purge` (Windows) to remove all local data permanently.

---

## Contribute and Support

AlphaCode is open source and welcomes issues, bug reports, docs, and pull requests.

```bash
git clone https://github.com/dragonked2/alphacode.git
cd alphacode
cargo build --release
cargo test --lib
cargo clippy --lib -- -D warnings
```

Read [[CONTRIBUTING.md](https://github.com/dragonked2/alphacode/blob/main/CONTRIBUTING.md)](https://github.com/dragonked2/alphacode/blob/main/CONTRIBUTING.md) before submitting a pull request.

If AlphaCode saves you time: **[[star the repository](https://github.com/dragonked2/alphacode)](https://github.com/dragonked2/alphacode)**, report reproducible bugs, improve the docs, or share it with a teammate.

## Official Links

- [[GitHub repository](https://github.com/dragonked2/alphacode)](https://github.com/dragonked2/alphacode)
- [[Official website](https://alphacli.github.io/)](https://alphacli.github.io/)
- [[Releases](https://github.com/dragonked2/alphacode/releases)](https://github.com/dragonked2/alphacode/releases)
- [[Documentation](https://github.com/dragonked2/alphacode/tree/main/docs)](https://github.com/dragonked2/alphacode/tree/main/docs)
- [[Configuration reference](https://github.com/dragonked2/alphacode/blob/main/docs/configuration.md)](https://github.com/dragonked2/alphacode/blob/main/docs/configuration.md)
- [[Changelog](https://github.com/dragonked2/alphacode/blob/main/CHANGELOG.md)](https://github.com/dragonked2/alphacode/blob/main/CHANGELOG.md)
- [[Firefox Browser Agent](https://addons.mozilla.org/en-US/firefox/addon/alphacode-browser-agent/)](https://addons.mozilla.org/en-US/firefox/addon/alphacode-browser-agent/)
- [[Report a bug](https://github.com/dragonked2/alphacode/issues)](https://github.com/dragonked2/alphacode/issues)
- [[Security policy](https://github.com/dragonked2/alphacode/blob/main/SECURITY.md)](https://github.com/dragonked2/alphacode/blob/main/SECURITY.md)

---

**Related searches:** free AI coding agent, open source AI coding assistant, Claude Code alternative, Codex CLI alternative, Aider alternative, OpenCode alternative, terminal AI coding agent, CLI AI pair programmer, AI coding agent no API key, free AI coding assistant for terminal, Rust AI agent, local LLM coding agent, Ollama coding agent, LM Studio coding assistant, OpenAI-compatible coding agent, AI browser automation Firefox, desktop automation AI agent, multi-agent coding swarm, MCP coding agent, agentic AI developer tools, AI bug bounty assistant, autonomous coding agent.

*AlphaCode is MIT licensed and built with Rust by [[Ali Essam](https://github.com/dragonked2)](https://github.com/dragonked2).*