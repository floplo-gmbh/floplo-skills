# Aura Specification

**Version:** 1.0  
**Status:** Draft

Diese Datei definiert die formale Struktur des Aura-Dokumentationsstandards.

## Top-Level-Struktur

Alle Aura-Dokumentation lebt unter `docs/aura/`. Sieben Top-Level-Ordner mit Nummern-Präfixen:

```
docs/aura/
├── README.md                  [Pflicht]
├── 01-overview/              [Pflicht]
├── 02-architecture/          [Pflicht]
├── 03-integrations/          [Pflicht falls externe Abhängigkeiten existieren]
├── 04-product/               [Pflicht für domänen-getragene Systeme]
├── 05-technical/             [Pflicht]
├── 06-operations/            [Pflicht für betriebene Systeme]
└── 07-development/           [Pflicht]
```

Nummern sind **verbindlich**. Sie kodieren Lese-Reihenfolge für Menschen und Agenten.

---

## `docs/aura/README.md` [Pflicht]

Navigationskarte. Inhalt:

- Aura-Version
- Eine-Zeile-Beschreibung des Systems
- Verlinkte Übersicht aller sieben Bereiche mit einem Satz Zweck
- Hinweis auf `01-overview/system-description.md` für Vollbeschreibung

---

## 01-overview/ [Pflicht]

**Zweck:** „Was ist dieses System?" — Einstiegs-Wissen.

| Datei | Status | Inhalt |
|-------|--------|--------|
| `system-description.md` | Pflicht | Zweck, Stakeholder, Geschäftskontext, Out-of-Scope |
| `system-classification.md` | Pflicht | Backend / Frontend / Microservice / Monolith / Library; Sync/Async; mehr |
| `glossary.md` | Pflicht | Domänen-Terminologie (Ubiquitous Language) |
| `conventions.md` | Pflicht | Sprache, Naming, Datum, Zahlen, Währung, Zeitzone |

---

## 02-architecture/ [Pflicht]

**Zweck:** „Wie ist es gebaut?" — technische Wahrheit.

| Pfad | Status | Inhalt |
|------|--------|--------|
| `overview.md` | Pflicht | Big Picture (C4 Level 1: System Context) |
| `components.md` | Pflicht | Container/Komponenten-Sicht (C4 Level 2) |
| `data-model.md` | Pflicht | ER-Diagramm + Index aller Detail-Schemas |
| `data-model/` | Optional | Detail-Schema pro Entity |
| `data-model/<entity>.md` | Optional | Tabelle, Spalten, Indizes, FKs, Constraints |
| `decisions/` | Pflicht (Ordner) | ADRs |
| `decisions/README.md` | Pflicht | Index aller ADRs |
| `decisions/NNNN-<slug>.md` | n×Optional | Eine Entscheidung pro Datei |
| `diagrams/` | Optional | Quelldateien (Mermaid, PlantUML, draw.io) |

---

## 03-integrations/ [Pflicht falls externe Abhängigkeiten existieren]

**Zweck:** „Womit redet das System?"

| Pfad | Status | Inhalt |
|------|--------|--------|
| `README.md` | Pflicht | Übersicht aller externen Abhängigkeiten |
| `upstream/` | Optional | Systeme, die uns aufrufen |
| `upstream/<system>.md` | n×Optional | Pro Caller eine Datei |
| `downstream/` | Optional | Systeme, die wir aufrufen |
| `downstream/<system>.md` | n×Optional | Pro Callee eine Datei |
| `infrastructure/` | Optional | DB, Cache, Queue, Object Storage |
| `infrastructure/<service>.md` | n×Optional | Pro Infrastruktur-Komponente eine Datei |

---

## 04-product/ [Pflicht für domänen-getragene Systeme]

**Zweck:** Fachliche Komponenten — Domain-Wissen.

| Pfad | Status | Inhalt |
|------|--------|--------|
| `README.md` | Pflicht | Index aller Domain-Komponenten mit Status |
| `<component>/overview.md` | Pflicht je Komponente | Fachliche Beschreibung |
| `<component>/entities/<entity>.md` | n×Optional | Fachliche Entity-Beschreibung |
| `<component>/workflows/<workflow>.md` | n×Optional | Geschäftsprozess-Beschreibung |

**Regel:** Jede Entity-Datei verlinkt auf das technische Schema in `02-architecture/data-model/`.

---

## 05-technical/ [Pflicht]

**Zweck:** Technische Komponenten — Cross-Cutting Concerns.

| Pfad | Status | Inhalt |
|------|--------|--------|
| `README.md` | Pflicht | Index technischer Komponenten |
| `<concern>.md` | n×Optional | Eine Datei je Cross-Cutting Concern |

Typische Concerns: `authentication.md`, `authorization.md`, `audit-logging.md`, `file-storage.md`, `event-bus.md`, `caching.md`, `i18n.md`.

**Abgrenzung zu `04-product/`:** Die *Implementierung* von Cross-Cutting Concerns gehört hierher. Die *Geschäftsregeln* dahinter gehören in `04-product/`.

Beispiel: `05-technical/authentication.md` beschreibt JWT-Mechanik. `04-product/access-control/` beschreibt Rollen und Berechtigungen aus Domänensicht.

---

## 06-operations/ [Pflicht für betriebene Systeme]

**Zweck:** „Wie läuft es?"

| Pfad | Status | Inhalt |
|------|--------|--------|
| `deployment.md` | Pflicht | Wie wird deployed |
| `environments.md` | Pflicht | Dev / Staging / Prod Unterschiede |
| `observability.md` | Pflicht | Logging, Metriken, Tracing |
| `runbooks/` | Optional | Operative Anleitungen |
| `runbooks/<incident>.md` | n×Optional | Was tun bei Problem X |

---

## 07-development/ [Pflicht]

**Zweck:** „Wie arbeite ich daran?"

| Pfad | Status | Inhalt |
|------|--------|--------|
| `setup.md` | Pflicht | Lokales Setup |
| `workflows.md` | Pflicht | Git-Flow, Branch-Naming, Reviews |
| `testing.md` | Pflicht | Test-Strategie, Test-Buckets |
| `quality-gates.md` | Pflicht | QA-Befehle, Linting, Coverage |

---

## Übergreifende Regeln

### Link-Konventionen

- Cross-Links zwischen Bereichen: **immer relative Pfade**, nie absolute
- Bidirektionale Links zwischen `04-product/` und `02-architecture/data-model/`: **Pflicht**
- Jeder Fachbegriff bei Erstverwendung in einem Dokument: Link auf `01-overview/glossary.md`

### Status-Marker

Dokumente können einen Status im Frontmatter führen:

```yaml
---
status: draft | review | stable | deprecated
aura_version: 1.0
last_reviewed: 2026-05-16
---
```

### TODO-Marker

Unvollständige Inhalte werden mit HTML-Kommentaren markiert:

```markdown
<!-- AURA-TODO: Welche Retry-Strategie bei 5xx vom Downstream? -->
```

Der Aura-Skill scannt diese Marker in der Review-Phase.

### Sprachkonvention

- Eine Hauptsprache pro Aura-Instanz, im `conventions.md` festgelegt
- Technische Begriffe dürfen englisch bleiben, auch wenn Hauptsprache Deutsch ist
- Dateinamen immer englisch und `kebab-case`

### ADR-Naming

`NNNN-kurzer-slug.md` mit vier Stellen Nummer, beginnend bei `0001`.

### Diagramme

- Vorzugsweise Mermaid (im Markdown direkt einbettbar)
- PlantUML akzeptabel
- Pixel-Bilder (.png, .svg) nur als zusätzliche Renderings, Quelle muss textbasiert sein