# Deploy-Rezept: NocoDB (EU-Daten-Grid)

Airtable-artige Tabellen-UI als **sichtbares, geteiltes Daten-Backend**. Nur nötig, wenn n8n Data Tables nicht reichen (z.B. Nicht-Techniker sollen Daten im Grid sehen/pflegen).

## 1. Als Coolify-Service
- Coolify → **Add Resource → NocoDB** (oder Docker-Image `nocodb/nocodb:latest`).
- Persistenz: Volume für `/usr/app/data` (oder externe Postgres-DB angeben).
- Domain: `nocodb.hack.<domain>` (SSL via Coolify).
- Beim ersten Aufruf **Admin anlegen**.

**Docker (falls ohne Coolify):**
```bash
docker run -d --name nocodb --restart unless-stopped \
  -p 127.0.0.1:8080:8080 \
  -v nocodb_data:/usr/app/data \
  nocodb/nocodb:latest
```

## 2. API-Token erzeugen
NocoDB → **Account → Tokens → Add New Token**. Dieses Token nutzt n8n.

## 3. In n8n einbinden (pro Teilnehmer vorbereiten)
- In der destination.one-n8n eine **NocoDB-Credential** anlegen: Host = `https://nocodb.hack.<domain>`, API-Token = obiges Token.
- Dann steht der **NocoDB-Node** in den Workflows bereit → Claude kann „speicher/lies das in NocoDB-Tabelle X".

## 4. Datentrennung
Pro Gruppe eine eigene **Base** (oder eigenes Token) anlegen, damit Gruppen sich nicht in die Tabellen sehen.

## Hinweis
Für die meisten Tourismus-Fälle reichen **n8n Data Tables** ohne NocoDB. NocoDB nur, wenn eine sichtbare Tabellen-Oberfläche gewünscht ist.
