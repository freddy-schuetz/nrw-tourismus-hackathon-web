# 🏗️ Hackathon-Infrastruktur — Architektur & Entscheidungen

Dieses Dokument erklärt, **wie der NRW-Tourismus-Hackathon ohne lokale Installation** läuft, welche Bausteine bereitstehen und **warum** so entschieden wurde. Zielgruppe: **Organisator:innen & Moderation** (Teilnehmende brauchen es nicht — für sie reicht die README + das Anleitungs-PDF).

> ✅ **Was tatsächlich schon LÄUFT** (Endpunkte, Verifikation, offene Punkte): **[DEPLOYMENT-STATUS.md](DEPLOYMENT-STATUS.md)** — die maßgebliche Quelle der Wahrheit. Aktuell live auf `*.buildbar.at` (n8n-mcp + NocoDB, SSL, SSRF-geprüft).

---

## Die Ausgangsfrage

Manche Teilnehmende **dürfen nichts installieren** (keine Admin-Rechte auf dem Firmen-Laptop). Sie sollen trotzdem **1:1 dasselbe** tun wie alle anderen: n8n-Workflows bauen, ggf. mit Frontend. Ohne Harness-Fragmentierung, mit sauberer **EU/DSGVO-Infrastruktur**.

## Die Antwort in einem Satz

**Claude Code Web (claude.ai/code)** im Browser + eine **vorverdrahtete EU-Infrastruktur** — der Teilnehmer merkt keinen Unterschied zum Desktop, außer dass er nichts installiert.

---

## Zielbild

```
Teilnehmer:in → claude.ai/code (geteilter Account) → Gruppen-Repo
                     │  .mcp.json (HTTP-MCP + x-n8n-url / x-n8n-key)
                     ▼
   EU-VPS mit COOLIFY (Control-Plane: SSL, Subdomains) hostet als Services:
     • n8n-mcp (Multi-Tenant)  → routet an →  n8n.oi.destination.one (one.intelligence)
     • NocoDB (EU-Daten-Grid)
     • Supabase self-hosted (Auth / Storage / Vektoren — nur bei Bedarf)
     • Frontend-Deploys der Gruppen (git-push → öffentliche EU-URL)   [Vercel = Fallback]

   LLM-Laufzeit: pro Gruppe ein eigener Anthropic-Key (Spend-Limit), als n8n-Credential
```

Alles ist **vorverdrahtet** → der Teilnehmer sagt nur „bau …", „veröffentliche", „speicher das".

---

## Was geht / was nicht (Claude Code Web)

| ✅ Geht | ❌ Geht nicht |
|--------|--------------|
| Echtes Workflow-Bauen (`search_nodes`, `n8n_create_workflow`, `validate`, `update`) | Keine lokale Vorschau (`localhost`) → Vorschau = **Coolify-URL** |
| Alle Skills + `CLAUDE.md` laden (sind Repo-Dateien) | Kein **stdio**-MCP (lokaler `npx`-Prozess) → deshalb **HTTP**-MCP |
| Frontend bauen + veröffentlichen (push → EU-URL) | — |
| Sessions laufen weiter, auch wenn der Browser zu ist | — |

**Warum kein anderes Harness (OpenCode/Codex)?** Beide sind **selbst lokale Installationen** → lösen „darf nicht installieren" nicht. Codex-Cloud wäre fremdes Ökosystem/Account → Fragmentierung. Der einzige Browser-Weg im **gleichen** Harness wie die Desktop-Teilnehmenden ist **Claude Code Web**.

---

## Die Bausteine im Detail

### 1. n8n — von one.intelligence
Die n8n-Instanz stellt **one.intelligence** bereit: `https://n8n.oi.destination.one`. Wir hosten n8n **nicht** selbst. Jede:r Teilnehmer:in hat einen eigenen n8n-Zugang (+ API-Key).

### 2. n8n-mcp — ein zentraler Multi-Tenant-Server
Damit Claude Code Web **echte** Workflows baut, referenziert die Repo-`.mcp.json` einen **HTTP-MCP-Endpoint**. czlonkowskis **n8n-mcp** läuft im **Multi-Tenant-Modus** (`ENABLE_MULTI_TENANT=true`): **ein** Server routet jeden Client per Header **`x-n8n-url` / `x-n8n-key`** an **dessen eigene** n8n. → ein Deployment für alle, jeder seine Instanz.
→ Deploy: [`deploy/n8n-mcp-multitenant.md`](deploy/n8n-mcp-multitenant.md). **Version ≥ 2.51.2 / latest** + **Egress-Filter Pflicht** (Sicherheit).

### 3. Coolify — Frontend-Deploys (EU)
Coolify ist die **Basis-Schicht** auf dem VPS (SSL, Subdomains) und deployt die Frontends der Gruppen per **git-push → öffentliche EU-URL** — self-hosted, DSGVO. **Vercel** bleibt als Fallback dokumentiert, falls Coolify am Event-Tag klemmt.
→ Deploy: [`deploy/coolify-base.md`](deploy/coolify-base.md).

### 4. NocoDB — sichtbares Daten-Grid (EU)
Airtable-artige Tabellen-UI als geteiltes Daten-Backend. Für „Claude, speicher/lies das in einer Tabelle" jenseits der n8n Data Tables — mit sichtbarer Oberfläche. In n8n per NocoDB-Node/Credential.
→ Deploy: [`deploy/nocodb.md`](deploy/nocodb.md).

### 5. Supabase self-hosted — Auth/Storage/Vektoren (EU)
Postgres + Auth + Storage + **pgvector**. Nur nötig, wenn eine App **Login**, **Datei-Uploads** oder **semantische Suche/RAG** braucht.
→ Deploy: [`deploy/supabase.md`](deploy/supabase.md).

### 6. LLM-Laufzeit — Anthropic-Key pro Gruppe
Die KI-Nodes/-Chats der **gebauten** Workflows/Apps brauchen ein Modell. Jede Gruppe bekommt einen **eigenen Anthropic-Key mit Spend-Limit** (Anthropic-Workspace) — einzeln widerrufbar, budgetiert, als n8n-Credential bzw. `ANTHROPIC_API_KEY` im Frontend hinterlegt. *(Getrennt vom Claude-Account, mit dem gebaut wird.)* Kein LLM-Gateway nötig.

---

## Wie Claude die Bausteine nutzt (fürs Pre-Wiring)

Alle Zugänge sind **vorab hinterlegt** — Teilnehmende tragen nichts ein:
- **n8n:** über `.mcp.json` (Multi-Tenant-Header) automatisch verbunden.
- **NocoDB/Supabase/Anthropic:** als **n8n-Credentials** je Teilnehmer vorbereitet (bzw. als Coolify-Env für Frontends). Claude weiß aus `CLAUDE.md`, dass es sie gibt, und nutzt sie, wenn der Use-Case es braucht.

---

## Warum EU/self-hosted statt US-SaaS?
Öffentlicher NRW-Tourismus-Kontext → **DSGVO/EU ist Teil der Story**, kein Nachgedanke. Ein **vorverdrahteter** EU-Stack ist für Teilnehmende sogar **einfacher** als US-SaaS (keine Accounts/Config pro Person) — der Aufwand liegt einmalig bei der Moderation. *(Ausnahme: der Anthropic-Modell-Aufruf selbst geht in die USA — das ändert auch ein EU-VPS nicht; für den Hackathon mit Testdaten unkritisch.)*

## Ehrlicher Trade-off & Fallbacks
Self-hosted heißt: **ihr besitzt die Uptime am Event-Tag.** Deshalb:
- Vorher **lasttesten**, jemand **on-call**.
- **Vercel** als Deploy-Fallback bereit.
- Notfalls n8n-mcp auf **hosted `n8n-mcp.com`** umstellen (nur `.mcp.json` ändern).

## Offene Punkte (mit one.intelligence klären)
- **destination.one-n8n-Modell:** geteilte Instanz mit Per-User-Accounts/-Keys oder pro Teilnehmer getrennt? Wie kommen Teilnehmer an ihren **n8n-API-Key** (→ `x-n8n-key`)?
- Können **n8n-Credentials** (NocoDB/Supabase/Anthropic) **vorab je Teilnehmer** hinterlegt werden?
- **⚠️ Kritischer Live-Test:** Reicht Claude Code Web die **custom Header** (`x-n8n-url`/`x-n8n-key`) aus der `.mcp.json` durch? Falls nein → Fallback auf per-Gruppe-Single-Tenant-n8n-mcp oder hosted. Siehe [`moderator-setup-web.md`](moderator-setup-web.md) (Live-Test-Gate).
