# Deploy-Rezept: n8n-mcp im Multi-Tenant-Modus (zentral, hinter dem Hub)

**Ein** n8n-mcp-Server bedient alle Teilnehmenden. Er läuft im Multi-Tenant-Modus, aber die Teilnehmenden sprechen ihn **nicht direkt** an: davor sitzt der **buildbar-Hub**. Der Hub kennt aus dem Onboarding die **eigene n8n-URL + den eigenen n8n-API-Key** jeder Person, hält sie **server-seitig** und vergibt eine anonyme **`/g/<token>/mcp`-URL**. Beim Request löst der Hub den Token auf und routet an den Multi-Tenant-n8n-mcp, der die jeweilige n8n anspricht. So braucht es **kein** Deployment pro Gruppe — und **keine** Zugangsdaten im Teilnehmer-Repo.

> **Version:** unbedingt **≥ 2.51.2 / latest** — ältere Multi-Tenant-Builds hatten Sicherheitslücken (SSRF `GHSA-4ggg-h7ph-26qr` gefixt 2.47.4; Header-Fallback `GHSA-jxx9-px88-pj69` gefixt 2.51.2).

## 1. Als Coolify-Service (oder plain Docker)

**Env:**
```bash
MCP_MODE=http
ENABLE_MULTI_TENANT=true
AUTH_TOKEN=<langer-zufalls-token>     # Gate des Servers; kennt nur der HUB, nicht die Teilnehmer
PORT=3000
# KEINE N8N_API_URL / N8N_API_KEY setzen → reiner Multi-Tenant, kein Fallback-Instanz-Risiko
```

**Docker (falls nicht über Coolify):**
```bash
docker run -d --name n8n-mcp --restart unless-stopped \
  --env-file .env -p 127.0.0.1:3000:3000 \
  ghcr.io/czlonkowski/n8n-mcp:latest
```
Reverse-Proxy/Coolify legt HTTPS auf `mcp.buildbar.at` → interner Endpoint = `https://mcp.buildbar.at/mcp`. Nach außen sprechen die Teilnehmenden **nur** die Hub-URL `https://hub.buildbar.at/g/<token>/mcp` an; der Hub setzt intern `AUTH_TOKEN` sowie die n8n-Header der Person.

## 2. ⚠️ SSRF-Absicherung (zwei Schichten)
Die pro Person hinterlegte n8n-URL wird vom Hub als Tenant-Ziel an den n8n-mcp weitergereicht → ohne Schutz ließe sich der Server gegen **interne** Ziele lenken (SSRF).

**Schicht 1 — App-Layer (primär, redeploy-fest):** n8n-mcp **≥ 2.47.4** lehnt private/link-local Tenant-URLs von sich aus ab (GHSA-4ggg-Fix). Das ist die **load-bearing** Kontrolle und deckt auch **Nachbar-Container** im selben Docker-Netz, die per L2-Bridge an iptables/DOCKER-USER **vorbeireden**. Verifizieren (muss `Invalid instance configuration` liefern):
```bash
# direkt gegen den internen /mcp-Endpoint, mit einer internen Tenant-URL:
#   x-n8n-url: http://10.0.0.5:5432   bzw.   http://169.254.169.254
# Erwartung: {"error":{"code":-32602,"message":"Invalid instance configuration"}}
```

**Schicht 2 — Netz-Egress (defense-in-depth, für geroutete Ziele):** ausgehenden Verkehr **nur der n8n-mcp-Container-IP** zu privaten Netzen sperren.
> ⚠️ **Kein** Blanko-`iptables -I DOCKER-USER -d 10.0.0.0/8 -j DROP` — das bricht auf einem Coolify-Host dessen **eigene** interne Netze (10.0.1.x / 172.x) und legt die Plattform lahm. Immer **auf die Container-Quell-IP scopen** und in einer **eigenen Chain**, und weil die IP sich bei jedem Redeploy ändert, per systemd-Watcher **automatisch nachtragen**.

Referenz-Implementierung (systemd-Dienst `n8n-mcp-egress` + Skripte, scopet auf die Container-IP, State `NEW` → DROP nur zu RFC1918/CGNAT/Link-Local/Loopback, `ESTABLISHED,RELATED` → RETURN): siehe **[../DEPLOYMENT-STATUS.md](../DEPLOYMENT-STATUS.md)** (Abschnitt *Sicherheit*).

## 3. Test
Interner Tenant-Weg (nur Organisation, direkt gegen `mcp.buildbar.at`):
```bash
curl -H "Authorization: Bearer <AUTH_TOKEN>" \
     -H "x-n8n-url: https://<eine-test-n8n>" \
     -H "x-n8n-key: <ein-test-n8n-api-key>" \
     https://mcp.buildbar.at/mcp
```
Muss antworten (kein Connection-/Auth-Fehler); Header-lose Requests werden ab 2.51.2 mit 400 abgewiesen — korrekt.

End-to-End über den Hub (so, wie Teilnehmende es nutzen):
```bash
curl https://hub.buildbar.at/g/<TOKEN>/mcp
```
Der Hub ergänzt `AUTH_TOKEN` + die n8n-Header der Person selbst — im Request steht **nichts** davon.

## 4. `.mcp.json` im Teilnehmer-Repo
Der Hub legt sie beim Onboarding automatisch an. Server-Name **muss `n8n-mcp`** bleiben (`.claude/settings.json` ist darauf abgestimmt). Sie enthält **nur** die anonyme Hub-URL — **keine** Header, **kein** Token, **kein** n8n-Key:
```json
{
  "mcpServers": {
    "n8n-mcp": {
      "type": "http",
      "url": "https://hub.buildbar.at/g/<TOKEN>/mcp"
    }
  }
}
```
Der `<TOKEN>` identifiziert den Tenant; die n8n-Zugangsdaten liegen **server-seitig auf dem Hub**, nie im Repo. Token nach dem Event **entwerten/rotieren**.

## 5. ⚠️ Live-Test zuerst (kritisch)
In **claude.ai/code** prüfen, ob die anonyme `/g/<token>/mcp`-URL korrekt an die **eigene** n8n der Person routet → `n8n_health_check` trifft ihre Instanz. **Falls nicht:** Hub-Token-Auflösung + hinterlegte n8n-Zugangsdaten prüfen; Fallback = pro Person ein **Single-Tenant**-n8n-mcp (eigene `N8N_API_URL/KEY`, kein MT) **oder** hosted `n8n-mcp.com`.
