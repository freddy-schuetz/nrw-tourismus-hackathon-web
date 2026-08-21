# Deploy-Rezept: Coolify als Basis (EU-VPS)

Coolify ist die **Control-Plane** des Hackathon-VPS: es verwaltet Container, **SSL** und **Subdomains** und übernimmt die **Frontend-Deploys** der Gruppen (git-push → öffentliche EU-URL). n8n-mcp, NocoDB und Supabase laufen als **Coolify-Services** darauf.

> Es gibt bereits einen **Coolify-PoC mit voller Vercel-Parität** — den kannst du nutzen/klonen statt bei null zu starten.

## 1. VPS
- **EU-Standort**, **~16 GB RAM** (Coolify + Supabase + NocoDB + n8n-mcp zusammen sind spürbar), Docker.
- Debian/Ubuntu, gehärtet (SSH-Key-only, ufw).

## 2. DNS ⚠️
- **Dedizierte Hackathon-Domain/Subdomain** verwenden, z.B. `*.hack.<deine-domain>`.
- **NICHT** den bestehenden Wildcard-Eintrag anfassen, der auf die Prod-n8n + Tool-Backends zeigt — sonst legst du Produktivsysteme lahm.
- Wildcard `*.hack.<domain>` → VPS-IP; Coolify vergibt daraus die Service-/Deploy-Subdomains.

## 3. Coolify installieren
```bash
curl -fsSL https://cdn.coollabs.io/coolify/install.sh | bash
```
Danach Coolify-UI öffnen, Admin anlegen, **Wildcard-Domain** + Let's-Encrypt (SSL) hinterlegen.

## 4. Frontend-Deploys pro Gruppe verbinden
Für **jedes** Gruppen-Repo ein Coolify-Application-Projekt:
- **Source:** GitHub-Repo der Gruppe (Coolify-GitHub-App mit Zugriff).
- **Build Pack:** Nixpacks/Node → Next.js wird erkannt; **Root** = `frontend-starter` (bzw. wo die App liegt).
- **Branch:** `main` → **Auto-Deploy bei Push** aktivieren.
- **Domain:** z.B. `gruppe01.hack.<domain>`.
- **Env-Vars** im Projekt setzen (nicht ins Repo committen!): `NEXT_PUBLIC_N8N_BASE`, `ANTHROPIC_API_KEY` (Gruppen-Key), ggf. `NEXT_PUBLIC_SUPABASE_URL/ANON_KEY`, `NEXT_PUBLIC_NOCODB_URL`.

→ Ergebnis: Teilnehmer sagt „veröffentliche" → Claude pusht `main` → Coolify baut → EU-URL.

## 5. Weitere Services aufsetzen
- n8n-mcp (Multi-Tenant): [`n8n-mcp-multitenant.md`](n8n-mcp-multitenant.md)
- NocoDB: [`nocodb.md`](nocodb.md)
- Supabase: [`supabase.md`](supabase.md)

## Fallback
Klemmt Coolify am Event-Tag: **Vercel** je Repo verbinden (`vercel git connect`, Framework `Next.js`, Protection aus) — identischer push→URL-Flow, nur US.
