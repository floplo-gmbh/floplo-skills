---
name: agent-error-retrospective
description: >
  Run a structured post-mortem AFTER the AI agent made a mistake during a task
  (wrong API assumption, missing closing tag, skipped QA step, broken edit,
  hallucinated function, etc.), then optionally turn the lesson into a
  preventive artifact. Use this whenever the user points out an agent error,
  says a fix is done and wants to capture the lesson, asks how to prevent a
  recurrence, or uses phrases like "Post-Mortem", "Retrospektive", "lern aus
  dem Fehler", "mach eine Rule draus", "wie verhindern wir das künftig",
  "/learn-from-error". Always classify single-case vs. systematic, prefer a
  deterministic check (linter/test/types) over a prose rule, and NEVER create
  any rule or skill file without explicit user approval.
---

# Fehler-Retrospektive (Agent Error Retrospective)

Ein manuell ausgelöster Workflow, der **nach einem erkannten Agent-Fehler** die
Ursache analysiert, einordnet, ob er sich systematisch vermeiden lässt, und dem
Nutzer einen konkreten Präventiv-Vorschlag vorlegt — **ohne** ungefragt Dateien
anzulegen.

Sprache: Die **Analyse und der Dialog mit dem Nutzer laufen auf Deutsch**
(Projektkonvention). Nur das `description`-Frontmatter erzeugter Skills bleibt
auf Englisch, weil das agentenübergreifende Routing darüber läuft.

## Grundprinzip (warum dieser Skill zurückhaltend ist)

Präventive Regeln helfen nur, wenn sie auf **beobachtetes Versagen** reagieren,
nicht auf Spekulation. Studien zu Agent-Kontextdateien zeigen, dass
LLM-generierte, spekulativ angelegte Regeln die Trefferquote eher senken und
Kontext-Kosten erhöhen, während gezielt aus echten Fehlern abgeleitete,
menschlich freigegebene Regeln nützen. Daraus folgt die Haltung dieses Skills:

- Bei einem **Einzelfall** wird **keine** Regel erzwungen — kurze Begründung genügt.
- Ein **deterministischer Check** (Linter, Formatter, Typprüfung, Test) ist
  einer Prosa-Regel **immer vorzuziehen**, wenn der Fehler so abfangbar ist.
- **Keine Datei** (Rule oder Skill) wird ohne **ausdrückliche Freigabe** angelegt.
- Vor dem Anlegen wird geprüft, ob die Lektion **schon abgedeckt** ist
  (Erweiterung statt Duplikat).

## Phasenüberblick

```
1. Kontext sammeln   →  Symptom + Diff/Verlauf
2. Root Cause        →  echte Ursache, nicht nur das Symptom
3. Triage            →  Einzelfall? deterministisch? ortsgebunden? thematisch?
4. Vorschlag         →  Zusammenfassung + Entwurf an den Nutzer (STOPP)
5. Freigabe          →  auf explizites "ja, anlegen" warten
6. Artefakt anlegen  →  erst Duplikatcheck, dann Skill und/oder Cursor-Rule
```

Phase 4 endet mit einer **Pause**. Erst nach Freigabe in Phase 5 darf Phase 6
laufen.

---

## Phase 1 — Kontext sammeln

Trage zusammen, was tatsächlich passiert ist. Frage gezielt nach, wenn etwas
fehlt — rate nicht.

- **Symptom**: Was war das sichtbare Fehlverhalten? (Fehlermeldung, falsches
  Ergebnis, kaputtes UI, fehlgeschlagener Build/Test.)
- **Kontext**: In welchem Schritt / welcher Datei / welchem Task trat es auf?
- **Diff/Verlauf**: Was hatte der Agent gerade geändert oder angenommen? Wenn der
  Fix schon erfolgt ist, betrachte den Unterschied vorher/nachher.

## Phase 2 — Root Cause

Trenne **Symptom** von **Ursache**. Ein fehlendes `</div>` ist das Symptom; die
Ursache ist z. B. „Template per Hand zusammengesetzt, ohne den Formatter/Linter
laufen zu lassen". Beantworte knapp:

- **Was** ist schiefgelaufen (Symptom vs. Root Cause)?
- **Warum** ist es passiert (falsche Annahme, fehlende Verifikation,
  vergessener QA-Schritt, lückenhafter Kontext)?

## Phase 3 — Triage

Ordne den Fehler genau **einem** der vier Wege zu. Das bestimmt, was (wenn
überhaupt) vorgeschlagen wird.

```
                 ┌─ Deterministisch abfangbar? ── ja ─→ Weg A: Check/Test/Lint
                 │   (Linter, Formatter, Typen,
                 │    Schema, automatischer Test)
   Fehler ──────►├─ Nein, aber wiederholbar?
                 │      │
                 │      ├─ an einen Pfad/Dateityp gebunden? ─ ja ─→ Weg B: ortsgebundene Regel
                 │      │   ("immer bei *.vue", "in src/api/**")
                 │      │
                 │      └─ eher Thema/Vorgehen?            ─────→ Weg C: themen­getriggerter Skill
                 │          ("API-Annahmen verifizieren")
                 │
                 └─ Echter Einzelfall? ───────────────────────→ Weg D: nichts anlegen
```

- **Weg A — deterministisch:** Empfiehl konkret den Check (z. B. ESLint-Regel,
  Prettier, `vue-tsc`, Unit-Test). **Keine** Prosa-Regel für etwas, das ein
  Werkzeug zuverlässiger fängt. Das ist fast immer die beste Lösung.
- **Weg B — ortsgebunden:** Lektion gilt nur, wenn bestimmte Dateien angefasst
  werden. → später als `.cursor/rules/*.mdc` mit `globs:`.
- **Weg C — thematisch/Vorgehen:** Lektion ist ein Vorgehen, das kontextabhängig
  gilt. → später als eigener Skill `improvement-<slug>` (agentenübergreifend
  on-demand getriggert über die `description`).
- **Weg D — Einzelfall:** Begründe in 1–2 Sätzen, warum keine Regel sinnvoll ist,
  und stoppe.

Wege A–C schließen sich nicht gegenseitig aus. Wenn ein deterministischer Check
existiert, hat er Vorrang; eine Regel ergänzt ihn höchstens um das, was sich
nicht prüfen lässt.

## Phase 4 — Vorschlag an den Nutzer (STOPP nach diesem Schritt)

Lege dem Nutzer **auf Deutsch** eine kompakte Zusammenfassung vor und **warte
dann auf Freigabe**. Lege nichts an. Verwende dieses Format:

```markdown
## Retrospektive: <Kurztitel>

**Symptom:** <eine Zeile>
**Root Cause:** <eine Zeile>
**Einordnung:** Weg A/B/C/D — <Begründung>

**Vorschlag zur Vermeidung:**
<konkrete Maßnahme: Check/Test ODER ortsgebundene Regel ODER Skill ODER nichts>

**Bereits abgedeckt durch:** <vorhandene Rule/Skill/keine — siehe Phase 6 Check>

---
**Entwurf** (nur falls Weg B oder C):
<vollständiger Entwurf der Rule- bzw. Skill-Datei, siehe references/>

Soll ich das so anlegen? (z. B. "ja, anlegen")
```

Bei Weg A nennst du die konkrete Werkzeug-Konfiguration statt eines Datei-Entwurfs.
Bei Weg D entfällt der Entwurf komplett.

## Phase 5 — Freigabe abwarten

Lege erst an, wenn der Nutzer **ausdrücklich** zustimmt (z. B. „ja", „anlegen",
„Rule erstellen", „mach den Skill"). Bei „nein"/„anpassen" stoppst du oder
überarbeitest den Entwurf und legst ihn erneut vor.

## Phase 6 — Artefakt anlegen (nur nach Freigabe)

**Schritt 6.0 — Duplikatcheck zuerst.** Prüfe vor dem Schreiben:

- `.cursor/skills/improvement-*` — gibt es schon eine Lektion zum selben Thema?
- `.cursor/rules/*.mdc` — ist die Konvention schon hinterlegt?
- Bestehende fachliche Skills/Rules (z. B. `backend-dev-environment-and-qa.mdc`,
  Nuxt-/Vue-Skills) — passt die Lektion dort besser als Erweiterung hinein?

Wenn ja: schlage **Erweiterung** der vorhandenen Datei vor statt einer neuen,
und hole dafür erneut kurz Freigabe.

**Schritt 6.1 — Skill anlegen (Weg C).**
Erzeuge `.cursor/skills/improvement-<slug>/SKILL.md` nach
`references/improvement-skill-template.md`. Konventionen:

- Ordnername **muss exakt** dem `name`-Feld entsprechen (case-sensitive),
  sonst lädt der Skill nicht.
- Slug lowercase-kebab, **immer mit Präfix** `improvement-`
  (z. B. `improvement-api-assumption-verification`).
- `description` auf Englisch, mit klaren Trigger-Phrasen und einem kurzen
  „Entstanden aus Fehler: …"; Body auf Deutsch.

**Schritt 6.2 — Cursor-Rule anlegen (Weg B, oder ergänzend zu C).**
Wenn `.cursor/` existiert und die Lektion ortsgebunden ist, erzeuge zusätzlich
`.cursor/rules/improvement-<slug>.mdc` nach `references/cursor-rule-template.md`.
In Cursor ist die Rule der zuverlässigste Auto-Trigger; halte sie schlank und
verweise bei Bedarf auf den Skill, um Duplikate zu vermeiden.

**Schritt 6.3 — Bestätigen.** Nenne dem Nutzer den/die angelegten Pfade in einem
Satz. Keine langen Nacherklärungen.

---

## Universalität (kurz)

Der Skill bleibt portabel: SKILL.md ist ein agentenübergreifender Standard.
`.cursor/skills/` ist hier der kanonische Ort. Wenn das Repo später auch von
Claude Code oder Codex genutzt wird, kann man deren Skill-Verzeichnisse per
Symlink auf `.cursor/skills/` zeigen lassen — dann ziehen alle dieselben
Improvement-Skills. Die Cursor-`.mdc`-Rules sind Cursor-spezifisch und dienen
dort als zuverlässiger Auto-Trigger.

## Beispiel (Lehrstück: nicht jeder Fehler wird eine Regel)

**Fehler:** Fehlendes `</div>` in einem Vue-Template → Build bricht.
**Root Cause:** Template manuell editiert, ohne Linter/Formatter.
**Triage:** Weg A. Ein Formatter/Linter (`eslint-plugin-vue`, Prettier) bzw.
`vue-tsc` fängt das deterministisch ab.
**Ergebnis:** **Keine** Prosa-Regel „achte auf schließende Tags". Stattdessen
Empfehlung, den vorhandenen Lint-Schritt vor dem Commit verbindlich zu machen.

Gegenbeispiel (Weg C): Der Agent nahm wiederholt eine API-Response-Struktur an,
statt sie zu prüfen. Das ist ein **Vorgehen**, kein Linter-Fall → Skill
`improvement-api-assumption-verification`.

## Vorlagen

- `references/improvement-skill-template.md` — Gerüst für `improvement-<slug>/SKILL.md`
- `references/cursor-rule-template.md` — Gerüst für `.cursor/rules/*.mdc` (mit den
  vier Aktivierungsmodi und wann welcher passt)