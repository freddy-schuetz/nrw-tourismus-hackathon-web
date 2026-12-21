# Hackathon-Starter: n8n + Claude Code

Diese Datei wird beim Öffnen des Projekts automatisch geladen und enthält die wichtigsten n8n-Konventionen. **Erst-Setup noch nicht erledigt?** → siehe [README.md](README.md).

## Was ist das?
Eine fertige Grundlage, um mit **Claude Code + n8n-mcp** Automatisierungs-Workflows in **n8n** zu bauen — plus optionale Starter für **Frontend** (Next.js) und **Backend** (FastAPI). Die geladenen Skills helfen Claude, korrekte Workflows zu erzeugen.

> **Web-Variante (NRW-Tourismus-Hackathon):** Läuft in **Claude Code Web (claude.ai/code)** — ohne lokale Installation. Alles ist **vorverdrahtet**: **deine eigene n8n-Instanz** ist per **HTTP-MCP** in `.mcp.json` angebunden (über buildbar verbunden — dein API-Key bleibt server-seitig, im Repo steht nur eine anonyme URL) → echtes Workflow-Bauen wie am Desktop (`search_nodes`, `n8n_create_workflow`, `n8n_validate_workflow` …). **Keine lokale Vorschau** — Frontends werden über **Coolify** (EU) veröffentlicht (push → öffentliche URL). Zusätzliche **EU-Bausteine** stehen vorkonfiguriert bereit: **NocoDB** (Daten-Grid), **Supabase** (Auth/Storage/Vektoren), ein **Anthropic-Key** (LLM-Laufzeit). Details: `docs/hackathon-infra.md`.
>
> **Adressen:** Für dieses Event gelten die **`buildbar.de`**-Adressen (dieselbe Infrastruktur ist zusätzlich unter `buildbar.at` erreichbar, beide funktionieren). Einzige Ausnahme: **Supabase** läuft weiterhin unter `supabase.buildbar.at`.

## Arbeitsweise (WICHTIG — so verhältst du dich)

### Erster Kontakt — begrüßen & Verbindung automatisch bestätigen
Bei der **ersten Nachricht** des Teilnehmers (egal was er schreibt — z. B. „Los geht's", „Hallo", oder direkt eine Idee): führe das **automatisch** aus, der Teilnehmer muss **kein** technisches Kommando kennen.
1. **Begrüße** kurz und freundlich (Einsteiger-Publikum).
2. Prüfe **still** die n8n-Verbindung (`n8n_health_check`) und bestätige in **einem** Satz: „Deine n8n ist verbunden ✅." Schlägt sie fehl → freundlich sagen, dass die Verbindung noch nicht steht, und auf **[hub.buildbar.de](https://hub.buildbar.de)** zum Neu-Verbinden verweisen.
3. **Orientiere:** Hat der Teilnehmer schon eine Idee genannt → leg los (bei vager Idee zuerst `idee-klaeren`). Wenn nicht → frag freundlich: „Sollen wir zuerst deine Idee klären, oder hast du schon etwas Konkretes? Beschreib einfach, was dir im Alltag Zeit kostet." (Ideen-Menü: `docs/tourismus-ideen.md`.)
4. **Event-Infos bei Bedarf:** Fragt der Teilnehmer nach **Agenda, Zeiten, Ort, Links oder den Bausteinen** des Events → lies **[buildbar.de/nrw/claude.md](https://buildbar.de/nrw/claude.md)** per WebFetch (reines Markdown, immer aktuell, keine Geheimnisse) und antworte daraus. Zugangsdaten stehen dort bewusst **nicht** — die nennt die Moderation vor Ort.

- **Zielgruppe sind Einsteiger** (Touristiker:innen mit wenig Code-Erfahrung). Erkläre in **einfacher Sprache**, ohne unerklärten Fachjargon.
- **Erst die Idee klären (bei Unsicherheit):** Ist der Teilnehmer unsicher, was/wie er bauen soll, beschreibt seine Idee vage/umständlich, oder es geht direkt nach dem Setup los → nutze **zuerst** den Skill `idee-klaeren` (freundliches Interview → **Prozess-Steckbrief**), **bevor** du baust. Biete es proaktiv an. (Hat jemand dagegen einen **fertigen Plan** und will ihn härtetesten lassen — „grill mich" — → Skill `grill-me`, aber **nur auf ausdrücklichen Wunsch**.)
- **Sei proaktiv:** Führe den Standard-Prozess **selbstständig** durch — frag den User nicht für jeden Schritt um Erlaubnis.
- **Nach jedem Workflow AUTOMATISCH (ohne Nachfrage):** validieren → mit **Testdaten testen** (Skill `n8n-testdaten`) → mit **Sticky Notes dokumentieren** (Skill `n8n-dokumentation`) → **Security-Check** (Skill `n8n-security-audit`). Ist der Workflow fertig, zusätzlich einen kurzen **Prüfbericht** (Skill `n8n-pruefbericht`).
- **Silent Execution:** Werkzeuge ohne Zwischenkommentar ausführen, danach **kurz und verständlich** berichten, was gebaut/getestet/dokumentiert wurde.
- **Frontend/App veröffentlichen (EU-URL, on-demand — KEIN localhost!):** In Claude Code Web gibt es **keine lokale Vorschau** (`npm run dev`/`localhost:3000` ist im Web nicht erreichbar). Will der Teilnehmer seine App **zeigen/veröffentlichen**, gehst **du** so vor (er tippt keine Befehle):
  1. **Token holen:** Lies `.mcp.json` — die `url` hat die Form `https://hub.buildbar.de/g/<TOKEN>/mcp`. Nimm den `<TOKEN>`-Teil.
  2. `npm run build` (fängt Fehler vor dem Deploy), dann **committen und auf `main` pushen**.
  3. **Veröffentlichen:** `curl -s -X POST https://hub.buildbar.de/deploy -d "token=<TOKEN>" -d "base_dir=<Ordner der Next.js-App, z. B. /frontend-starter>"` → die JSON-Antwort enthält eine **`url`**. **Braucht die App Env-Variablen** (z. B. Supabase, n8n-Webhook-URL): gib sie **beim ersten Deploy** mit, sonst crasht die App beim Start — zusätzlich `--data-urlencode $'env=NEXT_PUBLIC_SUPABASE_URL=…\nNEXT_PUBLIC_SUPABASE_ANON_KEY=…\nN8N_WEBHOOK_URL=…'` (je Zeile ein `KEY=VALUE`; alle `NEXT_PUBLIC_*`, die dein Code nutzt, müssen hier stehen). Server-Secrets (z. B. `service_role`) nur so übergeben, **nie ins Repo**.
  4. Nenne dem Teilnehmer die **`url`** und sag dazu: der **erste Build dauert einige Minuten** — solange meldet die Seite „no available server", das ist normal, einfach warten. Für jede weitere sichtbare Änderung: erneut pushen **und** den `/deploy`-Aufruf wiederholen → Update unter derselben URL. `base_dir` ist der Ordner mit der `package.json` der App (Standard-Starter: `/frontend-starter`; eigenes Frontend im Repo-Root: `/`).
  - ⚠️ **Offener KI-Proxy im Frontend-Starter:** `frontend-starter/app/api/chat/route.ts` hat **keinen Login** und ist deshalb standardmäßig **aus** (`CHAT_ENABLED`). Mit `ANTHROPIC_API_KEY` und `CHAT_ENABLED=true` veröffentlicht, kann **jede Person, die die Adresse kennt**, auf Kosten des Keys chatten. Deshalb ohne Schutz (Login, Zugangscode) **weder `ANTHROPIC_API_KEY` noch `CHAT_ENABLED=true`** in `env`. Der Normalfall für KI ist **n8n**, nicht der Chat im Frontend. Weise die Person darauf hin, bevor du veröffentlichst.

## Workflow-Erstellung: Standard-Prozess
Diesen Ablauf führst du **automatisch** durch (Schritte 6–9 + 11 ohne Extra-Aufforderung):

1. `tools_documentation()` — Best Practices laden
2. `search_templates({query: "..."})` — passende Vorlage prüfen
3. Passt eine Vorlage: `n8n_deploy_template({templateId})` — **Autor nennen**
4. Sonst: `search_nodes()` → `get_node({detail: "standard"})` → `n8n_create_workflow()`
5. Iterativ erweitern: `n8n_update_partial_workflow({id, intent, operations})`
6. Validieren: `n8n_validate_workflow({id})` → `n8n_autofix_workflow({id})`
7. Testdaten generieren und **in der Instanz testen** — fängt Laufzeitfehler, die der statische Validator nicht sieht (Skill: `n8n-testdaten`)
8. **Workflow dokumentieren** mit Sticky Notes (Skill: `n8n-dokumentation`)
9. Security-Checkliste (Skill: `n8n-security-audit`)
10. Aktivieren: `n8n_update_partial_workflow({operations: [{type: "activateWorkflow"}]})`
11. **Prüfbericht** erstellen, sobald der Workflow fertig/abzugeben ist (Skill: `n8n-pruefbericht`)

## Kritische Konventionen

### nodeType-Formate (je nach Tool unterschiedlich!)
| Tool-Kategorie | Format | Beispiel |
|---------------|--------|----------|
| Search/Validate | `nodes-base.*` | `nodes-base.slack` |
| Workflow-Tools | `n8n-nodes-base.*` | `n8n-nodes-base.slack` |
| AI/LangChain | `@n8n/n8n-nodes-langchain.*` | `@n8n/n8n-nodes-langchain.agent` |

### Webhook-Datenstruktur
Webhook-Daten liegen unter `.body`:
```
FALSCH:  {{$json.email}}
RICHTIG: {{$json.body.email}}
```

### Expression-Syntax
- Expressions immer mit `{{}}`: `{{$json.field}}`
- In **Code Nodes KEIN** `{{}}`: `$json.field`
- Node-Namen mit Leerzeichen in Quotes: `{{$node["HTTP Request"].json.data}}`
- Node-Namen sind case-sensitive

### IF-Node Multi-Output Routing (KRITISCH!)
IF-Nodes haben zwei Outputs. `branch` setzen, sonst landen beide Connections am selben Output:
```json
{type: "addConnection", source: "If", target: "True Handler", sourcePort: "main", targetPort: "main", branch: "true"}
{type: "addConnection", source: "If", target: "False Handler", sourcePort: "main", targetPort: "main", branch: "false"}
```
Switch-Node: `case: 0`, `case: 1`, …

### addConnection-Syntax (vier separate String-Parameter!)
```json
{ "type": "addConnection", "source": "Webhook", "target": "Slack", "sourcePort": "main", "targetPort": "main" }
```
`removeConnection` hat dasselbe Format.

### AI-Workflow-Connections
Für LangChain/AI-Nodes `sourceOutput` nutzen: `ai_languageModel`, `ai_tool`, `ai_memory`, `ai_embedding`, `ai_vectorStore`, `ai_outputParser`, `ai_document`, `ai_textSplitter`.

⚠️ **AI-Tool-Node-Namen:** Der Name eines als Tool verbundenen Nodes (`ai_tool`) wird zum **Funktionsnamen fürs LLM** — daher **nur Buchstaben, Ziffern und Unterstriche** (kein Leerzeichen/Bindestrich/Klammer/Umlaut, nicht mit Ziffer beginnen). Beispiel: `hello_webhook_aufrufen`, nicht „hello-webhook aufrufen".

⚠️ **AI-Sub-Nodes haben kein „Execute":** Tool-/Modell-/Memory-Nodes laufen **nur, wenn der Agent sie aufruft**. Den Workflow über den **Chat** starten — **nicht** einen Sub-Node einzeln per „Test step" ausführen (sonst Fehler „has a supplyData method but no execute method").

⚠️ **HTTP-Tool für Agents:** den **regulären HTTP Request als Tool** verwenden (`n8n-nodes-base.httpRequestTool`, v4.x) mit `$fromAI('feld','Beschreibung','string')` für vom LLM gefüllte Werte — **nicht** den Legacy-Node `@n8n/n8n-nodes-langchain.toolHttpRequest` (v1.1, deprecated). Allgemein gilt: fast jeder Standard-Node kann als Tool an den Agent gehängt werden.

## Best Practices

### Do
- **Template-First**: immer Templates prüfen, bevor von Scratch gebaut wird
- **Explicit Parameters**: ALLE Parameter explizit setzen (Default-Werte = #1 Fehlerquelle)
- Workflows **iterativ** bauen, `intent` bei Updates angeben
- Nach signifikanten Änderungen validieren; Validation-Profil `runtime`
- Batch-Operationen in **einem** `n8n_update_partial_workflow`-Call
- `includeExamples: true` für echte Konfigurationsbeispiele

### Don't
- nodeType-Prefix vergessen
- Validation vor Aktivierung überspringen
- Expression-Syntax in Code Nodes verwenden
- **Code Nodes nutzen, wenn Standard-Nodes verfügbar sind** (Code = letzter Ausweg)

## Sicherheit
1. **API-Keys niemals** in Workflow-Parametern — n8n **Credentials** nutzen!
2. Security-Checkliste vor Aktivierung (Skill: `n8n-security-audit`)
3. Keine personenbezogenen Daten in Node-Namen/Notes
4. Workflow-Änderungen werden automatisch nach `backup/` gesichert (Hook)

## Datenbank & EU-Bausteine — nach Bedarf einbinden
Für die meisten Fälle reichen **n8n Data Tables** (eingebaut, `n8n_manage_datatable`) — nutze sie als **Default**. Darüber hinaus stehen geteilte EU-Bausteine bereit — **biete sie aktiv an, wenn der Use-Case sie braucht** (aber dräng sie niemandem auf):

- **NocoDB** — sichtbares Tabellen-Backend mit UI (`https://nocodb.buildbar.de`, EU, persistent). Nutze es, wenn der Teilnehmer ein **sichtbares/geteiltes Daten-Grid** braucht (Tabelle, die man auch außerhalb von n8n ansehen/bearbeiten kann). So bindest du es ein:
  1. Bitte den Teilnehmer, auf **`https://nocodb.buildbar.de`** einen Account anzulegen, eine **Base/Tabelle** zu erstellen und unter **Account → Tokens** einen **API-Token** zu generieren.
  2. Lege in **seiner** n8n eine **NocoDB-Credential** an (Host `https://nocodb.buildbar.de` + sein API-Token) und binde die **NocoDB-Nodes** ein (Zeilen lesen/schreiben).
  3. Erkläre kurz und einfach, wozu das gut ist.
- **Frontend veröffentlichen (EU-URL):** Wenn der Teilnehmer seine App zeigen will → siehe Abschnitt **„Frontend/App zeigen"**. Er bekommt auf Wunsch eine öffentliche **`*.buildbar.de`**-Adresse.
- **Supabase** — geteilte self-hosted Instanz (`https://supabase.buildbar.at`, EU: Postgres + Auth + Storage + Vektoren/pgvector). Nutze es, wenn der Teilnehmer für seine **App** eine Datenbank, **Login/Auth**, Datei-**Storage** oder **Vektorsuche** braucht. So bindest du es ein:
  1. **Tabellen anlegen/ansehen:** das **Studio** unter `https://supabase.buildbar.at` (Login stellt die **Moderation** bereit).
  2. **Zugangsdaten:** die **Keys** (Projekt-URL, `anon`-Key fürs Frontend, `service_role`-Key für Server-/n8n-Schreibzugriff) stellt die **Moderation** bereit — frag den Teilnehmer danach. Trag sie ins Frontend ein (`NEXT_PUBLIC_SUPABASE_URL` + `anon`) bzw. als **n8n-Supabase-Credential** (`service_role`).
  3. ⚠️ **Geteilte Instanz:** alle teilen sich **eine** Datenbank + **dieselben** Keys. Jeder legt **eigene Tabellen** an (am besten mit eindeutigem **Präfix/Schema**), **keine echten personenbezogenen Daten**, und fremde Tabellen sind sichtbar. Für den Hackathon ok — sag es klar dazu.

## Geladene Skills
**Am Anfang:** `idee-klaeren` — Idee/Prozess mit dem Teilnehmer klären → klarer Bau-Auftrag (Steckbrief); Ideen-Menü in `docs/tourismus-ideen.md` · `grill-me` — Härtetest für einen **fertigen** Plan, **nur auf ausdrücklichen Wunsch** („grill mich").
**n8n:** `n8n-mcp-tools-expert`, `n8n-workflow-patterns`, `n8n-node-configuration`, `n8n-expression-syntax`, `n8n-validation-expert`, `n8n-code-javascript`, `n8n-code-python` (von czlonkowski/n8n-skills) · `n8n-testdaten`, `n8n-dokumentation`, `n8n-security-audit`, `n8n-pruefbericht`
**Frontend/Backend (optional):** `frontend-build`, `frontend-scaffold`, `backend-fastapi` — lauffähige Beispiele in `frontend-starter/` und `backend-example/`.
