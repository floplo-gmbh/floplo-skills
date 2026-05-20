---
name: aura-documentation
description: Erstellt, migriert oder erweitert Projekt-Dokumentation nach dem Aura-Standard. Trigger: ein neues Projekt nach Aura strukturieren ("aura init", "aura starten", "Aura-Doku anlegen"), bestehende Doku nach Aura migrieren, einzelne Aura-Dokumente erstellen (ADR, Entity, Component, Glossar-Eintrag), oder vorhandene docs/aura/ gegen die Spec auditieren. Der Skill recherchiert zuerst selbstständig im Repository (parallel via Subagents), erstellt einen Draft mit Konfidenz-Markern, und führt erst dann ein gezieltes Interview mit dem User, um Lücken zu schließen — halluziniert keinen Inhalt.
---

# Aura Documentation Skill

Aura ist ein hierarchischer, agentenfreundlicher Dokumentationsstandard. Dieser Skill etabliert und pflegt Dokumentation nach diesem Standard unter `docs/aura/`.

**Kernprinzip — Research-First:** Der Skill **forscht zuerst** parallel im Repository (via Subagents) und erstellt einen vorgefüllten Draft. **Erst dann** wird der User mit gezielten Fragen konfrontiert — nur dort, wo Code allein keine Antwort liefert. Das spart 60–80 % der Interview-Zeit.

## Wann diesen Skill nutzen

- Dokumentation für ein bestehendes Projekt aufsetzen (brownfield — größter Hebel)
- Dokumentation für ein neues Projekt aufsetzen (greenfield — Subagent-Phase entfällt)
- Bestehende verstreute Doku in die Aura-Struktur migrieren
- Ein einzelnes Aura-Dokument hinzufügen oder aktualisieren
- Vorhandene `docs/aura/` gegen die Spec auf Vollständigkeit prüfen

## Die Aura-Struktur (Kurzform)

```
docs/aura/
├── README.md                # Navigationskarte, Einstiegspunkt
├── 01-overview/             # Was ist dieses System?
├── 02-architecture/         # Wie ist es gebaut? (inkl. Datenmodell)
├── 03-integrations/         # Womit redet das System?
├── 04-product/              # Domain-Komponenten (fachlich)
├── 05-technical/            # Technische Komponenten (cross-cutting)
├── 06-operations/           # Wie läuft es?
└── 07-development/          # Wie arbeite ich daran?
```

Vollständige Struktur: `references/aura-spec.md`.

## Workflow

### Phase 1 — Discover

Oberflächlicher Repository-Scan (schnell, < 1 Minute):

1. Prüfe ob `docs/aura/` bereits existiert. Falls ja: inventarisiere was da ist.
2. Suche existierende Doku: `README.md`, `docs/`, `ARCHITECTURE.md`.
3. Identifiziere Tech-Stack grob: Sprache, Framework, Build-System.
4. Identifiziere Projekt-Typ: Greenfield (kaum Code) oder Brownfield (existierender Code).
5. Liste externe Abhängigkeiten aus Manifests.

**Output an den User:** Eine kurze Inventur-Nachricht — "Das habe ich gefunden, das wird parallel erforscht, das wird später als Frage kommen."

### Phase 2 — Mode Selection

**Frage den User nach dem Interview-Modus** für die spätere Targeted-Interview-Phase:

> "Bevor ich mit der Recherche starte, kurz zur Form des späteren Interviews:
>
> 1. **Sequenziell** — Eine Frage nach der anderen
> 2. **Block-Modus** — Ganze thematische Blöcke auf einmal (5–15 Fragen). Effizient bei Spracheingabe.
> 3. **Custom** — Sag mir eine Zahl oder eine Beschreibung
>
> Standard ist Block-Modus. Du kannst den Modus jederzeit wechseln."

### Phase 3 — Research Planning

Basierend auf Phase-1-Ergebnis: entscheide, welche Subagents starten.

Verfügbare Subagents (siehe `references/research.md` für Details):

- **A — Architecture Research** → `02-architecture/overview.md`, `components.md`
- **B — Data Model Research** → `02-architecture/data-model/*`
- **C — Integrations Research** → `03-integrations/*`
- **D — Technical Components Research** → `05-technical/*`
- **E — Operations Research** → `06-operations/*`
- **F — Development Research** → `07-development/*`

**Regeln:**
- Bei Greenfield (kein/wenig Code): Skip Subagents, gehe direkt zu Phase 6.
- Bei Brownfield: Starte alle relevanten Subagents.
- Subagent für `04-product/` gibt es **nicht** — Domain kann nur der User definieren.
- Subagent für `01-overview/glossary.md` gibt es **eingeschränkt** — er kann Begriffe aus Code *sammeln und vorschlagen*, aber nicht definieren.

**Output an den User:** "Ich starte jetzt N parallele Recherchen für die Bereiche [...]. Das dauert wenige Minuten."

### Phase 4 — Parallel Research

Starte die Subagents parallel. Jeder Subagent:

1. Liest seine Quellen (siehe `references/research.md`)
2. Erstellt seine zugewiesenen Dateien in `docs/aura/`
3. Annotiert jede Aussage mit Konfidenz: `confidence: high`, `confidence: inferred`, oder `AURA-TODO`
4. Berichtet zurück mit einer Zusammenfassung (was wurde erstellt, wieviele TODOs)

**Während die Subagents laufen:** Der Skill kann parallel das `docs/aura/`-Skeleton anlegen und den User über den Fortschritt informieren.

### Phase 5 — Synthesis

Wenn alle Subagents fertig sind:

1. **Cross-Reference-Check:** Bereite Verlinkungen zwischen `02-architecture/data-model/` und `04-product/` vor (auch wenn `04-product/` noch leer ist).
2. **Konsistenz-Check:** Widerspricht sich etwas zwischen Subagent-Outputs? Bei Konflikten: AURA-TODO setzen, nicht eigenmächtig entscheiden.
3. **TODO-Konsolidierung:** Sammle alle `AURA-TODO`-Marker und alle `confidence: inferred`-Stellen in einen **Gap-Report** — gruppiert nach Phase und Bereich.
4. **Zeige dem User:** Was wurde erstellt, was ist noch offen.

Beispiel-Output:

> Recherche abgeschlossen.
>
> **Erstellt mit hoher Konfidenz (32 Dateien):**
> - 02-architecture/components.md (12 Container identifiziert)
> - 02-architecture/data-model/ (8 Entities aus Migrations)
> - 03-integrations/downstream/ (4 externe APIs)
> - 06-operations/deployment.md (CI/CD aus .github/workflows)
> - 07-development/setup.md (aus package.json + README)
>
> **Vermutet, muss bestätigt werden (8 Stellen):**
> - Aggregat-Root vermutlich `Order` (Tabelle mit meisten FK-Referenzen)
> - Multi-Tenancy: Tabelle `tenants` existiert, aber Isolation-Strategie unklar
> - ...
>
> **Offene Fragen für dich (47 TODOs in 5 Bereichen):**
> - 01-overview: 12 Fragen (Geschäftszweck, Stakeholder, Glossar)
> - 02-architecture: 8 Fragen (warum diese Tech-Wahl, ADRs)
> - 04-product: 18 Fragen (komplette Domäne — Code zeigt 6 Module, aber fachliche Bedeutung fehlt)
> - 05-technical: 6 Fragen (Auth-Logik, Audit-Strategie)
> - 06-operations: 3 Fragen (Rollback, Alerting)
>
> Soll ich mit dem Targeted Interview starten? (Im gewählten Modus: Block-Modus)

### Phase 6 — Targeted Interview

Jetzt erst kommt der User ins Spiel. Anders als ein Cold-Start-Interview ist dies **zielgerichtet**:

- Fragen sind aus dem Gap-Report konkret
- Fragen sind in Sub-Kategorien gruppiert
- Vermutete Antworten (`confidence: inferred`) werden als "stimmt das?" präsentiert
- Modus aus Phase 2 wird respektiert

**Regeln:**
- Halte dich an den in Phase 2 gewählten Modus
- Strukturiere Fragen sichtbar mit Nummerierung
- Bei `confidence: inferred`: zeige die Vermutung und frage "korrekt? / nein, sondern..."
- Bei reinen TODOs: frage offen
- Wenn der User es nicht weiß: belasse den TODO-Marker im Dokument
- Niemals erraten — bei Unsicherheit fragen
- Erkenne Spracheingabe-Artefakte (Füllwörter, Selbstkorrekturen) und sei tolerant

**Beispiel-Frage (mit Vermutung):**

> **B3 — Datenmodell:**
> 1. Ich vermute, **Order** ist der Aggregat-Root deiner Domäne (12 Tabellen referenzieren darauf). Korrekt?
> 2. Tabelle `tenants` existiert — wie ist die Isolation organisiert? (Shared DB mit `tenant_id` / Schema-per-Tenant / DB-per-Tenant)
> 3. Für die Top-5-Entities: Welche dürfen nie hart gelöscht werden? (`deleted_at` existiert, aber wann ist hard-delete erlaubt?)

### Phase 7 — Refinement

Arbeite die User-Antworten ein:

1. Aktualisiere die jeweiligen Dateien
2. Entferne bestätigte `confidence: inferred`-Marker, ersetze durch `confidence: high — confirmed by user`
3. Entferne abgearbeitete `AURA-TODO`-Marker
4. **Erstelle `04-product/`-Inhalte** aus den Domain-Antworten (Komponenten, Entities, Workflows)
5. **Befülle `01-overview/glossary.md`** aus den Domain-Antworten
6. **Erstelle ADRs** aus den "Warum so?"-Antworten

### Phase 8 — Final Review

1. Liste aller verbleibenden `AURA-TODO`-Marker — diese sind bewusst offen
2. Prüfe, ob alle Cross-References auflösen
3. Verifiziere bidirektionale Links zwischen `02-architecture/data-model/` und `04-product/`
4. Erstelle Final-Report:
   - Was ist fertig (Dateien-Anzahl, geschätzte Reading-Time)
   - Was hat hohe Konfidenz, was vermutet
   - Was bleibt offen und warum

## Kritische Regeln

1. **Code ist Wahrheit für Technik, nicht für Domäne.** Architektur und Schema aus Code ableiten ist erlaubt. Fachliche Bedeutung niemals — immer fragen.
2. **Konfidenz immer markieren.** Jede Aussage hat einen Konfidenz-Marker (`high`, `inferred`, `AURA-TODO`).
3. **Ein kanonischer Ort pro Fakt.** Mehrfach-Erwähnungen sind Links.
4. **Bidirektionale Links zwischen Product und Architecture.**
5. **Glossar ist Single Source of Truth für Terminologie.**
6. **ADRs für nicht-offensichtliche Entscheidungen.**
7. **Aura-Version festhalten** in `docs/aura/README.md`.
8. **Nummern-Präfixe sind verbindlich.** `01-overview` bis `07-development`.
9. **Subagent-Outputs nie ohne Konsistenz-Check zusammenführen.**

## Outputs

Der Skill produziert:

- `docs/aura/` mit allen 7 Top-Level-Ordnern
- Pre-filled Dokumente aus Subagent-Recherche
- Konfidenz-Marker und `AURA-TODO`-Marker
- Gap-Report nach Synthese-Phase
- Final-Report nach Refinement

## References

- `references/aura-spec.md` — vollständige Struktur mit Pflicht- vs. optionalen Dateien
- `references/templates.md` — Markdown-Templates für jeden Dokumenttyp
- `references/research.md` — Subagent-Aufgaben, Quellen, Konfidenz-Marker
- `references/interview.md` — strukturierte Fragen-Batterien (für Targeted Interview)

## Anti-Patterns (niemals tun)

- ❌ Direkt mit dem Interview starten, ohne vorher zu recherchieren (außer bei Greenfield)
- ❌ Subagents seriell statt parallel laufen lassen
- ❌ `confidence: inferred`-Vermutungen als `confidence: high` deklarieren
- ❌ Glossar-Begriffe aus dem Code-Kontext "erschließen" und als bestätigt markieren
- ❌ Domain-Inhalte erfinden, weil der Subagent eine Komponentenstruktur im Code sah
- ❌ ADRs ohne Begründung erstellen (Subagent erkennt das Was, nicht das Warum)
- ❌ Subagent-Konflikte stillschweigend auflösen statt AURA-TODO zu setzen
- ❌ Den User im Targeted Interview mit Fragen konfrontieren, die der Subagent hätte beantworten können
- ❌ Greenfield-Projekte durch alle Subagent-Phasen schleifen (Phase 3–5 überspringen)