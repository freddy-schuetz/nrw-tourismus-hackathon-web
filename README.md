# 🚀 Hackathon-Starter für NRW Tourismus — **Web-Variante** (Claude Code Web + n8n)

Die **Web-Variante** des Hackathon-Starters — für alle, die **nichts installieren können/wollen** (z.B. keine Admin-Rechte auf dem Firmen-Laptop). Alles läuft im Browser über **[claude.ai/code](https://claude.ai/code)**: Du beschreibst deinen Alltag/deine Idee, **Claude baut** die Automatisierung in **n8n** (und bei Bedarf eine kleine Web-Oberfläche) — **genauso wie in der Desktop-Variante**, nur ohne Installation.

> 📝 **Schon vor dem Hackathon: [Use-Case-Vorbereitung als PDF](docs/Use-Case-Vorbereitung.pdf)** — ein paar Leitfragen (was nervt/kostet Zeit?) + womit du arbeitest (Tools & Programme), plus ein kurzer Steckbrief zum Mitbringen. Kein Technik-Wissen nötig. *(Auch als [Druckversion](docs/Use-Case-Vorbereitung-Druck.pdf).)*
>
> 📄 **Zum ersten Mal hier? → [Schritt-für-Schritt-Anleitung als PDF](docs/Anleitung-ClaudeCode_n8n_Setup.pdf)**
> Vom Einloggen bis zur veröffentlichten App — in einfacher Sprache, ohne Vorkenntnisse, ohne Installation. *(Auch als [druckfreundliche Version](docs/Anleitung-ClaudeCode_n8n_Setup-Druck.pdf).)*

> 🧭 **Noch keine Idee — oder Idee da, aber schwer zu beschreiben?** Kein Problem: sag **„Hilf mir, meine Idee zu klären"** — Claude stellt dir ein paar einfache Fragen und macht daraus einen fertigen Bau-Plan. Ideen zum Stöbern: **[docs/tourismus-ideen.md](docs/tourismus-ideen.md)**.

> ℹ️ **Kannst du installieren?** Dann ist die **Desktop-Variante** meist bequemer (lokale Vorschau deiner App). Diese Web-Variante ist der Weg **ohne Installation**.

---

## ✨ So legst du los (3 Schritte, keine Installation)

1. **Einloggen:** Öffne **[claude.ai/code](https://claude.ai/code)** und melde dich mit dem **Zugang an, den du von der Moderation bekommst**.
2. **Dein Projekt öffnen:** Wähle in der Oberfläche **dein vorbereitetes Gruppen-Repo** aus (die Moderation hat es für dich eingerichtet — n8n-Anbindung und Online-Hosting sind schon verbunden).
   > ⚠️ **Wichtig:** Wähle das Repo **in der Oberfläche aus** — sag **nicht** „richte mir dieses Repo ein". (Im Web führt das zu Fehlern.)
3. **Loslegen:** Schreib **„Hilf mir, meine Idee zu klären"** — oder, wenn du schon weißt, was du willst, beschreib es einfach direkt. Claude baut, testet, dokumentiert und sichert den Workflow **automatisch**.

Das war's. Deine n8n-Verbindung ist bereits aktiv (siehe nächster Abschnitt) — du kannst **sofort** Workflows bauen lassen.

---

## 🔌 Deine n8n-Verbindung

Damit Claude echte n8n-Workflows bauen kann, ist eine **n8n-Instanz** angebunden (über die Datei `.mcp.json`, per HTTP). **Das hat die Moderation für dich vorbereitet** — meist auf einem dieser zwei Wege (deine Moderation sagt dir, welcher gilt):

- **Weg A — dein eigenes n8n:** Du hast (wie in der Desktop-Variante) **deine eigene n8n-Instanz**. Statt lokal etwas zu installieren, wird sie über einen kleinen Online-Dienst angebunden — die Moderation gibt dir dazu eine **Kurz-Anleitung** (deine n8n-URL + API-Key eintragen).
- **Weg B — geteilte Hackathon-n8n:** Alle arbeiten auf einer **gemeinsamen** Hackathon-n8n-Instanz (mit Namens-/Projekt-Trennung). Dann ist **nichts weiter zu tun** — es läuft schon.

Prüfen kannst du es jederzeit: sag **„prüfe die n8n-Verbindung"** (Claude ruft `n8n_health_check` auf → muss OK liefern).

> 🔑 **Noch gar keine n8n-Instanz?** Auf **[n8n.io](https://n8n.io)** kostenlose **Cloud-Trial** starten (Instanz-URL notieren; in n8n unter **Settings → n8n API → Create API Key** einen Key erstellen). Für Weg A brauchst du beides.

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
| `.mcp.json` | Die Verbindung zu deinem n8n (per HTTP) — von der Moderation vorbereitet. |
| `examples/workflows/` | Importierbare Lern-Beispiele (alle mit Sticky-Notes-Erklärung): **`n8n-grundlagen.json`** (Grundlogik, Trigger-Arten & wichtigste Bausteine), **`ai-agent-grundlagen.json`** (KI-Agent mit Sprachmodell, Memory & Tool), **`ai-agent-datatable.json`** (KI-Agent → Antwort in eine n8n Data Table speichern), **`ai-agent-tool-webhook.json`** (KI-Agent ruft per Tool den hello-webhook auf), **`hello-webhook.json`** (Mini-Workflow). |
| `frontend-starter/` | Lauffähige Web-App: Formular → n8n-Webhook (+ optionaler KI-Chat). |
| `backend-example/` | Lauffähiges FastAPI-Backend (`/health` + Beispiel-Endpoint). |
| `docs/datenbank.md` | Wann welche Datenbank (n8n Data Tables / Supabase / SQLite). |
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

### 👀 So siehst du deine App — über Vercel (öffentliche URL)
Im Web gibt es **keine lokale Vorschau** (`localhost` läuft nur auf einem eigenen Rechner — den hast du hier nicht). Stattdessen bekommst du **direkt eine echte, öffentliche Internet-Adresse** über **[Vercel](https://vercel.com)** — ideal für die Präsentation.

**So einfach ist es für dich:** Sag **„veröffentliche meine Änderungen"** (oder „zeig mir meine App"). Claude **committet und pusht** deine Änderungen — und weil dein Gruppen-Repo bereits mit Vercel verbunden ist (von der Moderation eingerichtet), erscheint deine App **automatisch** unter einer Adresse wie **`https://dein-projekt.vercel.app`**. Nach jeder Änderung einfach neu veröffentlichen lassen und die Seite neu laden.

> Du brauchst **kein** eigenes Vercel-Konto und **nichts zu installieren** — das Hosting ist vorbereitet. Braucht deine App deine n8n-Adresse, sag es Claude; falls nötig hinterlegt die Moderation sie in den Vercel-Einstellungen.

### Die Seeds zum Draufaufbauen
- **`frontend-starter/`** — minimales Beispiel: Formular → n8n-Webhook + optionaler KI-Chat.
- **`backend-example/`** — FastAPI-Service (`/health` + Beispiel-Endpoint), falls n8n für schwere Rechen-/DB-/Geo-Logik nicht reicht. Start: siehe `backend-example/README.md`.

---

## 🗄️ Brauche ich eine Datenbank?

Meistens nicht extern. Faustregel:
- **Daten im n8n-Workflow** → **n8n Data Tables** (eingebaut, null Setup, in der Trial dabei).
- **Deployte App / Login / Vektoren** → **Supabase Free** (keine Kreditkarte nötig).
- **Nur lokal** → **SQLite** (nicht auf Vercel-Serverless!).

Details + How-to: **[`docs/datenbank.md`](docs/datenbank.md)**.

---

## ⚠️ Sicherheit
- **Niemals** API-Keys (n8n, Anthropic) in Workflow-Parameter schreiben — dafür gibt es **n8n-Credentials**.
- Der Zugang in `.mcp.json` ist von der Moderation vorbereitet und (bei geteilten Instanzen) nur für den Hackathon gedacht. Trag dort **keine** echten Kunden-Zugangsdaten ein.
- Für den Hackathon reichen **Testdaten** — keine echten personenbezogenen Daten verarbeiten.

## 🧑‍🏫 Für Organisator:innen
Wie man diese Web-Variante vor dem Event einrichtet (n8n-Anbindung wählen, Gruppen-Repos & Vercel vorbereiten, Live-Test) steht in **[docs/moderator-setup-web.md](docs/moderator-setup-web.md)**.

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
