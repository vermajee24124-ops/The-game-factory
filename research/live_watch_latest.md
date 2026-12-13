# Game Factory Live Research Watch

- Retrieved at (UTC): 2026-12-13T19:52:59.647914+00:00
- Uses public metadata endpoints only; no LLM/Gemini quota is consumed by this watcher.
- A result is a candidate for human/agent review, not automatic approval to install or ship it.

## Godot stable releases

Source: https://api.github.com/repos/godotengine/godot/releases?per_page=10
Status: **ok**

- [4.8-stable](https://github.com/godotengine/godot/releases/tag/4.8-stable) | 4.8-stable | published: 2026-12-10T19:16:23Z
- [3.6.3-stable](https://github.com/godotengine/godot/releases/tag/3.6.3-stable) | 3.6.3-stable | published: 2026-08-22T14:05:19Z
- [4.7.2-stable](https://github.com/godotengine/godot/releases/tag/4.7.2-stable) | 4.7.2-stable | published: 2026-08-18T16:12:28Z
- [4.7.1-stable](https://github.com/godotengine/godot/releases/tag/4.7.1-stable) | 4.7.1-stable | published: 2026-07-14T18:03:10Z
- [4.7-stable](https://github.com/godotengine/godot/releases/tag/4.7-stable) | 4.7-stable | published: 2026-06-18T12:06:17Z

## GitHub Godot AI/MCP repositories

Source: https://api.github.com/search/repositories?q=Godot%20MCP%20AI%20agent&sort=updated&per_page=8
Status: **ok**

- [regiellis/godot-mcp-go](https://github.com/regiellis/godot-mcp-go) | updated: 2026-11-22T15:02:57Z | stars: 74 | license: MIT
  - Build, inspect, test, and debug Godot games from your terminal. Automate repetitive work with scripts, or let an agent use the same commands. No agent, model, or AI account is required. MCP is an optional interface.
- [stratease/gamescrye-mcp](https://github.com/stratease/gamescrye-mcp) | updated: 2026-12-13T14:57:52Z | stars: 1 | license: MIT
  - Connect your game to Gamescrye. Agent Skill + Claude plugin for the Gamescrye MCP server: your AI coding agent reads your game design doc and proposes GDD updates from your Unity, Unreal, Godot, GameMaker or other game dev project. Every change is reviewed before it's applied.
- [regiellis/godot-reversi](https://github.com/regiellis/godot-reversi) | updated: 2026-12-03T21:53:53Z | stars: 1 | license: MIT
  - A complete Reversi game for Godot 4.7, built end to end by AI agents driving godot-mcp against a live editor. Everything on screen is drawn in code.
- [bagidea/bagidea-office](https://github.com/bagidea/bagidea-office) | updated: 2026-12-12T03:15:42Z | stars: 269 | license: MIT
  - A living AI-agent office on your desktop wallpaper — Claude Code agents that walk, work, delegate, learn & hold meetings. Per-agent swappable models (Claude/GLM/DeepSeek/Qwen/Kimi/OpenAI/Gemini/Groq/Ollama…), workflows, plugins, voice & Telegram/Discord/LINE. Open source.
- [GrimmReaper0/spritemcp](https://github.com/GrimmReaper0/spritemcp) | updated: 2026-12-13T12:16:43Z | stars: 0 | license: MIT
  - Zero-dependency Pixel-Art & Sprite Sheet MCP Server — deterministic 6-state rigged 2D animations, Selout outlines, and JSON atlases for AI agents.
- [jesspig/Game-Develop-Autopilot](https://github.com/jesspig/Game-Develop-Autopilot) | updated: 2026-12-11T19:01:56Z | stars: 1 | license: MIT
  - In-editor MCP server for Godot: lets AI agents build scenes, play the running game themselves, screenshot and read logs to iterate on their own — no bridge process.
- [gua-project/gua](https://github.com/gua-project/gua) | updated: 2026-12-08T03:23:32Z | stars: 27 | license: MIT
  - Playwright-style UI testing for Godot & Unity. One semantic automation layer for tests, CI, and AI coding agents via MCP.
- [laaielichter/Reverseport](https://github.com/laaielichter/Reverseport) | updated: 2026-12-12T21:14:59Z | stars: 44 | license: MIT
  - Reverse engineer anything. Port it anywhere. MCP server, CLI and Claude Code plugin for AI coding agents: read Godot .pck, Unity IL2CPP, .NET and native builds (via your own Ghidra, IDA or Hopper), compare builds, keep proof for every claim, and port games between Godot, Unity, Unreal and three.js with parity checks. Local, MIT.

## Hugging Face Godot models

Source: https://huggingface.co/api/models?search=godot&limit=10&sort=lastModified&direction=-1
Status: **ok**

- [tritan23332233/qwen35-4b-godot-lora](https://huggingface.co/tritan23332233/qwen35-4b-godot-lora) | updated: 2026-11-21T09:13:38.000Z | task: not stated
- [2177-AI-LAB/Godot-Skills](https://huggingface.co/2177-AI-LAB/Godot-Skills) | updated: 2026-11-12T18:18:43.000Z | task: not stated
- [badhorr/qwen-2.5-3b-godot-urdu](https://huggingface.co/badhorr/qwen-2.5-3b-godot-urdu) | updated: 2026-11-08T22:01:43.000Z | task: not stated
- [rbrasga/Godoter3.8-27B-GGUF](https://huggingface.co/rbrasga/Godoter3.8-27B-GGUF) | updated: 2026-10-22T17:32:19.000Z | task: image-text-to-text
- [rbrasga/Godoter3.8-27B](https://huggingface.co/rbrasga/Godoter3.8-27B) | updated: 2026-10-22T17:31:02.000Z | task: image-text-to-text
- [mradermacher/Godoter3.8-27B-i1-GGUF](https://huggingface.co/mradermacher/Godoter3.8-27B-i1-GGUF) | updated: 2026-10-21T11:59:08.000Z | task: not stated
- [mradermacher/Godoter3.8-27B-GGUF](https://huggingface.co/mradermacher/Godoter3.8-27B-GGUF) | updated: 2026-10-21T09:23:39.000Z | task: not stated
- [arunsrajan/qwen3.5-2b-godot-thinking-GGUF](https://huggingface.co/arunsrajan/qwen3.5-2b-godot-thinking-GGUF) | updated: 2026-10-11T11:14:03.000Z | task: not stated
- [arunsrajan/qwen3.5-2b-godot-thinking](https://huggingface.co/arunsrajan/qwen3.5-2b-godot-thinking) | updated: 2026-10-11T10:59:30.000Z | task: image-text-to-text
- [arunsrajan/qwen3.5-2b-godot-docs-GGUF](https://huggingface.co/arunsrajan/qwen3.5-2b-godot-docs-GGUF) | updated: 2026-10-11T08:45:38.000Z | task: not stated

## Review rules

- Confirm version compatibility with the pinned Godot version before use.
- Verify each source's license and dependency permissions before adding it.
- Do not upload private material or secrets to public locations.
- Public repository/model discovery does not prove commercial-use or training rights.
