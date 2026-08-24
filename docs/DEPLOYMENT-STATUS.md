# Deployment-Status — buildbar Hackathon-Infrastruktur

**Stand: 2026-08-23.** Diese Datei ist die **maßgebliche Quelle der Wahrheit** für die tatsächlich laufende Infrastruktur (Endpunkte, Verifikation, offene Punkte). Die konzeptionelle Architektur steht in [hackathon-infra.md](hackathon-infra.md); die Reproduktion in [deploy/](deploy/).

## Domain-Strategie (DE + AT)

`buildbar` ist eine **wiederverwendbare Marke** für mehrere Events/Bootcamps — je ein Domain-Paar, identische Services:

- **buildbar.at** — ✅ **LIVE**, voll delegiert (nic.at → `ns1-4.helloly.com`), Wildcard `*.buildbar.at` → VPS. Trägt aktuell die gesamte Infrastruktur.
- **buildbar.de**: ✅ **LIVE** (Stand 2026-08-24), delegiert und in Coolify je Service als **zweite Domain** eingetragen. Verifiziert mit HTTP 200 und gültigem Zertifikat: `buildbar.de`, `hub.`, `mcp.`, `nocodb.`, `deploy.` sowie die App-Subdomains `app-xxxx.`. **Ausnahme:** `supabase` hängt weiterhin allein an `.at`, weil die Domain dort nur über die Coolify-UI umgestellt werden kann.

Für deutsche Events läuft alles zusätzlich unter `*.buildbar.de`, für österreichische unter `*.buildbar.at`. Beide Domains zeigen auf dieselben Dienste. **Teilnehmer-sichtbare Adressen nennen wir beim NRW-Tourismus-Hackathon in der `.de`-Variante**; die Endpunkt-Tabellen unten dokumentieren weiterhin den `.at`-Stand, der unverändert gültig bleibt.

**Ticket-Wortlaut für den Registrar (historisch, erledigt):** *„buildbar.de ist bei DENIC mit einem A-Record-Parkeintrag (93.180.69.101) statt einer Nameserver-Delegation eingetragen. Bitte die DENIC-NS-Delegation auf ns1-4.helloly.com setzen (identisch zu buildbar.at, das korrekt delegiert ist)."*

## Server & Control-Plane

- **VPS:** 24fire, Debian 12, 6 Kern / 64 GB RAM, IP `194.117.224.32`. SSH **nur per Key** (Passwort-Login deaktiviert). Lokaler SSH-Alias: `hack`.
- **Coolify** (self-hosted PaaS, Traefik + Let's-Encrypt): Projekt **buildbar**. Admin-UI über den Server-Port (optionale Domain `coolify.buildbar.at` siehe offene Punkte).
- **Alle Secrets** (Coolify-API-Token, n8n-mcp `AUTH_TOKEN`, NocoDB-JWT) liegen **nur auf dem Server** als root-only Dateien — **nicht im Repo**.

## Laufende Dienste

| Dienst | URL | Status | Verifiziert |
|--------|-----|--------|-------------|
| n8n-mcp (Multi-Tenant) | `https://mcp.buildbar.at/mcp` | ✅ live, LE-SSL | Routing an echte n8n + Auth + SSRF |
| NocoDB (EU-Daten-Grid) | `https://nocodb.buildbar.at` | ✅ live, LE-SSL | HTTP 200, Cert ok — ⏳ persistentes Volume offen |

### n8n-mcp (Multi-Tenant)
- Image `ghcr.io/czlonkowski/n8n-mcp:latest` (**2.73.0**), `MCP_MODE=http`, `ENABLE_MULTI_TENANT=true`, `AUTH_TOKEN` gesetzt, **keine** feste `N8N_API_URL/KEY`.
- Routing pro Anfrage über Header `x-n8n-url` + `x-n8n-key`; `Authorization: Bearer <AUTH_TOKEN>` gated den Serverzugang.
- Realer `AUTH_TOKEN`: Server-Datei `/root/n8n_mcp_auth_token` (`ssh hack 'cat /root/n8n_mcp_auth_token'`). Kommt in jede `.mcp.json` — Gruppen-Repos daher **privat** halten.

### NocoDB
- Image `nocodb/nocodb:latest`, Port 8080, Domain `nocodb.buildbar.at`.
- ⏳ **Offen (1 UI-Schritt):** persistentes Volume. Coolify → App `nocodb` → **Storages** → *Add* → Ziel `/usr/app/data` → **Redeploy**. (Der API-`/storages`-Endpoint ist für getypte Cloud-Storages, nicht für simple Volumes — daher der UI-Weg.)

## Sicherheit (umgesetzt & verifiziert)

- **App-Layer-SSRF-Sperre (primär, redeploy-fest):** n8n-mcp 2.73.0 lehnt private/link-local Tenant-URLs ab. Verifiziert: `x-n8n-url=http://10.0.1.4:5432` (coolify-db) und `http://169.254.169.254` (Cloud-Metadata) → `Invalid instance configuration`. Deckt auch **Nachbar-Container** im selben Docker-Netz (die per L2-Bridge an DOCKER-USER vorbeireden).
- **Netz-Egress-Filter (defense-in-depth):** systemd-Dienst `n8n-mcp-egress` (`/usr/local/sbin/n8n-mcp-egress*.sh`). Hängt eine eigene iptables-Chain in DOCKER-USER, die **nur die n8n-mcp-Container-IP** zu RFC1918/CGNAT/Link-Local/Loopback (State NEW) sperrt; öffentlicher Egress + Antworten bleiben offen. Ein Watcher trägt die Regel bei **jedem Redeploy** automatisch nach (die Container-IP ändert sich). Deckt **geroutete** interne Ziele (Metadata, fremde RFC1918-Netze).
  - ⚠️ **Kein** Blanko-`DOCKER-USER -d 10.0.0.0/8 DROP` — das würde Coolifys eigene interne Netze (10.0.1.x / 172.x) brechen.
- **Auth:** `/mcp` ohne Token → 401; mit Token, ohne Tenant-Header → 400.
- **Coolify-MCP-Endpoint bewusst AUS.** API-Token minimal (read+write+deploy), **nach dem Event löschen**.

## Verifikation (2026-08-23)

| Test | Erwartung | Ergebnis |
|------|-----------|----------|
| `GET https://mcp.buildbar.at/health` (LE-Cert) | 200, Cert gültig | ✅ 200, `ssl_verify=0` |
| `POST /mcp` ohne Token | 401 | ✅ 401 |
| `POST /mcp` Token, ohne Tenant-Header | 400 | ✅ „Multi-tenant headers required" |
| E2E: Tenant = echte n8n → `n8n_health_check` | routet, liefert Health | ✅ `success:true, status:ok, mcpVersion:2.73.0` |
| SSRF: Tenant = coolify-db / Metadata | abgelehnt | ✅ `Invalid instance configuration` |
| `https://nocodb.buildbar.at` | 200 + Cert | ✅ 200, `ssl_verify=0` |

## Offene Punkte / nächste Schritte

1. **⭐ Claude-Code-Web-Header-Passthrough (der eine kritische Live-Test — nur im Browser machbar):**
   Prüfen, ob claude.ai/code die Custom-Header `x-n8n-url` / `x-n8n-key` aus `.mcp.json` durchreicht.
   1. Eine n8n + deren API-Key bereithalten (z. B. eine eigene Instanz).
   2. In einem Repo `.mcp.json` setzen: `url = https://mcp.buildbar.at/mcp`, `Authorization: Bearer <AUTH_TOKEN>` (aus `/root/n8n_mcp_auth_token`), `x-n8n-url` = n8n-URL, `x-n8n-key` = API-Key.
   3. Repo in **claude.ai/code** öffnen → Claude bitten: „prüfe die n8n-Verbindung" (`n8n_health_check`).
   4. **PASS:** trifft die richtige n8n (liefert deren Daten). **FAIL:** Header-Fehler / falsche Instanz → claude.ai/code reicht Custom-Header nicht durch → **Fallback:** pro Gruppe ein **Single-Tenant**-n8n-mcp (feste `N8N_API_URL/KEY`, kein Header-Routing).
   > Server-seitig ist alles bewiesen (E2E-Routing an eine echte n8n funktioniert). Offen ist **nur** das Client-Verhalten von claude.ai/code.
2. **NocoDB persistentes Volume** (1 UI-Schritt, s. o.).
3. ~~**buildbar.de-Delegation** beim Registrar~~ ✅ **erledigt** (2026-08-24): delegiert, je Service als zweite Domain ergänzt. **Rest-Punkt:** `supabase.buildbar.de` in der Coolify-UI nachtragen.
4. **Optional:** Coolify-Admin-Domain `coolify.buildbar.at` (Coolify → Settings → Instance Domain). Bewusst **nicht** unbeaufsichtigt gesetzt (Lockout-Risiko).
5. **Pro-Gruppe Anthropic-Key** mit Spend-Limit (separater Anthropic-Workspace), als n8n-Credential.
6. **Optional (Politur):** Teilnehmer-PDF neu rendern, falls `mcp.buildbar.at` die Standard-Anbindung wird.

## buildbar.de später dranhängen (Kurzrezept)

✅ **Für `buildbar.de` bereits ausgeführt** (2026-08-24); das Rezept bleibt für weitere Domains und für den noch offenen Supabase-Eintrag stehen. Wildcard-DNS `*.buildbar.de` → `194.117.224.32` setzen (wie `.at`), dann in Coolify je App → **Domains** → **beide** eintragen, z. B. `https://mcp.buildbar.at,https://mcp.buildbar.de` → Redeploy. Let's-Encrypt stellt das zweite Zertifikat automatisch aus.
