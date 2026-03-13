# n8n AI Cost Estimator

![Solomon Christ AI](https://raw.githubusercontent.com/SolomonChrist/AICode/main/solomonchristai_banner_logo.jpg)

**Know the cost before you send.** Estimate token count and pricing for your AI prompts — including file uploads like PDFs — before sending them to any major AI platform.

## What It Does

This n8n workflow estimates how many tokens your prompt will consume and how much it will cost, **before** you send it to the AI. It supports text prompts and file uploads (PDFs, code files, text, images, etc.) across all major AI providers.

### Two Entry Points

| Entry Point | Who It's For | How It Works |
|-------------|-------------|-------------|
| **Web Form** | Humans | Fill out the form in a browser, get a styled HTML results page |
| **Webhook API** | AI agents, bots, scripts | POST JSON, get structured JSON back |

### Supported Providers & Models

- **Anthropic**: Claude Opus 4.6, Sonnet 4.6, Haiku 4.5, Haiku 3.5, Haiku 3
- **OpenAI**: GPT-4o, GPT-4o Mini, GPT-4.1, GPT-4.1 Mini, GPT-4.1 Nano, o3, o3 Mini, o4 Mini
- **Google**: Gemini 2.5 Pro, Gemini 2.5 Flash, Gemini 2.5 Flash-Lite

### Three Modes

1. **Cost Estimate** (default) — Estimate tokens and cost for your prompt + files
2. **Pricing Refresh** — Update model pricing from provider websites (coming soon)
3. **File Calibration** — Calibrate token estimates using real API calls (coming soon)

## How to Use

### Option 1: Web Form (Humans)

1. Import the workflow into your n8n instance
2. Configure your Google Sheets OAuth2 credentials
3. Activate the workflow
4. Open the form URL in your browser
5. Select mode, paste your prompt, upload files, pick a model
6. Click **Estimate Cost**

### Option 2: Webhook API (Bots/Scripts)

```bash
curl -X POST https://your-n8n-instance.com/webhook/ai-cost-estimator \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "Your prompt text here",
    "model": "claude-opus-4-6",
    "files": [
      {"name": "doc.pdf", "content": "<base64-encoded>"}
    ]
  }'
```

**Response:**
```json
{
  "total_tokens": 47832,
  "estimated_cost_usd": 0.2392,
  "model": "claude-opus-4-6",
  "model_display": "Claude Opus 4.6",
  "breakdown": {
    "prompt_tokens": 1250,
    "file_tokens": 46582,
    "files": [
      {"name": "doc.pdf", "tokens": 46582, "chars": 195644, "type": "pdf"}
    ]
  },
  "pricing": {
    "input_per_mtok": 5.00,
    "output_per_mtok": 25.00,
    "note": "Output cost depends on response length — estimate only covers input"
  }
}
```

Use `"model": "All Models"` to get a comparison table sorted by cheapest first.

## How to Import

1. Download `TOOL_AI_Cost_Estimator.json`
2. In your n8n instance, go to **Workflows** → **Import from File**
3. Select the JSON file
4. **Configure credentials**: The workflow uses Google Sheets OAuth2 — you'll need to set up your own credentials and update the nodes
5. Activate the workflow

## Architecture

```
┌─────────────────┐     ┌──────────────────┐
│   Web Form      │     │   Webhook API    │
│   (Humans)      │     │   (Bots/Scripts) │
└────────┬────────┘     └────────┬─────────┘
         │                       │
    ┌────▼────┐            ┌─────▼─────┐
    │Normalize│            │ Normalize  │
    │  Form   │            │  Webhook   │
    └────┬────┘            └─────┬──────┘
         │                       │
    ┌────▼────────┐        ┌─────▼──────────┐
    │ Route by    │        │ WH Sheet Ready │
    │ Mode        │        └─────┬──────────┘
    └──┬───┬───┬──┘              │
       │   │   │           ┌─────▼──────────┐
       │   │   │           │ WH Read Pricing│
       │   │   │           │ + Calibration  │
       │   │   │           └─────┬──────────┘
  ┌────▼┐ ┌▼┐ ┌▼───┐      ┌─────▼──────────┐
  │Cost │ │P│ │File│      │ WH Estimate    │
  │Est. │ │R│ │Cal.│      │ Tokens         │
  └──┬──┘ └─┘ └────┘      └──┬──────────┬──┘
     │                        │          │
┌────▼──────────┐     ┌──────▼───┐ ┌────▼────┐
│ Google Sheet  │     │ Respond  │ │ WH Log  │
│ Check/Create  │     │ Webhook  │ │ History │
└────┬──────────┘     │ JSON     │ └─────────┘
     │                └──────────┘
┌────▼──────────┐
│ Read Pricing  │
│ + Calibration │
└────┬──────────┘
     │
┌────▼──────────┐
│ Estimate      │
│ Tokens        │
└──┬─────────┬──┘
   │         │
┌──▼──┐  ┌──▼───────┐
│HTML │  │Log to    │
│Form │  │History   │
└─────┘  └──────────┘
```

**Form and Webhook paths are completely independent** — no shared nodes after the triggers. This is required by n8n (Form Trigger workflows cannot contain Respond to Webhook nodes).

## Google Sheet (Auto-Created)

On first run, the workflow automatically creates a Google Sheet with three tabs:

| Tab | Purpose |
|-----|---------|
| **Model Pricing** | Provider, model, input/output $/MTok, context limit |
| **Calibration Factors** | File type → chars/token ratio + correction factor |
| **Estimate History** | Log of every estimate (timestamp, model, tokens, cost) |

## Requirements

- n8n instance (self-hosted or cloud)
- Google Sheets OAuth2 credentials (for pricing storage and logging)

## Disclaimer

This is an estimate only. Actual token counts and costs may vary depending on the provider's tokenizer, file encoding, and current pricing. Always verify with official provider documentation.

---

**Solomon Christ AI** · [solomonchrist.com](https://www.solomonchrist.com) · [Substack](https://solomonchristai.substack.com/)
