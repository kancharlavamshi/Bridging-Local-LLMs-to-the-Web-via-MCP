# 🚀 Bridging-Local-LLMs-to-the-Web-via-MCP

I successfully connected a local LLM (**Gemma-3-4B**) to the live internet using **LM Studio** and the **Model Context Protocol (MCP)**. This setup allows for real-time data retrieval while maintaining 100% local inference privacy.

<div align="center">
  <a href="https://www.youtube.com/watch?v=YOUR_VIDEO_ID">
    <img src="https://img.youtube.com/vi/YOUR_VIDEO_ID/maxresdefault.jpg" alt="Local LLM Agent Demo" style="width:100%;">
  </a>
  <p><i>Click above to watch the full demo on YouTube</i></p>
</div>

## 🛠️ The Setup
- **Model Runner:** [LM Studio](https://lmstudio.ai/) (v0.3.17+)
- **Model:** `Gemma-3-4B-Instruct` (Optimized for tool-calling/reasoning 🔨)
- **Protocol:** [MCP (Model Context Protocol)](https://modelcontextprotocol.io/)
- **Search Tool:** `mcp-duckduckgo` (No API key required!)

## 💡 How It Works
1. **Local Inference:** The LLM stays 100% on-device (Mac M-series).
2. **Tool Discovery:** LM Studio detects the MCP server configured in `mcp.json`.
3. **Reasoning:** When asked about current events (e.g., *"Apple M5 Pro release date"*), the model triggers a search tool call.
4. **Execution:** The MCP bridge runs a background search via DuckDuckGo and feeds the live results back into the model's context.

## 🔧 Configuration
To replicate this setup, add the following to your `mcp.json` file in LM Studio (found under **Settings > Program > MCP**):

```json
{
  "mcpServers": {
    "duckduckgo": {
      "command": "npx",
      "args": [
        "-y",
        "@oevortex/ddg_search@latest"
      ]
    }
  }
}

```
## ⚖️ Disclaimer & License
**For Educational Purposes Only.** This project is an experimental exploration of local LLMs and MCP. It is provided "as-is" without any warranties. Use at your own risk.

Licensed under the **MIT License**.
