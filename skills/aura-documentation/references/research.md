# Aura Research Protocol

Dieses Dokument definiert, **wie Subagents parallel das Repository erforschen** und Aura-Dokumente entwerfen, bevor der User mit gezielten Fragen konfrontiert wird.

Das Ziel: **Maximale Pre-Fill-Quote**. Wenn der Skill 70 % der Doku selbst entwerfen kann, muss der User nur 30 % beantworten.

---

## Prinzipien

1. **Code ist Wahrheit für Technik.** Was im Code steht, kann ein Subagent zuverlässig ermitteln.
2. **Code ist Spur für Domäne.** Klassennamen, Tabellen, Endpoints geben Hinweise auf Domain-Begriffe — aber die *Bedeutung* muss der User bestätigen.
3. **Jeder Subagent erstellt Output mit Konfidenz-Markern.** `// confidence: high` aus Code abgeleitet, `// confidence: inferred` aus Pattern erschlossen, `<!-- AURA-TODO: ... -->` für Lücken.
4. **Parallel, nicht seriell.** Subagents laufen gleichzeitig auf disjunkten Bereichen.
5. **Keine Halluzination bei Konflikt.** Wenn zwei Quellen widersprechen, AURA-TODO setzen.

---

## Subagent-Aufgaben

Der Skill startet 4–6 parallele Subagents, je nach Repo-Inhalt. Jeder hat einen **klar definierten Output-Bereich** in `docs/aura/`.

### Subagent A — Architecture Research

**Verantwortlich für:** `02-architecture/overview.md`, `02-architecture/components.md`

**Quellen scannen:**
- Build-Configs: `package.json`, `composer.json`, `pyproject.toml`, `pom.xml`, `Cargo.toml`
- Framework-Konfigs: `nuxt.config.ts`, `next.config.js`, `symfony.lock`, `config/*`
- Verzeichnisstruktur des Source-Codes
- `Dockerfile`, `docker-compose.yml` für Container-Sicht
- README-Dateien auf allen Ebenen

**Kann automatisch ableiten:**
- Tech-Stack mit Versionen
- Container/Service-Aufteilung
- Build- und Bundle-Tools
- Statische vs. dynamische Architektur

**Muss markieren (AURA-TODO):**
- Warum diese Tech-Wahl? (→ ADR-Material)
- Welche Architektur-Prinzipien gelten? (Stateless? Event-driven? Layered?)
- Geplante vs. aktuelle Architektur

---

### Subagent B — Data Model Research

**Verantwortlich für:** `02-architecture/data-model.md`, `02-architecture/data-model/*.md`

**Quellen scannen:**
- Migration-Dateien (Doctrine, Prisma, Alembic, Knex, Flyway)
- ORM-Entity-Klassen mit Annotations/Attributes
- SQL-Schemas, falls direkt vorhanden
- TypeScript/Pydantic-Typen für Schema-relevante Strukturen

**Kann automatisch ableiten:**
- Tabellenstruktur mit Spalten, Typen, NULL-Constraints
- Foreign Keys und Beziehungen
- Indizes
- ER-Diagramm (Mermaid) für die Top-Entities
- Migrations-Historie

**Muss markieren (AURA-TODO):**
- Fachliche Bedeutung jeder Entity
- Welche Invarianten/Geschäftsregeln gelten?
- Welche Entity ist der Aggregat-Root?
- Soft-Delete-Strategie (existiert eine `deleted_at` Spalte = ja, aber semantik klären)

---

### Subagent C — Integrations Research

**Verantwortlich für:** `03-integrations/README.md` und Unterdateien

**Quellen scannen:**
- HTTP-Clients im Code (`fetch`, `axios`, `HttpClient`, `Guzzle`)
- SDK-Imports (`@aws-sdk`, `stripe`, `openai`, ...)
- Env-Variablen für externe URLs (`*_URL`, `*_API_KEY`, `*_ENDPOINT`)
- Webhook-Endpoints im eigenen Routing
- Message-Queue-Konfigs (RabbitMQ, Kafka, SQS, Mercure)
- OAuth/SSO-Konfigs

**Kann automatisch ableiten:**
- Downstream-Liste (wen rufen wir auf)
- Upstream-Liste (wer ruft uns auf, falls Webhook-Empfänger erkennbar)
- Infrastruktur-Komponenten (DB, Cache, Queue, Storage)
- Verwendete Protokolle und Auth-Methoden

**Muss markieren (AURA-TODO):**
- Retry-/Fallback-Strategie pro Integration
- SLAs und Rate Limits
- Owner-Kontakte beim externen System
- Geschäftliche Bedeutung der Integration

---

### Subagent D — Technical Components Research

**Verantwortlich für:** `05-technical/README.md` und Unterdateien

**Quellen scannen:**
- Auth-/Security-Module im Code
- Middleware-Definitionen
- Logging-Konfigurationen
- Caching-Setup
- Audit-/Event-Sourcing-Patterns
- i18n-Setup
- Feature-Flag-Systeme

**Kann automatisch ableiten:**
- Welche Cross-Cutting Concerns existieren
- Eingesetzte Bibliotheken
- Konfigurationsmechanismen

**Muss markieren (AURA-TODO):**
- Warum dieser Concern auf diese Art? (Custom vs. Library)
- Bekannte Einschränkungen
- Verwandte ADRs

---

### Subagent E — Operations Research

**Verantwortlich für:** `06-operations/deployment.md`, `06-operations/environments.md`, `06-operations/observability.md`

**Quellen scannen:**
- `.github/workflows/`, `.gitlab-ci.yml`, `Jenkinsfile`, `azure-pipelines.yml`
- `Dockerfile`, `docker-compose.yml`, Helm Charts, Kubernetes Manifests
- Deployment-Skripte
- Logging-Setup (Pino, Winston, Monolog, structlog)
- Metriken-Setup (Prometheus, OpenTelemetry, Datadog)
- Health-Check-Endpoints

**Kann automatisch ableiten:**
- CI/CD-Pipeline-Schritte
- Anzahl und Namen der Umgebungen
- Deployment-Trigger (auto vs. manuell)
- Logging-Format und -Ziele
- Vorhandene Health-Checks

**Muss markieren (AURA-TODO):**
- Rollback-Strategie
- Alerting-Regeln
- Runbooks für bekannte Incidents
- SLOs/SLAs

---

### Subagent F — Development Research

**Verantwortlich für:** `07-development/setup.md`, `07-development/testing.md`, `07-development/quality-gates.md`

**Quellen scannen:**
- README, CONTRIBUTING
- `package.json` scripts, `composer.json` scripts, `Makefile`
- Linter-Configs (ESLint, Prettier, PHPStan, Ruff, Black)
- Test-Configs (Jest, Vitest, PHPUnit, Pytest)
- Dev-Container-Setup (`.devcontainer/`)
- `.editorconfig`, `.nvmrc`, `.tool-versions`

**Kann automatisch ableiten:**
- Setup-Schritte
- QA-Befehle
- Test-Buckets aus Verzeichnisstruktur (`unit/`, `integration/`, `e2e/`)
- Coverage-Schwellen aus Configs
- Tooling-Versionen

**Muss markieren (AURA-TODO):**
- Git-Workflow (Trunk vs. Git-Flow vs. GitHub-Flow)
- Review-Konventionen
- Pflicht-Reviewer

---

## Was nur der User beantworten kann (kein Subagent)

Diese Bereiche werden **nicht** vorab gefüllt — sie erfordern menschlichen Input:

- **`01-overview/system-description.md`** — Geschäftszweck, Stakeholder, Out-of-Scope
- **`01-overview/system-classification.md`** — Multi-Tenancy, geplante Skalierung
- **`01-overview/glossary.md`** — Fachliche Bedeutung von Begriffen (Subagent kann Begriffe nur *vorschlagen*, nicht *definieren*)
- **`04-product/`** — Domäne (Subagent kann nur die Komponenten-Struktur aus dem Code als Vermutung anlegen)
- **ADR-Begründungen** — Subagent erkennt die Entscheidung, nicht das Warum
- **Runbooks** — Erfahrungswissen
- **Geschäftsregeln und Invarianten**

---

## Konfidenz-Marker im Output

Jeder Subagent annotiert seine Outputs:

```markdown
<!-- confidence: high — abgeleitet aus migration 2024_03_15_create_journal_entries -->
| `id` | `uuid` | PK, NOT NULL | Primary Key |

<!-- confidence: inferred — aus Tabellenname und Beziehungen vermutet -->
**Aggregat-Root:** Vermutlich `JournalEntry`, da andere Tabellen darauf referenzieren

<!-- AURA-TODO: Warum wurde UUID statt BIGSERIAL gewählt? -->
```

Drei Stufen:

| Marker | Bedeutung | Aktion |
|--------|-----------|--------|
| `confidence: high` | Direkt aus Code/Config ableitbar | Bleibt im Final-Draft |
| `confidence: inferred` | Aus Pattern erschlossen, plausibel | User bestätigt in Targeted Interview |
| `AURA-TODO` | Lücke, nicht ableitbar | Wird im Interview gezielt gefragt |

---

## Synthese-Phase

Nachdem alle Subagents fertig sind, führt der Skill die Outputs zusammen:

1. **Cross-Reference-Check:** Verlinkungen zwischen `04-product/` (vom User) und `02-architecture/data-model/` (vom Subagent) vorbereiten.
2. **Konsistenz-Check:** Widerspricht sich etwas? (z. B. Subagent A sagt "Microservice", Subagent C findet nur eine DB → klären)
3. **TODO-Liste konsolidieren:** Alle `AURA-TODO`-Marker in eine priorisierte Liste extrahieren.
4. **Gap-Report für den User:** Ein einzelnes Dokument mit allen offenen Fragen, gruppiert nach Phase.

Erst dann startet das **Targeted Interview** — und es ist deutlich kürzer als ein Cold-Start-Interview.