# Deploy-Rezept: Supabase self-hosted (EU)

Postgres + **Auth** + **Storage** + **Vektoren (pgvector)**. Nur nötig, wenn eine deployte App **Login**, **Datei-Uploads** oder **semantische Suche/RAG** braucht. Für reine n8n-Workflows meist überflüssig.

> **Ehrlicher Hinweis:** Supabase self-hosted ist **schwergewichtig** (mehrere Container: db, auth, storage, kong, studio …). Plane dafür Ressourcen ein (der VPS sollte insgesamt **~16 GB RAM** haben). Wenn kaum jemand Auth/Vektoren braucht → **weglassen** und bei Bedarf am Tag nachziehen.

## 1. Als Coolify-Service (einfachster Weg)
- Coolify → **Add Resource → Supabase** (One-Click-Stack) — Coolify orchestriert die Container + SSL.
- Domain: `supabase.hack.<domain>`.
- Nach dem Start aus dem Coolify-/Supabase-Studio notieren: **Project URL**, **anon key**, **service_role key**, **Postgres-Connection-String**.

**Alternativ (ohne Coolify):** offizielles `supabase/docker` Compose (`git clone`, `.env` aus `.env.example`, `docker compose up -d`).

## 2. pgvector aktivieren (für RAG)
Im SQL-Editor:
```sql
create extension if not exists vector;
```

## 3. Einbinden (pro Teilnehmer vorbereiten)
- **Frontend (Coolify-Env):** `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY` (nur der **anon** key ins Frontend, **nie** service_role).
- **n8n:** Supabase-/Postgres-Credential mit dem Connection-String → Claude kann Daten schreiben/lesen, Vektor-Suche bauen.

## 4. Datentrennung
Pro Gruppe ein eigenes **Schema** (oder eigene Supabase-Instanz/Projekt), je nach Isolationswunsch.

## Leichtere Alternative
Nur ein Datenspeicher ohne Auth/Vektoren gewünscht? → **NocoDB** ([`nocodb.md`](nocodb.md)) oder **n8n Data Tables** reichen und sind viel leichter zu betreiben.
