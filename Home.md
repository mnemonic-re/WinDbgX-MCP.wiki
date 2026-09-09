# Welcome to the WinDbgX-MCP Wiki

Welcome to the official documentation wiki for **WinDbgX-MCP** — an open-source Model Context Protocol (MCP) server designed to equip AI coding assistants (Google Antigravity, VS Code Cline, Cursor, Claude Desktop, Codex, Windsurf) with native **WinDbg** automation, **DebugExt** (`de.dll`) reverse-engineering tools, and real-time visual GUI stepping.

---

## ⚡ Quick Navigation

* 🚀 **[[AI-Guide]]**: Master operational directives, directory hygiene, and live visual stepping protocols.
* 🛠️ **[[DebugExt-Command-Catalog]]**: Full reference of native WinDbg and extended `DebugExt` (`!de.*`) bang commands.
* 🔑 **[[Multi-Provider-Setup]]**: Environment variable configuration for 17 AI providers (Gemini, Claude, OpenAI, DeepSeek, Groq, Ollama, LM Studio).
* ⚙️ **[[Advanced-Usage-&-Architecture]]**: Remote CDB attachment, kernel debugging (KDNET/Pipes), and multi-session orchestration.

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

---

## 📖 Real-World Case Study & Example

For a complete end-to-end demonstration of **WinDbgX-MCP** tool usage — including automated assembly disassembly, algorithm extraction, key calculation for `GigaApp.exe`, and live visual stepping — check out our published research case study:

👉 **[WinDbgX-MCP AI Reverse Engineering Protocol (GigaApp Case Study)](https://mnemonic-re.github.io/research-notebook/research/windbgx-mcp-ai-reverse-engineering-protocol/)**
