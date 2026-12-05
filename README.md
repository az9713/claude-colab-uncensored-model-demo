# Claude Code + Google Colab: a private, uncensored Qwen 14B

**▶ Live web page: <https://az9713.github.io/claude-colab-uncensored-model-demo/colab-setup-guide.html>**

## Source video

**"This Is the BEST Feature in Your Gemini Plan"**, Mark Kashef, YouTube:
<https://www.youtube.com/watch?v=nOk4XbwZvwE>

The video shows that a paid Google AI plan includes Colab GPU time every month, and that a coding agent
(Claude Code, Codex, Antigravity) can use it through the Colab MCP server. This repo follows that idea.

## What this repo shows

Claude Code drives a Google Colab notebook through the
[Colab MCP server](https://github.com/googlecolab/colab-mcp). It runs an uncensored Qwen 14B model on a
Colab L4 GPU (24 GB), with a private chat window inside the notebook.

The full guide is the live web page above. GitHub Pages serves `colab-setup-guide.html` from the `main` branch.

## Results (one run, 4 December 2026)

| Metric | Value |
|---|---|
| GPU | NVIDIA L4, 23,034 MiB |
| Model | `huihui_ai/qwen2.5-abliterate:14b` (Qwen2.5-14B-Instruct, abliterated, Q4_K_M, ~9 GB) via Ollama |
| Boot time | ~372 s (176 s machine + 196 s install, download and load) |
| Video memory used | 9,276 MiB of 23,034 MiB (40%) |
| Speed | 28.1 tokens per second |
| Cost | ~4.5 cents per 10 minutes (2.73 compute units per hour) |

Privacy: Ollama listens only on `127.0.0.1` inside the Colab VM. There is no tunnel and no public URL.

## Files

| File | Content |
|---|---|
| [`colab-setup-guide.html`](https://az9713.github.io/claude-colab-uncensored-model-demo/colab-setup-guide.html) | The setup guide |
| [`colab-qwen14b-prompt-injection-redacted.ipynb`](colab-qwen14b-prompt-injection-redacted.ipynb) | Run notebook with the question "how to inject prompts"; answers redacted |
| [`scratchpad-redacted.ipynb`](scratchpad-redacted.ipynb) | Run notebook as saved from Colab; self-check answer redacted |
| [`colab-qwen14b-evidence-redacted.ipynb`](colab-qwen14b-evidence-redacted.ipynb) | First exported copy; self-check answer redacted |
| [`colab_snapshot_1-blurred.png`](colab_snapshot_1-blurred.png) | Chat window screenshot; answer blurred except the first line and the type labels |

Redaction: each Qwen answer keeps its first words plus its character and word count. The prompts and run stats are not changed.
