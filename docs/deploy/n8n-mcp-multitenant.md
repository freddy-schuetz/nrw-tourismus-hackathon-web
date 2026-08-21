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

## 2. ⚠️ Egress-Filter (PFLICHT)
Teilnehmende besitzen den `AUTH_TOKEN` (steht in ihren Repos) → ohne Filter ließe sich der Server per `x-n8n-url` gegen **interne** Ziele lenken (SSRF). Ausgehenden Verkehr des Containers zu privaten Netzen **blockieren** (öffentliche n8n-URLs bleiben erreichbar):
```bash
# Beispiel (Docker-Host, an dein Netz anpassen):
iptables -I DOCKER-USER -d 10.0.0.0/8      -j DROP
iptables -I DOCKER-USER -d 172.16.0.0/12   -j DROP
iptables -I DOCKER-USER -d 192.168.0.0/16  -j DROP
iptables -I DOCKER-USER -d 169.254.0.0/16  -j DROP
```
(Prüfen, dass der n8n-mcp-Container dadurch **nur** noch die öffentliche `n8n.oi.destination.one` erreicht.)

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
