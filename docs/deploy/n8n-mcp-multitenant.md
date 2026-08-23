# Deploy-Rezept: n8n-mcp im Multi-Tenant-Modus (zentral, für alle Gruppen)

**Ein** n8n-mcp-Server bedient alle Teilnehmenden: jede:r bringt per **Header** die eigene n8n-Instanz mit (`x-n8n-url` / `x-n8n-key`). So braucht es **kein** Deployment pro Gruppe.

> **Version:** unbedingt **≥ 2.51.2 / latest** — ältere Multi-Tenant-Builds hatten Sicherheitslücken (SSRF `GHSA-4ggg-h7ph-26qr` gefixt 2.47.4; Header-Fallback `GHSA-jxx9-px88-pj69` gefixt 2.51.2).

## 1. Als Coolify-Service (oder plain Docker)

**Env:**
```bash
MCP_MODE=http
ENABLE_MULTI_TENANT=true
AUTH_TOKEN=<langer-zufalls-token>     # Gate des Servers; kommt in jede .mcp.json
PORT=3000
# KEINE N8N_API_URL / N8N_API_KEY setzen → reiner Multi-Tenant, kein Fallback-Instanz-Risiko
```

**Docker (falls nicht über Coolify):**
```bash
docker run -d --name n8n-mcp --restart unless-stopped \
  --env-file .env -p 127.0.0.1:3000:3000 \
  ghcr.io/czlonkowski/n8n-mcp:latest
```
Reverse-Proxy/Coolify legt HTTPS auf eine Subdomain → Endpoint = `https://<subdomain>/mcp`.

## 2. ⚠️ SSRF-Absicherung (zwei Schichten)
Teilnehmende besitzen den `AUTH_TOKEN` (steht in ihren Repos) → ohne Schutz ließe sich der Server per `x-n8n-url` gegen **interne** Ziele lenken (SSRF).

**Schicht 1 — App-Layer (primär, redeploy-fest):** n8n-mcp **≥ 2.47.4** lehnt private/link-local Tenant-URLs von sich aus ab (GHSA-4ggg-Fix). Das ist die **load-bearing** Kontrolle und deckt auch **Nachbar-Container** im selben Docker-Netz, die per L2-Bridge an iptables/DOCKER-USER **vorbeireden**. Verifizieren (muss `Invalid instance configuration` liefern):
```bash
# über den fertigen /mcp-Endpoint, mit x-n8n-url auf ein internes Ziel:
#   x-n8n-url: http://10.0.0.5:5432   bzw.   http://169.254.169.254
# Erwartung: {"error":{"code":-32602,"message":"Invalid instance configuration"}}
```

**Schicht 2 — Netz-Egress (defense-in-depth, für geroutete Ziele):** ausgehenden Verkehr **nur der n8n-mcp-Container-IP** zu privaten Netzen sperren.
> ⚠️ **Kein** Blanko-`iptables -I DOCKER-USER -d 10.0.0.0/8 -j DROP` — das bricht auf einem Coolify-Host dessen **eigene** interne Netze (10.0.1.x / 172.x) und legt die Plattform lahm. Immer **auf die Container-Quell-IP scopen** und in einer **eigenen Chain**, und weil die IP sich bei jedem Redeploy ändert, per systemd-Watcher **automatisch nachtragen**.

Referenz-Implementierung (systemd-Dienst `n8n-mcp-egress` + Skripte, scopet auf die Container-IP, State `NEW` → DROP nur zu RFC1918/CGNAT/Link-Local/Loopback, `ESTABLISHED,RELATED` → RETURN): siehe **[../DEPLOYMENT-STATUS.md](../DEPLOYMENT-STATUS.md)** (Abschnitt *Sicherheit*).

## 3. Test
```bash
curl -H "Authorization: Bearer <AUTH_TOKEN>" \
     -H "x-n8n-url: https://n8n.oi.destination.one" \
     -H "x-n8n-key: <ein-test-n8n-api-key>" \
     https://<subdomain>/mcp
```
Muss antworten (kein Connection-/Auth-Fehler); Header-lose Requests werden ab 2.51.2 mit 400 abgewiesen — korrekt.

## 4. `.mcp.json` je Gruppen-Repo
Server-Name **muss `n8n-mcp`** bleiben (`.claude/settings.json` ist darauf abgestimmt):
```json
{
  "mcpServers": {
    "n8n-mcp": {
      "type": "http",
      "url": "https://<subdomain>/mcp",
      "headers": {
        "Authorization": "Bearer <SERVER-AUTH-TOKEN>",
        "x-n8n-url": "https://n8n.oi.destination.one",
        "x-n8n-key": "<n8n-API-Key DIESER Gruppe>"
      }
    }
  }
}
```
Token-Handling: Gruppen-Repos **privat**, Keys nach dem Event **rotieren**.

## 5. ⚠️ Live-Test zuerst (kritisch)
In **claude.ai/code** prüfen, ob die **custom Header** durchgereicht werden → `n8n_health_check` trifft die richtige Instanz. **Falls nicht:** Fallback = pro Gruppe ein **Single-Tenant**-n8n-mcp (je eigene `N8N_API_URL/KEY`, kein MT) **oder** hosted `n8n-mcp.com` pro Gruppe.
