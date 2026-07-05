# 🧑‍🏫 Moderator-Setup — Web-Variante (Claude Code Web)

Diese Anleitung ist **für Organisator:innen**. Sie beschreibt, wie du die Web-Variante **vor dem Event** vorbereitest, damit Teilnehmende **ohne Installation** in **[claude.ai/code](https://claude.ai/code)** loslegen können — mit **echtem n8n-Workflow-Bauen** (n8n-mcp per HTTP) und **öffentlicher App-URL** (Vercel).

> **Warum HTTP?** Claude Code Web liest die `.mcp.json` aus dem Repo und kann **HTTP-Transport-MCP** nativ ansprechen (der MCP-Traffic läuft über Anthropics Cloud; der Server muss nur öffentlich per HTTPS erreichbar sein). Damit funktioniert **czlonkowskis n8n-mcp im HTTP-Modus** im Web **genau wie am Desktop**. Nur der Default-`stdio`-Modus (lokaler `npx`-Prozess) geht im Web nicht.

---

## 0. Überblick & Entscheidung: welche n8n-Anbindung?

n8n-mcp im HTTP-Modus ist **single-tenant** — **eine** Deployment-Instanz zeigt auf **eine** n8n-Instanz (`N8N_API_URL`/`N8N_API_KEY` fix im Server, kein Per-User-Key). Daraus folgen drei Modelle — **du kannst kurzfristig wählen**, das Repo unterstützt alle drei ohne Änderung (nur der Inhalt von `.mcp.json` unterscheidet sich):

| Modell | n8n je Gruppe? | Aufwand | Datenschutz | Empfehlung |
|--------|----------------|---------|-------------|-----------|
| **A — `n8n-mcp.com` (hosted), pro Teilnehmer** | ✅ jeder sein eigenes | gering (self-service) | Drittanbieter (AiAdvisors/Polen) + Quota | „jeder eigenes n8n" ohne eigene Server |
| **B1 — self-hosted, geteilte n8n** | ❌ eine für alle | **minimal** (1 Deployment) | DSGVO-sauber (deine Infra) | einfachster Event-Betrieb |
| **B2 — self-hosted, pro Gruppe** | ✅ jeder sein eigenes | hoch (N Deployments) | DSGVO-sauber | volle Isolation |

Alle drei landen als **HTTP-Endpoint + Token in der `.mcp.json`**. Repo-Inhalt, Skills, CLAUDE.md, README, Vercel-Flow sind identisch.

---

## 1. n8n-Anbindung einrichten

### Option A — `n8n-mcp.com` (hosted), pro Teilnehmer *(Web-Zwilling des Desktop-Flows)*
Jede:r Teilnehmer:in richtet **selbst** ein (kein Admin-Recht nötig, alles im Browser):
1. Eigene **n8n-Cloud-Trial** anlegen (URL + API-Key, siehe README-Abschnitt „Noch keine n8n-Instanz?").
2. Account auf **dashboard.n8n-mcp.com** anlegen, dort **eigene n8n-URL + API-Key** hinterlegen → man erhält einen **eigenen HTTPS-MCP-Endpoint** (+ Token/OAuth).
3. Endpoint + Token in die **`.mcp.json`** des eigenen Gruppen-Repos eintragen (kann Claude in der Web-Session direkt für sie erledigen — „trag meinen n8n-mcp-Endpoint ein").

> ⚠️ **Quota beachten:** Free = **100 Tool-Calls/Tag** — für einen aktiven Bau-Tag oft **zu knapp** (ein Workflow-Bau = leicht >100 Calls). Für einen echten Hackathon-Tag **Supporter-Tier (19 €/Monat, unbegrenzt)** einplanen.
> ⚠️ **Datenschutz:** Zugriffe laufen über einen Drittanbieter — im Hackathon i.d.R. unkritisch (Testdaten), für Kundendaten nicht geeignet.

### Option B — self-hosted HTTP-n8n-mcp (DSGVO, kein Quota)
Auf deinem VPS (hinter deinem bestehenden Reverse-Proxy, eigene Subdomain, HTTPS):

```bash
# .env
MCP_MODE=http
AUTH_TOKEN=<langer-zufalls-token>        # Bearer-Token, den die .mcp.json nutzt
N8N_API_URL=https://<deine-hackathon-n8n>
N8N_API_KEY=<n8n-api-key>                 # aktiviert die 13 Management-Tools (n8n_create_workflow …)
PORT=3000
```
```bash
docker run -d --name n8n-mcp --restart unless-stopped \
  --env-file .env -p 3000:3000 \
  ghcr.io/czlonkowski/n8n-mcp:latest
```
- **Reverse-Proxy** auf eine Subdomain mit HTTPS legen → Endpoint ist dann `https://<subdomain>/mcp`.
- **Test:** `curl -H "Authorization: Bearer <AUTH_TOKEN>" https://<subdomain>/mcp` (muss antworten, kein Connection-Fehler).
- **B1 (geteilt):** genau **ein** Deployment für alle Gruppen; Trennung in n8n per **Projects** (paid) oder **Namens-Konvention** (`Gruppe3_…`).
- **B2 (pro Gruppe):** je Gruppe eigenes `AUTH_TOKEN` + eigene `N8N_API_URL` (eigene n8n) + eigene Subdomain → je Gruppe ein eigener Endpoint in der jeweiligen `.mcp.json`.

### `.mcp.json` befüllen (alle Optionen gleich)
Die mitgelieferte `.mcp.json` enthält Platzhalter. Trage pro (privatem) Gruppen-Repo ein:
```json
{
  "mcpServers": {
    "n8n-mcp": {
      "type": "http",
      "url": "https://<subdomain>/mcp",
      "headers": { "Authorization": "Bearer <TOKEN>" }
    }
  }
}
```
> Der Server-Name **muss `n8n-mcp` bleiben** — `.claude/settings.json` (`enabledMcpjsonServers` + Tool-Permissions + Backup-Hook) ist darauf abgestimmt.
>
> **Token-Handling:** Gruppen-Repos **privat** halten und den Token **nach dem Event rotieren**. Sauberere Alternative (v.a. für B1): n8n-mcp **nicht** im Repo, sondern als **org-weiten Connector** in den claude.ai-Einstellungen hinterlegen — Web-Sessions beziehen Connectors von dort, der Token liegt dann nicht im Repo.

---

## 2. Template-Repo & Gruppen-Repos

1. Dieses Web-Template als **GitHub-Repo** anlegen (als **Template-Repo** markieren).
2. Pro Gruppe ein **privates** Repo aus dem Template erzeugen:
   ```bash
   gh repo create nrw-hack-gruppe-01 --private --template <ORG>/nrw-tourismus-hackathon-web
   ```
3. In jedem Gruppen-Repo die **`.mcp.json`** mit dem passenden Endpoint/Token befüllen (Abschnitt 1). Bei Option A macht das die Gruppe selbst.

---

## 3. Vercel je Repo verbinden (öffentliche App-URL)

Damit „push auf `main` → öffentliche URL" ohne Teilnehmer-Konto funktioniert, verbindest du **je Gruppen-Repo** ein Vercel-Projekt (Git-Integration):

- `vercel link` + `vercel git connect` für jedes Repo.
- Im Vercel-Projekt setzen:
  - **Framework** = `Next.js`
  - **Root Directory** = `frontend-starter` (dort liegt die Next-App; falls Teilnehmende die App woanders scaffolden, anpassen).
  - **SSO/Password Protection** = **aus** (`ssoProtection: null`, `passwordProtection: null`), sonst liefert die URL 401.
  - **Env-Var** (falls das Frontend n8n direkt aufruft): `NEXT_PUBLIC_N8N_BASE` = n8n-URL der Gruppe.
- Deployment wird durch **Push auf `main`** ausgelöst → URL `https://<projekt>.vercel.app`.

> **Commit-Autor:** Die Commit-E-Mail muss zu einem GitHub-Account gehören, sonst kann der Push blockiert werden. Für den geteilten Account eine passende Git-Identität setzen.

---

## 4. Schreibrecht & Zugänge

- **GitHub-App „Claude"** mit **Write**-Recht auf **allen** Gruppen-Repos installieren — sonst scheitert der Push aus der Web-Session mit **403**.
- **Geteilter Claude-Account** mit **Claude-Code-Web-Zugang** (Research Preview: Pro/Max/Team bzw. Enterprise mit passenden Seats). Login-Codes/Weg pro Gruppe vorbereiten.
- Den Teilnehmenden nur sagen: **Repo in der Oberfläche auswählen** — **nicht** „richte mir das Repo ein" (zieht ein fremdes Repo per Tarball → Push scheitert).

---

## 5. ✅ Live-Test-Gate (PFLICHT vor dem Event)

Einmal in **claude.ai/code** auf einem **Test-Gruppen-Repo** durchspielen — **erst bei „grün" ausrollen** (die Web-Umgebung lässt sich nur so real prüfen):

1. **MCP verbunden?** Session lädt `.mcp.json` (HTTP) → `tools_documentation` / `search_nodes` liefern Antworten; `n8n_health_check` = OK.
2. **Skills & CLAUDE.md aktiv?** Claude kennt die n8n-Konventionen und bietet `idee-klaeren` an.
3. **Echter Bau?** `n8n_create_workflow` + `n8n_validate_workflow` gegen die (gewählte) n8n-Instanz erfolgreich; Workflow taucht in n8n auf.
4. **Frontend/Vercel?** Kleine Änderung → Claude committet + pusht `main` → **Vercel liefert 200** unter der öffentlichen URL.
5. **Schreibrecht & Auswahl?** Push ohne 403; Repo lässt sich im UI auswählen.

**Für die tatsächlich gewählte Anbindung testen** (A und/oder B). Bei Option A vorher **Quota/Tier** klären. Fällt etwas durch: Endpoint/Token & n8n-Erreichbarkeit prüfen; im Notfall auf eine andere Anbindung wechseln (nur `.mcp.json` ändern).

---

## 6. Kurz-Checkliste

- [ ] Anbindung gewählt (A / B1 / B2)
- [ ] HTTP-n8n-mcp erreichbar (`curl` ok) **oder** n8n-mcp.com pro Teilnehmer geklärt (Tier!)
- [ ] Template-Repo + private Gruppen-Repos angelegt
- [ ] `.mcp.json` je Repo befüllt (Server-Name `n8n-mcp`)
- [ ] Vercel je Repo verbunden (Framework/Root/Protection/Env)
- [ ] GitHub-App „Claude" mit Write auf allen Repos
- [ ] Geteilter Claude-Account + Login-Codes
- [ ] **Live-Test-Gate grün**
- [ ] (nach Event) Tokens rotieren, private Repos aufräumen
