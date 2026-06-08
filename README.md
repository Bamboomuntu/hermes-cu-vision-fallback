---
name: computer-use-vision-fallback
description: Route computer_use screenshots through auxiliary vision provider (Gemini, Claude, etc.) when the main LLM lacks native vision — enables desktop automation with non-vision models like DeepSeek.
version: 1.1.0
author: Timothy Mugote (@tmugote)
created: 2026-05-29
updated: 2026-06-08
license: MIT
tags: [hermes-patch, computer-use, vision, fallback, deepseek, non-vision-models, desktop-automation]
related_skills: [macos-computer-use]
---

# computer-use-vision-fallback

**Author:** Timothy Mugote

A Hermes Agent patch that enables `computer_use` (macOS desktop control) to work with **any** LLM — even models like DeepSeek, Llama, Qwen, or custom providers that don't support native image input.

## The Problem

`computer_use` captures screenshots and returns them as base64 images in tool results. Vision-capable models (Claude, GPT-4o, Gemini) can process these natively. But non-vision models — including DeepSeek — reject image input entirely. Without this patch, `computer_use` simply returns an error:

```
computer_use returned screenshot/image content, but the active model/provider
does not support image input.
```

## The Solution

When `computer_use` captures a screenshot and the active model lacks vision, this patch:

1. **Intercepts** the multimodal tool result before it reaches the main model
2. **Materializes** the base64 image to a temp file
3. **Routes** it through `vision_analyze_tool` — which uses the **auxiliary vision provider** (configured in `config.yaml` as `auxiliary.vision`, defaults to Gemini 2.5 Flash)
4. **Returns a text description** to the main model, preserving the SOM/AX element index for click-by-index navigation
5. **Caches** duplicate screenshots by SHA256 hash to avoid redundant Gemini calls

## User-Approval Gate

Before the first Gemini call, the user is prompted:

```
[⚠️ computer_use captured N screenshot(s) that needs the auxiliary vision
provider (Gemini) for analysis. This consumes vision provider tokens.
Reply with **allow vision** to permit routing for this conversation,
or **deny vision** to use a text-only summary (less accurate for UI work).]
```

The approval persists across gateway restarts via a flag file at `/tmp/hermes_cu_vision_allowed` with a 1-hour expiry.

| State | Behaviour |
|-------|-----------|
| `None` (first time) | Ask user for permission |
| `True` (approved) | Route through Gemini, cache result |
| `False` (denied) | Return text-only AX tree summary — no Gemini call |

## What Was Patched

### `run_agent.py` — `AIAgent._tool_result_content_for_active_model()`

The `computer_use` branch in this method (which previously returned a hard error for non-vision models) was replaced with the vision fallback pipeline. Two additional elegance improvements in v1.1.0:

1. **`_tool_result_content_for_active_model`** (primary) — intercepts computer_use multimodal results, checks approval gate, routes through `vision_analyze_tool` if approved
2. **`_describe_image_for_anthropic_fallback`** — shares the module-level cache with the computer_use handler (no more `getattr` lazy init)
3. **`_run_async_safely()`** (new helper, module-level) — replaces bare `asyncio.run()` with a running-loop guard that falls back to a thread-pool when an event loop is already active, preventing `RuntimeError` in async gateway contexts
4. **`_COMPUTER_USE_VISION_CACHE`** (module-level dict) — replaces the brittle `self._anthropic_image_fallback_cache` / `getattr` pattern with a clean module-level cache shared by both code paths

### `tests/tools/test_computer_use.py`

Test updated from asserting the error message to asserting the vision description is returned:

```python
# Before: assert "computer_use returned screenshot/image content" in parsed["error"]
# After:  assert "vision provider" in content
```

## Installation

```bash
# Apply the patch to your Hermes installation in one command
cd ~/.hermes/hermes-agent
curl -sL https://raw.githubusercontent.com/Bamboomuntu/hermes-cu-vision-fallback/main/cu-vision-fallback.patch | git apply

# 2. Configure your auxiliary vision provider (in config.yaml)
auxiliary:
  vision:
    provider: openrouter        # or: anthropic, google, openai, custom
    model: google/gemini-2.5-flash
    # Optional: timeout for vision analysis
    timeout: 120

# 3. Restart Hermes gateway
launchctl kickstart -k gui/501/ai.hermes.gateway
```

## Requirements

- Hermes Agent (any version with `computer_use` tool)
- An auxiliary vision provider configured (Gemini, Claude, GPT-4o, etc.)
- macOS (for `computer_use` / cua-driver)
- Python 3.10+

## How It Works

```
User: "capture the screen"
        │
        ▼
computer_use capture → screenshot (base64)
        │
        ▼
_tool_result_content_for_active_model()
        │
        ├── model supports vision? ──→ pass image to main model (normal path)
        │
        └── model NON-vision (e.g. DeepSeek)
                │
                ├── gate: approved? ──NO──→ return text summary only
                │       │
                │      YES
                │       ▼
                │   Check cache (SHA256)
                │       │
                │       ├── cache hit ──→ return cached description
                │       │
                │       └── cache miss
                │               │
                │               ▼
                │       vision_analyze_tool(Gemini)
                │               │
                │               ▼
                │       "A dark-themed WhatsApp Web window..."
                │       + SOM element index preserved
                │
                ▼
        DeepSeek receives text description of UI
        Can reason about layout and click by element number
```

## Limitations

- **Latency:** Each screenshot adds ~2-5s for the Gemini analysis round-trip
- **Token cost:** Gemini tokens are consumed per screenshot; the cache reduces repeated captures of the same area
- **Accuracy:** The text description is lossy — Gemini may miss fine details (small icons, specific pixel colours)
- **SOM element bounds:** The cua-driver SOM mode currently returns `(0, 0, 0, 0)` bounds for some AX elements; element-index clicking still works

## Verification

Run the test suite to confirm the patch is correctly applied:

```bash
cd ~/.hermes/hermes-agent
source venv/bin/activate
python -m pytest tests/tools/test_computer_use.py::TestRunAgentMultimodalHelpers -v
```

Expected: all 8 tests pass, including the new `test_computer_use_image_result_routed_through_vision_fallback` test.

## License

MIT — free to use, modify, and distribute. Attribution appreciated but not required.

## Patches

### Full diff

The complete patch file (`cu-vision-fallback.patch`) applies to both `run_agent.py` and `tests/tools/test_computer_use.py`. View the raw patch on GitHub or inspect the local diff:

```bash
cd ~/.hermes/hermes-agent
git diff HEAD -- run_agent.py tests/tools/test_computer_use.py
```
