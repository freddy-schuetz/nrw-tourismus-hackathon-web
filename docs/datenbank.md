# 🗄️ Brauche ich eine Datenbank? — Niederschwellig zuerst

Kurz: **meistens brauchst du keine externe DB.** Wähle nach *wo die Daten leben*:

| Fall | Lösung | Setup-Aufwand |
|------|--------|---------------|
| Daten gehören zu einem **n8n-Workflow** | **n8n Data Tables** | ⭐ null (eingebaut) |
| **Sichtbares Grid**, Nicht-Techniker pflegen Daten | **NocoDB** (geteilt, `nocodb.buildbar.at`) | gering (Account + Token) |
| **Deployte App / Login / Storage / Vektoren** | **Supabase** (geteilt, `supabase.buildbar.at`) | gering (Keys von der Moderation) |
| **Lokaler Prototyp / ein Backend-Prozess mit Volume** | **SQLite** | null (Datei) |

---

## 1. n8n Data Tables — Default für Workflows (null Setup)

In n8n **eingebaut** — direkt in **deiner eigenen n8n**. Keine Anmeldung, kein Connection-String, kein eigener Server.

- Tabellen mit Spalten anlegen, aus Workflows **lesen / schreiben / aktualisieren / löschen** (Node **„Data Table"**) — oder von Claude per MCP (`n8n_manage_datatable`).
- Auf n8n Cloud gilt ein **Gesamtlimit von 50 MB** (alle Tabellen zusammen) — für Hackathon-Mengen reichlich.
- Ideal für: Lookups, Status/State merken, kleine Listen, Deduplizierung, Zwischenspeicher.
- Sag zu Claude: *„Leg eine Data Table `leads` mit Spalten name, email, status an und schreib im Workflow neue Einträge rein."*
- Winziger State ohne Tabelle: n8n **workflow static data** (Schlüssel-Werte).

→ **Das ist für die allermeisten n8n-Use-Cases der richtige, niederschwelligste Weg.**

## 2. NocoDB — sichtbares, geteiltes Daten-Grid

Wenn Daten in einer **Airtable-artigen Oberfläche** sichtbar sein oder von **Nicht-Techniker:innen** gepflegt werden sollen. Es gibt **eine geteilte Instanz**: **`https://nocodb.buildbar.at`** (EU, persistent).

- **Self-Service:** Account anlegen → **Account → Tokens → Add New Token** → eigenes API-Token.
- Claude bindet das Token in **deiner eigenen n8n** als **NocoDB-Credential** ein → der **NocoDB-Node** steht in den Workflows bereit.
- Geteilte Instanz: **eigene Base/Präfix**, **keine echten personenbezogenen Daten**.
- Details: [`deploy/nocodb.md`](deploy/nocodb.md).

## 3. Supabase — echte geteilte DB für deployte Apps

Wenn eine **deployte App** (Coolify, `app-xxxx.buildbar.at`) und/oder **mehrere Dienste** eine **gemeinsame** Postgres-DB brauchen, oder du **Login/Auth**, **Storage** bzw. **Vektor-Suche (pgvector, z.B. KI-Memory)** willst. Es gibt **eine geteilte, self-hosted Instanz**: **`https://supabase.buildbar.at`** (EU).

- **Keys** (Project URL, anon-Key, service_role-Key) kommen von der **Moderation**; **Selbst-Registrierung ist aktiv** (keine Bestätigungs-Mail nötig).
- Tabellen mit **eigenem Präfix** anlegen — geteilte Instanz, **schwache Isolation**, **keine echten personenbezogenen Daten**.
- **n8n:** Node **„Supabase"** oder **„Postgres"**. **Frontend:** `@supabase/supabase-js` mit `NEXT_PUBLIC_SUPABASE_URL` + `NEXT_PUBLIC_SUPABASE_ANON_KEY` (nur **anon** ins Frontend). **FastAPI:** `psycopg` mit dem Connection-String (siehe auskommentiertes Beispiel in `../backend-example/app/main.py`).
- ⚠️ Keys nur in Deploy-Env / n8n-Credentials — **nie ins Repo**. Beim Veröffentlichen gibt Claude sie über den `/deploy`-Endpoint mit.
- Details: [`deploy/supabase.md`](deploy/supabase.md).

## 4. SQLite — nur lokal / ein einzelner Prozess

Null Setup, eine Datei. Gut für **lokale Prototypen** oder ein **Backend, das als ein dauerhafter Prozess mit Volume** läuft (z.B. `backend-example` als Docker-Container mit gemountetem Volume).

- ⚠️ **Funktioniert NICHT für eine deployte Serverless-/Nixpacks-App:** dort ist das Dateisystem flüchtig — die `.sqlite`-Datei überlebt Redeploys nicht. Für ein deploytes Frontend ist SQLite daher die falsche Wahl.
- Das [snipKI hackathon-starter-kit](https://github.com/freddy-schuetz/hackathon-starter-kit) nutzt SQLite, weil es **lokal** läuft — genau der passende Fall. **Sobald deployt → Supabase** (geteilt, `supabase.buildbar.at`).

---

### Faustregel
**n8n-Workflow → Data Tables. Sichtbares Grid → NocoDB (geteilt). Deployte App / Auth / Vektoren → Supabase (geteilt). Nur lokal → SQLite.**
