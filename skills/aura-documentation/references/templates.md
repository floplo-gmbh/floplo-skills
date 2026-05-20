# Aura Document Templates

Markdown-Templates für alle Aura-Dokumenttypen. Platzhalter in `{geschweiften_klammern}`. Unsicheres mit `<!-- AURA-TODO: ... -->` markieren.

---

## `docs/aura/README.md`

```markdown
# Documentation — {System Name}

**Aura Version:** 1.0  
**System:** {Eine-Zeile-Beschreibung}

## Navigation

| Bereich | Zweck |
|---------|-------|
| [01-overview](./01-overview/) | Was ist dieses System? |
| [02-architecture](./02-architecture/) | Wie ist es gebaut? |
| [03-integrations](./03-integrations/) | Womit redet das System? |
| [04-product](./04-product/) | Fachliche Komponenten |
| [05-technical](./05-technical/) | Technische Komponenten |
| [06-operations](./06-operations/) | Wie läuft es? |
| [07-development](./07-development/) | Wie arbeite ich daran? |

## Einstieg

Neu hier? Starte mit [01-overview/system-description.md](./01-overview/system-description.md).
```

---

## `01-overview/system-description.md`

```markdown
---
status: draft
aura_version: 1.0
---

# System Description

## Zweck

{Ein bis drei Sätze: Wofür existiert dieses System? Welches Problem löst es?}

## Hauptstakeholder

- {Persona 1}: {Was sie tun}
- {Persona 2}: {Was sie tun}

## Geschäftskontext

{Warum existiert das System? Welcher Geschäftsbereich?}

## Out of Scope

Was dieses System bewusst NICHT tut:

- {Abgrenzung 1}
- {Abgrenzung 2}
```

---

## `01-overview/system-classification.md`

```markdown
# System Classification

## Typ

- **Kategorie:** {Backend Service | Frontend App | Fullstack | Microservice | Monolith | Library | CLI}
- **Deployment:** {Container | Serverless | On-Premise | Hybrid}
- **Kommunikation:** {Sync REST | Async Messaging | GraphQL | gRPC | Mixed}
- **Statefulness:** {Stateful | Stateless}
- **Multi-Tenancy:** {Single-Tenant | Multi-Tenant Shared DB | Multi-Tenant Isolated}

## Position in der Systemlandschaft

{Wie passt dieses System in die größere Architektur ein?}
```

---

## `01-overview/glossary.md`

```markdown
# Glossary — Ubiquitous Language

Diese Datei ist die Single Source of Truth für domänenspezifische Terminologie.
Jeder Fachbegriff, der in anderen Aura-Dokumenten verwendet wird, MUSS hier definiert sein.

## A

### {Begriff}
**Englisch:** {English Term}  
**Code-Repräsentation:** `{ClassName}`

{Definition in ein bis drei Sätzen.}

**Verwendung in:**
- [04-product/...](../04-product/...)
- [02-architecture/data-model/...](../02-architecture/data-model/...)

## B

...
```

---

## `02-architecture/overview.md`

```markdown
# Architecture Overview

## System Context (C4 Level 1)

```mermaid
{System Context Diagram}
```

## Hauptprinzipien

1. {Prinzip 1 — z. B. „Stateless Services"}
2. {Prinzip 2 — z. B. „Event-driven für Audit"}

## Wichtige Entscheidungen

Siehe [decisions/](./decisions/) für ADRs.
```

---

## `02-architecture/data-model.md`

```markdown
# Data Model

## ER-Diagramm

```mermaid
erDiagram
  {Diagramm}
```

## Entities (Index)

| Entity | Schema-Detail | Fachliche Beschreibung |
|--------|---------------|------------------------|
| {Entity1} | [data-model/{entity1}.md](./data-model/{entity1}.md) | [04-product/.../{entity1}.md](../04-product/.../{entity1}.md) |

## Datenbank-Konventionen

- Primary Keys: {z. B. UUIDv7}
- Timestamps: {z. B. created_at, updated_at, deleted_at}
- Soft Deletes: {ja/nein, wo}
```

---

## `02-architecture/data-model/{entity}.md`

```markdown
# Data Model: {Entity Name}

**Fachliche Beschreibung:** [04-product/.../{entity}.md](../../04-product/.../{entity}.md)

## Schema

| Spalte | Typ | Constraint | Beschreibung |
|--------|-----|------------|--------------|
| `id` | `uuid` | PK, NOT NULL | |
| `{column}` | `{type}` | {constraints} | {description} |

## Indizes

- `idx_{entity}_{column}` on `({columns})` — {Zweck}

## Foreign Keys

- `{column}` → `{other_table}.id` ON DELETE {CASCADE|RESTRICT|SET NULL}

## Constraints

- {Check Constraint 1}

## Migrationsverlauf

- {Migration 1 — Erstanlage}
- {Migration 2 — was geändert}
```

---

## `02-architecture/decisions/NNNN-{slug}.md` (ADR)

```markdown
# ADR-{NNNN}: {Titel}

**Status:** {Proposed | Accepted | Deprecated | Superseded by ADR-NNNN}  
**Datum:** {YYYY-MM-DD}  
**Entscheider:** {Personen oder Rollen}

## Kontext

{Welches Problem stand zur Entscheidung? Was war der Druck?}

## Entscheidung

{Was wurde entschieden? Aktiv formuliert: „Wir verwenden X."}

## Alternativen

### Option A: {Name}
- Vorteile: {…}
- Nachteile: {…}

### Option B: {Name}
- Vorteile: {…}
- Nachteile: {…}

## Konsequenzen

**Positiv:**
- {…}

**Negativ:**
- {…}

**Neutral:**
- {…}
```

---

## `03-integrations/{up|down}stream/{system}.md`

```markdown
# Integration: {System Name}

**Richtung:** {Upstream (ruft uns) | Downstream (wir rufen)}  
**Protokoll:** {REST | gRPC | AMQP | Webhook | ...}  
**Owner (extern):** {Team/Kontakt}

## Zweck der Integration

{Warum reden die beiden Systeme miteinander?}

## Endpunkte / Topics

| Pfad/Topic | Methode | Zweck |
|------------|---------|-------|
| {…} | {…} | {…} |

## Authentifizierung

{Wie wird authentifiziert?}

## Fehler-/Retry-Strategie

{Was passiert bei Fehlern?}

## SLAs / Erwartungen

- Latenz: {…}
- Verfügbarkeit: {…}
- Rate Limits: {…}
```

---

## `04-product/{component}/overview.md`

```markdown
# {Component Name} (Fachliche Komponente)

**Technische Implementierung:** {Pfad im Code, z. B. `src/api/Module/{Component}/`}

## Fachlicher Zweck

{Was leistet diese Komponente für die Geschäftsdomäne?}

## Kernkonzepte

- [{Entity 1}](./entities/{entity1}.md)
- [{Entity 2}](./entities/{entity2}.md)

## Workflows

- [{Workflow 1}](./workflows/{workflow1}.md)

## Geschäftsregeln (Übergreifend)

1. {Regel 1}
2. {Regel 2}
```

---

## `04-product/{component}/entities/{entity}.md`

```markdown
# {Entity Name}

**Glossar:** [{Begriff}](../../../01-overview/glossary.md#{anker})  
**Schema:** [02-architecture/data-model/{entity}.md](../../../02-architecture/data-model/{entity}.md)  
**Code:** `{Pfad zur Klasse}`

## Fachliche Bedeutung

{Was repräsentiert diese Entity in der Domäne?}

## Lebenszyklus

{Wie entsteht eine Instanz? Welche Zustände durchläuft sie? Wie endet sie?}

## Invarianten

- {Was muss IMMER gelten?}
- {Was darf NIE eintreten?}

## Geschäftsregeln

1. {Regel}
2. {Regel}

## Beziehungen (fachlich)

- Gehört zu: {Andere Entity}
- Enthält: {Andere Entity}
- Referenziert: {Andere Entity}
```

---

## `05-technical/{concern}.md`

```markdown
# Technical: {Concern Name}

**Status:** {Implemented | Planned | Deprecated}  
**Verwandte ADRs:** [ADR-NNNN]({adr-pfad})

## Zweck

{Welches technische Problem löst diese Komponente?}

## Implementierung

{Wie ist es technisch realisiert? Bibliotheken, Patterns, Konfiguration?}

## Schnittstellen

{Wie nutzen andere Komponenten dies?}

## Konfiguration

{Welche Env-Vars, Config-Files, Secrets?}

## Bekannte Einschränkungen

- {Limitation}
```

---

## `06-operations/deployment.md`

```markdown
# Deployment

## Deployment-Pipeline

{Vom Commit bis Production — die Schritte}

## Umgebungen

| Umgebung | Branch | URL | Zweck |
|----------|--------|-----|-------|
| Dev | {…} | {…} | {…} |
| Staging | {…} | {…} | {…} |
| Prod | {…} | {…} | {…} |

## Rollback-Strategie

{Wie wird ein fehlerhaftes Deployment zurückgenommen?}

## Database Migrations

{Wann laufen Migrations? Manuell oder automatisch?}
```

---

## `07-development/setup.md`

```markdown
# Local Setup

## Voraussetzungen

- {Tool 1, Version}
- {Tool 2, Version}

## Erste Schritte

```bash
{Schritt-für-Schritt-Commands}
```

## Verifikation

Nach dem Setup sollte folgendes funktionieren:

- `{command}` → {erwarteter Output}
```