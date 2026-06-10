# FlashLearn — Umsetzungsplan (PHASE 1)

> Offline-first iOS-Flashcard-App. Expo SDK 56 · RN 0.85 · React 19.2 · TypeScript strict ·
> expo-router · New Architecture · Hermes. **Dieser Plan baut noch nichts** — er ist
> Entscheidungsgrundlage. Nach Freigabe folgt Phase 2 (parallele Umsetzung).

---

## 0. Projekt-Verortung — ENTSCHIEDEN: eigenes, neues Repo

Das Repo `comparch-tutorium` enthält nur Lern-PDFs. Die App wird **NICHT** dort abgelegt,
sondern in einem **neuen, eigenständigen GitHub-Repo unter dem Owner `drixber`** (Repo-Name,
Sichtbarkeit & Owner-Schreibweise „deixber/drixber" werden vor dem Bau bestätigt — §12).
Die App ist dann die **Repo-Wurzel** dieses neuen Repos; alle Pfade unten sind relativ zur
Repo-Wurzel. `comparch-tutorium` bleibt unangetastet.

**Konsequenz:** Vor Phase 2 muss das neue Repo angelegt und der Session hinzugefügt werden
(`create_repository` + `add_repo`), und dort der Entwicklungsbranch erstellt werden.

---

## 1. Ordner- & Dateistruktur (expo-router, file-based)

```
flashlearn/
├── app.json / app.config.ts        # Expo-Config (Name, Bundle-ID, Plugins, Share-Intents)
├── package.json
├── tsconfig.json                   # strict: true
├── babel.config.js                 # reanimated-Plugin
├── metro.config.js
├── jest.config.js
├── eas.json                        # für spätere EAS-Builds (Platzhalter)
├── assets/
│   ├── katex/                      # gebündelte KaTeX-Assets (offline, kein CDN)
│   │   ├── katex.min.css
│   │   ├── katex.min.js
│   │   └── fonts/...
│   ├── fonts/
│   └── samples/                    # Beispiel-Decks (JSON + CSV) für Dev & Tests
│       ├── lineare-gleichungen.flashlearn.json
│       └── beispiel.csv
├── app/                            # ==== expo-router Routen ====
│   ├── _layout.tsx                 # Root: Provider (Theme, DB-Init, Store-Hydration)
│   ├── (tabs)/
│   │   ├── _layout.tsx             # Bottom-Tabs: Heute · Decks · Statistik · Einstellungen
│   │   ├── index.tsx               # "Heute": fällige Karten, Streak-Header, Start-Button
│   │   ├── decks.tsx               # Deck-Liste, Import-Button
│   │   ├── stats.tsx               # Statistik-Dashboard
│   │   └── settings.tsx            # Tagesziel, Dark Mode, Feature-Flags, Export/Backup
│   ├── study/
│   │   └── [deckId].tsx            # Lernmodus (Flip + Bewertung) — Kern-Screen
│   ├── deck/
│   │   └── [deckId].tsx            # Deck-Detail (umbenennen/löschen, Kartenliste) [Kann]
│   ├── import.tsx                  # Import-Flow (Datei wählen → Vorschau → bestätigen)
│   └── +not-found.tsx
├── src/
│   ├── theme/
│   │   ├── tokens.ts               # Farben, Typo, Spacing, Radius, Schatten (light+dark)
│   │   ├── theme.ts                # zusammengesetztes Theme-Objekt + Typen
│   │   └── ThemeProvider.tsx       # Context, Hook useTheme(), Dark-Mode-Umschaltung
│   ├── db/
│   │   ├── client.ts               # expo-sqlite async-Handle (Singleton)
│   │   ├── migrations.ts           # versionierte Migrationen (user_version PRAGMA)
│   │   ├── schema.sql.ts           # DDL als Strings
│   │   └── repositories/
│   │       ├── deckRepo.ts
│   │       ├── cardRepo.ts
│   │       ├── reviewRepo.ts
│   │       ├── settingsRepo.ts
│   │       └── streakRepo.ts
│   ├── domain/                     # REINE LOGIK (framework-frei, voll testbar)
│   │   ├── scheduler/
│   │   │   ├── fsrs.ts             # ts-fsrs-Wrapper (Serialisierung Card <-> DB)
│   │   │   └── types.ts
│   │   ├── streak/
│   │   │   └── streakEngine.ts     # Tageslogik, Freeze, Zeitzone
│   │   ├── import/
│   │   │   ├── parseJson.ts        # flashlearn-v1
│   │   │   ├── parseCsv.ts
│   │   │   ├── normalize.ts        # gemeinsame Karten-Normalisierung + Defaults
│   │   │   ├── validate.ts         # Zod-Schema + Fehlerreport
│   │   │   └── apkg/               # [Feature-Flag, Prio 3, NICHT MVP]
│   │   │       └── parseApkg.ts    # Stub + isoliertes Modul
│   │   └── stats/
│   │       └── computeStats.ts     # Aggregation aus reviews
│   ├── store/
│   │   ├── sessionStore.ts         # Zustand: laufende Lern-Session
│   │   └── appStore.ts             # Zustand: Settings-Cache, Streak-Cache, Flags
│   ├── components/
│   │   ├── LatexView.tsx           # KaTeX-WebView-Renderer (offline)
│   │   ├── Markdown.tsx            # Markdown + Inline-/Block-LaTeX-Mix
│   │   ├── Flashcard.tsx           # Flip-Animation (reanimated)
│   │   ├── RatingBar.tsx           # Wieder/Schwer/Gut/Einfach
│   │   ├── StreakFlame.tsx         # Flammen-Anzeige + Erreicht-Animation
│   │   ├── StatCard.tsx, Charts/   # Diagramme (Verlauf, Erfolgsquote)
│   │   └── ui/                     # Button, Card, Sheet (ggf. @expo/ui-Wrapper)
│   ├── hooks/
│   │   ├── useDueCards.ts
│   │   ├── useStreak.ts
│   │   └── useSettings.ts
│   ├── lib/
│   │   ├── flags.ts                # Feature-Flags (apkg, export, cardEditor)
│   │   ├── date.ts                 # Tagesgrenzen, lokale Zeitzone-Helfer
│   │   └── result.ts              # Result<T,E>-Typ für Import-Fehler ohne Crash
│   └── types/
│       └── index.ts
└── __tests__/                      # Jest (Mehrheit gegen src/domain/**)
    ├── scheduler.test.ts
    ├── streakEngine.test.ts
    ├── parseJson.test.ts
    ├── parseCsv.test.ts
    └── computeStats.test.ts
```

---

## 2. DB-Schema (expo-sqlite, async API)

Migrationen via `PRAGMA user_version`. Zeiten als **ISO-8601 UTC-Strings** (`TEXT`);
Tagesgrenzen werden in der Domain-Schicht mit lokaler Zeitzone berechnet, nicht in SQL.

```sql
-- decks
CREATE TABLE decks (
  id           TEXT PRIMARY KEY,           -- uuid
  name         TEXT NOT NULL,
  description  TEXT,
  created_at   TEXT NOT NULL,
  updated_at   TEXT NOT NULL
);

-- cards  (enthält den persistierten FSRS-State)
CREATE TABLE cards (
  id            TEXT PRIMARY KEY,          -- stabile ID aus Import oder uuid
  deck_id       TEXT NOT NULL REFERENCES decks(id) ON DELETE CASCADE,
  front         TEXT NOT NULL,
  back          TEXT NOT NULL,
  front_is_latex INTEGER NOT NULL DEFAULT 0,
  back_is_latex  INTEGER NOT NULL DEFAULT 0,
  tags          TEXT,                      -- JSON-Array als String
  -- FSRS-State (ts-fsrs Card):
  due           TEXT NOT NULL,             -- ISO UTC
  stability     REAL NOT NULL DEFAULT 0,
  difficulty    REAL NOT NULL DEFAULT 0,
  elapsed_days  REAL NOT NULL DEFAULT 0,
  scheduled_days REAL NOT NULL DEFAULT 0,
  learning_steps INTEGER NOT NULL DEFAULT 0,
  reps          INTEGER NOT NULL DEFAULT 0,
  lapses        INTEGER NOT NULL DEFAULT 0,
  state         INTEGER NOT NULL DEFAULT 0, -- 0=New 1=Learning 2=Review 3=Relearning
  last_review   TEXT,                       -- ISO UTC, nullable
  created_at    TEXT NOT NULL,
  updated_at    TEXT NOT NULL
);
CREATE INDEX idx_cards_deck ON cards(deck_id);
CREATE INDEX idx_cards_due  ON cards(due);

-- reviews  (unveränderliche Historie -> Quelle aller Statistik)
CREATE TABLE reviews (
  id            INTEGER PRIMARY KEY AUTOINCREMENT,
  card_id       TEXT NOT NULL REFERENCES cards(id) ON DELETE CASCADE,
  deck_id       TEXT NOT NULL,
  rating        INTEGER NOT NULL,          -- 1=Again 2=Hard 3=Good 4=Easy
  state_before  INTEGER NOT NULL,
  reviewed_at   TEXT NOT NULL,             -- ISO UTC
  elapsed_ms    INTEGER,                   -- Antwortzeit (optional)
  scheduled_days REAL,                     -- Intervall nach diesem Review
  local_day     TEXT NOT NULL             -- "YYYY-MM-DD" lokale Zeitzone (Streak-Aggregation)
);
CREATE INDEX idx_reviews_card ON reviews(card_id);
CREATE INDEX idx_reviews_day  ON reviews(local_day);

-- settings  (key/value, getypt in der App)
CREATE TABLE settings (
  key   TEXT PRIMARY KEY,
  value TEXT NOT NULL                       -- JSON
);
-- Defaults: daily_goal=5, theme="system", timezone=<device>, flags{}, freeze_available=true

-- streak_log  (pro lokalem Tag ein Eintrag; abgeleitet, aber gecached)
CREATE TABLE streak_log (
  local_day      TEXT PRIMARY KEY,          -- "YYYY-MM-DD"
  reviews_count  INTEGER NOT NULL DEFAULT 0,
  goal_met       INTEGER NOT NULL DEFAULT 0,
  freeze_used    INTEGER NOT NULL DEFAULT 0
);
```

---

## 3. Entscheidung: LaTeX-Rendering — **KaTeX in WebView** ✅

Gewählt: **KaTeX, offline gebündelt, in einer `react-native-webview`**.

| Kriterium | KaTeX-WebView | react-native-math-view |
|---|---|---|
| Mehrzeilige Lösungswege (`aligned`, `\\`) | ✅ voll | ⚠️ eingeschränkt |
| Brüche/Wurzeln/Exponenten-Qualität | ✅ Referenz | ✅ ok |
| Markdown + LaTeX gemischt | ✅ (HTML-Template) | ❌ nur Formeln |
| Wartung/Aktualität | ✅ aktiv | ⚠️ unregelmäßig, RN-0.85/New-Arch-Risiko |
| Offline | ✅ Assets bundeln, kein CDN | ✅ |
| Kosten | ⚠️ WebView-Overhead pro Karte | ✅ leichter |

**Begründung:** Mathe-Lernen lebt von korrekt gesetzten mehrzeiligen Umformungen — genau die
Stärke von KaTeX und die Schwäche von math-view. Die Anforderung "mehrere Zeilen, Brüche,
Wurzeln" ist der Ausschlag.

**Performance-Mitigation (gegen WebView-Overhead, siehe Risiko §10):**
- **Eine** persistente WebView pro Karten-Screen, Inhalt per `postMessage`/`injectJavaScript`
  austauschen statt WebView neu zu mounten.
- KaTeX-Render im Auto-Mode (`renderMathInElement`), Höhe via `postMessage` an RN zurück.
- Assets aus `assets/katex/` lokal laden (`Asset`/`expo-file-system`), niemals CDN.
- Reiner Text/Markdown ohne `$…$` umgeht die WebView komplett (`Markdown.tsx` entscheidet).

---

## 4. Entscheidung: State-Management — **Zustand** ✅

Gewählt: **Zustand** für flüchtigen UI-/Session-State; **SQLite ist Single Source of Truth**
für persistente Daten.

**Begründung:**
- Lern-Session (aktueller Karten-Index, aufgedeckt/zugedeckt, Session-Zähler) ist häufig
  ändernder State → Zustand vermeidet Context-Re-Render-Kaskaden über den ganzen Baum.
- Minimaler Boilerplate, kein Provider-Wrapping nötig, gut testbar, winzig.
- Persistente Daten kommen über Repositories/Hooks aus SQLite — Stores cachen nur abgeleitete
  Werte (Streak, Settings) und werden bei App-Start hydriert.
- Context nutzen wir gezielt nur dort, wo es konzeptionell passt: **Theme** (selten geändert).

---

## 5. FSRS-Integration (`ts-fsrs`)

- **Persistenz:** Der ts-fsrs-`Card` wird 1:1 in den FSRS-Spalten der `cards`-Tabelle
  gespeichert (§2). `fsrs.ts` kapselt `toDbCard()` / `fromDbCard()` (Date ⇄ ISO-String,
  `State`-Enum ⇄ INTEGER).
- **Neuberechnung:** Beim Aufdecken zeigt `RatingBar` vier Optionen; mit dem gewählten Rating
  ruft `fsrs.next(card, now, rating)` → liefert neuen Card-State + `ReviewLog`.
  Wir schreiben in **einer Transaktion**: (1) `cards`-Update mit neuem State,
  (2) `reviews`-Insert (Historie), (3) `streak_log`-Upsert für `local_day`.
- **Parameter:** `request_retention` (Default 0.9), `maximum_interval`, `enable_fuzz=true`
  zentral konfigurierbar in `settings` → später in Einstellungen exponierbar.
- **Fällige Karten:** `due <= now` (UTC-Vergleich) je Deck/global; "Heute"-Screen nutzt
  `useDueCards`. Neue Karten (`state=New`) werden mit Tageslimit eingestreut.
- **Determinismus für Tests:** `now` und Fuzz injizierbar (Fuzz im Test deaktivierbar), damit
  `scheduler.test.ts` reproduzierbar ist.

---

## 6. Streak-Logik (exakt spezifiziert)

**Begriffe & Zeitzone**
- Maßgeblich ist der **lokale Kalendertag** des Geräts (`local_day = "YYYY-MM-DD"`),
  berechnet aus `reviewed_at` + Geräte-Zeitzone. Bei jedem Review wird `local_day` mitgeschrieben,
  damit nachträgliche Zeitzonenwechsel die Historie nicht verfälschen.
- Ein "Review zählt" nur, wenn eine Karte **tatsächlich bewertet** wurde (Insert in `reviews`).
  Reines App-Öffnen zählt nie.

**Wann ist ein Tag „erfüllt"?**
- `goal_met(day) = reviews_count(day) >= daily_goal` (Default 5, in Settings änderbar).
- `daily_goal` wird zum Zeitpunkt der Bewertung ausgewertet (spätere Zieländerung verändert
  vergangene `goal_met`-Flags nicht — Flags sind im `streak_log` eingefroren).

**Streak-Berechnung**
- Aktueller Streak = Anzahl aufeinanderfolgender erfüllter Tage, rückwärts ab heute (bzw. ab
  gestern, falls heute noch offen — heute „bricht" den Streak nicht vorzeitig).
- Längster Streak = Maximum über alle historischen Folgen.

**Freeze-Regel (1 Tag Puffer, nicht manipulativ)**
- Wird **genau ein** Kalendertag zwischen zwei erfüllten Tagen verpasst, gilt der Streak als
  fortgesetzt, sofern ein Freeze verfügbar ist (`freeze_used` markiert den Lückentag).
- Freeze-Budget: max. **1 gespeicherter Freeze**, regeneriert nach z. B. 7 erfüllten Tagen.
  Wird **automatisch** angewandt (kein Angst-Prompt). Zwei+ verpasste Tage in Folge → Streak
  beginnt neu.
- **Keine** Guilt-Trips, keine Fake-Dringlichkeit, kein Verlust-Countdown. Nur sachliche
  Anzeige: aktueller Streak, längster Streak, ob heute erfüllt.

**Implementierung**
- `streakEngine.ts` ist **reine Funktion**: `(streakLogRows, today, dailyGoal) => StreakState`.
  Voll unit-testbar mit konstruierten Tagereihen (inkl. Freeze-Kanten, Zeitzonenwechsel,
  DST-Übergang). `streak_log` ist nur der gecachte Input.

---

## 7. Import-Pipeline (JSON + CSV)

**Eintritt:** (a) iOS Share-Sheet / „Öffnen mit" (Share-Intent in `app.config.ts` registriert,
Dateiendungen/UTI für `.json`/`.csv`), (b) `expo-document-picker`. Beide münden in denselben
`import.tsx`-Flow: **Datei lesen → parsen → validieren → Vorschau → bestätigen → schreiben.**

**Schritte**
1. **Lesen** mit `expo-file-system` (Text). Größe begrenzen (Schutz).
2. **Format-Erkennung:** Endung + Inhalt (JSON beginnt `{`, sonst CSV-Heuristik).
3. **Parsen**
   - `parseJson.ts`: `flashlearn-v1`-Schema.
   - `parseCsv.ts`: Header `front,back[,tags,deck]`; robust gegen Quoting/Kommas/`\n`
     in Feldern (kleiner, getesteter CSV-Parser, kein schwergewichtiges Lib nötig).
4. **Validierung** (`validate.ts`, **Zod**): `front`/`back` Pflicht & nicht leer; optionale
   Felder → Defaults (`front_is_latex=false`, `tags=[]`, Deckname Fallback = Dateiname).
   Ergebnis ist ein `Result<Deck, ImportError[]>` — **nie eine Exception bis ins UI**.
5. **Duplikat-Handling**
   - Karten-ID vorhanden → Upsert nach `id` (Inhalt aktualisieren, **FSRS-State behalten**).
   - Keine ID → ID aus stabilem Hash(`front`+`back`) ableiten → idempotenter Re-Import.
   - Deck-Match per Name/ID; Nutzer wählt in Vorschau „in bestehendes Deck" vs. „neues Deck".
6. **Schreiben** in einer Transaktion; Teilfehler werden gesammelt und am Ende berichtet.

**Fehlertoleranz (Leitplanke):** Kaputte/teilweise Dateien crashen nie. Vorschau zeigt
„X gültige Karten, Y übersprungen (Grund)". Komplett unlesbare Datei → klare Meldung, kein Write.

**`.apkg`** — ENTSCHIEDEN: **voll implementieren** (nicht nur Stub). Bleibt dennoch ein
**isoliertes Modul** in `import/apkg/` hinter `flags.apkg`, damit Kern-MVP unabhängig stabil
bleibt. Umfang: Entzippen (`.apkg` = ZIP) → enthaltene SQLite (`collection.anki2`/`anki21`)
mit `expo-sqlite` öffnen → `notes`/`cards`/`col`(models) lesen → Felder per Modell-Template auf
`front`/`back` mappen → HTML/Anki-Cloze grob nach Markdown/LaTeX normalisieren → Medien (`media`-
Mapping) zunächst ignorieren/auslassen. Eigener Test mit kleinem Beispiel-`.apkg`. Siehe erhöhtes
Risiko in §10 (eigener Arbeits-Stream **H**, parallel, nicht MVP-blockierend).

---

## 8. Teststrategie (Jest + RNTL)

Kritische Logik = Pflicht (reine `src/domain/**`, schnell, kein Native nötig):
- **`scheduler.test.ts`** — fsrs-Wrapper: Serialisierung roundtrip; Rating-Übergänge
  (New→Learning→Review, Again→Relearning/Lapse++); deterministisch (Fuzz aus, fixes `now`).
- **`streakEngine.test.ts`** — aufeinanderfolgende/lückige Tage, Freeze-Anwendung &
  Erschöpfung, Zielwechsel, Zeitzonen-/DST-Kante, „heute noch offen bricht nicht".
- **`parseJson.test.ts` / `parseCsv.test.ts`** — gültig, fehlende optionale Felder→Defaults,
  kaputtes JSON/CSV → `Result.error` ohne Throw, Duplikat-/ID-Hash-Idempotenz, CSV-Quoting.
- **`computeStats.test.ts`** — Erfolgsquote, Lapses, „schwierigste Karten"-Sortierung,
  Karten/Tag-Aggregation aus konstruierter Review-Historie.
- **UI (leichtgewichtig, RNTL):** `Flashcard` Flip-Toggle, `RatingBar` löst korrektes Rating,
  Import-Vorschau rendert Fehlerzusammenfassung. (Reanimated/WebView gemockt.)

Repository-Tests laufen gegen In-Memory-SQLite, falls in Jest verfügbar; sonst Repos hinter
einem Interface gemockt — die **Domain-Logik** ist DB-unabhängig und damit der Testkern.

---

## 9. Arbeitspakete & Abhängigkeitsgraph (parallele Subagenten)

**Zuerst seriell (Fundament, blockiert alles):**
- **A0 — Scaffold:** `create-expo-app` in `flashlearn/`, tsconfig strict, babel/metro,
  jest-Setup, Ordnergerüst, Feature-Flags-Stub, leere Routen. → Commit `chore: scaffold`.

**Dann parallel (nach A0):**

```
A0 ─┬─► A: theme/Design-System + Navigation/Routing-Gerüst        (UI-Fundament)
    ├─► B: DB-Layer (client, migrations, schema, repositories) + Tests
    ├─► C: FSRS-Wrapper + Streak-Engine + Tests        (reine Logik, früh testbar)
    └─► D: Import-Parser JSON+CSV + Validierung + Tests (reine Logik, früh testbar)

(B,C,D fertig) ─┬─► E: Lernmodus-UI (Flip, Bewertung) + LatexView/Markdown
                │      braucht: B(persist), C(scheduling), A(theme)
                └─► F: Statistik-Dashboard + Streak-UI/Animation
                       braucht: B(reviews), C(streak), A(theme)

(B,D fertig) ─► H: .apkg-Import (entzippen + SQLite + Mapping) hinter flags.apkg  [parallel]

(E,F,H) ─► G: Import-Screen-Verdrahtung + Share-Intent + Settings + README + Beispiel-Decks
```

- **Logik-Agenten B, C, D laufen sofort parallel** und sind ohne UI testbar (Kernrisiko früh
  abgesichert). **A** läuft daneben (kein Logik-Block).
- **E, F** starten, sobald B/C/D grün und A steht.
- **H** (.apkg) läuft isoliert parallel (braucht B + Import-Normalisierung aus D), blockiert
  das MVP nicht.
- **G** integriert und schließt ab.

---

## 10. Risiken

| Risiko | Wirkung | Gegenmaßnahme |
|---|---|---|
| **KaTeX-WebView-Performance** (viele Karten, Flip-Latenz) | Ruckeln, langsames Aufdecken | Persistente Single-WebView + `postMessage`-Inhaltstausch; Höhen-Callback; reiner Text umgeht WebView; ggf. Pre-Render nächster Karte. |
| **`.apkg`-Parsing** (gezippte SQLite, komplexes Schema, Cloze, Medien, Templates) — jetzt **voll** im Scope | Hoher Aufwand, viele Edge-Cases (Modelle/Templates, HTML, Cloze, Medien) | Isoliertes Modul hinter `flags.apkg` (Kern-MVP entkoppelt); paralleler Stream **H**; Medien im ersten Wurf ausgelassen; defensives Parsing + `Result`-Typ; eigener Test mit Beispieldatei. Nicht MVP-blockierend. |
| **App-Store-Review 4.3 (Spam/Vorlagen-App)** | Ablehnung bei Veröffentlichung | Eigenständiges Design-System, echte Funktion (lokale Stats/FSRS), kein Template-Look; klares Nischen-Wertversprechen (Mathe-LaTeX-Lernen). Veröffentlichung ist optional/„später". |
| **New-Arch-Kompatibilität von Libs** (reanimated, webview, math-Libs auf RN 0.85) | Build-/Runtime-Fehler | Nur New-Arch-fähige, gepflegte Libs (reanimated, react-native-webview, ts-fsrs); math-view bewusst vermieden (§3). |
| **expo-sqlite in Jest** (kein Native) | Repo-Tests evtl. nicht lauffähig | Domain-Logik DB-frei halten; Repos hinter Interface mockbar; In-Memory nur wo möglich. |
| **Zeitzonen/DST bei Streak** | Falsche Streak-Brüche | `local_day` beim Review einfrieren; Engine als reine, mit DST-Kanten getestete Funktion. |
| **Import-Sicherheit** (riesige/bösartige Dateien) | Crash/OOM | Größenlimit, defensives Parsen, `Result`-Typ, niemals throw bis UI. |

---

## 11. Commit-Reihenfolge (Phase 2, je logische Gruppe)

`chore: scaffold` → `feat: theme/design-system` → `feat: db layer (+tests)` →
`feat: fsrs scheduler + streak engine (+tests)` → `feat: import json/csv (+tests)` →
`feat: study screen + latex rendering` → `feat: stats dashboard + streak ui` →
`feat: import screen + share-intent + settings` → `docs: README + sample decks`.
Jeder Commit für sich kohärent.

---

## 12. Entscheidungen & letzte offene Punkte

**Bereits entschieden:**
- **Projektort:** eigenes, **neues Repo unter `drixber`** (nicht in `comparch-tutorium`).
- **`.apkg`:** **voll implementieren** (isoliertes Modul, Stream H — §7/§10).
- **UI-Sprache:** **Deutsch** (einsprachig, kein i18n-Overhead).

**Noch vor dem Bau zu bestätigen:**
1. **Owner-Schreibweise:** „deixber" war vermutlich ein Tippfehler für **`drixber`**
   (= GitHub-Owner dieser Session) — bitte bestätigen.
2. **Repo-Name** des neuen Repos (Vorschlag: `flashlearn`).
3. **Sichtbarkeit:** privat (empfohlen, da in Entwicklung) oder öffentlich?
4. **Bundle-ID / App-Name** für `app.config.ts` (Vorschlag: `com.drixber.flashlearn`).

> **HARTER STOPP.** Ich lege noch **kein** Repo an und baue nichts, bis du „go"/„umsetzen" sagst.
