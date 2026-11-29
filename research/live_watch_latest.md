# Game Factory Live Research Watch

- Retrieved at (UTC): 2026-11-29T14:11:15.385249+00:00
- Uses public metadata endpoints only; no LLM/Gemini quota is consumed by this watcher.
- A result is a candidate for human/agent review, not automatic approval to install or ship it.

## Godot stable releases

Source: https://api.github.com/repos/godotengine/godot/releases?per_page=10
Status: **ok**

- [3.6.3-stable](https://github.com/godotengine/godot/releases/tag/3.6.3-stable) | 3.6.3-stable | published: 2026-08-22T14:05:19Z
- [4.7.2-stable](https://github.com/godotengine/godot/releases/tag/4.7.2-stable) | 4.7.2-stable | published: 2026-08-18T16:12:28Z
- [4.7.1-stable](https://github.com/godotengine/godot/releases/tag/4.7.1-stable) | 4.7.1-stable | published: 2026-07-14T18:03:10Z
- [4.7-stable](https://github.com/godotengine/godot/releases/tag/4.7-stable) | 4.7-stable | published: 2026-06-18T12:06:17Z
- [4.6.3-stable](https://github.com/godotengine/godot/releases/tag/4.6.3-stable) | 4.6.3-stable | published: 2026-05-20T20:49:16Z

## GitHub Godot AI/MCP repositories

Source: https://api.github.com/search/repositories?q=Godot%20MCP%20AI%20agent&sort=updated&per_page=8
Status: **error**

Request note: HTTPError: HTTP Error 403: rate limit exceeded

No items returned.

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
