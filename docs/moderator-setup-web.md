# 🧑‍🏫 Moderator-Setup — Web-Variante (Claude Code Web + EU-Infra)

Für **Organisator:innen**: wie du die Web-Variante **vor dem Event** vorbereitest, damit Teilnehmende **ohne Installation** in **[claude.ai/code](https://claude.ai/code)** loslegen — mit echtem n8n-Bauen und **vorverdrahteter EU-Infrastruktur**.

**Architektur-Überblick zuerst lesen:** [`hackathon-infra.md`](hackathon-infra.md). Deploy-Details stehen in [`deploy/`](deploy/).

> ✅ **Live-Status (was schon läuft + der eine offene Live-Test):** [`DEPLOYMENT-STATUS.md`](DEPLOYMENT-STATUS.md). Infra steht auf `*.buildbar.at` (n8n-mcp `https://mcp.buildbar.at/mcp`, NocoDB `https://nocodb.buildbar.at`).

---

## 0. Mit one.intelligence klären (Blocker)
n8n kommt von **one.intelligence** (`n8n.oi.destination.one`):
- Bekommt **jede:r Teilnehmer:in** einen eigenen Zugang **+ eigenen n8n-API-Key**? (→ `x-n8n-key`)
- Ist die `x-n8n-url` für alle gleich (`https://n8n.oi.destination.one`) oder pro Teilnehmer eine eigene Sub-URL?
- Können **n8n-Credentials** (NocoDB/Supabase/Anthropic) **vorab je Teilnehmer** hinterlegt werden? (sonst muss Claude/die Gruppe sie in der Session anlegen)

## 1. EU-VPS + Coolify
→ [`deploy/coolify-base.md`](deploy/coolify-base.md). ⚠️ **Dedizierte Hackathon-Domain**, den bestehenden Prod-Wildcard-DNS **nicht** anfassen.

## 2. Zentraler n8n-mcp (Multi-Tenant)
→ [`deploy/n8n-mcp-multitenant.md`](deploy/n8n-mcp-multitenant.md). **≥ 2.51.2/latest**, `ENABLE_MULTI_TENANT=true`, `AUTH_TOKEN`, **Egress-Filter Pflicht**.

## 3. Datenbank-Bausteine (optional, nach Bedarf)
→ [`deploy/nocodb.md`](deploy/nocodb.md) · [`deploy/supabase.md`](deploy/supabase.md). Default bleiben **n8n Data Tables** — Extra-Dienste nur, wenn ein Use-Case sie braucht.

## 4. LLM: Anthropic-Key pro Gruppe
Im Anthropic-Console je Gruppe einen **Workspace + API-Key mit Spend-Limit** anlegen. Als **n8n-Credential** (LLM) je Teilnehmer hinterlegen und als `ANTHROPIC_API_KEY` in der Coolify-Env des Gruppen-Frontends.

## 5. Template- & Gruppen-Repos
1. Dieses Web-Template als **GitHub-Template-Repo** markieren.
2. Pro Gruppe ein **privates** Repo:
   ```bash
   gh repo create nrw-hack-gruppe-01 --private --template <ORG>/nrw-tourismus-hackathon-web
   ```
3. In jedem Gruppen-Repo die **`.mcp.json`** befüllen (Multi-Tenant-Header — Form siehe [`deploy/n8n-mcp-multitenant.md`](deploy/n8n-mcp-multitenant.md)): `Authorization: Bearer <SERVER-TOKEN>`, `x-n8n-url`, `x-n8n-key: <Key dieser Gruppe>`.

## 6. Deploys je Repo (Coolify) + Fallback
Coolify-Application je Gruppen-Repo (Auto-Deploy bei Push auf `main`, Root `frontend-starter`, Env gesetzt). **Vercel** als Fallback bereithalten. → [`deploy/coolify-base.md`](deploy/coolify-base.md).

## 7. Zugänge
- **GitHub-App „Claude"** mit **Write** auf allen Gruppen-Repos (sonst Push-403 aus der Web-Session).
- **Geteilter Claude-Account** mit **Claude-Code-Web-Zugang** (Pro/Max/Team/Enterprise). Login-Codes pro Gruppe.
- Teilnehmenden nur sagen: **Repo im UI auswählen** — **nicht** „richte mir das Repo ein".

## 8. ✅ Live-Test-Gate (PFLICHT vor dem Event)
Einmal in **claude.ai/code** auf einem Test-Gruppen-Repo:
1. **⚠️ Custom-Header-Passthrough (kritisch, zuerst):** `n8n_health_check`/`search_nodes` treffen die **richtige** destination.one-n8n (d.h. Claude Code Web reicht `x-n8n-url`/`x-n8n-key` durch). **Falls nicht → Fallback** (per-Gruppe Single-Tenant-n8n-mcp oder hosted n8n-mcp.com).
2. **Skills & CLAUDE.md** aktiv (Claude bietet `idee-klaeren` an, kennt die EU-Bausteine).
3. **Echter Bau:** `n8n_create_workflow` + `n8n_validate_workflow` gegen die n8n; Workflow taucht dort auf.
4. **Coolify-Deploy:** kleine Änderung → push `main` → **EU-URL 200** (SSL ok).
5. **NocoDB/Supabase/Anthropic** aus Test-Workflow/-Frontend erreichbar; **Egress-Filter greift**.
6. **Push-Recht** (kein 403), Repo-im-UI-Auswahl.

## 9. Kurz-Checkliste
- [ ] one.intelligence: n8n-Zugänge + API-Keys je Teilnehmer geklärt
- [ ] VPS + Coolify (dedizierte Domain, Prod-Wildcard unangetastet)
- [ ] n8n-mcp Multi-Tenant erreichbar (`curl` mit 3 Headern), Egress-Filter aktiv, Version ≥ 2.51.2
- [ ] NocoDB/Supabase nach Bedarf; Anthropic-Key je Gruppe (Spend-Limit)
- [ ] Template + private Gruppen-Repos, `.mcp.json` je Repo befüllt (Name `n8n-mcp`)
- [ ] Coolify-Deploy je Repo (Vercel-Fallback bereit)
- [ ] GitHub-App Write + geteilter Claude-Account + Login-Codes
- [ ] **Live-Test-Gate grün** (v.a. Header-Passthrough)
- [ ] (nach Event) Tokens/Keys rotieren, private Repos aufräumen
