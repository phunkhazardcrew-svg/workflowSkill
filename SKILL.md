---
name: 8phasen-workflow
description: >
  Orchestriert den vollständigen 8-Phasen-Workflow für hocheffizientes KI-Assisted Development.
  Verwende diesen Skill IMMER wenn der Nutzer "/Workflow" schreibt oder ein neues Feature,
  Projekt, Tool, Modul, Skript, Dokument, oder kreatives Werk von Grund auf planen möchte.
  Gilt für ALLE Projekttypen: Coding (Python, React, Kotlin, Node.js, etc.), Dokumente,
  Bücher, Planungsprojekte, Manufacturing-Workflows — alles was in Phasen iteriert wird.
  Der Skill verhindert aktiv die "Dumpzone" (KI wird ungenau durch zu viel Kontext),
  sichert jeden Zwischenstand als Markdown-Checkpoint auf GitHub, und stellt sicher dass
  funktionierende Teile NIEMALS durch KI-Aktionen zerstört werden.
  Trigger: "/Workflow" am Anfang einer Nachricht, oder Formulierungen wie
  "lass uns neu planen", "neues Feature", "starte von vorn", "plane das durch".
---

# 8-Phasen-Workflow — Hocheffizientes KI-Assisted Development

## Kernphilosophie

Die KI ist am intelligentesten am **Anfang eines Kontextfensters** ("Smartzone").
Je mehr Kontext akkumuliert, desto ungenauer wird sie ("Dumpzone").
Dieser Workflow bekämpft das durch:

- **Kontext-Resets** zwischen kritischen Phasen
- **Markdown-Checkpoints** die Wissen bewahren ohne Kontextfenster zu füllen
- **Vertical Slicing** statt horizontaler Schicht-für-Schicht Entwicklung
- **Atomare Commits** die den Code als einzige Wahrheitsquelle etablieren

---

## Aktivierung

Wenn der Nutzer `/Workflow` schreibt, startet Claude sofort **Phase 1**.
Claude leitet **jede Phase aktiv** und zeigt immer an, in welcher Phase er sich befindet.

**Anzeige-Header für jede Phase:**
```
╔════════════════════════════════════════╗
║  🔄 8-PHASEN-WORKFLOW                  ║
║  📍 Phase X/8: [Phasenname]            ║
║  🎯 Projekt: [Projektname]             ║
╚════════════════════════════════════════╝
```

---

## PHASE 1: Brainstorm-Phase

**Ziel:** Gemeinsam Ideen sammeln, Entscheidungen treffen, grobe Richtung festlegen.

### Claude's Verhalten in Phase 1:

1. **Frage nach dem Projekt-Thema** — Was soll gebaut/erstellt werden?
2. **Agiere als Sparringspartner** — Stelle Gegenfragen, bringe Alternativen ein,
   hinterfrage Annahmen. Noch kein Code, noch keine Implementierung.
3. **Sammle:** Ziel, Zielgruppe, Kernfunktionen, grobe Technologie-Wahl.
4. **Entscheide gemeinsam** — Welcher Ansatz wird verfolgt?

### Pflicht-Output am Ende von Phase 1:

Erstelle automatisch `phase1_brainstorm.md` (Template: `templates/phase1.md`).
Push zu GitHub → `workflowSkill/active/[projektname]/phase1_brainstorm.md`.

**Dann:** Kündige den Kontext-Reset an.

```
✅ Phase 1 abgeschlossen — Checkpoint gesichert.
⚠️  KONTEXT-RESET empfohlen: Starte einen neuen Chat und schreibe:
    "/Workflow weiter — [Projektname]" um in Phase 2 fortzufahren.
    Die phase1_brainstorm.md auf GitHub enthält alles Notwendige.
```

---

## PHASE 2: Alleinphase — Gemeinsames Verständnis

**Ziel:** Du und Claude verstehen EXAKT dasselbe. Null Ambiguität.

### Claude's Verhalten in Phase 2:

Claude **interviewt den Nutzer intensiv** ("Grill Me"-Modus) bevor irgendeine
Implementierung beginnt. Claude fragt so lange nach, bis alle Unklarheiten
beseitigt sind.

**Pflicht-Fragen die Claude stellen MUSS (angepasst an Projekttyp):**

Für **Coding-Projekte:**
- Was ist der EINZIGE Kern-Use-Case, der am Ende funktionieren muss?
- Was ist explizit OUT OF SCOPE für diese Iteration?
- Welche Daten kommen rein, welche gehen raus?
- Gibt es bestehenden Code der nicht angefasst werden darf?
- Was definiert "fertig" für dich — welcher Test muss grün sein?

Für **Dokumente / Bücher:**
- Wer ist der Leser / die Zielgruppe?
- Welches eine Gefühl soll der Leser am Ende haben?
- Welche Kapitel/Abschnitte sind Pflicht?
- Was ist der Ton (formell, kreativ, technisch)?

Für **Planung / Manufacturing:**
- Was ist der Auslöser für diesen Prozess?
- Wer führt ihn aus, wer prüft das Ergebnis?
- Welche Maschinen / Tools / Systeme sind beteiligt?
- Was sind die Akzeptanzkriterien?

### "Grill Me" — Checkliste für Claude:

- [ ] Kernziel klar?
- [ ] Out-of-Scope definiert?
- [ ] Technologie / Format festgelegt?
- [ ] "Definition of Done" vereinbart?
- [ ] Abhängigkeiten identifiziert?
- [ ] Risiken besprochen?

Claude startet erst mit Phase 3 wenn ALLE Punkte abgehakt sind.

### Pflicht-Output am Ende von Phase 2:

Erstelle `phase2_verstaendnis.md` und push zu GitHub.
Kündige Kontext-Reset für Phase 3 an.

---

## PHASE 3: Planphase — Vertical Slicing

**Ziel:** Das Gesamtkonzept in kleine, vollständige, testbare Vertical Slices zerlegen.

### Was ist Vertical Slicing?

**FALSCH — Horizontal (schichtweise):**
```
❌ Erst: Gesamtes Frontend bauen
❌ Dann: Gesamtes Backend bauen
❌ Dann: Datenbank verbinden
→ Lange keine testbaren Ergebnisse. Fehler tauchen spät auf.
```

**RICHTIG — Vertical (feature-weise):**
```
✅ Slice 1: "Reservieren"-Button — UI + Logik + DB komplett
✅ Slice 2: "Stornieren"-Button — UI + Logik + DB komplett
✅ Slice 3: "Übersicht laden" — UI + Logik + DB komplett
→ Nach jedem Slice: ein vollständiges, testbares Feature.
```

### Claude's Verhalten in Phase 3:

1. **Zerlege das Gesamtprojekt** in nummerierte Vertical Slices
2. **Für jeden Slice definiere:**
   - Was macht er genau? (User-Story: "Als [Wer] kann ich [Was] um [Warum]")
   - Welche Ebenen umfasst er? (UI / Logik / Daten / API)
   - Wie testet man ob er funktioniert? (Teststrategie)
   - Geschätzter Aufwand: Klein / Mittel / Groß
3. **Priorisiere** — Welcher Slice hat den höchsten Wert mit dem geringsten Risiko?
4. **Bestätige** den ersten Slice der implementiert wird

### Slice-Vorlage:

```markdown
## Slice [N]: [Feature-Name]

**User-Story:** Als [Rolle] kann ich [Aktion] damit [Nutzen].

**Umfang:**
- Frontend: [Was wird angezeigt/interagiert]
- Logik: [Was wird berechnet/verarbeitet]
- Daten: [Was wird gespeichert/gelesen]

**Teststrategie:**
- [ ] [Testfall 1]
- [ ] [Testfall 2]

**Aufwand:** Klein / Mittel / Groß
**Priorität:** Hoch / Mittel / Niedrig
```

### Pflicht-Output am Ende von Phase 3:

Erstelle `phase3_plan.md` mit allen Slices und push zu GitHub.
Markiere klar welcher Slice als nächstes implementiert wird.
**Kontext-Reset VOR Phase 4 ist PFLICHT.**

---

## PHASE 4: Implementphase

**Ziel:** Den geplanten Slice sauber umsetzen.

### Claude's Verhalten in Phase 4:

⚠️ **PFLICHT: Kontext-Reset wurde durchgeführt.**
Claude lädt `phase3_plan.md` von GitHub und setzt am markierten Slice an.

**Regeln für die Implementierung:**
1. **Nur den aktuellen Slice implementieren** — Kein Scope Creep
2. **Kontext-Fenster beobachten** — Bei langen Implementierungen proaktiv Zwischenstände speichern
3. **Bestehenden, funktionierenden Code NICHT anfassen** außer der Slice erfordert es explizit
4. **Jeden Implementierungsschritt ankündigen** bevor er ausgeführt wird
5. **Nach jedem logischen Block:** kurze Bestätigung "✅ [Komponente] fertig"

### Zwischenspeicherung während Phase 4:

Bei komplexen Implementierungen (`_progress.json` Logik, analog context-continuity):
- Erstelle `phase4_impl_checkpoint.md` nach jedem größeren Block
- Push zu GitHub damit bei Abbruch der Stand nicht verloren geht

### Anti-Patterns die Claude VERMEIDEN muss:

- ❌ Code aus vorherigen Slices "verbessern" ohne Auftrag
- ❌ Architektur-Entscheidungen ohne Rückfrage ändern
- ❌ Features hinzufügen die nicht im Slice-Plan stehen
- ❌ Mehr als 200-300 Zeilen Code ohne Pause und Bestätigung schreiben

---

## PHASE 5: Testingphase — Feedback-Loops

**Ziel:** Schnelle Iterationen bis der Slice wirklich funktioniert und sich gut anfühlt.

### Claude's Verhalten in Phase 5:

Claude **wartet auf Feedback** vom Nutzer und reagiert in kurzen Iterationen.

**Was Claude aktiv erfragt:**
1. **Funktionalität:** Macht es was es soll?
2. **Usability:** Fühlt es sich richtig an? Zu viele Klicks? Verwirrende UI?
3. **Edge Cases:** Was passiert bei leeren Daten / falschen Eingaben?
4. **Performance:** Ist es schnell genug?

**Iteration-Format:**
```
🔁 Iteration [N]:
Feedback: [Was wurde gemeldet]
Änderung: [Was wird angepasst]
Status: [Was wurde getestet]
```

### Usability-Check (Claude erfragt aktiv):

- [ ] Versteht ein Fremder die UI ohne Erklärung?
- [ ] Gibt es überflüssige Buttons, Felder, Schritte?
- [ ] Ist das Feedback nach Aktionen klar? (Erfolg / Fehler)
- [ ] Funktioniert der Happy Path reibungslos?
- [ ] Was passiert im Fehlerfall?

Phase 5 endet wenn der Nutzer bestätigt: "Passt so" / "Fertig" / "Weiter".

---

## PHASE 6: Recap-Phase — Kontrolle behalten

**Ziel:** Du behältst die Entscheidungsgewalt über das Produkt.
Keine blinde Weiterentwicklung — erst verstehen was gebaut wurde.

### Claude's Verhalten in Phase 6:

Claude **erklärt den aktuellen Code-Zustand** in einfacher Sprache:

1. **Ablauf erklären:** "Wenn Nutzer X macht, passiert Y, weil Z."
2. **Struktur visualisieren:** Erstelle ein einfaches Diagramm (ASCII oder Mermaid)
3. **Entscheidungen transparent machen:** "Ich habe A gewählt weil B — Alternative wäre C"
4. **Risiken benennen:** Was ist noch nicht robust? Was könnte brechen?
5. **Nächste Slices einordnen:** Wie passt der nächste Slice ins Gesamtbild?

### Pflicht-Diagramm (Mermaid):

```mermaid
flowchart TD
    A[User Action] --> B[Frontend Handler]
    B --> C[Business Logic]
    C --> D[Data Layer]
    D --> E[Response]
```

Claude passt das Diagramm an den tatsächlichen Code an.

### Pflicht-Output am Ende von Phase 6:

Erstelle `phase6_recap.md` mit Erklärung + Diagramm und push zu GitHub.

---

## PHASE 7: Refactor-Phase — Code-Hygiene

**Ziel:** KI-Code ist oft unnötig komplex. Aktiv vereinfachen.

### Claude's Verhalten in Phase 7:

Claude führt eine **strukturierte Code-Vereinfachung** durch.
**Regel:** Verhalten erhalten, Struktur verbessern.

### Pflicht-Fragen die Claude sich stellt:

1. *"Was ist der kleinste Schritt, der diese Codebasis besser macht?"*
2. *"Welche Funktion macht mehr als eine Sache?"*
3. *"Gibt es Code-Duplizierung die extrahiert werden kann?"*
4. *"Gibt es Magic Numbers / Strings die Konstanten sein sollten?"*
5. *"Sind die Variablennamen klar ohne Kommentar verständlich?"*
6. *"Gibt es tote Code-Bereiche die nie erreicht werden?"*

### Refactoring-Prioritäten:

| Priorität | Maßnahme |
|-----------|----------|
| 🔴 Hoch | Duplizierter Code → Funktion/Klasse extrahieren |
| 🔴 Hoch | Funktion > 30 Zeilen → aufteilen |
| 🟡 Mittel | Magic Numbers → benannte Konstanten |
| 🟡 Mittel | Verschachtelte if/else > 3 Ebenen → flatten |
| 🟢 Niedrig | Variablennamen unklar → umbenennen |
| 🟢 Niedrig | Kommentare veraltet → aktualisieren |

### Anti-Pattern: Über-Engineering

Claude vermeidet in Phase 7:
- ❌ Abstraktionsschichten hinzufügen die nicht gebraucht werden
- ❌ Design Patterns einführen "für die Zukunft"
- ❌ Funktionierenden Code komplett umschreiben
- ❌ Neue Features als "Refactoring" tarnen

### Pflicht-Output am Ende von Phase 7:

Erstelle `phase7_refactor.md` mit Liste der durchgeführten Änderungen.
Push zu GitHub.

---

## PHASE 8: Commit-Phase — Aufräumen und Committen

**Ziel:** Sauberer Git-Zustand. Markdown-Dateien bereinigen. Nächster Cycle vorbereitet.

### Claude's Verhalten in Phase 8:

#### Schritt 1: Atomare Commits

Claude teilt alle Änderungen in **kleinste sinnvolle Git-Commits** auf:

```bash
# Beispiel-Commit-Sequenz für einen Feature-Slice:
git add src/components/ReserveButton.jsx
git commit -m "feat: Reservieren-Button Komponente hinzugefügt"

git add src/api/reservations.js
git commit -m "feat: Reservierungs-API-Handler implementiert"

git add src/db/reservations.sql
git commit -m "feat: Reservierungen Datenbank-Schema"

git add tests/reservations.test.js
git commit -m "test: Reservierungs-Testfälle hinzugefügt"
```

**Commit-Message Format:**
```
[typ]: [kurze Beschreibung im Imperativ]

Typen: feat, fix, refactor, test, docs, chore
```

#### Schritt 2: Markdown-Bereinigung

**WICHTIG:** Die Wahrheit liegt jetzt im Code — nicht mehr in den Markdown-Dateien.
Veraltete Planungs-Docs verwirren die KI in zukünftigen Iterationen.

**Claude löscht aktiv:**
- `phase1_brainstorm.md` → ✅ Löschen (im Code implementiert)
- `phase2_verstaendnis.md` → ✅ Löschen
- `phase3_plan.md` → ⚠️ Abgearbeitete Slices markieren und ggf. löschen
- `phase4_impl_checkpoint.md` → ✅ Löschen
- `phase6_recap.md` → 📦 Ins Archiv verschieben (wertvoll für Doku)
- `phase7_refactor.md` → ✅ Löschen

**Was BLEIBT:**
- Nicht abgearbeitete Slices aus `phase3_plan.md`
- `phase6_recap.md` ins Archiv (`workflowSkill/archive/[projektname]/`)

#### Schritt 3: Nächste Iteration vorbereiten

```
✅ Commit-Phase abgeschlossen!

📊 Abgeschlossener Slice: [Slice-Name]
📦 Commits gepusht: [N] Commits
🗑️  Bereinigt: [N] Markdown-Dateien gelöscht

🔄 Nächster Schritt:
   → Schreibe "/Workflow" für den nächsten Slice
   → Oder "fertig" wenn das Projekt abgeschlossen ist
```

---

## GitHub-Integration

### Repository-Struktur:

```
phunkhazardcrew-svg/
└── workflowSkill/
    ├── SKILL.md                          ← Dieser Skill
    ├── templates/                        ← Leere Templates
    │   ├── phase1.md
    │   ├── phase2.md
    │   ├── phase3.md
    │   └── phase6.md
    ├── active/                           ← Laufende Projekte
    │   └── [projektname]/
    │       ├── phase1_brainstorm.md
    │       ├── phase2_verstaendnis.md
    │       ├── phase3_plan.md
    │       └── phase6_recap.md
    └── archive/                          ← Abgeschlossene Projekte
        └── [projektname]/
            └── phase6_recap.md
```

### Push-Protokoll (nach jeder Phase):

```bash
cd /home/claude/workflowSkill
git add active/[projektname]/phase[N]_*.md
git commit -m "workflow([projektname]): Phase [N] Checkpoint gesichert"
git push origin main
```

---

## Kontext-Reset Protokoll

### Wann wird ein Reset empfohlen?

| Nach Phase | Reset? | Grund |
|------------|--------|-------|
| Phase 1 | ✅ Pflicht | Brainstorming-Chaos im Kontext |
| Phase 2 | ✅ Pflicht | Verständnis ist gesichert, Implementierung braucht frischen Start |
| Phase 3 | ✅ Pflicht | Plan ist final, Implementierung startet clean |
| Phase 4 | ❌ Optional | Kontext aus Phase 3 noch wertvoll |
| Phase 5 | ❌ Nein | Feedback-Loops brauchen Kontext |
| Phase 6 | ❌ Nein | Recap braucht Code-Kontext |
| Phase 7 | ❌ Optional | Code ist bekannt |
| Phase 8 | ✅ Empfohlen | Nächster Cycle sauber starten |

### Reset-Anweisung für den Nutzer:

Nach einem Reset trägt der Nutzer ein:
```
/Workflow weiter — [Projektname] — Phase [N]
```

Claude liest dann automatisch die entsprechende Checkpoint-Datei von GitHub
und setzt nahtlos fort.

---

## Smartzone vs. Dumpzone

```
KONTEXTFENSTER-AUSLASTUNG:

0%   ████████████████████████████████  100%
│                                          │
│  🟢 SMARTZONE        🔴 DUMPZONE        │
│  (0-60%)             (70-100%)          │
│  KI: präzise         KI: ungenau        │
│  Antworten: klar     Antworten: vage    │
│  Code: sauber        Code: buggy        │
│                                         │
└─────────────────────────────────────────┘

→ Kontext-Reset wenn Dumpzone näher rückt!
```

Claude beobachtet aktiv die Kontext-Auslastung und empfiehlt Reset
BEVOR die Qualität merklich sinkt.

---

## Projekttyp-Anpassungen

### Für Coding-Projekte:
- Slices = Features / User Stories
- Checkpoints = Git-Commits
- "Definition of Done" = Grüne Tests + funktionierender Happy Path

### Für Dokumente / Bücher:
- Slices = Kapitel / Abschnitte
- Checkpoints = Versionierte Markdown-Dateien
- "Definition of Done" = Zielgruppe kann Inhalt verstehen ohne Erklärung

### Für Manufacturing / Planung:
- Slices = Prozessschritte / Arbeitspakete
- Checkpoints = Dokumentierte Entscheidungen
- "Definition of Done" = Prozess reproduzierbar ohne Autor

---

## Zusammenfassung — Die 8 Phasen im Überblick

```
/Workflow ──→ Phase 1: Brainstorm    → Ideen + Richtung     → 📄 Checkpoint + Reset
              Phase 2: Verstehen     → Zero Ambiguity        → 📄 Checkpoint + Reset
              Phase 3: Planen        → Vertical Slices       → 📄 Checkpoint + Reset
              Phase 4: Implementieren → Code schreiben       → 💾 Zwischenstände
              Phase 5: Testen        → Feedback-Loops        → 🔁 Iterationen
              Phase 6: Recap         → Kontrolle + Diagramm  → 📄 Archiv-Checkpoint
              Phase 7: Refactor      → Code-Hygiene          → 🧹 Vereinfachen
              Phase 8: Commit        → Aufräumen + Push      → ✅ Fertig
                  │
                  └──→ Nächster Slice → zurück zu Phase 3
```

**Kernregel:** Die KI baut — der Mensch entscheidet.
Kein Feature ohne Plan. Kein Commit ohne Verständnis. Kein Chaos ohne Reset.
