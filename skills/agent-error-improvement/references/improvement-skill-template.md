# Vorlage: Improvement-Skill

Gerüst für eine vom Retrospektive-Skill erzeugte Lektion (Weg C).
Ablageort: `.cursor/skills/improvement-<slug>/SKILL.md`.

## Regeln

- Ordnername **= `name`-Feld** (exakt, case-sensitive). Sonst lädt der Skill nicht.
- Slug lowercase-kebab, **Präfix `improvement-`**.
- `description` auf **Englisch**, mit Trigger-Phrasen + „Entstanden aus Fehler: …".
  Sie ist der einzige Auto-Trigger — vage Descriptions triggern selten,
  spezifische mit Schlüsselwörtern triggern zuverlässig. Ruhig leicht „pushy".
- Body auf **Deutsch**, imperativ, kurz. Begründe das *Warum*, statt nur zu verbieten.
- Mindestens **ein konkretes Gegenbeispiel** ("Was NICHT tun").

## Gerüst

```markdown
---
name: improvement-<slug>
description: >
  Use BEFORE <konkrete Situation, in der der Fehler erneut droht>.
  Triggers when <Tätigkeiten/Dateien/Schlüsselwörter, die das Routing matchen>.
  Make sure to apply this whenever <breiter gefasste Auslöser>, even if not
  explicitly asked. Entstanden aus Fehler: <eine Zeile>.
---

# Improvement: <Kurztitel>

## Was schiefging (1 Satz)
<Symptom → Root Cause in einem Satz>

## Regel
1. <imperative Anweisung, konkret>
2. <imperative Anweisung, konkret>
3. <bei Unsicherheit: was tun, bevor weitergemacht wird>

## Gegenbeispiel / Was NICHT tun
<konkretes Anti-Pattern, an dem der Fehler entstand>

## Verweise (optional)
<verwandte Skills/Rules, falls vorhanden — keine Dopplung>
```

## Beispiel (ausgefüllt)

```markdown
---
name: improvement-api-assumption-verification
description: >
  Use BEFORE calling or integrating any API whose response shape you are
  inferring rather than verifying. Triggers when writing fetch/HTTP/SDK calls,
  parsing responses, or assuming field names. Apply whenever response structure
  is uncertain, even if not asked. Entstanden aus Fehler: falsche Annahme über
  die Response-Struktur führte zu Laufzeitfehler.
---

# Improvement: API-Annahmen verifizieren

## Was schiefging (1 Satz)
Agent nahm Feldnamen einer API aus dem Gedächtnis an, statt sie zu belegen → Laufzeitfehler.

## Regel
1. Vor der Nutzung die echte Response-Struktur belegen (Doku, Beispiel-Call oder Typen).
2. Keine Feldnamen aus dem Gedächtnis — die Quelle nennen.
3. Bei Unsicherheit kurz das Schema oder einen Probe-Call zeigen, dann implementieren.

## Gegenbeispiel / Was NICHT tun
Nicht annehmen, das Feld heiße sicher `data.items`, ohne es zu prüfen.
```