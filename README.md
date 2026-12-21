# LLM Playground — Groq API Teaching Console

A single-file, zero-dependency web app for learning how large language models respond to different prompts and settings. Paste your own [Groq](https://groq.com) API key, tweak sampling parameters, send a prompt, and watch the response stream in while the side panels show **what kind of prompt you wrote**, **how fast the model was**, and **how many tokens it used**.

Everything lives in one file, `index.html` (HTML + CSS + vanilla JavaScript). No build step, no framework, no backend.

---

## Features

### Chat and streaming
- Streams responses token by token from Groq's OpenAI-compatible Chat Completions endpoint.
- **Stop** button to abort a stream mid-generation.
- Lightweight built-in Markdown renderer (headings, lists, inline formatting, fenced code blocks) with escaped output for safety.
- Pre-filled few-shot prompt so you can press **Submit** right away.
- Friendly error cards for common API failures (for example, a 429 rate limit shows the retry-after time).

### Parameters panel (left)
| Control | What it does |
|---|---|
| **Groq API key** | Entered at runtime and never hard-coded. Optional "Remember key in this tab" stores it in `sessionStorage` only. **Clear key** wipes it. |
| **Temperature** | 0 to 2 (default 0.7), with a synced slider and number box. |
| **Max tokens** | 50 to 1000 (default 300). |
| **Stop sequences** | Comma-separated strings that end generation early. |
| **Web search** | Off by default. Uses Groq's `browser_search` tool on supported models and shows source cards. |
| **Reasoning** | Off by default. Streams the model's thinking steps on models that support it. |
| **Reset conversation** | Clears the chat and starts fresh. |

### Insights panel (right)
- **Prompt analysis**
  - Rule-based shot detection: `ZERO-SHOT`, `ONE-SHOT`, or `FEW-SHOT (n)`. It runs 6 example-detection rules (Input/Output, Question/Answer, other repeated labels, arrows, quoted pairs, and blocks) and takes the maximum, not the sum.
  - Technique chips for Chain-of-Thought, Role, Negative, and Format prompting.
  - A "Why" checklist showing every rule that did or didn't match, with the matched snippet.
- **Speed**: time to first token, total time, and tokens per second.
- **Token usage**: input, reasoning, output, and total tokens, plus remaining tokens in the current minute (read from Groq's rate-limit headers).

### View code
A modal that generates live **curl** and **Python** snippets for the exact request you're about to send, with copy buttons. It is handy for moving from the playground into your own scripts.

### Models
After you enter a key, the app fetches the live model list from `GET /openai/v1/models` and filters it to chat models. If that fails (no key, offline, or an HTTP error), it falls back to a built-in list:

- `llama-3.1-8b-instant`
- `llama-3.3-70b-versatile` (default)
- `openai/gpt-oss-120b`
- `openai/gpt-oss-20b`
- `qwen/qwen3.8-27b`

Per-model capabilities (reasoning mode, web-search support) are looked up in a `MODEL_CAPABILITIES` table, and the toggles enable, disable, or lock themselves to match the selected model.

---

## Getting started

### 1. Get a Groq API key
Create a free account at [console.groq.com](https://console.groq.com) and generate a key (it starts with `gsk_`).

### 2. Run the app
No installation needed. Pick whichever you prefer:

```bash
# Option A: just open the file
open index.html          # macOS
xdg-open index.html      # Linux
start index.html         # Windows

# Option B: serve it locally
python3 -m http.server 8000
# then visit http://localhost:8000
```

### 3. Use it
1. Paste your Groq API key into the **Groq API key** field.
2. Choose a model from the top bar.
3. Edit the prompt in the box at the bottom of the chat (or keep the default).
4. Press **Submit** and watch the response stream in.
5. Check the **Insights** panel for prompt analysis, speed, and token usage.
6. Click **View code** to copy the equivalent curl or Python request.

---

## Things to try

- Set **temperature** to 0, then 1.5, and send the same prompt each time. Compare the outputs.
- Delete the examples from the default prompt and watch the badge change from `FEW-SHOT` to `ZERO-SHOT`.
- Add "Think step by step" and see the **Chain-of-Thought** chip light up.
- Add a **stop sequence** like `\n\n` and see where generation halts.
- Switch to `openai/gpt-oss-120b` and enable **Web search** to see source cards, then compare the token cost.
- Turn on **Reasoning** with a Qwen model and compare reasoning tokens vs. output tokens.

---

## Privacy and security

- Your API key is sent **only** to `api.groq.com`, directly from your browser.
- The key is never written to disk or stored in the code. If you opt in, it is kept in `sessionStorage` and disappears when the tab closes.
- Model output is HTML-escaped before rendering, and source links are validated as `http(s)` URLs.
- Because requests are made client-side, treat the key as personal. Don't deploy this page with a shared or hard-coded key.

---

## Project structure

```
.
├── index.html   # The entire app: markup, styles, and scripts
└── README.md
```

Inside `index.html`, the code is organized as:

1. **CSS**: dark theme tokens, a three-column grid (280px | chat | 340px) that stacks below 1100px.
2. **HTML**: top bar, Parameters, Chat, Insights, and the View code dialog.
3. **JavaScript**: constants and model capabilities, key storage, model loading, prompt analysis rules, code-snippet builders, Markdown rendering, SSE stream parsing, metrics, and error handling.

Most blocks carry a `WHAT THIS DOES:` comment, which makes the file easy to read as a teaching resource.

---

## Tech stack

- HTML5, CSS3 (custom properties, grid, `dvh` units), and vanilla JavaScript (ES2020+)
- `fetch` with streaming (SSE) and `AbortController`
- [Groq Chat Completions API](https://console.groq.com/docs/api-reference#chat) (OpenAI-compatible)

---

## Troubleshooting

| Problem | Likely cause |
|---|---|
| Model list shows "Fallback list" | No key entered yet, the key is invalid, or you're offline. |
| `401` error | Invalid or expired API key. |
| `429` error | Rate limit reached. Wait for the retry-after time shown on the error card. |
| Web search or Reasoning toggle is disabled | The selected model doesn't support it (or always reasons). Pick another model. |
| Response cuts off | Raise **Max tokens**. Reasoning models share this budget with their thinking tokens. |

---

## License

Add your preferred license here (for example, MIT).
