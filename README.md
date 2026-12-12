# Aria: AI Voice Customer Support Agent 

A browser-based voice customer support agent. Open the page, click **Start call**, and talk to Aria.
She answers brand and policy questions and looks up live order details with a tool call.

**Live demo:** https://aria-voice-agent-beta.vercel.app (use Chrome or Edge and allow the microphone)

## Architecture

```
Browser (Chrome / Edge)
  mic -> SpeechRecognition (en-IN) -> text -> POST /api/chat -> Gemini (+ get_order_details tool) -> reply -> speechSynthesis
Flask API (api/index.py): /api/chat  /api/orders  /api/order  /api/summary  /api/health
```

- **Frontend:** React (Vite). Handles the mic, the Listening / Thinking / Speaking indicator, the test orders panel, the transcript and the post-call summary.
- **Backend:** Python (Flask) on Vercel as a serverless function. The API key stays on the server.
- **LLM:** Gemini with function calling. The model decides when to call `get_order_details`; the API runs it and gives the result back to the model.
- **Guardrails:** Brand policies are in the system prompt. Eligibility flags (`cancellable`, `return_window_open`) are calculated in the tool, not by the LLM.
- **Voice:** The browser picks the best Indian voice available: Neerja, then a Google en-IN voice, then Prabhat or any "Natural" voice, then any en-IN voice, then the default voice.
- **Reliability:** Gemini model fallbacks with one retry, so a busy or retired model does not end the call.
- **Post-call:** On End call, the transcript goes to `/api/summary`, which returns the structured JSON outcome.

## Run locally

Needs Python 3.10+ and Node 18+.

1. Copy `.env.example` to `.env` and fill it in:

   | Variable | Meaning |
   |---|---|
   | `GEMINI_API_KEY` | Free key from https://aistudio.google.com |
   | `GEMINI_MODEL` | Main Gemini model |
   | `GEMINI_FALLBACKS` | Comma-separated backup models |

2. Start the backend from the project root:
   ```bash
   pip install -r requirements.txt
   python api/index.py
   ```
3. In a second terminal, start the frontend:
   ```bash
   cd frontend
   npm install
   npm run dev
   ```
4. Open http://localhost:5173 in Chrome or Edge, allow the microphone, and click **Start call**.

## Try these

- "Where is my order ORD-101?" (order lookup)
- "I bought ORD-102 and opened it, can I return it?" (outside the 7-day return window)
- "ORD-103 is eligible for cancellation; ORD-101 is not" (only while Processing)
- "Can you book me a flight to Goa?" (out of scope)
- "Check order ORD-999" (order not found)

## Known limitations

- Voice calls work only in Chrome and Edge, and need an internet connection.
- The voice comes from the browser, so it sounds different on different devices.
- No barge-in: Aria cannot be interrupted while she speaks.
- A network error ends the call, and the transcript is not saved after a page reload.

## Deploy

Push to GitHub, import the repo in Vercel (framework preset: Other), and add the three environment variables above. `vercel.json` handles the build and routes `/api/*` to the Flask function.

## Challenges
Making the voice loop reliable: speech recognition could mishear
order IDs, and some Gemini models were retired or busy. I added
model fallbacks with one retry and prompted the agent to ask the
customer to repeat or verify unclear details.

## Future improvements
- Reconnect after network errors and keep the transcript
- Better speech service, interruption support and Hinglish
- Authentication and rate limiting for the API
