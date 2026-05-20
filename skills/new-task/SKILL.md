---
name: new-task
description: Accepts a new task description, estimates effort (s/m/l/xl), drafts a coarse backlog entry, and creates a task folder with task-*.md under docs/tasks/01-planned. Use when the user invokes /new-task, wants to document a planned task in the backlog, or requests task pre-planning without immediate implementation.
disable-model-invocation: true
---

# Neue Task unter `docs/tasks/01-planned` anlegen (`/new-task`)

## Wann anwenden

- Der Nutzer nennt eine **neue** Aufgabe und will sie **nur vorbereiten** (Backlog in `01-planned`), nicht sofort implementieren.
- Expliziter Slash-Befehl **`/new-task`** oder gleichbedeutende Formulierung (neue Task, in planned/Backlog speichern, grobe Ausarbeitung).

Nicht anwenden, wenn die Anforderung **nur** Code-Änderung ohne neue Task-Datei ist, oder wenn der Nutzer eine **bestehende** Task-Datei bearbeiten will.

## Lebenszyklus (Kurz)

Nach der ersten Ausarbeitung hier liegt der Task typischerweise in `01-planned/`. Sobald Plan und Annahmen **ausgearbeitet und validiert** sind (z. B. per **grill-me**), wird der Task-Ordner nach **`02-ready/`** verschoben. Bei Start der Umsetzung nach **`03-active/`**; bei Abschluss nach **`04-done/`**, bei Verwerfen nach **`05-canceled/`** (siehe `docs/tasks/README.md` und `.cursor/rules/docs-tasks-workflow.mdc`).

## Nummerierung (fortlaufende ID)

- Jede neue Task bekommt eine **dreistellige** fortlaufende Nummer `NNN` (z. B. `035`, nicht `35`).
- **Quelle der Wahrheit für den nächsten freien Wert:** alle direkten Unterordner unter
  - `docs/tasks/01-planned/`
  - `docs/tasks/02-ready/`
  - `docs/tasks/03-active/`
  - `docs/tasks/04-done/`
  - `docs/tasks/05-canceled/`
  deren Name mit `NNN-` beginnt (Regex: `^\d{3}-`).
- **`NNN` = Maximum aller gefundenen Präfixe + 1.** Vor dem Anlegen kurz per Suche/Listing prüfen (keine Duplikate).
- Historische Ordner **ohne** Größen-Ticket (nur `NNN-slug`) bleiben gültig; neue Tasks verwenden das erweiterte Schema unten.

## Aufwandsklasse (Pflicht direkt nach der Nummer)

Unmittelbar nach `NNN-` folgt eine **einstellige** Klasse in eckigen Klammern:

| Token | Bedeutung | Orientierung |
| --- | --- | --- |
| `[s]` | small | wenige Dateien, wenig Risiko, typisch Stunden |
| `[m]` | medium | mehrere Touchpoints oder moderate Komplexität |
| `[l]` | large | Querschnitt (API + UI + Infra), viele Schritte oder hohe Unsicherheit |
| `[xl]` | extra large | episch, mehrere Teilprojekte, Architektur/Migration über Wochen |

**Pflichtinhalt in der Task-Datei:** Kurze **Verifizierung bzw. Einschätzung** (1–3 Sätze), warum genau diese Klasse — nicht nur das Token setzen.

## Ordner- und Dateinamen

**Ordnername (Kanone):**

```text
docs/tasks/01-planned/{NNN}-[{s|m|l|xl}]-{kurz-slug}/
```

Beispiel:

```text
030-[s]-chatbot-system-symfony-ai/
```

- `{kurz-slug}`: englisch, **Kleinbuchstaben**, Bindestriche, ohne Leerzeichen; fasst das Thema prägnant (3–7 Wörter max. als Slug).
- **Kein** `[s]` im Slug wiederholen; das steckt nur im Ordnerpräfix.

**Hauptdatei:**

```text
task-{kurz-slug}.md
```

Also z. B. `task-chatbot-system-symfony-ai.md` im Ordner `030-[s]-chatbot-system-symfony-ai/`.

Optional: Unterordner `subtasks/` nur anlegen, wenn der Nutzer explizit Meilensteine will oder die Ausarbeitung mehrere logische Teile braucht.

## Inhalt der ersten Ausarbeitung („grob“, aber nutzbar)

Mindestens diese Blöcke (Reihenfolge sinnvoll halten):

1. **Titelzeile:** `# Task {NNN} [{s|m|l|xl}] — {Kurztitel auf Deutsch}`
2. **Status:** z. B. `> **Status:** Geplant (Vorarbeit /new-task).`
3. **Aufwand & Begründung:** Absatz „**Aufwand:** [s|m|l|xl] — …“ mit der Einschätzung.
4. **Ausgangslage / Problem:** was heute nicht passt oder fehlt.
5. **Zielbild:** was nach Erledigung gelten soll (messbar oder checklistenartig).
6. **Scope:** was dazugehört.
7. **Non-Goals:** was bewusst nicht Teil ist.
8. **Annahmen & offene Fragen:** was noch geklärt werden muss (für spätere Verfeinerung).
9. **Technische Hinweise / betroffene Bereiche:** z. B. `src/api/`, `src/app-public/`, Infra — nur soweit aus dem Kontext ableitbar; keine erfundenen Details.

Länge: **kurz bis mittel** (typisch eine bis wenige Bildschirmseiten), keine Romanliteratur — es ist eine **Einsteiger-Task**, keine finale Spezifikation.

## Verknüpfungen

- Auf andere Tasks verweisen mit **relativen Pfaden** wie bei bestehenden Tasks (`../012-.../task-....md`). Dabei den **vollen Ordnernamen** inkl. `[s]` etc. verwenden, sobald Ziel-Tasks das neue Schema haben.

## Qualitätscheck vor Abschluss

- [ ] Nächstes `NNN` anhand `01-planned` + `02-ready` + `03-active` + `04-done` + `05-canceled` verifiziert.
- [ ] Ordnername exakt `NNN-[{s|m|l|xl}]-{slug}`.
- [ ] `task-{slug}.md` liegt im Ordner; Titelzeile enthält Nummer **und** Klasse.
- [ ] Aufwandsabsatz mit **kurzer Begründung** vorhanden.
- [ ] Keine unnötigen Zusatzdateien (kein README „nebenbei“), außer der Nutzer verlangt explizit Subtasks o. Ä.
