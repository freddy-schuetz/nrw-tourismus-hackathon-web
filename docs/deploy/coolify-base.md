# Deploy-Rezept: Coolify als Basis (EU-VPS)

Coolify ist die **Control-Plane** des buildbar-VPS (24fire, EU): es verwaltet Container, **SSL** und **Subdomains** und übernimmt die **On-Demand-Frontend-Deploys** der Teilnehmenden (Hub-Endpoint `/deploy` → öffentliche EU-URL). Der **buildbar-Hub**, der **Multi-Tenant-n8n-mcp**, **NocoDB** und **Supabase** laufen als **Coolify-Services** auf diesem VPS.

> Es gibt bereits einen **Coolify-PoC mit voller Vercel-Parität** — den kannst du nutzen/klonen statt bei null zu starten.

## 1. VPS
- **EU-Standort** (24fire), **~16 GB RAM** (Coolify + Hub + Supabase + NocoDB + n8n-mcp zusammen sind spürbar), Docker.
- Debian/Ubuntu, gehärtet (SSH-Key-only, ufw).

## 2. DNS ⚠️
- Eigene Hackathon-Domain **`buildbar.at`**; daraus die Service-Subdomains `hub.`, `mcp.`, `nocodb.`, `supabase.` und die Deploy-Subdomains `app-xxxx.`.
- **NICHT** einen bestehenden Wildcard-Eintrag anderer Systeme anfassen (Prod-n8n / Tool-Backends) — sonst legst du Produktivsysteme lahm.
- **Wildcard-Zertifikat noch offen:** Für ein `*.buildbar.at`-Zertifikat wäre ein **DNS-Umzug zu Cloudflare** nötig (aktuell offen). Bis dahin je Subdomain einzeln Let's-Encrypt über Coolify.
- **`buildbar.de`** folgt später (hängt am Registrar).

## 3. Coolify installieren
```bash
curl -fsSL https://cdn.coollabs.io/coolify/install.sh | bash
```
Danach Coolify-UI öffnen, Admin anlegen, Domain(s) + Let's-Encrypt (SSL) hinterlegen.

## 4. buildbar-Hub + Services
Der **Hub** (`https://hub.buildbar.at`) ist die zentrale Anlaufstelle und übernimmt:
- **GitHub-OAuth + Onboarding:** Die Person trägt ihre **eigene n8n-URL + den eigenen n8n-API-Key** ein, meldet sich per GitHub an und autorisiert die buildbar-App. Der Hub erzeugt daraus im **GitHub-Account der Person** ein **privates Repo** aus der Vorlage (inkl. aller Skills/Docs, n8n-Verbindung bereits auf `main`).
- **Multi-Tenant-Routing:** Der Hub hält die n8n-Zugangsdaten **server-seitig** und vergibt eine anonyme **`/g/<token>/mcp`-URL**, die der Multi-Tenant-n8n-mcp an die jeweilige n8n routet → Details: [`n8n-mcp-multitenant.md`](n8n-mcp-multitenant.md).
- **`/deploy`:** On-Demand-Frontend-Deploy (Abschnitt 5).

## 5. Frontend-Deploys (on-demand, nicht pro Gruppe)
**Kein** Coolify-Application-Projekt pro Gruppe und **kein** Auto-Deploy bei jedem Push. Stattdessen:
- Teilnehmer:in sagt **„veröffentliche meine App"**.
- Claude **committet + pusht** das Repo und ruft den Hub-Endpoint **`/deploy`**.
- Coolify baut das Frontend mit **Nixpacks** und vergibt eine öffentliche URL **`https://app-xxxx.buildbar.at`**.
- **Erster Build dauert einige Minuten** (solange „no available server" erscheint = normal).
- Braucht die App **Env** (Supabase-Keys / n8n-Webhook-URL), gibt Claude sie **beim Deploy** mit. Es wird **nichts auf Vorrat** verbunden.

## 6. Weitere Services aufsetzen
- n8n-mcp (Multi-Tenant, hinter dem Hub): [`n8n-mcp-multitenant.md`](n8n-mcp-multitenant.md)
- NocoDB (geteilt): [`nocodb.md`](nocodb.md)
- Supabase (geteilt, self-hosted): [`supabase.md`](supabase.md)
