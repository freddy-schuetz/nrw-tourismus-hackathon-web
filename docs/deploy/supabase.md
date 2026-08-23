# Deploy-Rezept: Supabase self-hosted (EU)

Postgres + **Auth** + **Storage** + **Vektoren (pgvector)**. Nur nötig, wenn eine deployte App **Login**, **Datei-Uploads** oder **semantische Suche/RAG** braucht. Für reine n8n-Workflows meist überflüssig.

Es gibt **eine geteilte, self-hosted Supabase-Instanz** in der EU: **`https://supabase.buildbar.at`**. Studio-Zugang und Keys (**Project URL**, **anon-Key**, **service_role-Key**) stellt die **Moderation** bereit. **Selbst-Registrierung ist aktiv** — Nutzer:innen können sich ohne Bestätigungs-Mail anmelden.

> **Geteilt-Hinweis:** Alle arbeiten auf **derselben** Instanz. Deshalb: **eigene Tabellen mit eigenem Präfix**, **keine echten personenbezogenen Daten**, **schwache Isolation**. Für Prototypen ok, nicht für Produktivdaten.

## 1. Betrieb (Organisation) — als Coolify-Service
- Coolify → **Add Resource → Supabase** (One-Click-Stack) — Coolify orchestriert die Container + SSL.
- Domain: `supabase.buildbar.at`.
- **Selbst-Registrierung aktivieren** (keine Bestätigungs-Mail), damit Teilnehmende sofort Nutzer anlegen können.
- Aus dem Studio notieren und der Moderation bereitstellen: **Project URL**, **anon key**, **service_role key**, **Postgres-Connection-String**.

> **Ehrlicher Hinweis:** Supabase self-hosted ist **schwergewichtig** (mehrere Container: db, auth, storage, kong, studio …). Der VPS sollte insgesamt **~16 GB RAM** haben.

## 2. pgvector aktivieren (für RAG)
Im SQL-Editor:
```sql
create extension if not exists vector;
```

## 3. Nutzen (Teilnehmer:in)
- **Keys** kommen von der **Moderation** (Project URL, anon-Key, service_role-Key).
- **Selbst-Registrierung ist an** → per anon-Key Nutzer anlegen, ohne auf eine Bestätigungs-Mail zu warten.
- **Frontend:** `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY` (nur der **anon**-Key ins Frontend, **nie** service_role). Claude gibt sie **beim `/deploy`** als Env mit (siehe [`coolify-base.md`](coolify-base.md)).
- **n8n:** Supabase-/Postgres-Credential mit dem Connection-String → Claude kann Daten schreiben/lesen, Vektor-Suche bauen.

## 4. Datentrennung
Geteilte Instanz → **eigenes Präfix / eigenes Schema** je Person. **Keine echten personenbezogenen Daten** — die Isolation ist bewusst schwach.

## Leichtere Alternative
Nur ein Datenspeicher ohne Auth/Vektoren gewünscht? → **NocoDB** ([`nocodb.md`](nocodb.md)) oder **n8n Data Tables** reichen und sind viel leichter zu betreiben.
