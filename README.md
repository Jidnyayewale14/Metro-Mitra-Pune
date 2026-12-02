# MetroMitra Pune — GDG Pune Metro AI Co-Pilot

Multimodal **Marathi / Hindi / English** AI commute, sign-reading, last-mile, crowd-pulse, and step-free accessibility companion for **Pune Metro** (Purple Line & Aqua Line), powered by **Google AI Studio (`gemini-3.8-flash` Interactions API)**.

## Tracks Covered
1. **Urban Mobility:** Shortest-path routing across all 29 Pune Metro stations, Civil Court interchange guidance, PMPML feeder buses, shared auto stands, and coach-level crowd hints.
2. **Civic & Community Tools:** Marathi, Hindi, and English voice & text UX, step-free wheelchair/lift routing, and crowdsourced station accessibility check-ins.
3. **Open Innovation / AI for India:** Built with Google AI Studio (`@google/genai` + `gemini-3.8-flash`) with multimodal image/sign reading and deterministic JSON structured output.

## Quick Start

```bash
npm install
cp .env.example .env   # Optional: add your GEMINI_API_KEY from Google AI Studio
npm run dev
```

- **Frontend:** `http://localhost:5174`
- **API Server:** `http://localhost:3001`
- **Zero-Key Stage Demo Mode:** Works even without `GEMINI_API_KEY` (or click **AI Studio Key** in the top-right to paste a key live without restarting).

## 90-Second Judge Demo Flow
1. Click **1. Marathi Voice: Shivajinagar → Vanaz** in the demo bar (or click **Speak** and ask in Marathi).
2. Click **2. Snap Station / Bus Board (Vision)** to generate and analyze a bilingual Pune station sign via Gemini multimodal vision.
3. Click **3. Step-Free Wheelchair: PCMC → Ruby Hall** and inspect the **Structured JSON** drawer + **Crowd & Access** tab.
