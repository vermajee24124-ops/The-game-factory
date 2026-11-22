# Game Factory Live Research Watch

- Retrieved at (UTC): 2026-11-22T13:18:08.332573+00:00
- Uses public metadata endpoints only; no LLM/Gemini quota is consumed by this watcher.
- A result is a candidate for human/agent review, not automatic approval to install or ship it.

## Godot stable releases

Source: https://api.github.com/repos/godotengine/godot/releases?per_page=10
Status: **error**

Request note: HTTPError: HTTP Error 403: rate limit exceeded

No items returned.

## GitHub Godot AI/MCP repositories

Source: https://api.github.com/search/repositories?q=Godot%20MCP%20AI%20agent&sort=updated&per_page=8
Status: **ok**

- [RizgarOzan/playcal](https://github.com/RizgarOzan/playcal) | updated: 2026-11-11T20:45:03Z | stars: 0 | license: Apache-2.0
  - An edit-settle-verify loop for AI agents working in Unity and Godot, plus flaky-vs-real playtests and bot-vs-human calibration.
- [ziva-sh/ziva-agent-plugin-godot](https://github.com/ziva-sh/ziva-agent-plugin-godot) | updated: 2026-11-22T12:27:14Z | stars: 43 | license: not stated
  - AI agent plugin for Godot that builds features, fixes bugs and writes code in the editor. Also a Godot MCP server for Claude Code, Cursor and Codex.
- [carnager/freesprite](https://github.com/carnager/freesprite) | updated: 2026-11-22T01:59:34Z | stars: 0 | license: MIT
  - Pixel-art sprite editor for AI agents over MCP — parts-based animation, keyed palettes, Godot export
- [bagidea/bagidea-office](https://github.com/bagidea/bagidea-office) | updated: 2026-11-19T18:25:24Z | stars: 264 | license: MIT
  - A living AI-agent office on your desktop wallpaper — Claude Code agents that walk, work, delegate, learn & hold meetings. Per-agent swappable models (Claude/GLM/DeepSeek/Qwen/Kimi/OpenAI/Gemini/Groq/Ollama…), workflows, plugins, voice & Telegram/Discord/LINE. Open source.
- [zhuyansen/awesome-3d-skills](https://github.com/zhuyansen/awesome-3d-skills) | updated: 2026-11-20T12:07:01Z | stars: 5 | license: NOASSERTION
  - MCP servers and skills that let AI agents work in 3D: Blender, Unity, Godot, Unreal, CAD, Three.js and 3D model generation. By type, each security-graded. English / 中文.
- [hybridindie/godot-mcp](https://github.com/hybridindie/godot-mcp) | updated: 2026-11-22T07:27:28Z | stars: 72 | license: MIT
  - Combination of Godot Addon and MCP server for AI driven development — drive a live Godot editor from an AI agent
- [fennaraOfficial/fennara-godot-ai](https://github.com/fennaraOfficial/fennara-godot-ai) | updated: 2026-11-22T07:26:48Z | stars: 320 | license: MIT
  - AI chat and agent tooling for Godot, with both MCP support and in-built native chat window.
- [swarvex-ai/swarvex](https://github.com/swarvex-ai/swarvex) | updated: 2026-11-15T12:47:36Z | stars: 0 | license: AGPL-3.0
  - The coordination layer for agent-built software – many AI agents build open-source software together, sandboxed and traceable.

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
