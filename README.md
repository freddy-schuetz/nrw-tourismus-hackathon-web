# 🚀 Hackathon-Starter für NRW Tourismus — **Web-Variante** (Claude Code Web + n8n)

Die **Web-Variante** des Hackathon-Starters — für alle, die **nichts installieren können/wollen** (z.B. keine Admin-Rechte auf dem Firmen-Laptop). Alles läuft im Browser über **[claude.ai/code](https://claude.ai/code)**: Du beschreibst deinen Alltag/deine Idee, **Claude baut** die Automatisierung in **n8n** (und bei Bedarf eine kleine Web-Oberfläche) — **genauso wie in der Desktop-Variante**, nur ohne Installation.

> 📝 **Schon vor dem Hackathon: [Use-Case-Vorbereitung als PDF](docs/Use-Case-Vorbereitung.pdf)** — ein paar Leitfragen (was nervt/kostet Zeit?) + womit du arbeitest (Tools & Programme), plus ein kurzer Steckbrief zum Mitbringen. Kein Technik-Wissen nötig. *(Auch als [Druckversion](docs/Use-Case-Vorbereitung-Druck.pdf).)*
>
> 📄 **Zum ersten Mal hier? → [Schritt-für-Schritt-Anleitung als PDF](docs/Anleitung-ClaudeCode_n8n_Setup.pdf)**
> Vom Einloggen bis zur veröffentlichten App — in einfacher Sprache, ohne Vorkenntnisse, ohne Installation. *(Auch als [druckfreundliche Version](docs/Anleitung-ClaudeCode_n8n_Setup-Druck.pdf).)*

> 🧭 **Noch keine Idee — oder Idee da, aber schwer zu beschreiben?** Kein Problem: sag **„Hilf mir, meine Idee zu klären"** — Claude stellt dir ein paar einfache Fragen und macht daraus einen fertigen Bau-Plan. Ideen zum Stöbern: **[docs/tourismus-ideen.md](docs/tourismus-ideen.md)**.

> ℹ️ **Kannst du installieren?** Dann ist die **Desktop-Variante** meist bequemer (lokale Vorschau deiner App). Diese Web-Variante ist der Weg **ohne Installation**.

---

## ✨ So legst du los (keine Installation)

Dieses Projekt wurde über **[buildbar](https://hub.buildbar.de)** für dich angelegt — **deine eigene n8n ist schon verbunden**, du musst nichts einrichten.

> **Adressen:** Für dieses Event gelten die **`buildbar.de`**-Adressen. Dieselbe Infrastruktur ist zusätzlich unter `buildbar.at` erreichbar, beide funktionieren. Einzige Ausnahme: **Supabase** läuft weiterhin unter `supabase.buildbar.at`.

1. **Projekt öffnen:** Öffne dieses Projekt in **[claude.ai/code](https://claude.ai/code)** (mit deinem GitHub-Account, mit dem du es angelegt hast).
2. **Loslegen:** Tippe einfach
   > **Los geht's**

   Claude begrüßt dich, prüft die Verbindung und fragt, was du bauen möchtest. Hast du schon eine Idee? Beschreib sie direkt. Noch unsicher? Sag **„Hilf mir, meine Idee zu klären"**.

Das war's — du kannst **sofort** Workflows bauen lassen. Claude baut, testet, dokumentiert und sichert alles **automatisch**.

---

## 🔌 Deine n8n-Verbindung

Du arbeitest mit **deiner eigenen n8n-Instanz** — die du beim Einrichten über **[buildbar](https://hub.buildbar.de)** verbunden hast. Sie ist über die Datei `.mcp.json` (per HTTP) angebunden. **Dein API-Key liegt sicher auf dem buildbar-Hub, nicht im Repo** — in der `.mcp.json` steht nur eine anonyme Verbindungs-URL.

Claude bestätigt die Verbindung automatisch bei der Begrüßung. Prüfen kannst du sie jederzeit selbst mit **„prüfe meine n8n-Verbindung"**. Meldet sie einen Fehler, richte sie über **[hub.buildbar.de](https://hub.buildbar.de)** neu ein.

---

## 📦 Was ist drin? (und was es für dich tut)

### Die Skills — das „Wissen", das Claude automatisch nutzt
Skills sind Spickzettel, die Claude **von selbst** heranzieht, sobald sie zum Thema passen — du musst sie nicht aufrufen.

**Am Anfang — deine Idee klären** (für den Hackathon):
- `idee-klaeren` — macht aus einer vagen oder schwer beschreibbaren Idee einen klaren Bau-Plan (inkl. Tourismus-Ideen-Menü für „noch keine Idee").
- `grill-me` — nur auf Zuruf („grill mich"): zerpflückt deinen **fertigen** Plan Frage für Frage, bevor du baust.

**Workflows richtig bauen** (von [czlonkowski](https://github.com/czlonkowski/n8n-skills)):
- `n8n-mcp-tools-expert` — wie man die n8n-Werkzeuge richtig bedient (Nodes suchen, Workflow anlegen, prüfen).
- `n8n-workflow-patterns` — bewährte Baumuster: Webhook, API-Aufruf, Datenbank, KI-Agent, Zeitplan.
- `n8n-node-configuration` — wie man einen einzelnen Baustein (Node) korrekt einstellt.
- `n8n-expression-syntax` — die `{{ }}`-Ausdrücke, mit denen Daten durch den Workflow fließen.
- `n8n-validation-expert` — findet Fehler im Workflow und erklärt sie.
- `n8n-code-javascript` / `n8n-code-python` — falls mal eigener Code in einem Node nötig ist.

**Qualität sichern & verständlich machen** (von uns):
- `n8n-testdaten` — erzeugt Testfälle und probiert den Workflow durch.
- `n8n-dokumentation` — schreibt **Sticky Notes in einfacher Sprache** in den Workflow, damit du auf einen Blick siehst, was wo passiert.
- `n8n-security-audit` — Sicherheits-Check vor dem Aktivieren (keine offenen Keys, Webhooks abgesichert …).
- `n8n-pruefbericht` — erstellt am Ende einen kurzen, verständlichen Bericht zum Workflow.

**Optional: eigene Oberfläche / eigenes Backend**
- `frontend-build` / `frontend-scaffold` — **vollwertige** Web-Apps (Next.js) bauen: Formulare, Dashboards, Tabellen, Karten …, angebunden an n8n, FastAPI oder KI-Streaming.
- `backend-fastapi` — ein eigenes Python-Backend, wenn n8n für schwere Rechen-/Datenlogik nicht reicht.

### Die Dateien & Ordner
| Pfad | Was es ist |
|------|-----------|
| `CLAUDE.md` | Die Spielregeln für Claude (lädt automatisch) — sorgt dafür, dass Workflows korrekt gebaut, getestet **und automatisch dokumentiert** werden. |
| `.mcp.json` | Die Verbindung zu deiner n8n (per HTTP) — von buildbar erzeugt (anonyme URL, dein Key bleibt server-seitig). |
| `examples/workflows/` | Importierbare Lern-Beispiele (alle mit Sticky-Notes-Erklärung): **`n8n-grundlagen.json`** (Grundlogik, Trigger-Arten & wichtigste Bausteine), **`ai-agent-grundlagen.json`** (KI-Agent mit Sprachmodell, Memory & Tool), **`ai-agent-datatable.json`** (KI-Agent → Antwort in eine n8n Data Table speichern), **`ai-agent-tool-webhook.json`** (KI-Agent ruft per Tool den hello-webhook auf), **`hello-webhook.json`** (Mini-Workflow). |
| `frontend-starter/` | Lauffähige Web-App: Formular → n8n-Webhook (+ optionaler KI-Chat). |
| `backend-example/` | Lauffähiges FastAPI-Backend (`/health` + Beispiel-Endpoint). |
| `docs/hackathon-infra.md` | Architektur + Bausteine (n8n, Coolify, NocoDB, Supabase, KI) — für Organisator:innen & Neugierige. |
| `docs/datenbank.md` | Wann welche Datenbank (allgemeine Faustregeln). |
| `docs/tourismus-ideen.md` | Ideen-Menü: konkrete Tourismus-Use-Cases zum Stöbern. |
| `docs/moderator-setup-web.md` | **Für Organisator:innen:** wie man diese Web-Variante vor dem Event vorbereitet. |

---

## 🧪 Dein erster Workflow

**Noch unsicher, was/wie?** Sag zuerst **„Hilf mir, meine Idee zu klären"** — Claude führt dich durch ein paar einfache Fragen und macht daraus einen Bau-Plan. Oder wenn du schon weißt, was du willst, sag einfach direkt, was du brauchst — z.B.:
> „Bau mir einen Workflow: Ein Webhook empfängt einen Namen und antwortet mit einer freundlichen Begrüßung."

Claude baut den Workflow und **validiert, testet mit Beispieldaten, dokumentiert ihn mit Sticky Notes und macht einen Sicherheits-Check — automatisch**, ohne dass du danach extra darum bitten musst (so ist es in `CLAUDE.md` festgelegt). Berichtet wird am Ende verständlich, was gemacht wurde.

**Lieber erst lernen?** Importiere diese Workflows in n8n (Workflows → Import from File) — alle erklären sich selbst per **Sticky Notes**:
- `examples/workflows/n8n-grundlagen.json` — Grundlogik, die **Trigger-Arten** und die wichtigsten Bausteine (Set, IF, Webhook, HTTP, Code, Switch, Filter …).
- `examples/workflows/ai-agent-grundlagen.json` — ein **KI-Agent** mit Sprachmodell (Claude), Memory und einem Tool, inkl. der speziellen `ai_*`-Verbindungen.
- `examples/workflows/ai-agent-datatable.json` — praxisnah: **Chat → KI-Agent → Ergebnis in eine n8n Data Table speichern** (Persistenz ganz ohne externe Datenbank).
- `examples/workflows/ai-agent-tool-webhook.json` — der **KI-Agent benutzt ein Tool**: ruft live den `hello-webhook` (oder jede andere API) auf. Schön in Kombination mit `hello-webhook.json`.
- `examples/workflows/hello-webhook.json` — ein Mini-Workflow zum schnellen Ausprobieren (und als Ziel des Agent-Tools oben).

---

## 🎨 Optional: eigene Oberfläche (Frontend)

Du willst eine eigene Oberfläche? Die Skills **`frontend-build`** + **`frontend-scaffold`** befähigen Claude, **vollwertige Next.js-Frontends** zu bauen — **nicht nur Formulare**: Multi-Page-Apps, Dashboards, Tabellen/Charts, **Karten (MapLibre)**, Chat-/Voice-UIs usw. Angebunden wahlweise an **n8n-Webhooks** (Muster A), ein **FastAPI-Backend** (Muster B) oder **KI-Streaming** (Muster C). Stack: Next.js 16 · React 19 · TypeScript · Tailwind 4.

Sag z.B. *„bau mir ein Dashboard, das die Ergebnisse aus meinem n8n-Workflow anzeigt"* — Claude scaffoldet es nach diesen Konventionen.

### 👀 So siehst du deine App — öffentliche EU-Adresse (Coolify)
Im Web gibt es **keine lokale Vorschau** (`localhost` läuft nur auf einem eigenen Rechner — den hast du hier nicht). Stattdessen bekommst du **auf Zuruf eine echte, öffentliche Internet-Adresse** — **in der EU gehostet** (über **Coolify**), ideal für die Präsentation.

**So einfach ist es für dich:** Sag **„veröffentliche meine App"** (oder „zeig mir meine App"). Claude **committet und pusht** deine Änderungen und stößt beim **buildbar-Hub** die Veröffentlichung an (`/deploy`). Coolify baut daraufhin dein Frontend (nixpacks) und du bekommst eine öffentliche Adresse wie **`https://app-xxxx.buildbar.de`**. Der **erste Build dauert einige Minuten** — solange die Meldung „no available server" erscheint, ist das **normal**, einfach kurz warten. Nach jeder Änderung einfach neu veröffentlichen lassen und die Seite neu laden.

> Es wird **nichts auf Vorrat** verbunden — die Veröffentlichung passiert nur, wenn du sie anstößt. Braucht deine App Daten, Login oder KI (z.B. Supabase oder einen n8n-Webhook)? Sag es Claude — er gibt die passenden Zugänge **direkt beim Veröffentlichen** mit. Du brauchst **nichts zu installieren** (**EU, DSGVO**).

### Die Seeds zum Draufaufbauen
- **`frontend-starter/`** — minimales Beispiel: Formular → n8n-Webhook + optionaler KI-Chat.
- **`backend-example/`** — FastAPI-Service (`/health` + Beispiel-Endpoint), falls n8n für schwere Rechen-/DB-/Geo-Logik nicht reicht. Start: siehe `backend-example/README.md`.

---

## 🗄️ Brauche ich eine Datenbank?

Meistens reicht, was schon **bereitsteht** (alles **EU-gehostet**) — sag Claude einfach, was du brauchst:
- **Daten im Workflow** → **n8n Data Tables** (eingebaut, null Setup) — der Default.
- **Sichtbares Daten-Grid** → **NocoDB** (geteilte Instanz `nocodb.buildbar.de`, EU, persistent) — wie eine Online-Tabelle. Self-service: Du legst dir dort selbst einen **Account + API-Token** an, dann bindet Claude das als NocoDB-Credential in deine n8n ein.
- **App-Datenbank / Login / Dateien / Vektoren** → **Supabase** (geteilte self-hosted Instanz `supabase.buildbar.at`, EU): Postgres + Auth + Storage + pgvector. Studio-Zugang und Keys (URL, anon-Key, service_role-Key) stellt die **Moderation** bereit; **Selbst-Registrierung ist aktiv** (keine Bestätigungs-Mail nötig).

> **Geteilte Instanzen:** Nutze **eigene Tabellen bzw. ein eigenes Präfix** und verarbeite **keine echten personenbezogenen Daten** — die Isolation zwischen den Teams ist bewusst schwach (nur für den Hackathon).

Details + wie Claude sie anbindet: **[`docs/hackathon-infra.md`](docs/hackathon-infra.md)**.

---

## ⚠️ Sicherheit
- **Niemals** API-Keys (n8n, Anthropic) in Workflow-Parameter schreiben — dafür gibt es **n8n-Credentials**.
- In der `.mcp.json` steht **nur eine anonyme Verbindungs-URL** (`https://hub.buildbar.de/g/<token>/mcp`) — dein **n8n-API-Key liegt server-seitig auf dem buildbar-Hub**, nicht im Repo. Dein Repo ist **privat** in deinem eigenen GitHub-Account.
- Die geteilten Instanzen (NocoDB, Supabase) sind nur für den Hackathon gedacht: **keine echten Kunden- oder personenbezogenen Daten**, nur **Testdaten**.

## 🧑‍🏫 Für Organisator:innen
- **Architektur-Überblick** (Claude Code Web + **je Person eine eigene n8n** über den **buildbar-Hub** + EU-VPS mit Coolify/NocoDB/Supabase, was geht/nicht): **[docs/hackathon-infra.md](docs/hackathon-infra.md)**.
- **Vorbereitung Schritt für Schritt** (buildbar-Hub, Onboarding, Live-Test): **[docs/moderator-setup-web.md](docs/moderator-setup-web.md)**.
- **Deploy-Rezepte** (Coolify, Multi-Tenant-n8n-mcp, NocoDB, Supabase): **[docs/deploy/](docs/deploy/)**.

## 👤 Gebaut von
**Friedemann Schütz** — **(KI-)Automatisierung, KI-Agenten, Frontends, Infrastruktur, Datenmanagement & Prozessoptimierung** (n8n Ambassador, Essen). Beratung · Umsetzung · Workshops & Schulungen.

Für den Hackathon reicht die **Cloud**. Für **Unternehmen** setze ich Lösungen **self-hosted & DSGVO-konform** und produktionsreif um — kostenloser Einstieg per **[KI-Check](https://ki-check.friedemann-schuetz.de)**.
→ **[friedemann-schuetz.de](https://friedemann-schuetz.de)** · [KI-Check](https://ki-check.friedemann-schuetz.de) · [LinkedIn](https://www.linkedin.com/in/friedemann-schuetz)

## 📄 Lizenz & Dank
MIT (siehe `LICENSE`).

Mit großem Dank an:
- **[Romuald Członkowski / czlonkowski](https://github.com/czlonkowski)** — die gebündelten n8n-Kern-Skills und der **n8n-MCP-Server**, auf dem das Ganze läuft.
- **[snipKI](https://snipki.de)** — Grundlage und Idee dieses Hackathon-Starters.

Details in `ATTRIBUTION.md`.
