# Frontend-Starter (Next.js 16 + React 19 + Tailwind 4)

Minimaler, lauffähiger Starter für Hackathon-Frontends.

## Start (Web-Variante: Vorschau über Vercel)
In Claude Code Web gibt es **keine lokale Vorschau** — `localhost` ist nicht erreichbar. So siehst du deine App:

**Sag Claude *„veröffentliche meine Änderungen"*** — Claude baut (`npm run build` zur Fehlerprüfung), **committet und pusht auf `main`**; das verbundene **Vercel**-Projekt deployt automatisch und du bekommst eine **öffentliche URL** (`https://…vercel.app`). Du musst nichts tippen.

> `NEXT_PUBLIC_N8N_BASE` (deine n8n-Adresse) wird in den **Vercel-Projekt-Einstellungen** hinterlegt (von der Moderation vorbereitet). Lokales `npm run dev`/`localhost` funktioniert im Web nicht.

## Was ist drin?
- **`/` (Muster A — n8n-Webhook):** Formular → POST an `${NEXT_PUBLIC_N8N_BASE}/webhook/hello`.
  Baue dazu in n8n den Workflow aus `../examples/workflows/hello-webhook.json`.
- **`/chat` (Muster C — KI-Chat, optional):** Token-Streaming von Claude via Vercel AI SDK.
  Braucht `ANTHROPIC_API_KEY` in `.env.local`.

## Struktur
```
app/page.tsx          Webhook-Formular (Muster A)
app/chat/page.tsx     KI-Chat (Muster C)
app/api/chat/route.ts Streaming-Endpoint (Muster C)
lib/n8n.ts            Webhook-Helper
lib/ai/model.ts       LLM-Provider/Modell (Anthropic)
```

## Deploy
`npm run build` muss grün sein, dann nach Vercel pushen (`NEXT_PUBLIC_N8N_BASE` als Env setzen).
Backend-Logik gehört nach n8n (Muster A) — für eigene Rechen-/DB-Logik siehe `../backend-example/`.
