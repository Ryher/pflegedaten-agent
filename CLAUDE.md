# CLAUDE.md

Leitfaden für Claude Code in diesem Repository (`Ryher/pflegedaten-agent`).

## Projekt

**Pflegedaten-Agent**: eine End-to-End-Lösung in Azure. Data Factory lädt öffentliche Pflegedaten
(Destatis Pflegestatistik, GENESIS-API) in eine Azure SQL Database. Ein KI-Agent (Python, Azure OpenAI,
Function Calling) beantwortet Fachfragen über ein SQL-Tool. Eine React-App dient als Chat-Oberfläche.

Die Azure-Umgebung existiert **nur auf Abruf**: `scripts/up` baut alles auf, `scripts/down` löscht alles.
Außerhalb einer Sitzung gibt es keine Azure-Ressourcen und keine Kosten.

## Spec-Driven Development – verbindlicher Ablauf

1. **[spec.md](spec.md)** legt fest, *was* gebaut wird (Anforderungen mit IDs wie `F-AG-03`, `NF-02`).
2. **[plan.md](plan.md)** legt fest, *wie* und in welcher Reihenfolge gebaut wird (Phasen, Aufgaben mit Spec-Referenzen).
3. Erst danach folgt der Code.

Regeln:
- Vor jeder Aufgabe die zugehörigen Spec-IDs und die Plan-Aufgabe lesen. Nichts bauen, was nicht in der Spec steht.
- Ändern sich Anforderungen, zuerst `spec.md` anpassen, dann `plan.md`, dann den Code. Spec und Code dürfen nie widersprüchlich sein.
- Bei Unklarheiten nachfragen, statt zu raten. Entscheidungen zu Anforderungen kommen in spec §7, technische Detailentscheidungen in `docs/decisions.md`.
- Nach Abschluss einer Plan-Aufgabe deren Checkbox in `plan.md` auf `[x]` setzen.
- Phasen der Reihe nach abarbeiten; eine Phase gilt erst als fertig, wenn ihre **Abnahme** erfüllt ist.
- Jede neue Azure-Komponente wird sofort in Bicep und in `scripts/up`/`down` eingehängt, nie nur manuell angelegt.
- Commit-Nachrichten referenzieren die Plan-Aufgabe, z. B. `feat(agent): add sql guard (4.3, F-AG-03)`.

## Azure-Sitzungen (Kosten!)

- `scripts/up` und `scripts/down` **nie ohne ausdrückliche Zustimmung** ausführen: `up` verursacht Kosten, `down` löscht alles.
- Am Ende jeder Arbeitssitzung, in der eine Umgebung lief, aktiv daran erinnern, `scripts/down` auszuführen.
- Keine Ressourcen außerhalb von `rg-pflegedaten-demo` anlegen (einzige Ausnahme: Budget-Alert, spec F-ENV-05).
- Keine Portal-Klicks als Lösung vorschlagen, ohne sie in Bicep oder das Skript zurückzuführen.

## Repo-Struktur

```
scripts/    up.ps1, down.ps1 – Lebenszyklus der Azure-Umgebung
infra/      Bicep (main.bicep auf Subscription-Ebene + modules/)
adf/        Data-Factory-Pipelines als JSON
database/   migrations/, procedures/, seed/, tests/, migrate.py
backend/    Python-Agent + FastAPI (src/pflegedaten_agent/), Dockerfile
frontend/   React + TypeScript + Vite
eval/       Evaluationsfragen und -läufe
docs/       data-sources, decisions, architecture, demo/
```

## Befehle

> Werden beim Anlegen der jeweiligen Komponente bestätigt bzw. aktualisiert.

```powershell
# Azure-Umgebung (nur nach Zustimmung!)
./scripts/up.ps1 -Stage infra|data|all     # Standard: all
./scripts/down.ps1                         # -Force überspringt die Rückfrage

# Backend
cd backend
uv sync
uv run ruff check . ; uv run ruff format --check .
uv run mypy src
uv run pytest                              # nur Unit-Tests
uv run pytest -m integration               # braucht laufende Umgebung
uv run uvicorn pflegedaten_agent.api.main:app --reload --host 127.0.0.1 --port 8000

# Frontend
cd frontend
npm ci
npm run lint ; npm test ; npm run build
npm run dev                                # VITE_API_BASE_URL=http://127.0.0.1:8000

# Datenbank / Evaluation
uv run --project backend python database/migrate.py
uv run --project backend python eval/run_eval.py --base-url <url>

# Infrastruktur prüfen (ohne Deployment)
az bicep build --file infra/main.bicep
```

Die Shell ist Windows (PowerShell / Git Bash). Der lokale Projektordner enthält `&`, deshalb Pfade immer in Anführungszeichen setzen.
Lokale Konfiguration: `.env` (GENESIS-Zugang, von Hand gepflegt) und `.env.azure` (vom Setup erzeugt). Beide sind gitignored; `.env.example` wird gepflegt.

## Konventionen

**Allgemein**
- Code, Bezeichner, Commits: Englisch. Dokumentation, UI-Texte, Agent-Antworten, DB-Beschreibungen (`MS_Description`): Deutsch.
- Keine Secrets, Keys oder Connection-Strings mit Passwort im Repo. Azure-Zugriff ausschließlich über Entra ID (Managed Identity bzw. Azure-CLI-Login).

**Python (backend/, database/, eval/)**
- Python 3.12, `uv`, vollständige Typannotationen, `ruff` (Lint + Format), `mypy --strict` für `src/`.
- Konfiguration über `pydantic-settings` in `config.py`; kein direkter `os.environ`-Zugriff im restlichen Code.
- Azure-Authentifizierung über `azure-identity` (`DefaultAzureCredential`). Keine API-Keys.
- Unit-Tests mocken LLM und DB. Tests gegen Azure tragen `@pytest.mark.integration` und laufen nicht in der CI.

**SQL (database/)**
- T-SQL für Azure SQL Database. Tabellen/Spalten in `snake_case`, Englisch; `fact_*`, `dim_*`, Views `v_*`, Prozeduren `usp_*`.
- Migrationen sind nummeriert (`NNN_beschreibung.sql`), idempotent (`IF NOT EXISTS` / `CREATE OR ALTER`) und müssen auf einer leeren DB durchlaufen. Nach dem Merge werden sie nicht mehr geändert; Änderungen kommen als neue Migration.
- `stg → core` nur per `MERGE` in Stored Procedures; Destatis-Sonderzeichen → `NULL` + Qualitäts-Flag.

**Frontend (frontend/)**
- React mit Funktionskomponenten, TypeScript `strict`, ESLint, Vitest. API-Typen spiegeln spec §5.1 exakt.
- Keine Zustandsbibliothek, solange `useState`/`useReducer` reicht. CSS Modules.

**Infrastruktur (infra/, adf/, scripts/)**
- Nur Bicep. Namensschema `<typ>-pflegedaten-demo` (Storage/ACR ohne Bindestriche, ggf. eindeutiges Suffix).
- Region und Modell laut `docs/decisions.md` (EU, NF-10/NF-11). Kostenrahmen NF-04: serverless/Scale-to-Zero, kleinste SKUs.
- Skripte sind wiederholbar: ein erneuter Lauf nach einem Abbruch setzt fort, statt zu scheitern.

## Sicherheitsregeln für den Agenten (nicht verhandelbar)

- Agenten-SQL läuft **immer** unter `agent_reader` (`EXECUTE AS USER … WITH NO REVERT`, frische Verbindung pro Abfrage). `agent_reader` hat nur `SELECT` auf Schema `agent`; die Backend-Identität darf nur `agent_reader` impersonieren (NF-02). Diese Grenze nie aufweichen, auch nicht „zum Testen“.
- Jede SQL des Modells läuft vorher durch `tools/sql_guard.py` (sqlglot, ein Statement, nur SELECT/CTE, nur `agent.*`, `TOP 200`, Timeout 15 s) (F-AG-03/04).
- Rate-Limit und Tages-Token-Limit bleiben aktiv (NF-03).
- Der Agent nennt keine Zahlen, die nicht aus einem Tool-Ergebnis stammen (F-AG-07). Prompt-Änderungen immer mit dem Evaluationsset prüfen.
- Neue Tools oder neue Views im Schema `agent` sind Spec-Änderungen und kommen zuerst in `spec.md`.

## Definition of Done (pro Aufgabe)

- Code entspricht den referenzierten Spec-IDs.
- Lint, Typprüfung und Tests sind lokal grün; neue Logik hat Tests.
- Neue Azure-Teile sind in Bicep und `scripts/up`/`down` enthalten.
- `plan.md`-Checkbox ist aktualisiert; bei Abweichungen ist die Spec angepasst.
- Bei Änderungen an Prompt, Views oder Tools ist das Evaluationsset gelaufen und hält ≥ 80 % (NF-06).
