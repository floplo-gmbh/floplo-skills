# new-task

Legt eine neue Aufgabe als grobe Task-Datei im Projekt-Backlog an — per Slash-Befehl **`/new-task`**, ohne sofortige Umsetzung.

## Voraussetzungen im Zielprojekt

Dieser Skill ist **nicht standalone**. Das Projekt braucht eine Task-Ordnerstruktur:

```text
docs/tasks/
├── README.md
├── 01-planned/      # Backlog (Ziel dieses Skills)
├── 02-ready/        # spezifiziert, bereit zum Start
├── 03-active/       # in Bearbeitung
├── 04-done/         # erledigt
└── 05-canceled/     # verworfen
```

Die fortlaufende Task-Nummer `NNN` wird über **alle** fünf Phasen-Ordner ermittelt (höchste vorhandene Nummer + 1).

### Optional, aber empfohlen

- **`docs/tasks/README.md`** — Kurzbeschreibung der Phasen
- **`.cursor/rules/docs-tasks-workflow.mdc`** — Lebenszyklus-Regel für den Agenten (Verschieben zwischen Phasen)

Ohne diese Regel funktioniert `/new-task` trotzdem; Verschieben und spätere Phasen sind dann weniger einheitlich dokumentiert.

## Installation

Aus dem Repo-Root:

```bash
cp -r skills/new-task /pfad/zum/projekt/.cursor/skills/
```

Oder global:

```bash
cp -r skills/new-task ~/.cursor/skills/
```

## Nutzung

Im Agent-Chat:

```text
/new-task Kurzbeschreibung der neuen Aufgabe …
```

Der Agent schätzt den Aufwand (`[s]` … `[xl]`), legt einen Ordner unter `docs/tasks/01-planned/` an und schreibt `task-<slug>.md` mit grober Ausarbeitung.

## Nächste Schritte (nicht Teil dieses Skills)

- Verfeinerung und Validierung (z. B. Skill **grill-me**, falls im Projekt vorhanden)
- Verschieben nach `02-ready/`, dann `03-active/` bei Umsetzung
