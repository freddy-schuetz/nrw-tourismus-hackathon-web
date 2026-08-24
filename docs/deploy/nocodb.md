# Deploy-Rezept: NocoDB (EU-Daten-Grid)

Airtable-artige Tabellen-UI als **sichtbares, geteiltes Daten-Backend**. Nur nötig, wenn n8n Data Tables nicht reichen (z.B. Nicht-Techniker sollen Daten im Grid sehen/pflegen).

Es gibt **eine geteilte, persistente NocoDB-Instanz** in der EU: **`https://nocodb.buildbar.at`**. Sie läuft als Coolify-Service auf dem buildbar-VPS — es muss **nichts pro Gruppe** aufgesetzt werden.

> **Hinweis zur Adresse:** Dieselbe Instanz ist zusätzlich unter **`https://nocodb.buildbar.de`** erreichbar. Bei deutschen Events, etwa dem NRW-Tourismus-Hackathon, geben wir Teilnehmenden die **`.de`**-Adresse; die `.at`-Angaben in diesem Betriebs-Rezept bleiben gültig.

## 1. Betrieb (Organisation) — als Coolify-Service
- Coolify → **Add Resource → NocoDB** (oder Docker-Image `nocodb/nocodb:latest`).
- Persistenz: Volume für `/usr/app/data` (oder externe Postgres-DB angeben).
- Domain: `nocodb.buildbar.at` (SSL via Coolify).
- Beim ersten Aufruf **Admin anlegen**.

**Docker (falls ohne Coolify):**
```bash
docker run -d --name nocodb --restart unless-stopped \
  -p 127.0.0.1:8080:8080 \
  -v nocodb_data:/usr/app/data \
  nocodb/nocodb:latest
```

## 2. Self-Service: Account + Token (Teilnehmer:in)
- `https://nocodb.buildbar.at` öffnen und **selbst einen Account anlegen**.
- NocoDB → **Account → Tokens → Add New Token** → **eigenes API-Token** erzeugen.

## 3. In die eigene n8n einbinden
- Das Token Claude nennen; Claude legt in der **eigenen n8n** eine **NocoDB-Credential** an: Host = `https://nocodb.buildbar.at`, API-Token = obiges Token.
- Dann steht der **NocoDB-Node** in den Workflows bereit → „speicher/lies das in NocoDB-Tabelle X".

## 4. Datentrennung
Geteilte Instanz → **eigene Base** (oder eigenes Token/Präfix) je Person, damit sich Gruppen nicht in die Tabellen sehen. **Keine echten personenbezogenen Daten** ablegen.

## Hinweis
Für die meisten Tourismus-Fälle reichen **n8n Data Tables** ohne NocoDB. NocoDB nur, wenn eine sichtbare Tabellen-Oberfläche gewünscht ist.
