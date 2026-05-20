# Aura Interview Protocol

Strukturierte Fragen-Batterien für jede Phase. Reihenfolge ist verbindlich.

**Block-Größe richtet sich nach dem in Phase 2 gewählten Modus:**
- **Sequenziell:** Eine Frage nach der anderen, in der nummerierten Reihenfolge
- **Block-Modus:** Gesamter thematischer Block einer Phase auf einmal (A1+A2+A3 = ein Block)
- **Custom (N Fragen):** Die nächsten N Fragen aus der laufenden Phase

**Format (alle Modi):** Immer nummeriert, mit Untergruppen, klar gegliedert. Der User soll während der Antwort den Überblick behalten.

---

## Phase A — Identity Block (vor Skeleton-Erstellung)

### A1. Zweck und Klassifikation

1. In **einem Satz**: Welches Problem löst dieses System für wen?
2. Welchen Typ hat es: Backend-Service, Frontend-App, Fullstack, Microservice, Monolith, Library, CLI?
3. Wird es produktiv betrieben? (Falls nein: Phase 6 — Operations kann später ergänzt werden.)

### A2. Stakeholder

4. Wer sind die Hauptnutzer? (Personas mit ihrer Rolle)
5. Gibt es interne Stakeholder, die mitsprechen? (Compliance, Security, Finance, ...)

### A3. Sprache und Konventionen

6. Welche **Hauptsprache** hat die Dokumentation? (Deutsch / Englisch / andere)
7. Werden technische Begriffe übersetzt oder bleiben sie englisch?
8. Welche Datums-, Zahlen- und Währungsformate gelten?

---

## Phase B — Architecture Block

### B1. Big Picture

9. Erkläre die Architektur in **einem Diagramm**. Welche Container/Services gibt es?
10. Welche Datenbank(en)? (Typ und Zweck je DB)
11. Gibt es asynchrone Verarbeitung? (Queues, Events, Cron)

### B2. Wichtige Entscheidungen

12. Welche **drei** Architekturentscheidungen würdest du einem neuen Entwickler zuerst erklären?
13. Für jede: Welche Alternativen gab es? Warum die Wahl?
14. Gibt es Entscheidungen, die du heute anders treffen würdest? (→ Deprecation in ADR)

### B3. Datenmodell

15. Was sind die **Top 5 Entities** des Systems? (für `data-model/`-Detail-Files)
16. Welche Entity ist die "Wurzel" der Domäne? (Aggregat-Root)
17. Gibt es Konventionen für IDs, Timestamps, Soft Deletes?

---

## Phase C — Domain Block (Glossar + Product-Komponenten)

### C1. Ubiquitous Language

18. Welche **10 Fachbegriffe** muss jeder Entwickler kennen?
19. Für jeden Begriff: Gibt es eine englische Code-Repräsentation, die abweicht? (z. B. "Buchungssatz" = `JournalEntry`)
20. Gibt es Begriffe, die historisch falsch verwendet werden und korrigiert werden sollen?

### C2. Domain-Komponenten

21. Wie würdest du das System fachlich in **Hauptkomponenten** zerlegen?
22. Für jede Komponente: Was ist ihre fachliche Verantwortung in einem Satz?
23. Welche Komponente ist die wichtigste / komplexeste? (Dort starten wir mit Detail-Doku.)

### C3. Geschäftsregeln und Workflows

24. Welche **kritischen Workflows** durchqueren mehrere Komponenten? (Kandidaten für `workflows/`-Files)
25. Welche Invarianten dürfen NIE verletzt werden? (Pro Hauptentity sammeln)
26. Welche Geschäftsregeln werden häufig falsch verstanden?

---

## Phase D — Integrations Block

### D1. Externe Abhängigkeiten

27. Welche externen Systeme ruft euer System auf? (Downstream)
28. Welche externen Systeme rufen euer System auf? (Upstream)
29. Welche Infrastruktur-Komponenten gibt es? (DB, Cache, Queue, Object Storage, LLM-Provider)

### D2. Pro Integration

30. Welches Protokoll und welche Authentifizierung?
31. Wie wird mit Fehlern umgegangen? (Retry, Circuit Breaker, Fallback)
32. Gibt es SLAs oder feste Rate Limits?

---

## Phase E — Technical Block (Cross-Cutting Concerns)

### E1. Identifikation

33. Welche **Cross-Cutting Concerns** gibt es? (Auth, Audit, Logging, Caching, i18n, Feature Flags, ...)
34. Für jeden: Ist die Implementierung selbstgebaut oder Library-basiert?

### E2. Abgrenzung zu Product

35. Bei Auth/Authorization: Welche **fachlichen** Rollen gibt es? (Diese gehören in `04-product/`.)
36. Bei Audit: Welche fachlichen Ereignisse müssen nachweisbar sein? (Diese gehören in `04-product/`.)

---

## Phase F — Operations Block

### F1. Deployment

37. Wie wird deployed? (Branch-Strategie, CI/CD, manueller Eingriff?)
38. Welche Umgebungen gibt es? (Dev / Staging / Prod)
39. Wie wird ein fehlerhaftes Deployment zurückgenommen?

### F2. Observability

40. Welches Logging-Format und welche Ziele?
41. Welche Metriken werden erfasst? (Was ist "das System läuft gesund"?)
42. Gibt es Tracing? (OpenTelemetry, Jaeger, ...)

### F3. Runbooks

43. Welche Incidents gab es in den letzten 6 Monaten?
44. Gibt es bereits dokumentierte Vorgehensweisen für Standard-Probleme?
45. Wer wird wann alarmiert?

---

## Phase G — Development Block

### G1. Setup

46. Welche Tools muss ein neuer Entwickler installiert haben? (mit Versionen)
47. Gibt es ein Dev-Container-Setup?
48. Wie lange dauert das erste lauffähige Setup?

### G2. Workflows

49. Welcher Git-Workflow? (Trunk-based / Git-Flow / GitHub Flow)
50. Wie werden Reviews gehandhabt? (Pflicht-Reviewer, Tools)
51. Wie sieht ein typischer Feature-Branch von Anlage bis Merge aus?

### G3. Quality

52. Welche QA-Kommandos sind **Pflicht** vor jedem Commit / PR?
53. Welche Test-Buckets gibt es? (Unit, Integration, E2E, Contract, ...)
54. Welche Coverage-Schwellen gelten?

---

## Sonder-Phasen

### Phase X — Bei vorhandener Doku (Migration)

- X1. Welche bestehenden Dokumente sind **noch aktuell**?
- X2. Welche sind **veraltet aber referenziert** und brauchen Update?
- X3. Welche sind **historisch** und sollen archiviert werden?
- X4. Gibt es Doku außerhalb von `docs/`? (Wiki, Confluence, Notion, Code-Kommentare)

### Phase Y — Bei Greenfield (kein bestehender Code)

- Y1. Welche dieser Bereiche sind heute noch unklar / werden iterativ entstehen?
- Y2. Welche Aura-Bereiche sollen mit `AURA-TODO` als Stubs angelegt werden?
- Y3. Gibt es Reference-Projekte / Inspirationen?

---

## Interview-Etikette

- **Modus beachten.** Der User hat in Phase 2 einen Modus gewählt (sequenziell / Block / Custom). Halte dich daran. Bei Modus-Wechsel-Signalen ("frag mich einzeln", "alles auf einmal") sofort anpassen und kurz bestätigen.
- **Nummeriere und gruppiere sichtbar.** Unabhängig vom Modus: Fragen müssen klar erkennbar und referenzierbar sein. Untergruppen (A1, A2, A3) helfen auch im sequenziellen Modus zur Orientierung.
- **Erkenne unvollständige Antworten.** Wenn der User 8 von 12 Fragen beantwortet hat: frage gezielt die ausgelassenen nach, nicht den ganzen Block erneut.
- **Erkenne Müdigkeit oder Sättigung.** Wenn Antworten knapper werden, Phase abschließen statt nachzubohren. Optional anbieten: "Sollen wir hier pausieren und morgen weitermachen?"
- **Erkenne Spracheingabe.** Antworten mit Füllwörtern, Selbstkorrekturen ("also eher..."), umgangssprachlichen Wendungen → der User spricht. Sei tolerant gegenüber unscharfer Formulierung, antworte aber strukturiert schriftlich.
- **Spiegele bei Unklarheit.** "Habe ich richtig verstanden, dass …?" — gezielt, nicht reflexartig nach jeder Antwort.
- **Erkenne Widersprüche.** Wenn etwas zu früherer Antwort nicht passt: nicht ignorieren, klären.
- **Niemals raten.** Lieber `AURA-TODO`-Marker setzen als plausibel Klingendes erfinden.