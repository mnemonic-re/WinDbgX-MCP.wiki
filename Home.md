# Welcome to the WinDbgX-MCP Wiki

Welcome to the official documentation wiki for **WinDbgX-MCP** — an open-source Model Context Protocol (MCP) server designed to equip AI coding assistants (Google Antigravity, VS Code Cline, Cursor, Claude Desktop, Codex, Windsurf) with native **WinDbg** automation, **DebugExt** (`de.dll`) reverse-engineering tools, and real-time visual GUI stepping.

---

## 📚 Operational & Setup Guides Index

All primary documentation guides are hosted directly in our repository under [`guides/`](https://github.com/mnemonic-re/WinDbgX-MCP/tree/main/guides):

- 📖 **[Real-World Case Study & Tool Usage Example](https://mnemonic-re.github.io/research-notebook/research/windbgx-mcp-ai-reverse-engineering-protocol/)**: Live benchmark demonstration of automated assembly reversing, keygen algorithm extraction, and visual stepping on `GigaApp.exe`.
- 🔑 **[AI Provider Setup & Environment Guide](https://github.com/mnemonic-re/WinDbgX-MCP/blob/main/guides/AI_Provider_Setup_Guide.md)**: Detailed configuration for Google Gemini, OpenAI, Anthropic, Mistral, Groq, Cerebras, Ollama, LM Studio, and OpenRouter outside of IDEs (PowerShell, CMD, Bash) and inside MCP host JSONs.
- 🚀 **[AI Operational & Reversing Guide](https://github.com/mnemonic-re/WinDbgX-MCP/blob/main/guides/AI_Guide.md)**: Workspace directory hygiene rules (`analysis/<TARGET>/`), token-efficient live reversing protocols, and command reference catalogs.
- 🛠️ **[WinDbg & DebugExt RE Command Reference](https://github.com/mnemonic-re/WinDbgX-MCP/blob/main/guides/RE_Commands.md)**: Complete command reference catalog for native WinDbg / CDB commands and DebugExt (`de.dll`) bang commands (`!de.*`).
- ⚙️ **[Advanced Usage & Multi-Session Guide](https://github.com/mnemonic-re/WinDbgX-MCP/blob/main/guides/Advanced_Usage_Guide.md)**: Full architecture guide for remote CDB servers, kernel debugging, and multi-client setups.
- 🏗️ **[Developer & Architecture Guide](https://github.com/mnemonic-re/WinDbgX-MCP/blob/main/guides/CLAUDE.md)**: Internal developer guide, environment setup, and design rules for WinDbgMCP contributors.

---

## 📦 Zero-Config Installation

WinDbgX-MCP is packaged as a self-contained Python wheel bundling pre-compiled 64-bit and 32-bit `de.dll` binaries:

```bash
pip install https://raw.githubusercontent.com/mnemonic-re/WinDbgX-MCP/main/WinDbgMCP/dist/windbg_mcp-0.1.0-py3-none-any.whl
windbg-mcp --help
```

---

## 🖥️ Live WinDbg GUI Visual Stepping

When attached to a desktop **WinDbg GUI** (`WinDbgX` / `DbgX.Shell.exe`) server (`.server tcp:port=5005`), WinDbgX-MCP streams live intent banners (`=== [AI INTENT]: <reasoning> ===`), DML colorized milestone blocks, and moves the disassembly cursor in real-time inside your desktop debugger window!
