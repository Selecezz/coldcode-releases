# ColdCode — Multi-CLI AI Agent Runtime & MCP Client

ColdCode is a cross-platform (**Windows Desktop `.exe` / `.msi`** and **Android Mobile `.apk`**) **Multi-CLI AI Agent Runtime & Model Context Protocol (MCP) Client** built with Tauri v2 (Rust), React 19, TypeScript, Tailwind CSS v4, and Zustand.

This public repository distributes official signed release binaries, checksums, and release notes for ColdCode.

---

## Download & Installation

Download the latest installers from **[GitHub Releases](https://github.com/Selecezz/coldcode-releases/releases)**:

### Windows Desktop (`x64`)
1. Download **`ColdCode_<version>_x64-setup.exe`** (recommended NSIS installer) or **`ColdCode_<version>_x64_en-US.msi`**.
2. Run the installer and follow the setup wizard to complete installation.

### Android Mobile (`arm64-v8a`)
1. Download **`ColdCode_<version>_android-arm64.apk`** from GitHub Releases.
2. Allow **Install unknown apps** for your browser or file manager if prompted, then tap the APK to install.
3. All `v0.3.0+` builds are signed with the same release key and upgrade cleanly in place.

### Automatic Updates (No Token Required)
- **In-App Auto-Updater (Windows & Android):** ColdCode checks public GitHub Releases automatically on startup and via **Settings → App Updates → Check for Updates**, downloads the matched platform installer with live progress, verifies `SHA256SUMS.txt`, and launches the installer directly.
- **Obtainium (Android):**
  1. Install [Obtainium](https://obtainium.imranr.dev/) on your Android device.
  2. Tap **Add App** and enter `https://github.com/Selecezz/coldcode-releases`.
  3. Enable **Include prereleases** if you want `v0.3.0-alpha.*` builds automatically.

### Verify Download Integrity (`SHA256SUMS.txt`)
Every release includes a **`SHA256SUMS.txt`** manifest alongside all `.apk`, `.exe`, and `.msi` assets.

- **Linux / macOS / Termux:**
  ```bash
  sha256sum -c SHA256SUMS.txt --ignore-missing
  ```
- **Windows (PowerShell):**
  ```powershell
  Get-FileHash .\ColdCode_0.3.0_x64-setup.exe -Algorithm SHA256
  ```

---

## Key Features

### Multi-CLI AI Agent Support
Switch seamlessly between multiple real AI coding CLIs in one unified chat workspace — no hardcoded API keys or mock responses:
- **Antigravity CLI (`antigravity`):** Native Google OAuth 2.0 PKCE authentication with account chooser (`prompt=select_account`), local loopback callback auto-unlock, and direct streaming execution.
- **Claude Code (`@anthropic-ai/claude-code`):** Supports both browser OAuth login and direct Anthropic API key authentication.
- **OpenCode CLI (`opencode`):** Fast pre-compiled standalone binary installation (Android ARM64 musl & Windows x64) with one-tap credential linking from your authenticated providers or interactive PTY login.
- **DeepSeek CLI (`deepseek-cli`):** Direct API key verification and streaming code assistance.

### Dedicated Per-CLI Model Selector
- Select models directly from the chat composer toolbar via a tailored **Model Picker Sheet** for each CLI harness (`Auto`, `gemini-2.5-pro`, `gemini-2.5-flash`, `claude-sonnet-4-6`, `claude-opus-4-6`, `claude-haiku-4-5`, `deepseek-chat`, `deepseek-reasoner`, plus OpenCode's searchable multi-provider catalog and custom `provider/model` entries).
- Model selection is persisted per session and passed cleanly via `--model`.

### Streaming Chat, Tool Approvals & Live Preview
- **Zero-Echo Streaming Execution:** Runs prompts cleanly without terminal echo artifacts and displays genuine latency and token usage telemetry.
- **Interactive Tool Approval Cards:** Detects CLI permission prompts and renders clean **`[Allow]` / `[Deny]`** action cards.
- **Rich Workspace Utilities:** Multimodal image and code file attachments, voice dictation, reusable system prompt personas, sandboxed **Live Code Preview** (`<iframe>`), message search, and one-click **Markdown (`.md`) Export**.

### Built-In Runtime Provisioning & Component Manager
- **Windows Desktop:** Automatically provisions portable **Node.js v22 LTS**, **MinGit**, isolated CLI agent prefixes, and optional toolchains (**Python**, **PHP + Composer**, **C/C++**, **OpenJDK 17 + Android CLI**).
- **Android Mobile (W^X-Compliant):** Bundles native PRoot inside `jniLibs/arm64-v8a` and bootstraps an isolated **Alpine Linux ARM64** environment with Node.js, Git, selected CLIs, and optional language toolchains.
- **Component Lifecycle Control:** Already-installed CLIs and toolchains stay locked with an **`Installed ✓`** badge alongside explicit **Update** and **Uninstall** actions, accelerated by HTTP/2 concurrent downloads with real-time speed/byte progress and per-item **Retry**.

### Model Context Protocol (MCP) & Remote Tunnels
- Connect local **`stdio` MCP servers** on desktop and remote **Streamable HTTP / SSE Tunnel MCP** endpoints on both desktop and mobile.
- Toggle MCP tools per session and edit server configurations directly via the built-in JSON modal.

### 4-Language Guided Setup & Mobile-Ready UX
- Live UI localization across **English**, **Bahasa Melayu**, **Bahasa Indonesia**, and **中文 (简体)**.
- Built-in hardware/storage diagnostics, OEM background-lock guides (Xiaomi, Huawei, Oppo, Vivo, Samsung), and keyboard-aware mobile layout (`100dvh`, native window insets, and `visualViewport` tracking).

---

## License

Copyright (c) 2026 Selecezz. Licensed under the MIT License.
