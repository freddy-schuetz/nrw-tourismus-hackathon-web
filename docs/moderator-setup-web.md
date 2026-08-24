# 🧑‍🏫 Moderator-Setup — Web-Variante (buildbar-Hub + EU-Infra)

Für **Organisator:innen**: wie du die Web-Variante **vor dem Event** vorbereitest, damit Teilnehmende **ohne Installation** self-service über **[hub.buildbar.de](https://hub.buildbar.de)** loslegen — mit echtem n8n-Bauen in **[claude.ai/code](https://claude.ai/code)** und **EU-Infrastruktur**.

**Architektur-Überblick zuerst lesen:** [`hackathon-infra.md`](hackathon-infra.md). Deploy-Details stehen in [`deploy/`](deploy/).

> ✅ **Live-Status (was schon läuft + offene Punkte):** [`DEPLOYMENT-STATUS.md`](DEPLOYMENT-STATUS.md). Infra steht auf `*.buildbar.de` **und** `*.buildbar.at` (beide Domains sind live und zeigen auf dieselben Dienste): Hub `https://hub.buildbar.de`, n8n-mcp, NocoDB `https://nocodb.buildbar.de`, Supabase `https://supabase.buildbar.at`. **Teilnehmenden nennen wir bei deutschen Events die `.de`-Adressen**; Supabase bleibt vorerst unter `.at`, weil die Domain dort nur über die Coolify-UI umgestellt werden kann.

Das Vorbereitungs-Modell in einem Satz: **Du richtest einmalig den buildbar-Hub auf dem EU-VPS ein; Teilnehmende onboarden sich danach vollständig self-service — mit der eigenen n8n.**

---

## 1. EU-VPS + Coolify
→ [`deploy/coolify-base.md`](deploy/coolify-base.md). Coolify ist die Control-Plane (SSL, Subdomains, Deploys). ⚠️ **Dedizierte `buildbar`-Domain**, bestehende Prod-Wildcard-DNS **nicht** anfassen.

## 2. buildbar-Hub (das Herzstück)
Der Hub trägt Onboarding **und** Routing. Als Coolify-Application auf dem VPS, erreichbar unter `https://hub.buildbar.de` (und `https://hub.buildbar.at`). Er leistet:
- **GitHub-OAuth-App „buildbar"** registrieren (GitHub → Settings → Developer settings → OAuth Apps). Sie erlaubt „Weiter mit GitHub" und das **Anlegen eines privaten Repos** im Account der Person. Client-ID/Secret als Hub-Env hinterlegen.
- **Repo-Vorlage:** Dieses Web-Template als Quelle setzen — der Hub generiert daraus je Person ein **privates** Repo (inkl. aller Skills/Docs), mit der n8n-Verbindung schon auf `main`.
- **Multi-Tenant-Routing:** Der Hub vergibt je Onboarding einen **Token** und stellt die anonyme MCP-URL `https://hub.buildbar.de/g/<TOKEN>/mcp` bereit; den eingegebenen n8n-API-Key legt er **server-seitig** ab (nie ins Repo).
- **`/deploy`-Endpoint:** nimmt On-demand-Frontend-Deploys an und stößt den Coolify-Build an.

## 3. Multi-Tenant-n8n-mcp
→ [`deploy/n8n-mcp-multitenant.md`](deploy/n8n-mcp-multitenant.md). **≥ 2.51.2/latest**, `ENABLE_MULTI_TENANT=true`, `AUTH_TOKEN`, **Egress-Filter Pflicht**. Der Hub reicht je Anfrage die zum Token gehörende n8n-URL + den Key durch — die Teilnehmer-`.mcp.json` enthält **nur** die anonyme `/g/<TOKEN>/mcp`-URL, **keine** Custom-Header, **keinen** Key.

## 4. NocoDB (self-service bereitstellen)
→ [`deploy/nocodb.md`](deploy/nocodb.md). Geteilte Instanz unter `https://nocodb.buildbar.de` (EU, persistentes Volume). Teilnehmende legen dort self-service **Account + API-Token** an; Claude bindet das als NocoDB-Credential in der eigenen n8n ein. Nichts pro Person vorbereiten — nur sicherstellen, dass die Instanz **erreichbar + persistent** ist.

## 5. Supabase (self-registration aktiv, Keys bereitlegen)
→ [`deploy/supabase.md`](deploy/supabase.md). Geteilte, **self-hosted** Instanz unter `https://supabase.buildbar.at` (EU). **Selbst-Registrierung aktivieren** (keine Bestätigungs-Mail nötig). **Studio-Zugang + Keys** (Project-URL, anon-Key, service_role-Key) bereitlegen, damit die Moderation sie im Event ausgeben kann. Klar kommunizieren: **eigene Tabellen/Präfix**, **keine** echten personenbezogenen Daten, **schwache Isolation** (geteilt).

## 6. Frontend-Deploy on-demand (Coolify)
**Kein** Auto-Deploy pro Repo mehr. Deploys laufen **on-demand**: Person sagt „veröffentliche meine App" → Claude commit+push + Hub `/deploy` → Coolify baut per **nixpacks** → `https://app-xxxx.buildbar.de`. Env (Supabase/n8n-Webhook) gibt Claude **beim Deploy** mit. Sicherstellen, dass Coolify Builds über den `/deploy`-Endpoint annehmen kann und genug Ressourcen für parallele Builds hat. Der **erste** Build dauert **einige Minuten** („no available server" = normal).

## 7. Domains / DNS
`*.buildbar.at` **und** `*.buildbar.de` zeigen auf den VPS (Hub, mcp, nocodb, app-xxxx); beide Domains sind live und liefern gültige Zertifikate. **Ausnahme:** `supabase` hängt noch allein an `.at` (Domain nur über die Coolify-UI umstellbar). Für deutsche Events, etwa den NRW-Tourismus-Hackathon, geben wir Teilnehmenden die **`.de`**-Adressen. Für ein sauberes **Wildcard-Zertifikat** wäre ein **DNS-Umzug zu Cloudflare** nötig — **offen**; aktuell stellt Let's-Encrypt je Subdomain aus.

## 8. Was Teilnehmende mitbringen (nichts installieren)
Vorher kommunizieren — jede Person braucht nur:
- eine **eigene n8n-Instanz** (self-hosted oder Cloud) **+ eigenen n8n-API-Key**,
- einen **eigenen GitHub-Account**,
- **Claude-Zugang** (claude.ai/code).

Ablauf für Teilnehmende (in die Einladung übernehmen):
1. `https://hub.buildbar.de` öffnen → **eigene n8n-URL + eigenen n8n-API-Key** eintragen.
2. **„Weiter mit GitHub"** → mit dem **eigenen** GitHub anmelden → **buildbar-App autorisieren**.
3. Der Hub legt automatisch ein **privates Repo im eigenen Account** an (fertig verdrahtet auf `main`).
4. Dieses Repo in **claude.ai/code** öffnen → **„Los geht's"** tippen. Claude begrüßt, prüft still die Verbindung, fragt nach der Idee.

## 9. ✅ Test-Gate (vor dem Event)
Einmal komplett self-service durchspielen (mit einer Test-n8n + Test-GitHub):
1. **Onboarding:** `hub.buildbar.de` → n8n-URL/-Key eintragen → „Weiter mit GitHub" → App autorisieren → **privates Repo entsteht** im Test-Account.
2. **Verbindung:** Repo in claude.ai/code öffnen → „Los geht's" → `n8n_health_check`/`search_nodes` treffen die **richtige** (eigene) n8n über die anonyme `/g/<TOKEN>/mcp`-URL.
3. **Skills & CLAUDE.md** aktiv (Claude begrüßt, kennt die EU-Bausteine, fragt nach der Idee).
4. **Echter Bau:** `n8n_create_workflow` + `n8n_validate_workflow` → Workflow taucht in der eigenen n8n auf.
5. **Frontend-Deploy:** „veröffentliche meine App" → `/deploy` → **EU-URL 200** (`app-xxxx.buildbar.de`, SSL ok). Erst-Build dauert Minuten.
6. **NocoDB self-service:** Account + Token anlegen → als Credential in der n8n einbinden → Tabelle erreichbar. **Egress-Filter greift** (SSRF-Sperre aktiv).
7. **Supabase:** Selbst-Registrierung + Keys funktionieren; App-Env beim Deploy zieht.

## 10. Kurz-Checkliste
- [ ] VPS + Coolify (dedizierte `buildbar`-Domain, Prod-Wildcard unangetastet)
- [ ] buildbar-Hub live (`hub.buildbar.de`): GitHub-OAuth-App + Repo-Vorlage + Token-Routing + `/deploy`
- [ ] Multi-Tenant-n8n-mcp erreichbar, Egress-Filter aktiv, Version ≥ 2.51.2
- [ ] NocoDB erreichbar + persistent (self-service Account/Token)
- [ ] Supabase self-hosted: Selbst-Registrierung aktiv, Studio + Keys bereitgelegt
- [ ] Coolify nimmt On-demand-`/deploy` an (nixpacks), Ressourcen für parallele Builds
- [ ] DNS: `*.buildbar.at` **und** `*.buildbar.de` auf VPS (beide live); Wildcard-Cert/Cloudflare-Umzug notiert (offen); Supabase noch unter `.at`
- [ ] Teilnehmer-Voraussetzungen kommuniziert (eigene n8n + GitHub + Claude, **nichts installieren**)
- [ ] **Test-Gate grün** (Onboarding → eigene Repo → n8n-Verbindung → Bau → Deploy → NocoDB/Supabase)
- [ ] (nach Event) Tokens/Keys rotieren, Hub-Sessions/Repos aufräumen
