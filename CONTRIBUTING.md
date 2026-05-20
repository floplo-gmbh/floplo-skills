# Beitragen zu floplo-skills

Danke, dass du Skills für KI-Agenten mit einbringen möchtest.

## Struktur

- Ein Skill = ein Ordner unter `skills/<kebab-name>/`
- Pflichtdatei: `SKILL.md` mit YAML-Frontmatter
- Optional: `README.md` (Deutsch) für Voraussetzungen, Beispiele und Projekt-Setup

## Anforderungen an `SKILL.md`

| Feld | Regel |
| --- | --- |
| `name` | Kleinbuchstaben, Bindestriche; muss dem Ordnernamen entsprechen |
| `description` | **Englisch**, dritte Person, beschreibt Was und Wann (Trigger) |
| Body | Deutsch (Repo-Sprache), sofern nicht anders vereinbart |

Slash-Commands oder explizit manuell aufgerufene Workflows sollten `disable-model-invocation: true` setzen.

## Qualität

- Keine Secrets, API-Keys oder projektspezifischen Credentials
- Keine erfundenen Pfade oder Konventionen — nur dokumentieren, was der Skill wirklich braucht
- Kurz und fokussiert: der Agent kennt Grundlagen bereits; nur domänenspezifisches Wissen ergänzen

## Pull Request

Bitte kurz angeben:

1. Wofür der Skill gedacht ist
2. Wann der Agent ihn anwenden soll (Trigger)
3. Ob das Zielprojekt eine bestimmte Ordnerstruktur braucht
