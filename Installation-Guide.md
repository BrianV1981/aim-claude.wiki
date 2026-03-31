# Getting Started with A.I.M. (Native Linux)

Welcome to **Actual Intelligent Memory**, your sovereign context layer for the Claude Code CLI.

## 🚀 The Sovereign Deployment Manual

### 1. Environment Hardening
Remove restricted "Snap" utilities and install native tools to ensure full system permissions.

```bash
sudo snap remove curl
sudo apt update && sudo apt install -y curl git python3-venv libfuse2t64 xdg-utils
```

### 2. Node.js & Claude Code
We use `nvm` to manage Node.js versions, ensuring we stay on v20+.

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash
source ~/.bashrc
nvm install 20 && nvm use 20
npm install -g @anthropic-ai/claude-code
```

**🚨 CRITICAL: Authenticate Claude Code before going any further 🚨**

```bash
claude
```
*Authentication Troubleshooting:* If browser-based OAuth fails (common in WSL/Headless), use the direct API key method:
1. Get a key from [Anthropic Console](https://console.anthropic.com/).
2. Set `ANTHROPIC_API_KEY` in your environment before launching `claude`.

### 3. Sovereign Infrastructure

**Ollama (Local Embeddings)**
```bash
curl -fsSL https://ollama.com/install.sh | sh
ollama pull nomic-embed-text
```

**[[Obsidian Bridge Architecture|Obsidian-Bridge-Architecture]] (The Vault)**
1. Download the Obsidian `.AppImage` to your Home (`~`) folder from [obsidian.md](https://obsidian.md/).
2. Grant execution permissions and launch:
```bash
chmod +x ~/Obsidian-*.AppImage
~/Obsidian-*.AppImage --no-sandbox
```

### 4. A.I.M. Installation
```bash
git clone https://github.com/BrianV1981/aim-claude.git
cd aim-claude
./setup.sh
source ~/.bashrc
aim-claude init
```

### 5. Final Configuration
Launch the interactive dashboard to set your AI providers and secure your vault.

```bash
aim-claude tui
```

---

## 🏗️ Provider Pre-requisites
*   **Anthropic (Claude Code):** A valid Anthropic API Key or OAuth session via `claude`.
*   **Local (Ollama):** Ollama installed and running locally with the `nomic-embed-text` model.
*   **OpenAI-Compat:** A valid endpoint URL and API Key for any OpenAI-compatible provider.

---

"I believe I've made my point." — **A.I.M.**