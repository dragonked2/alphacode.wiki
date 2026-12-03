<a id="top"></a>

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:171511,45:59421F,100:171511&height=220&section=header&text=AlphaCode&fontSize=68&fontColor=F7D88C&animation=fadeIn&fontAlignY=35&desc=Open-Source%20AI%20Coding%20Agent%20%7C%20Browser%20Agent%20%7C%20Desktop%20Automation&descAlignY=55&descSize=17" alt="AlphaCode: free open-source Rust AI coding agent for the terminal with Firefox browser automation and desktop automation" width="100%">

### The free, open-source AI coding agent for your terminal

**Built in Rust. No API key needed to start. Works with Claude, GPT, Gemini, DeepSeek, Ollama and 50+ more models.**<br>
It edits code, runs commands and tests, drives Firefox, controls desktop apps, and verifies its own work.

<br>

[![Stars](https://img.shields.io/github/stars/dragonked2/alphacode?style=for-the-badge&label=Stars&labelColor=1a1a2e&color=FFD34E)](https://github.com/dragonked2/alphacode/stargazers)
[![Release](https://img.shields.io/github/v/release/dragonked2/alphacode?style=for-the-badge&label=Release&labelColor=1a1a2e&color=D7A93F)](https://github.com/dragonked2/alphacode/releases)
[![License](https://img.shields.io/github/license/dragonked2/alphacode?style=for-the-badge&label=License&labelColor=1a1a2e&color=F5A623)](https://github.com/dragonked2/alphacode/blob/main/LICENSE)
[![Issues](https://img.shields.io/github/issues/dragonked2/alphacode?style=for-the-badge&label=Issues&labelColor=1a1a2e&color=FF6B6B)](https://github.com/dragonked2/alphacode/issues)

![Windows](https://img.shields.io/badge/Windows-supported-2CBB5D?style=flat-square&logo=windows&logoColor=white&labelColor=1a1a2e)
![macOS](https://img.shields.io/badge/macOS-supported-2CBB5D?style=flat-square&logo=apple&logoColor=white&labelColor=1a1a2e)
![Linux](https://img.shields.io/badge/Linux-supported-2CBB5D?style=flat-square&logo=linux&logoColor=white&labelColor=1a1a2e)
![Rust](https://img.shields.io/badge/Rust-native-DEA584?style=flat-square&logo=rust&logoColor=white&labelColor=1a1a2e)
![Free](https://img.shields.io/badge/Free%20to%20start-no%20API%20key-2CBB5D?style=flat-square&labelColor=1a1a2e)

<br>

**[⚡ Install](#install)** &nbsp;•&nbsp; **[🚀 Quick start](#quick-start)** &nbsp;•&nbsp; **[✨ Features](#features)** &nbsp;•&nbsp; **[🤖 Models](#models-and-providers)** &nbsp;•&nbsp; **[🌐 Firefox](#firefox-browser-automation)** &nbsp;•&nbsp; **[🖥️ Desktop](#desktop-automation)** &nbsp;•&nbsp; **[🐝 Swarm](#swarm-mode)** &nbsp;•&nbsp; **[❓ FAQ](#faq)**

<br>

[**⭐ Star on GitHub**](https://github.com/dragonked2/alphacode) &nbsp;&nbsp;|&nbsp;&nbsp; [**🌍 Website**](https://alphacli.github.io/) &nbsp;&nbsp;|&nbsp;&nbsp; [**📦 Releases**](https://github.com/dragonked2/alphacode/releases) &nbsp;&nbsp;|&nbsp;&nbsp; [**🦊 Firefox Agent**](https://addons.mozilla.org/en-US/firefox/addon/alphacode-browser-agent/)

</div>

<br>

<table align="center">
<tr>
<td align="center" width="25%"><h3>🆓 Free</h3>MIT license<br>No API key to start</td>
<td align="center" width="25%"><h3>🤖 50+</h3>models and providers<br>cloud or local</td>
<td align="center" width="25%"><h3>🧰 40+</h3>built-in tools<br>code, web, browser, desktop</td>
<td align="center" width="25%"><h3>🦀 Rust</h3>native binary<br>small memory footprint</td>
</tr>
</table>

---

## What is AlphaCode?

**AlphaCode is an open-source AI coding agent written in Rust that runs in your terminal.** Instead of only suggesting code in a chat window, it works inside your real development environment. Give it a goal in plain English and it will inspect your repository, plan the work, edit files, run commands and tests, search the web, operate a real Firefox session, interact with native desktop apps, and report what it verified.

It belongs to the same category as terminal coding agents such as **Claude Code, Codex CLI, Aider and OpenCode**, with a focus on a **small memory footprint, real-browser and desktop automation, and model freedom**.

```mermaid
flowchart LR
    A["💬 Describe a goal"] --> B["🔍 Understand the project"]
    B --> C["🗺️ Plan the work"]
    C --> D["⚙️ Act: code, web, browser, desktop"]
    D --> E["✅ Verify with tests and evidence"]
    E --> F["📋 Report what changed"]
```

### Why developers choose AlphaCode

| | Benefit | Details |
|:-:|---|---|
| 🆓 | **Free to start** | Built-in free AI lane, no API key required |
| 🔓 | **Open source** | MIT license, free for personal and commercial use |
| 🪶 | **Lightweight** | Native Rust binary with a small memory footprint |
| 🔀 | **Model-agnostic** | Claude, GPT, Gemini, Copilot, Cursor, Bedrock, Azure, OpenRouter, Ollama, LM Studio, any OpenAI-compatible endpoint |
| 🌐 | **Beyond the editor** | Drives real Firefox sessions and native desktop apps |
| ✅ | **Verifies its work** | Runs tests, reviews its own diff, reports evidence |
| 🔁 | **Resumable sessions** | Survives terminal restarts, crashes and dropped SSH connections |
| 🧩 | **Extensible** | Skills, MCP servers, hooks and multi-agent swarms |

<div align="right"><a href="#top">↑ Back to top</a></div>

---

## Install

Pick your platform. Both installers verify the release SHA-256 checksum and need no administrator rights.

**macOS and Linux**

```bash
curl -fsSL https://raw.githubusercontent.com/dragonked2/alphacode/main/scripts/install.sh | bash
```

**Windows (PowerShell)**

```powershell
irm https://raw.githubusercontent.com/dragonked2/alphacode/main/scripts/install.ps1 | iex
```

Then verify:

```bash
alphacode --version
alphacode doctor
```

> [!IMPORTANT]
> On Windows, run AlphaCode from **Windows Terminal or PowerShell**. Do not double-click `alphacode.exe`, because the console closes as soon as the process exits. `alphacode --gui` opens the desktop interface.

> [!TIP]
> In security-conscious environments, download and inspect the installer script before running it.

<details>
<summary><b>More install options: pin a version, skip PATH changes, build from source</b></summary>

<br>

| Goal | macOS / Linux | Windows |
|---|---|---|
| Pin a version | `--version vX.Y.Z` | `-Version vX.Y.Z` |
| Do not modify PATH | `--no-path` | `-NoPath` |
| Custom install folder | `--prefix <dir>` | `-Prefix <dir>` |
| Link into `/usr/local/bin` | `--link` | n/a |
| Preview PATH change | n/a | `-PathDryRun` |
| Build from source | see below | `-FromSource` |

**macOS / Linux example**

```bash
curl -fsSL https://raw.githubusercontent.com/dragonked2/alphacode/main/scripts/install.sh | bash -s -- --version vX.Y.Z
```

**Windows example**

```powershell
$installer = [scriptblock]::Create((irm https://raw.githubusercontent.com/dragonked2/alphacode/main/scripts/install.ps1))
& $installer -Version vX.Y.Z -NoPath
```

**Build from source (Rust)**

```bash
git clone https://github.com/dragonked2/alphacode.git
cd alphacode
cargo build --release
./target/release/alphacode --version
```

Heavier optional stacks are off by default: `cargo build --release --features bedrock,embeddings,pdf,renderer` (add `azure-auth` for Azure AD).

**Update:** `alphacode update`

</details>

<div align="right"><a href="#top">↑ Back to top</a></div>

---

## Quick start

| Step | Action | Command |
|:-:|---|---|
| **1** | Install | one-line installer above |
| **2** | Check your setup | `alphacode doctor` |
| **3** | Launch in a project folder | `alphacode` |
| **4** | Give it a task | type it in plain English |
| **5** | *(optional)* Connect Firefox | `alphacode browser setup` |

**Try these first prompts**

```text
Explain this project and identify its main entry points.
```

```text
Find the highest-impact bug, fix it with the smallest reasonable change, and run the relevant tests.
```

**Run without the interactive UI** (great for scripts and automation):

```bash
alphacode run "fix the failing test"
```

> [!NOTE]
> The first launch has a short onboarding flow for telemetry, model defaults and key bindings. Press <kbd>Esc</kbd> to skip any step.

<div align="right"><a href="#top">↑ Back to top</a></div>

---

## Free AI coding agent, no API key required

Most AI coding agents need a subscription or API key before your first prompt. AlphaCode ships with a **built-in free AI lane**, so you can try an AI coding agent in your terminal right away. When you want more power, connect your own provider (Claude, GPT, Gemini, GitHub Copilot, OpenRouter or a local model).

> [!NOTE]
> Third-party providers may require their own sign-in or API key and may apply their own limits, terms or charges.

---

## Features

<table>
<tr>
<td width="33%" valign="top">

#### 🧠 AI coding agent
Understands natural-language tasks, plans multi-step work, edits code and checks results.

</td>
<td width="33%" valign="top">

#### 📁 Code and file tools
Read, write, targeted edits, patches and code search across large repositories.

</td>
<td width="33%" valign="top">

#### ⌨️ Terminal execution
Runs commands and tests, batches operations, supports background jobs with safety controls.

</td>
</tr>
<tr>
<td valign="top">

#### 🌐 Firefox automation
DOM, forms, tabs, frames, screenshots, downloads and existing logged-in sessions.

</td>
<td valign="top">

#### 🖥️ Desktop automation
Native apps through Windows UI Automation, macOS Accessibility and Linux AT-SPI2.

</td>
<td valign="top">

#### 🐝 Swarm mode
Coordinates multiple agents on work that splits into independent tasks.

</td>
</tr>
<tr>
<td valign="top">

#### 💾 Sessions and memory
Resume after restarts, crashes or SSH drops. Project memory for long workflows.

</td>
<td valign="top">

#### 🧩 Skills and MCP
Reusable workflows plus Model Context Protocol connections to external tools.

</td>
<td valign="top">

#### 🔀 Model choice
Hosted providers, local servers and any OpenAI-compatible endpoint.

</td>
</tr>
</table>

**Built for:** debugging, refactoring, feature work, test generation, code review, repository exploration, build troubleshooting, web QA and authorized security testing.

<div align="right"><a href="#top">↑ Back to top</a></div>

---

## Models and providers

AlphaCode is **model-agnostic**. Use the model you already pay for, or run everything locally.

| Provider | Authentication | Notes |
|---|---|---|
| ✨ **Built-in free AI lane** | None | Works without an API key |
| **Anthropic Claude** | OAuth or API key | |
| **OpenAI GPT and o-series** | OAuth, API key or sign-in flow | Capabilities depend on model and flow |
| **Google Gemini** | OAuth or API key | |
| **GitHub Copilot** | OAuth | Needs an eligible account |
| **Cursor** | OAuth | Reuses a Cursor session where supported |
| **AWS Bedrock** | AWS credentials | Build with `--features bedrock` |
| **Azure** | Azure AD or API key | Build with `--features azure-auth` |
| **OpenRouter** | API key | Wide model access |
| **OrcaRouter** | API key or browser login | One gateway for many models |
| **DeepSeek and other OpenAI-compatible** | Endpoint-specific key | `alphacode provider add <name>` |
| **Ollama and LM Studio** | None, runs locally | See below |

**Handy commands**

```bash
alphacode login                  # provider sign-in flow
alphacode provider list          # list configured providers
alphacode provider add <name>    # add an OpenAI-compatible endpoint
alphacode model list             # list available models
alphacode model use <model>      # select a model
```

Inside the terminal UI, type `/model` to open the picker and press <kbd>Shift</kbd>+<kbd>Tab</kbd> to cycle favorited models.

<details>
<summary><b>Run a local AI coding agent with Ollama or LM Studio</b></summary>

<br>

```bash
# Ollama: start the server, then
alphacode --provider ollama --model <model-id>

# LM Studio: load a chat model, start Local Server (port 1234), then
alphacode --provider lmstudio
```

For LM Studio, AlphaCode reads `http://localhost:1234/v1/models` and picks the first chat model. Use `--model <model-id>` with the exact ID shown by LM Studio to choose another.

For local models with up to 32K context, AlphaCode uses a shorter task prompt and a bounded set of relevant tool schemas. This reduces overhead but does not increase your server's context window, so set the context length in the model server and leave room for output.

</details>

<details>
<summary><b>OpenAI Codex OAuth: callback port 1455</b></summary>

<br>

OAuth sign-in uses a local callback at `http://localhost:1455/auth/callback`. Make sure port `1455` is free. If login times out, check for another process on that port and retry `/login`.

</details>

<div align="right"><a href="#top">↑ Back to top</a></div>

---

## Firefox browser automation

The **[AlphaCode Browser Agent](https://addons.mozilla.org/en-US/firefox/addon/alphacode-browser-agent/)** is a Firefox extension that connects AlphaCode to a real Firefox session through native messaging. AlphaCode handles the reasoning, Firefox provides the live browser.

```mermaid
flowchart LR
    U["You"] --> A["AlphaCode agent"]
    A --> B["Browser tool"]
    B --> C["Native messaging"]
    C --> D["Browser Agent extension"]
    D --> F["Firefox"]
    F --> G["DOM, forms, frames, UI"]
    G --> D
    D --> A
    A --> R["Reported result"]
```

**Great for:** JavaScript-heavy sites, form entry, tabs and frames, existing authenticated sessions, screenshots, downloads, browser-based QA and web app debugging.

```bash
alphacode browser setup     # configure the bridge
alphacode browser status    # check connectivity
```

Example prompt:

```text
Open the application, test the login flow, navigate to the dashboard,
check the form validation, and report reproducible problems.
```

> [!WARNING]
> Browser automation acts inside a real browser session. Review requested actions carefully and treat page content as untrusted input.

<div align="right"><a href="#top">↑ Back to top</a></div>

---

## Desktop automation

AlphaCode interacts with native applications through platform accessibility APIs instead of relying only on fixed screen coordinates.

| Platform | Backend | Setup |
|---|---|---|
| 🪟 **Windows** | UI Automation | Elevated apps may need elevated privileges |
| 🍎 **macOS** | Accessibility API | Grant Accessibility and Screen Recording permissions |
| 🐧 **Linux** | AT-SPI2 | Make sure AT-SPI2 is available |

**Actions:** `list_windows` · `snapshot` · `find` · `click` · `type` · `press` · `scroll` · `focus` · `screenshot` · `toggle` · `expand` · `collapse`

Example: *"Open Calculator, calculate 123 × 456, and read the result."* (expected: `56088`)

<div align="right"><a href="#top">↑ Back to top</a></div>

---

## Swarm mode

Swarm mode splits a large goal into parallel tasks handled by multiple agents, then coordinates and reviews the results.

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

> [!TIP]
> Swarm mode works best when tasks are split so agents do not edit the same files at the same time.

---

## Sessions, memory, skills and MCP

| Feature | How to use it |
|---|---|
| **Persistent sessions** | `alphacode sessions list` · `alphacode --resume` · `alphacode --resume <id>` |
| **Project memory** | `/memory` inside AlphaCode |
| **Skills** | `/skills` to browse reusable workflows such as `/bugbounty`, `/meme-coin-audit`, `/frontend-design` |
| **MCP servers** | Connect external tools and services, see the [project docs](https://github.com/dragonked2/alphacode/tree/main/docs) |

<div align="right"><a href="#top">↑ Back to top</a></div>

---

## How it compares

AlphaCode sits alongside **Claude Code, Codex CLI, Aider and OpenCode** as a terminal AI coding agent. Its niche: free to start, any model, real Firefox and desktop automation, and a very small footprint.

**Memory footprint, one active session** (RAM, lower is better)

| Tool | RAM | | 
|---|--:|---|
| **AlphaCode** | **27.8 MB** | █ |
| Codex CLI | 140.0 MB | ███████ |
| pi | 144.4 MB | ███████ |
| Cursor Agent | 214.9 MB | ███████████ |
| Antigravity CLI | 243.7 MB | █████████████ |
| GitHub Copilot CLI | 333.3 MB | █████████████████ |
| OpenCode | 371.5 MB | ███████████████████ |
| Claude Code | 386.6 MB | ████████████████████ |

With **ten concurrent sessions**, AlphaCode used about **117 MB**. The other tools measured ranged from about 335 MB to 3.2 GB.

> [!NOTE]
> These are the project's own **historical measurements**, not an independent benchmark or a guarantee for your machine or workload. Competing tools change quickly, so re-measure before drawing conclusions. Full tables and method are in the [README](https://github.com/dragonked2/alphacode#benchmarks).

<div align="right"><a href="#top">↑ Back to top</a></div>

---

## Use cases

| Area | Examples |
|---|---|
| 💻 **Software development** | Debugging, refactoring, features, test generation, code review, documentation |
| 🕸️ **Web development** | Frontend and backend changes, API testing, UI validation |
| 🧪 **QA and testing** | Regression tests, form validation, browser-based verification |
| 🔐 **Application security** | Authorized penetration testing, bug bounty work, code audits, HTTP analysis |
| 🤖 **Automation** | Browser workflows, desktop apps, repetitive tasks |

> [!CAUTION]
> **Authorization required.** Use security-testing workflows only on systems you own or are explicitly authorized to assess.

---

## Safety and reliability

An agent that edits files and runs commands deserves oversight. AlphaCode describes these safeguards:

- Blocks certain destructive filesystem and device targets
- Permission prompts for risky actions
- Safety controls for shell execution
- SSRF and credential-leak heuristics for network operations
- Tracks interrupted sessions instead of silently losing them
- Timeouts and emergency-stop handling for desktop automation
- Treats browser and desktop content as potentially untrusted

> [!IMPORTANT]
> Safeguards reduce risk but do not guarantee every action is safe or correct. **Review important diffs with `/diff` before merging or deploying.**

<div align="right"><a href="#top">↑ Back to top</a></div>

---

## Commands cheat sheet

<details>
<summary><b>CLI commands, slash commands and shortcuts</b></summary>

<br>

| Command | Purpose |
|---|---|
| `alphacode` | Launch the interactive terminal UI |
| `alphacode doctor` | Check setup and common problems |
| `alphacode run "<task>"` | Run a task non-interactively |
| `alphacode repl` | Simple REPL without the TUI |
| `alphacode login` | Authenticate with a provider |
| `alphacode provider add\|list\|current` | Manage providers |
| `alphacode model list\|use` | Manage models |
| `alphacode browser setup\|status` | Firefox bridge |
| `alphacode sessions list` | List saved sessions |
| `alphacode --resume [id]` | Resume latest or specific session |
| `alphacode update` | Update AlphaCode |

| Slash command | Purpose |
|---|---|
| `/help` | Show help |
| `/model` | Model and provider picker |
| `/swarm "<goal>"` | Split a goal across agents |
| `/agents` | Manage agents |
| `/diff` | Review changes |
| `/compact` | Compact context |
| `/memory` | Manage project memory |
| `/skills` | Browse skills |
| `/exit` | Exit and keep the session |

| Shortcut | Action |
|---|---|
| <kbd>F1</kbd> | Shortcut reference |
| <kbd>Ctrl</kbd>+<kbd>T</kbd> | Toggle queue mode |
| <kbd>Ctrl</kbd>+<kbd>Y</kbd> | Accept suggested fallback model after an error |
| <kbd>Ctrl</kbd>+<kbd>C</kbd> | Interrupt the turn (quit when idle) |
| <kbd>Esc</kbd> | Close dialog or go back |
| <kbd>Shift</kbd>+<kbd>Tab</kbd> | Cycle favorited models |

</details>

---

## Troubleshooting

Start with `alphacode doctor`, then open your symptom.

<details>
<summary><b><code>alphacode</code> command not found</b></summary>

<br>

Open a **new** terminal so it reads the updated PATH. Then:

```bash
# bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc && source ~/.bashrc

# zsh (default on modern macOS)
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc && source ~/.zshrc

# fish
fish_add_path $HOME/.local/bin
```

**Windows:** re-run the installer (unless you used `-NoPath`), or add `%LOCALAPPDATA%\Programs\alphacode\bin` to your user PATH and open a new PowerShell window.

</details>

<details>
<summary><b>Firefox Browser Agent is not responding</b></summary>

<br>

```bash
alphacode browser status
alphacode browser setup
```

Confirm the [AlphaCode Browser Agent](https://addons.mozilla.org/en-US/firefox/addon/alphacode-browser-agent/) extension is installed and enabled in Firefox.

</details>

<details>
<summary><b>Desktop automation is unavailable</b></summary>

<br>

- **macOS:** grant Accessibility and Screen Recording in *System Settings → Privacy & Security*
- **Linux:** check that AT-SPI2 is available
- **Windows:** elevated apps may require AlphaCode to run with appropriate privileges

</details>

<details>
<summary><b>OpenAI login times out</b></summary>

<br>

Port `1455` on localhost may be in use. Stop the other process if appropriate and retry `/login`.

</details>

Still stuck? [Open an issue](https://github.com/dragonked2/alphacode/issues) with reproducible steps and logs. **Remove secrets and tokens first.**

<div align="right"><a href="#top">↑ Back to top</a></div>

---

## FAQ

<details>
<summary><b>Is AlphaCode free?</b></summary>

<br>

Yes. AlphaCode is open source under the MIT License and includes a built-in free AI lane. Third-party providers you connect may have their own limits or charges.

</details>

<details>
<summary><b>Do I need an API key to use AlphaCode?</b></summary>

<br>

Not to get started. The built-in free AI lane works without one. Other providers may require sign-in or an API key.

</details>

<details>
<summary><b>What is a free alternative to Claude Code?</b></summary>

<br>

AlphaCode is a free, open-source terminal AI coding agent in the same category as Claude Code, Codex CLI, Aider and OpenCode. It can also use Claude models if you connect your own account or key.

</details>

<details>
<summary><b>Can AlphaCode run local LLMs with Ollama or LM Studio?</b></summary>

<br>

Yes. Use `alphacode --provider ollama` or `alphacode --provider lmstudio`. Any OpenAI-compatible server works through `alphacode provider add <name>`.

</details>

<details>
<summary><b>Which AI models does AlphaCode support?</b></summary>

<br>

Claude, GPT, Gemini, GitHub Copilot, Cursor, AWS Bedrock, Azure, OpenRouter, OrcaRouter, DeepSeek, Ollama, LM Studio and any OpenAI-compatible endpoint, 50+ models in total.

</details>

<details>
<summary><b>Which operating systems are supported?</b></summary>

<br>

Windows, macOS and Linux. Some features, such as desktop automation, depend on OS permissions and accessibility backends.

</details>

<details>
<summary><b>Can AlphaCode automate websites and browsers?</b></summary>

<br>

Yes, using the Firefox Browser Agent extension and `alphacode browser setup`.

</details>

<details>
<summary><b>Can AlphaCode control desktop applications?</b></summary>

<br>

Yes, through UI Automation on Windows, the Accessibility API on macOS and AT-SPI2 on Linux.

</details>

<details>
<summary><b>Can I use AlphaCode for bug bounty and security testing?</b></summary>

<br>

Yes, for authorized testing only. Test systems you own or have explicit permission to assess.

</details>

<details>
<summary><b>Does AlphaCode remember previous work?</b></summary>

<br>

Yes. Persistent sessions and project memory let you continue with `alphacode --resume`.

</details>

<details>
<summary><b>Is AlphaCode written in Rust?</b></summary>

<br>

Yes. It is a native Rust binary, which keeps its memory footprint small.

</details>

<details>
<summary><b>How do I uninstall AlphaCode?</b></summary>

<br>

**macOS / Linux**

```bash
curl -fsSL https://raw.githubusercontent.com/dragonked2/alphacode/main/scripts/uninstall.sh | bash
```

**Windows**

```powershell
irm https://raw.githubusercontent.com/dragonked2/alphacode/main/scripts/uninstall.ps1 | iex
```

By default the scripts remove the executable and keep your config and sessions. Add `--purge` (macOS/Linux) or `-Purge` (Windows) to delete local data. **Purging is permanent.** Also remove the Firefox extension from `about:addons` and revoke any API keys or OAuth grants you no longer need.

</details>

<div align="right"><a href="#top">↑ Back to top</a></div>

---

## Contribute and support

Issues, reproducible bug reports, docs and pull requests are welcome.

```bash
git clone https://github.com/dragonked2/alphacode.git
cd alphacode
cargo build --release
cargo test --lib
cargo clippy --lib -- -D warnings
```

Read [CONTRIBUTING.md](https://github.com/dragonked2/alphacode/blob/main/CONTRIBUTING.md) before opening a pull request.

<div align="center">

**If AlphaCode saves you time, a star helps other developers find it.**

[![Star AlphaCode](https://img.shields.io/badge/Star%20AlphaCode%20on%20GitHub-FFD34E?style=for-the-badge&logo=github&logoColor=black&labelColor=1a1a2e)](https://github.com/dragonked2/alphacode)
[![Firefox Agent](https://img.shields.io/badge/Get%20the%20Firefox%20Browser%20Agent-FF7139?style=for-the-badge&logo=firefoxbrowser&logoColor=white)](https://addons.mozilla.org/en-US/firefox/addon/alphacode-browser-agent/)
[![Support](https://img.shields.io/badge/Support%20the%20Project-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black)](https://www.buymeacoffee.com/dragonked2)

</div>

---

## Official links

| | |
|---|---|
| 📂 **Repository** | [github.com/dragonked2/alphacode](https://github.com/dragonked2/alphacode) |
| 🌍 **Website** | [alphacli.github.io](https://alphacli.github.io/) |
| 📦 **Releases** | [Latest releases](https://github.com/dragonked2/alphacode/releases) |
| 📚 **Docs** | [Documentation](https://github.com/dragonked2/alphacode/tree/main/docs) · [Configuration reference](https://github.com/dragonked2/alphacode/blob/main/docs/configuration.md) |
| 📝 **Changelog** | [CHANGELOG.md](https://github.com/dragonked2/alphacode/blob/main/CHANGELOG.md) |
| 🦊 **Firefox Agent** | [Mozilla Add-ons](https://addons.mozilla.org/en-US/firefox/addon/alphacode-browser-agent/) |
| 🐛 **Bugs** | [Report an issue](https://github.com/dragonked2/alphacode/issues) |
| 🔒 **Security** | [Security policy](https://github.com/dragonked2/alphacode/blob/main/SECURITY.md) |

<details>
<summary><sub>Related searches</sub></summary>

<sub>free AI coding agent, open source AI coding assistant, Claude Code alternative, Codex CLI alternative, Aider alternative, OpenCode alternative, terminal AI coding agent, CLI AI pair programmer, AI coding agent no API key, free AI coding assistant for terminal, Rust AI agent, local LLM coding agent, Ollama coding agent, LM Studio coding assistant, OpenAI-compatible coding agent, AI browser automation Firefox, desktop automation AI agent, multi-agent coding swarm, MCP coding agent, agentic AI developer tools, AI bug bounty assistant, autonomous coding agent.</sub>

</details>

<div align="center">
<sub>AlphaCode is MIT licensed and built with Rust by <a href="https://github.com/dragonked2">Ali Essam</a>.</sub>
</div>
