# Vorlage: Cursor-Rule (.mdc)

Gerüst für eine ortsgebundene oder themengetriggerte Cursor-Rule (Weg B, oder
ergänzend zu Weg C). Ablageort: `.cursor/rules/improvement-<slug>.mdc`.

In Cursor entscheidet das Frontmatter über den **Aktivierungsmodus** — also
ob und wann die Rule automatisch in den Kontext gezogen wird. Wähle den
**engsten Modus, der immer feuert, wenn er gebraucht wird**. `alwaysApply` ist
am teuersten (Token-Kosten bei jedem Request) und am unschärfsten — sparsam
einsetzen.

## Die vier Modi

| Modus | Frontmatter | Verhalten | Wann nutzen |
| --- | --- | --- | --- |
| Auto Attached | `globs:` gesetzt, `alwaysApply: false` | lädt nur, wenn eine passende Datei im Kontext ist | **Standard für Weg B** (ortsgebunden) |
| Agent Requested | `description:` gesetzt, keine `globs`, `alwaysApply: false` | die KI lädt sie selbst, wenn die Description zur Aufgabe passt | thematische Regeln ohne festen Pfad |
| Always | `alwaysApply: true` | immer im Kontext | nur echte globale Guardrails, sparsam |
| Manual | weder `description` noch `globs` noch `alwaysApply` | nur per `@rule-name` | seltene, schwere Regeln auf Abruf |

## Gerüst — Auto Attached (ortsgebunden, empfohlen)

```mdc
---
description: <kurz, worum es geht>
globs: ["src/**/*.vue"]
alwaysApply: false
---

# Improvement: <Kurztitel>

Entstanden aus Fehler: <eine Zeile>.

Beim Bearbeiten passender Dateien:
- <imperative Anweisung>
- <imperative Anweisung>

Was NICHT tun: <Anti-Pattern>.

Siehe auch: .cursor/skills/improvement-<slug>/ (Details, agentenübergreifend).
```

## Gerüst — Agent Requested (thematisch, ohne festen Pfad)

```mdc
---
description: >
  <Beschreibung, anhand derer die KI entscheidet, ob die Regel relevant ist.
  Klare Auslöser nennen — das ist hier der einzige Trigger.>
globs:
alwaysApply: false
---

# Improvement: <Kurztitel>

Entstanden aus Fehler: <eine Zeile>.

- <imperative Anweisung>
- <imperative Anweisung>
```

## Hinweise

- Knapp halten: Aufgeblähte Rules führen dazu, dass spätere Anweisungen weniger
  beachtet werden. Faustregel: Always-Rules deutlich unter ~200 Wörter.
- Keine Rule für etwas, das ein Linter/Formatter/Test deterministisch fängt
  (das ist Weg A, kein `.mdc`).
- Bei Überschneidung mit dem Skill: Rule schlank halten und auf den Skill
  verweisen, statt den Inhalt zu duplizieren.
- Prüfen, ob die Rule tatsächlich feuert: in einem frischen Chat „liste die
  aktiven Project-Rules und ihren Modus" fragen, oder eine passende Datei öffnen
  und sehen, ob die Rule angehängt ist.
```