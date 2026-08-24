# Frontend-Starter (Next.js 16 + React 19 + Tailwind 4)

Minimaler, lauffähiger Starter für Hackathon-Frontends.

## Start (Web-Variante: Veröffentlichen auf Zuruf über Coolify)
In Claude Code Web gibt es **keine lokale Vorschau** — `localhost` ist nicht erreichbar. So siehst du deine App:

**Sag Claude *„veröffentliche meine App"*** — Claude baut (`npm run build` zur Fehlerprüfung), **committet und pusht auf `main`** und stößt beim **buildbar-Hub** die Veröffentlichung an (`/deploy`). **Coolify** baut das Frontend (nixpacks) und du bekommst eine **öffentliche EU-URL** (`https://app-xxxx.buildbar.de`). Der **erste Build dauert einige Minuten** — solange „no available server" erscheint, ist das normal. Du musst nichts tippen.

> Env wird **beim Veröffentlichen mitgegeben** (nichts auf Vorrat): Braucht die App z.B. `NEXT_PUBLIC_N8N_BASE` (deine n8n-Adresse) oder Supabase-Keys, übergibt Claude sie beim `/deploy`-Aufruf. Lokales `npm run dev`/`localhost` funktioniert im Web nicht.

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
`npm run build` muss grün sein, dann auf `main` pushen und über den buildbar-Hub veröffentlichen lassen (`/deploy` → Coolify). Nötige Env (z.B. `NEXT_PUBLIC_N8N_BASE`) wird dabei mitgegeben — nichts wird auf Vorrat verbunden.
Backend-Logik gehört nach n8n (Muster A) — für eigene Rechen-/DB-Logik siehe `../backend-example/`.
