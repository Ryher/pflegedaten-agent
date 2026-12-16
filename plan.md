# Umsetzungsplan: Pflegedaten-Agent

> Basiert auf [spec.md](spec.md) v0.3. Jede Aufgabe verweist auf die Anforderungs-IDs, die sie erfüllt.
> Die Reihenfolge folgt den Abhängigkeiten. Eine Phase ist erst fertig, wenn ihre Abnahme erfüllt ist.
> Status-Legende: `[ ]` offen · `[~]` in Arbeit · `[x]` erledigt

---

## Grundidee der Umsetzung

Weil die Umgebung nicht dauerhaft existiert, entsteht **zuerst** das Aufbau-/Abbau-Gerüst (Phase 1). Jede spätere
Komponente wird direkt in `scripts/up` eingehängt. So ist zu jedem Zeitpunkt garantiert, dass sich alles mit einem
Befehl neu aufbauen und wieder löschen lässt.

**Arbeitsweise in der Entwicklung:** Für einen Arbeitstag mit `scripts/up -Stage <stufe>` nur die benötigten Teile
aufbauen, lokal gegen Azure entwickeln und am Ende `scripts/down` ausführen.

| Stufe | Enthält | Wird gebraucht ab |
|---|---|---|
| `infra` | Bicep-Deployment + Key-Vault-Secret | Phase 1 |
| `data` | `infra` + DB-Migrationen + Pipeline-Lauf | Phase 2/3 |
| `all` | `data` + Backend- und Frontend-Deployment + Smoke-Test | Phase 6 |

---

## Technische Entscheidungen

| Bereich | Entscheidung | Spec |
|---|---|---|
| IaC | Bicep: `infra/main.bicep` (Scope: Subscription, legt RG an) + `modules/` je Dienst | NF-07, F-ENV-05 |
| Skripte | PowerShell 7 (`scripts/up.ps1`, `scripts/down.ps1`), Hilfslogik in Python wo sinnvoll | F-ENV-01..04 |
| Storage | ADLS Gen2, Container `raw` | F-ING-01 |
| Datenbank | Azure SQL Database serverless (GP_S_Gen5_1, Auto-Pause 60 min), nur Entra-Auth | NF-01, NF-04 |
| DB-Migrationen | Nummerierte SQL-Skripte, Runner `database/migrate.py` | F-DB-05 |
| ADF | Pipelines/Datasets/Linked Services als JSON in `adf/`, Deployment per Bicep | NF-07 |
| Backend | Python 3.12, FastAPI, `openai`-SDK (Azure, Entra-Token), `pyodbc` + `azure-identity`, `sqlglot` | F-AG-*, Q6 |
| Image-Build | `az acr build` (Build in Azure, kein lokales Docker) → ACR Basic | F-ENV-04 |
| Backend-Hosting | Azure Container Apps, min. 0 / max. 1 Replica, User-Assigned Managed Identity | Q5, NF-04 |
| Frontend | React + TypeScript + Vite, CSS Modules; Deployment per SWA CLI auf Static Web Apps Free | F-UI-07 |
| Monitoring | Application Insights (workspace-based) + Log Analytics | NF-08 |
| CI | GitHub Actions: Lint, Typprüfung, Tests, Builds, `bicep build`; kein Azure-Zugriff | NF-09, Q8 |
| Namensschema | `<typ>-pflegedaten-demo[-<suffix>]`, RG `rg-pflegedaten-demo`; Storage/ACR ohne Bindestrich | F-ENV-05 |

## Ziel-Repo-Struktur

```
.
├── spec.md · plan.md · CLAUDE.md · README.md · .env.example
├── docs/
│   ├── data-sources.md     # GENESIS-Tabellen, Endpunkte, Spaltenmapping
│   ├── decisions.md        # technische Entscheidungen während der Umsetzung
│   ├── architecture.md
│   └── demo/               # Video-Link, screenshots/
├── scripts/                # up.ps1, down.ps1, lib/
├── infra/                  # main.bicep, modules/, main.bicepparam
├── adf/                    # linkedService/, dataset/, pipeline/
├── database/               # migrations/, procedures/, seed/, tests/, migrate.py
├── backend/                # pyproject.toml, Dockerfile, src/pflegedaten_agent/, tests/
├── frontend/               # package.json, src/
├── eval/                   # questions.yaml, run_eval.py, results/
└── .github/workflows/ci.yml
```

---

## Phase 0 – Grundlagen

Ziel: Repo steht, die Datenquelle ist geprüft und der Zugang funktioniert.

- [x] 0.1 Offene Fragen entscheiden → spec §7 (Review 2026-12-16)
- [ ] 0.2 Lokales Git-Repo anlegen, mit `Ryher/pflegedaten-agent` verbinden, `.gitignore` (inkl. `.env`, `logs/`), `.editorconfig`, `.env.example`, README-Skelett
- [ ] 0.3 GENESIS-Online-Konto registrieren (durch dich), Zugangsdaten in lokale `.env`
- [ ] 0.4 Datenquelle verifizieren: Tabellencodes für Pflegebedürftige und Pflegepersonal (Länder, ab 2017), API-Endpunkt, Exportformat, Sonderzeichen; dokumentieren in `docs/data-sources.md` (spec §2)
- [ ] 0.5 Je eine Beispielantwort pro Tabelle nach `database/seed/samples/` (für Tests ohne Azure)
- [ ] 0.6 Modell- und Regionsverfügbarkeit von Azure OpenAI prüfen, Region und Modell in `docs/decisions.md` festhalten (NF-10, NF-11)
- [ ] 0.7 Lokale Werkzeuge prüfen: Azure CLI + Bicep, PowerShell 7, `uv`, Node LTS, ODBC Driver 18, SWA CLI

**Abnahme:** `docs/data-sources.md` enthält für jede Tabelle den API-Aufruf und das Spaltenmapping; ein Test-Abruf per API klappt lokal.

---

## Phase 1 – Infrastruktur & Lebenszyklus-Gerüst

Ziel: Aufbau und Abbau funktionieren, bevor Inhalte entstehen.

- [ ] 1.1 `infra/main.bicep` (Subscription-Scope) → RG `rg-pflegedaten-demo` + Module (F-ENV-05)
- [ ] 1.2 Module: Log Analytics + Application Insights (NF-08)
- [ ] 1.3 Modul: Storage (ADLS Gen2, Container `raw`) (F-ING-01)
- [ ] 1.4 Modul: SQL Server (Entra-only, Admin = ausführende:r Nutzer:in) + DB serverless; Firewall: Azure-Dienste + aktuelle Client-IP (NF-01, NF-04)
- [ ] 1.5 Modul: Key Vault (RBAC-Modus, Purge Protection aus, damit Purge möglich ist) (F-ENV-02)
- [ ] 1.6 Modul: Data Factory mit System-MI; RBAC: Storage Blob Data Contributor, Key Vault Secrets User
- [ ] 1.7 Modul: Azure OpenAI (`disableLocalAuth: true`) + Modell-Deployment, Name als Parameter (NF-01, NF-11)
- [ ] 1.8 Modul: ACR Basic, Container Apps Environment, Container App (Platzhalter-Image), User-Assigned MI mit AcrPull + Cognitive Services OpenAI User (Q5)
- [ ] 1.9 Modul: Static Web App (Free) (F-UI-07)
- [ ] 1.10 `scripts/up.ps1 -Stage infra`: Voraussetzungen prüfen, Client-IP ermitteln, Bicep deployen, GENESIS-Secret aus `.env` in Key Vault schreiben, Ausgaben in `.env.azure` (lokal, gitignored) (F-ENV-01, F-ENV-04)
- [ ] 1.11 `scripts/down.ps1`: Bestätigung, RG löschen, soft-gelöschten Key Vault + OpenAI-Account purgen, Rest-Prüfung (F-ENV-02, F-ENV-03)
- [ ] 1.12 Budget-Alert auf Subscription-Ebene (einmalig, eigenes Bicep `infra/budget.bicep`) (NF-04)

**Abnahme:** `up -Stage infra` → `down` → `up -Stage infra` läuft zweimal hintereinander fehlerfrei; nach `down` meldet die Rest-Prüfung 0 Ressourcen.

---

## Phase 2 – Datenbankschema

Ziel: Das Zielschema inklusive Berechtigungen steht und ist getestet.

- [ ] 2.1 `001_schemas.sql`: `stg`, `core`, `meta`, `agent` (F-DB-01)
- [ ] 2.2 `002_meta.sql`: `meta.source_table`, `meta.load_log`, `meta.schema_version` (F-ING-04, F-ING-05)
- [ ] 2.3 `003_stg.sql`: Staging-Tabellen 1:1 zur API-Struktur, Spalten `NVARCHAR` (F-ING-02)
- [ ] 2.4 `004_core.sql`: Dimensionen + `fact_care_recipients` + `fact_care_staff` mit PK/FK und Qualitäts-Flags (F-DB-02, F-ING-07)
- [ ] 2.5 `005_agent_views.sql`: `agent.v_care_recipients`, `agent.v_care_staff` + `MS_Description` auf Deutsch (F-DB-03, F-DB-04)
- [ ] 2.6 `006_security.sql`: DB-User für ADF-MI (stg/meta schreiben, EXECUTE auf Prozeduren); `agent_reader` (`WITHOUT LOGIN`, nur SELECT auf `agent`); Backend-MI (nur CONNECT + IMPERSONATE auf `agent_reader`) (NF-02)
- [ ] 2.7 `database/migrate.py` (Entra-Token, Versionstabelle, idempotent) (F-DB-05)
- [ ] 2.8 Seed: Bundesländer (AGS), Pflegegrade 1–5, Versorgungsarten, Einrichtungsarten, `meta.source_table`
- [ ] 2.9 In `up.ps1 -Stage data` einhängen
- [ ] 2.10 Tests: `agent_reader` kann nicht schreiben und nicht auf `core`/`stg`/`meta` zugreifen; Backend-MI kann nur impersonieren (Akzeptanz 3)

**Abnahme:** Auf einer frisch aufgebauten DB laufen die Migrationen durch; die Rechte-Tests sind grün.

---

## Phase 3 – Datenintegration (ADF)

Ziel: Die Daten fließen automatisch und idempotent von der GENESIS-API bis `core`.

- [ ] 3.1 Linked Services: REST (GENESIS, Zugangsdaten aus Key Vault), ADLS Gen2 (MI), Azure SQL (MI), Key Vault (F-ING-01)
- [ ] 3.2 `pl_ingest_raw`: Lookup `meta.source_table` → ForEach → Copy REST → `raw/genesis/<tabelle>/<ladedatum>/` (F-ING-01, F-ING-04)
- [ ] 3.3 `pl_load_staging`: Copy `raw` → `stg.*` (vorher TRUNCATE) (F-ING-02)
- [ ] 3.4 `core.usp_merge_*`: Sonderzeichen → NULL + Flag, Fehlerquote > 5 % → Abbruch, MERGE nach `core` (F-ING-03, F-ING-07)
- [ ] 3.5 `meta.usp_log_start` / `usp_log_end` in allen Pipelines (F-ING-05)
- [ ] 3.6 `pl_master`: ingest → staging → merge, Fehlerpfad mit Log-Eintrag
- [ ] 3.7 ADF-Ressourcen per Bicep aus `adf/` deployen (NF-07)
- [ ] 3.8 `up.ps1 -Stage data`: `pl_master` starten, Status abfragen bis fertig, bei Fehler Log ausgeben (F-ING-06, F-ENV-01)
- [ ] 3.9 Test: zweiter Lauf → identische Zeilenzahl in `core` (Akzeptanz 2)

**Abnahme:** `up -Stage data` endet mit gefüllten `core`-Tabellen und Log-Einträgen; der Idempotenztest besteht.

---

## Phase 4 – KI-Agent (Backend)

Ziel: Der Agent beantwortet Fachfragen korrekt und sicher, zunächst lokal gegen die Azure-Umgebung.

- [ ] 4.1 Projekt-Setup `backend/` (uv, ruff, mypy, pytest), `config.py` mit pydantic-settings (liest `.env` / `.env.azure`)
- [ ] 4.2 `db/`: frische Verbindung pro Abfrage per Entra-Token, `EXECUTE AS USER = 'agent_reader' WITH NO REVERT`, Timeout 15 s, Retry bei DB-Kaltstart (NF-02, F-AG-04)
- [ ] 4.3 `tools/sql_guard.py`: sqlglot (`tsql`), genau ein Statement, nur SELECT/CTE, nur Objekte in `agent`, `TOP 200` erzwingen (F-AG-03, F-AG-04)
- [ ] 4.4 Tools `list_tables`, `describe_table`, `run_sql` inkl. JSON-Schemas (F-AG-02, spec §5.2)
- [ ] 4.5 Systemprompt `agent/prompts/system.md` (F-AG-01, F-AG-07)
- [ ] 4.6 `agent/runner.py`: Tool-Loop, max. 6 Tool-Calls, Fehler zurück ans Modell, SQL + Ergebnisse sammeln (F-AG-05, F-AG-06)
- [ ] 4.7 FastAPI: `POST /api/chat`, `GET /api/health`, Validierung, Verlauf ≤ 10 Nachrichten, Fehlercodes laut spec §5.1 (F-AG-08, F-AG-09)
- [ ] 4.8 Schutz: Rate-Limit pro IP, Tages-Token-Limit, `max_tokens`, CORS aus Konfiguration (NF-03)
- [ ] 4.9 Telemetrie per OpenTelemetry → Application Insights, lokal Konsole (NF-08)
- [ ] 4.10 Unit-Tests: SQL-Guard (Injection-Fälle: `;DROP`, `INSERT`, `EXEC`, `REVERT`, Kommentare, `core.*`, Systemviews), Tool-Loop mit gemocktem LLM, Limits
- [ ] 4.11 Integrationstest Prompt-Injection gegen echte DB (Akzeptanz 4)
- [ ] 4.12 `Dockerfile` (Multi-Stage, Non-Root, ODBC Driver 18)

**Abnahme:** `pytest` ist grün; lokal beantwortet `POST /api/chat` die Beispielfragen mit korrektem SQL.

---

## Phase 5 – Frontend (React)

Ziel: Die Chat-Oberfläche funktioniert lokal gegen das Backend.

- [ ] 5.1 Vite-Projekt (React + TS strict, ESLint, Vitest), API-Client mit Typen laut spec §5.1, Backend-URL über `VITE_API_BASE_URL`
- [ ] 5.2 `ChatWindow`, `MessageBubble`, `InputBar` (F-UI-01)
- [ ] 5.3 `QueryDetails`: ausklappbares SQL + Ergebnistabelle (F-UI-02)
- [ ] 5.4 Beispielfragen-Chips (F-UI-03)
- [ ] 5.5 Lade- und Fehlerzustände inkl. 429/503 (F-UI-04)
- [ ] 5.6 Footer mit Quelle/Lizenz (F-UI-05)
- [ ] 5.7 Responsive, Tastatur, `aria`-Labels (F-UI-06)
- [ ] 5.8 Komponententests für Antwort-, Lade- und Fehlerdarstellung

**Abnahme:** `npm run dev` + lokales Backend: Alle Beispielfragen funktionieren inklusive SQL-Anzeige.

---

## Phase 6 – Deployment in Azure & CI

Ziel: `scripts/up` stellt die komplette App in Azure bereit; die CI prüft jeden Push.

- [ ] 6.1 `up.ps1 -Stage all`: `az acr build` → Container App auf neues Image aktualisieren (Umgebungsvariablen, MI) (F-ENV-01)
- [ ] 6.2 Frontend bauen mit Backend-URL der Container App → `swa deploy` auf Static Web App (F-UI-07)
- [ ] 6.3 CORS des Backends auf die SWA-Domain setzen (NF-03)
- [ ] 6.4 Smoke-Test im Skript: `/api/health` + eine Beispielfrage, danach App-URL ausgeben (F-ENV-01)
- [ ] 6.5 `.github/workflows/ci.yml`: ruff, mypy, pytest (ohne `integration`), Frontend lint/test/build, `az bicep build` (NF-09)
- [ ] 6.6 Kompletter Durchlauf: `up` (all) → App im Browser testen → `down` → Rest-Prüfung (Akzeptanz 1, 7)

**Abnahme:** Aus einem leeren Zustand liefert `up` eine funktionierende App-URL; `down` hinterlässt nichts; die CI ist grün.

---

## Phase 7 – Evaluation

Ziel: Die Antwortqualität ist messbar und erfüllt NF-06.

- [ ] 7.1 `eval/questions.yaml`: ≥ 20 Fragen mit Referenz-SQL und Referenzwert (einfach, Zeitvergleich, Ranking, Anteil, Personal, Folgefrage, nicht beantwortbar)
- [ ] 7.2 `eval/run_eval.py --base-url <url>`: Zahlenvergleich (±0,5 %), Ablehnung bei nicht beantwortbaren Fragen prüfen
- [ ] 7.3 Ergebnis nach `eval/results/<datum>.md`; Prompt/Views verbessern bis ≥ 80 %, sonst Modellwechsel nach NF-11

**Abnahme:** Ein Bericht gegen die Azure-Umgebung weist ≥ 80 % aus (Akzeptanz 5).

---

## Phase 8 – Demo-Sitzung, Dokumentation & Abbau

Ziel: Die Demo ist dauerhaft festgehalten, Azure ist danach leer.

- [ ] 8.1 Drehbuch für das Video in `docs/demo/script.md` (2–4 min: Problem → Frage → Antwort → SQL → Architektur-Blick) (F-DEMO-01)
- [ ] 8.2 Demo-Sitzung: `scripts/up`, Evaluation laufen lassen, Video aufnehmen, Screenshots nach `docs/demo/screenshots/` (F-DEMO-01, F-DEMO-02)
- [ ] 8.3 `scripts/down` ausführen und Rest-Prüfung dokumentieren (Akzeptanz 7)
- [ ] 8.4 `README.md`: Kurzbeschreibung, Video, Screenshots, Architektur, „Selbst ausrollen“ (up/down), Kosten, Lizenzhinweis (F-DEMO-03, Akzeptanz 8)
- [ ] 8.5 `docs/architecture.md`: Datenfluss, Sicherheitskonzept (MI, `agent_reader`, SQL-Guard), Kosten
- [ ] 8.6 Abgleich aller Akzeptanzkriterien aus spec §6

---

## Risiken

| Risiko | Auswirkung | Gegenmaßnahme |
|---|---|---|
| Abbau vergessen | laufende Kosten | Budget-Alert (NF-04); `up` gibt am Ende einen Hinweis auf `down` aus; Container Apps/SQL skalieren im Leerlauf ohnehin herunter |
| Soft-Delete blockiert erneuten Aufbau | `up` schlägt mit Namenskonflikt fehl | Purge in `down` (F-ENV-02); `up` prüft vorab auf soft-gelöschte Ressourcen |
| Modell-Quota in der Region fehlt | Aufbau scheitert | Region/Modell in Phase 0 prüfen; Region und Modell als Parameter |
| GENESIS-API ändert sich oder fällt aus | Laden scheitert | CSV-Fallback `raw/manual/`; Beispieldaten im Repo |
| Modell erzeugt falsches SQL | falsche Zahlen | denormalisierte Views, Spaltenbeschreibungen, Evaluationsset |
| Prompt-Injection | Datenänderung/-abfluss | `agent_reader` + SQL-Guard; nur öffentliche Daten in der DB |
| Kostenmissbrauch während einer Sitzung | OpenAI-Kosten | Rate-Limit, Tages-Token-Limit, Sitzungen kurz halten |
| SQL-Kaltstart (Auto-Pause) | erste Anfrage langsam | Retry im Backend, Hinweis in der UI, Warm-up im Smoke-Test |
