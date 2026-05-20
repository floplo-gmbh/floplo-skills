# Floplo-skills

Kuratierte **Agent Skills** für KI-Coding-Agenten — primär [Cursor](https://cursor.com/docs/skills), kompatibel mit dem offenen [Agent-Skills-Standard](https://agentskills.io/).

Jeder Skill ist ein Ordner mit `SKILL.md` (Anweisungen für den Agenten). Skills können einzeln in Projekte kopiert oder global installiert werden.

## Installation

### In ein Projekt

```bash
cp -r skills/new-task /pfad/zum/projekt/.cursor/skills/
```

### Global (alle Projekte)

```bash
cp -r skills/new-task ~/.cursor/skills/
```

### Über Cursor (GitHub)

1. **Settings** → **Rules** → **Add Rule**
2. **Remote Rule (Github)** wählen
3. Repository-URL dieses Repos angeben (ggf. Unterpfad `skills/new-task`, je nach Cursor-Version)

## Skill-Index

| Skill | Kurzbeschreibung | Details |
| --- | --- | --- |
| [new-task](skills/new-task/) | Neue Aufgabe im Backlog anlegen (`/new-task`), Aufwand schätzen, grobe Task-Datei unter `docs/tasks/01-planned/` | [README](skills/new-task/README.md) |

## Beitragen

Siehe [CONTRIBUTING.md](CONTRIBUTING.md).

## Lizenz

[MIT](LICENSE)
