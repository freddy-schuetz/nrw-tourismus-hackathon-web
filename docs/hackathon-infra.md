# 🏗️ Hackathon-Infrastruktur — Architektur & Entscheidungen

Dieses Dokument erklärt, **wie der buildbar-Hackathon ohne lokale Installation** läuft, welche Bausteine bereitstehen und **warum** so entschieden wurde. Zielgruppe: **Organisator:innen & Moderation** (Teilnehmende brauchen es nicht — für sie reicht das Onboarding auf **[hub.buildbar.de](https://hub.buildbar.de)** + die README).

> ✅ **Was tatsächlich schon LÄUFT** (Endpunkte, Verifikation, offene Punkte): **[DEPLOYMENT-STATUS.md](DEPLOYMENT-STATUS.md)** — die maßgebliche Quelle der Wahrheit. Aktuell live auf `*.buildbar.de` **und** `*.buildbar.at` (Hub, n8n-mcp, NocoDB, Supabase, SSL, SSRF-geprüft). Für dieses Event nennen wir Teilnehmenden die **`.de`**-Adressen; einzige Ausnahme ist Supabase, das weiterhin unter `supabase.buildbar.at` läuft.

---

## Die Ausgangsfrage

Manche Teilnehmende **dürfen nichts installieren** (keine Admin-Rechte auf dem Firmen-Laptop). Sie sollen trotzdem **1:1 dasselbe** tun wie alle anderen: n8n-Workflows bauen, ggf. mit Frontend. Ohne Harness-Fragmentierung, mit sauberer **EU/DSGVO-Infrastruktur** — und **ohne** dass die Moderation vorab pro Person Konten und Zugänge verdrahten muss.

## Die Antwort in einem Satz

**Claude Code Web (claude.ai/code)** im Browser + der **buildbar-Hub**, über den sich jede:r in wenigen Minuten **self-service** anmeldet — mit der **eigenen** n8n-Instanz, dem **eigenen** GitHub-Account und **Claude-Zugang**. Der Teilnehmer merkt keinen Unterschied zum Desktop, außer dass er nichts installiert.

---

## Zielbild

```
Teilnehmer:in
  1. hub.buildbar.de  → eigene n8n-URL + eigenen n8n-API-Key eintragen
                      → „Weiter mit GitHub" → eigenes GitHub-Login → buildbar-App autorisieren
  2. Der Hub legt automatisch ein PRIVATES GitHub-Repo im EIGENEN Account an
     (generiert aus dieser Vorlage, inkl. aller Skills/Docs; n8n-Verbindung schon auf main)
  3. Repo in claude.ai/code öffnen → „Los geht's" tippen
     → Claude begrüßt, prüft still die Verbindung, fragt nach der Idee

  .mcp.json enthält NUR eine anonyme URL:  https://hub.buildbar.de/g/<TOKEN>/mcp
  (der n8n-API-Key liegt server-seitig auf dem Hub, NICHT im Repo)
                      │
                      ▼
   EU-VPS (24fire) mit COOLIFY (Control-Plane: SSL, Subdomains) hostet:
     • buildbar-Hub          (GitHub-OAuth · Onboarding · /deploy · Multi-Tenant-Routing)
     • Multi-Tenant-n8n-mcp   → routet per <TOKEN> an die EIGENE n8n der Person
     • NocoDB                 https://nocodb.buildbar.de    (geteilt, self-service)
     • Supabase self-hosted   https://supabase.buildbar.at  (geteilt, self-service)

   Frontend-Deploy on-demand:  Person sagt „veröffentliche meine App"
     → Claude commit+push + Hub-Endpoint /deploy → Coolify baut (nixpacks)
     → öffentliche URL  https://app-xxxx.buildbar.de
```

**Nichts wird auf Vorrat verbunden.** Der Teilnehmer sagt nur „bau …", „veröffentliche meine App", „speicher das in NocoDB" — die Bausteine werden **genau dann** angebunden, wenn der Use-Case sie braucht.

---

## Was geht / was nicht (Claude Code Web)

| ✅ Geht | ❌ Geht nicht |
|--------|--------------|
| Echtes Workflow-Bauen (`search_nodes`, `n8n_create_workflow`, `validate`, `update`) gegen die **eigene** n8n | Keine lokale Vorschau (`localhost`) → veröffentlichte App = **Coolify-URL** (`app-xxxx.buildbar.de`) |
| Alle Skills + `CLAUDE.md` laden (sind Repo-Dateien) | Kein **stdio**-MCP (lokaler `npx`-Prozess) → deshalb **HTTP**-MCP über die anonyme Hub-URL |
| Frontend bauen + veröffentlichen (on-demand `/deploy` → EU-URL) | — |
| Sessions laufen weiter, auch wenn der Browser zu ist | — |

**Warum kein anderes Harness (OpenCode/Codex)?** Beide sind **selbst lokale Installationen** → lösen „darf nicht installieren" nicht. Codex-Cloud wäre fremdes Ökosystem/Account → Fragmentierung. Der einzige Browser-Weg im **gleichen** Harness wie die Desktop-Teilnehmenden ist **Claude Code Web**.

---

## Die Bausteine im Detail

### 1. n8n — die eigene Instanz jeder Person
Es gibt **keine** zentral gestellte n8n mehr. **Jede:r bringt die eigene n8n-Instanz mit** (self-hosted oder Cloud) und trägt beim Onboarding auf dem Hub **die eigene n8n-URL + den eigenen n8n-API-Key** ein. Der Hub legt den Key **server-seitig** ab und verknüpft ihn mit einem anonymen Token — so kommt **kein** Key ins Repo.

### 2. buildbar-Hub — Onboarding & Routing
Der **Hub** (`hub.buildbar.de`) ist das Herzstück:
- **GitHub-OAuth:** „Weiter mit GitHub" → die Person meldet sich mit dem **eigenen** GitHub an und autorisiert die **buildbar-App**.
- **Repo-Generierung:** Der Hub legt automatisch ein **privates** Repo im Account der Person an — generiert aus **dieser Vorlage** (inkl. aller Skills/Docs), mit der **n8n-Verbindung bereits auf `main`**.
- **Token-Routing:** Der Hub stellt die anonyme MCP-URL `https://hub.buildbar.de/g/<TOKEN>/mcp` bereit und routet Anfragen hinter diesem Token an die **jeweils eigene** n8n der Person.
- **`/deploy`-Endpoint:** nimmt On-demand-Frontend-Deploys entgegen (siehe unten).

### 3. Multi-Tenant-n8n-mcp — ein zentraler Server
Damit Claude Code Web **echte** Workflows baut, referenziert die Repo-`.mcp.json` einen **HTTP-MCP-Endpoint** — und zwar **nur** die anonyme Hub-URL `https://hub.buildbar.de/g/<TOKEN>/mcp`. Dahinter läuft czlonkowskis **n8n-mcp** im **Multi-Tenant-Modus**: **ein** Server-Deployment, das jeden Client anhand seines **Tokens** an **dessen eigene** n8n routet. Der API-Key liegt server-seitig auf dem Hub — **nie** im Repo, **keine** Custom-Header in der Teilnehmer-`.mcp.json`.
→ Deploy: [`deploy/n8n-mcp-multitenant.md`](deploy/n8n-mcp-multitenant.md). **Version ≥ 2.51.2 / latest** + **Egress-Filter Pflicht** (Sicherheit).

### 4. Coolify — Frontend-Deploys on-demand (EU)
Coolify ist die **Basis-Schicht** auf dem VPS (SSL, Subdomains). Frontends werden **on-demand** veröffentlicht: Sagt die Person „veröffentliche meine App", committet + pusht Claude und ruft den Hub-Endpoint **`/deploy`** auf. Coolify baut das Frontend per **nixpacks**; Ergebnis ist eine öffentliche EU-URL `https://app-xxxx.buildbar.de`. Der **erste** Build dauert **einige Minuten** (solange „no available server" erscheint = normal). Braucht die App Env (Supabase-Keys, n8n-Webhook-URL), gibt Claude sie **beim Deploy** mit — self-hosted, DSGVO.
→ Deploy: [`deploy/coolify-base.md`](deploy/coolify-base.md).

### 5. NocoDB — sichtbares Daten-Grid (EU, self-service)
Airtable-artige Tabellen-UI als geteiltes Daten-Backend unter `https://nocodb.buildbar.de` (EU, persistent). Für „Claude, speicher/lies das in einer Tabelle" jenseits der n8n Data Tables — mit sichtbarer Oberfläche. **Self-service:** Die Person legt sich dort einen **Account + API-Token** an; Claude bindet das Token dann als **NocoDB-Credential** in der **eigenen** n8n ein.
→ Deploy: [`deploy/nocodb.md`](deploy/nocodb.md).

### 6. Supabase self-hosted — Auth/Storage/Vektoren (EU, self-service)
Geteilte, **self-hosted** Instanz unter `https://supabase.buildbar.at` (EU): Postgres + Auth + Storage + **pgvector**. Nur nötig, wenn eine App **Login**, **Datei-Uploads** oder **semantische Suche/RAG** braucht. **Studio + Keys** (URL, anon-Key, service_role-Key) stellt die **Moderation** bereit; die **Selbst-Registrierung ist aktiv** (keine Bestätigungs-Mail nötig). Weil die Instanz **geteilt** ist: **eigene Tabellen/eigenes Präfix**, **keine** echten personenbezogenen Daten, **schwache Isolation** (kein Ort für Produktivdaten).
→ Deploy: [`deploy/supabase.md`](deploy/supabase.md).

---

## Wie Claude die Bausteine nutzt

Es gibt **kein** Pre-Wiring pro Person mehr — die Anbindung passiert **self-service in der Session**:
- **n8n:** über die anonyme `.mcp.json`-URL automatisch verbunden (Token-Routing auf die eigene n8n). „Los geht's" → Claude prüft still die Verbindung.
- **NocoDB/Supabase:** werden **genau dann** angebunden, wenn der Use-Case es braucht — die Person legt self-service Account/Token bzw. nutzt die von der Moderation bereitgestellten Supabase-Keys, Claude verdrahtet sie als Credential in der eigenen n8n bzw. als Env beim Frontend-Deploy.
- **Frontend:** wird erst auf „veröffentliche meine App" gebaut (`/deploy`).

---

## Warum EU/self-hosted statt US-SaaS?
Öffentlicher Tourismus-Kontext → **DSGVO/EU ist Teil der Story**, kein Nachgedanke. Ein **self-service** EU-Stack ist für Teilnehmende sogar **einfacher** als US-SaaS (ein Onboarding-Klickpfad statt Accounts/Config pro Dienst) — der Aufwand liegt einmalig beim Aufbau des Hubs. *(Ausnahme: der Anthropic-Modell-Aufruf selbst geht in die USA — das ändert auch ein EU-VPS nicht; für den Hackathon mit Testdaten unkritisch.)*

## Ehrlicher Trade-off & Fallbacks
Self-hosted heißt: **ihr besitzt die Uptime am Event-Tag.** Deshalb:
- Vorher **lasttesten**, jemand **on-call**.
- Der **erste** Frontend-Build dauert **einige Minuten** — „no available server" ist dabei **normal**, kein Fehler. Moderation vorwarnen, damit niemand doppelt deployt.
- Notfalls Multi-Tenant-n8n-mcp auf **hosted `n8n-mcp.com`** umstellen (Hub-Routing anpassen).

## Offene Punkte
- **Wildcard-Zertifikat:** Für ein sauberes `*.buildbar.at`-Wildcard-Cert wäre ein **DNS-Umzug zu Cloudflare** nötig (offen). Aktuell stellt Let's-Encrypt je Subdomain aus.
- **buildbar.de:** **erledigt**, alle Services sind zusätzlich unter `*.buildbar.de` erreichbar (Hub, n8n-mcp, NocoDB, Deploy-Subdomains). Für deutsche Events nennen wir Teilnehmenden die `.de`-Adressen. **Offen:** Supabase läuft noch unter `supabase.buildbar.at` (Domain nur über die Coolify-UI umstellbar).
