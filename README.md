# Stellar Ultra-Low-Latency Voice Remittance Agent

A simple MVP for multilingual voice-driven remittances on Stellar.

## What It Does

- Captures user voice in browser (Web Speech API) for sub-second transcript updates
- Extracts remittance intent using an LLM (with regex fallback)
- Resolves recipient aliases (e.g., `supplier_dubai`)
- Checks Stellar balances and submits payments through Stellar SDK
- Returns transaction hash quickly so settlement feels near-synchronous in conversation

## Stack

- Voice: Browser Speech Recognition (Deepgram endpoint included for production STT)
- LLM: OpenAI chat completion intent extraction (fallback parser if key absent)
- Settlement: Stellar SDK + Horizon API
- Frontend: Vanilla HTML/CSS/JS single page
- Backend: Node.js + Express

## Quick Start

1. Install dependencies:

```bash
npm install
```

2. Configure environment:

```bash
copy .env.example .env
```

3. Fill at minimum:

- `STELLAR_SOURCE_SECRET` (test account secret for now)
- Optional for better parsing: `OPENAI_API_KEY`
- Optional for Deepgram transcription API route: `DEEPGRAM_API_KEY`

4. Run:

```bash
npm run dev
```

5. Open:

- `http://localhost:8787`

## Important Notes

- Default network is Stellar testnet.
- For non-XLM assets (e.g., USDC), include issuer in the parsed intent or request payload.
- Do not use production secrets in client code; this app keeps signing on backend only.
- Add recipient aliases in UI JSON or `RECIPIENTS_JSON` in `.env`.

## API Endpoints

- `GET /api/health`
- `POST /api/intent` `{ text, contacts }`
- `POST /api/transcribe` multipart field `audio` (Deepgram)
- `GET /api/balance`
- `POST /api/send` `{ destination, amount, assetCode, assetIssuer, memo }`
- `POST /api/voice-remit` `{ text, autoSubmit, contacts }`

## Example Voice Commands

- "Send 50 XLM to supplier_dubai memo April invoice"
- "What is my balance?"
- "Transfer 20 USDC to G..."
