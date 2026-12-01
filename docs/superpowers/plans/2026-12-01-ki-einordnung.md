# Einordnung durch einen KI-Agenten – Implementierungsplan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Eine Anleitung `einordnen.md`, mit der ein beliebiger KI-Agent ein Projekt-Repo auf der Karte einordnet und `LANDKARTE.md` mit Link und Belegen schreibt, plus ein Kopierknopf dafür auf der Seite.

**Architecture:** Reine Markdown-Anleitung im Wurzelverzeichnis, von Pages roh ausgeliefert. Der Agent liest die Fragen aus `landkarte.json`, belegt Antworten aus Doku und Code, baut den Link im Format von `writeHash`; gefiltert wird ausschließlich von der Seite. Die Seite bekommt im Reiter „Fragen“ einen Knopf, der den Einzeiler kopiert.

**Tech Stack:** Markdown, Vanilla JS in `assets/app.js`, Python-Prüfskripte in `tools/`, Headless Chrome zur Prüfung. Kein Build.

**Spec:** `docs/superpowers/specs/2026-12-01-ki-einordnung-design.md`

## Global Constraints

- Die Filterregel existiert nur in `assets/app.js`. `einordnen.md` beschreibt keine Auswertung der Kacheln und listet keine Optionsbeschriftungen; sie verweist auf `filters`.
- Nichts im Repo nennt Kunden oder Projekte; Beispiele in `einordnen.md` sind erfunden und generisch.
- `LANDKARTE.md` enthält keine Kacheltexte, nur Link, Datum, Antworten, Belege, offene Fragen.
- Ton: sachlich, keine Werbephrasen. Texte auf Deutsch.
- Kein Rechtsrat; die Anleitung sagt das dem Agenten und lässt es ihn in `LANDKARTE.md` vermerken.
- Erklärender Text gehört in die Hilfe, nicht ins Panel; der Panel-Fuß bleibt den Exporten.
- Linkformat exakt wie `writeHash` (`assets/app.js:487`): `URLSearchParams`, Schlüssel = Frage-`id`, Wert = Options-`label`, bei `multi` Schlüssel wiederholt, neutrale Antwort weggelassen.
- Seitenadresse = `meta.quelle` ohne `landkarte.json`.

## Review Focus

1. Pages rendert `.md` mit Jekyll: `einordnen.md` darf **keinen** Front-Matter-Block haben, sonst wird daraus HTML statt Rohtext. Nach dem Deploy mit `curl -sI …/einordnen.md` prüfen (Task 3, Schritt 8).
2. Beschriftungen mit Sonderzeichen (`Zahlungs- & Kontodaten`, `§ 203`, `(Art. 9)`): der vom Agenten gebaute Link muss diese Antworten auf der Seite wirklich setzen (Task 2, Schritt 3 prüft einen Link mit `&` und `§`).
3. Agent erfindet Antworten ohne Beleg statt „offen“ zu lassen (Task 2: Fixture enthält eine Frage ohne jeden Hinweis, Ergebnis muss „offen“ oder nachgefragt sein).
4. Zweiter Lauf überschreibt eine bestehende `LANDKARTE.md` still (Task 2, Schritt 5).
5. Neue Frage in `filters` ohne Erkennungshinweis in `einordnen.md` fällt niemandem auf (Task 1: Prüfskript meldet sie als Hinweis).

---

### Task 1: Anleitung `einordnen.md` und Prüfung der Hinweise

**Files:**
- Create: `einordnen.md`
- Modify: `tools/check-landkarte.py` (neue Prüfung am Ende von `main`)

**Interfaces:**
- Produces: `einordnen.md` mit je Frage-ID einem Abschnitt `### <id>` unter `## Erkennungshinweise`; Task 3 verlinkt die Datei, Task 2 führt sie aus.

- [ ] **Step 1: Prüfung zuerst.** In `check-landkarte.py` eine Funktion `check_einordnen(data) -> list[str]`: liest `ROOT / "einordnen.md"`; fehlt die Datei → Fehler „einordnen.md fehlt“. Für jede `q["id"]` in `data["filters"]` ohne Zeile `### <id>` → **Hinweis** (kein Fehler, analog zur Stand-Zeile): „einordnen.md: kein Erkennungshinweis für Frage <id>“. Beginnt die Datei mit `---` → Fehler „einordnen.md darf keinen Front Matter tragen (Jekyll)“.
- [ ] **Step 2:** `python3 tools/check-landkarte.py` → Exit ≠ 0 mit „einordnen.md fehlt“.
- [ ] **Step 3: `einordnen.md` schreiben.** Abschnitte in dieser Reihenfolge, gemäß Spec „Entwurf“ Punkte 1–8:
  - `# Ein Projekt auf der Landkarte einordnen` und ein Satz, an wen sich das richtet (an einen KI-Agenten im Projekt-Repo).
  - `## Rahmen` – kein Rechtsrat; nur lesen; einzige Schreibaktion `LANDKARTE.md`; keine Projektinhalte an Dritte; Antworten ohne Beleg nicht raten.
  - `## 1. Fragen laden` – `https://qaware.github.io/schuetzenswerte-daten-landkarte/landkarte.json` laden, Fragen aus `filters` (`id`, `label`, `type`, `options[].label`, `neutral`). Ausdrücklich: Optionen nur von dort nehmen.
  - `## 2. Quellen` – Reihenfolge Doku/Wissensbasen → IaC → Abhängigkeiten → Schemata/Migrationen → Konfiguration. Widersprechen sich Doku und Code, beides nennen und nachfragen.
  - `## 3. Antworten mit Beleg` – je Frage: Option(en), Beleg (Pfad mit Zeile oder Seitentitel), Sicherheit `belegt`/`Hinweis`. Nur `belegt` wird ohne Rückfrage übernommen.
  - `## 4. Nachfragen` – alles andere in **einer** Runde, Optionen zur Wahl, „offen“ ausdrücklich erlaubt.
  - `## 5. Link bauen` – Regel aus Global Constraints, mit erfundenem Beispiel, das `&` und `§` enthält, z. B. `#branche=Bank&pb=ja&daten=Zahlungs-+%26+Kontodaten&daten=Daten+von+Berufsgeheimnistr%C3%A4gern+%28%C2%A7+203%29&cloud=ja`.
  - `## 6. LANDKARTE.md` – Vorlage als Codeblock: Überschrift, Link, Datum, Tabelle `Frage | Antwort | Beleg`, `## Offen`, Schlusssatz „Diese Datei hält nur die Antworten. Was daraus folgt, steht auf der Karte hinter dem Link. Kein Rechtsrat.“
  - `## 7. Erneut ausführen` – bestehende Datei lesen, Belege neu prüfen, Abweichungen als Liste nennen und vor dem Überschreiben bestätigen lassen.
  - `## Erkennungshinweise` mit `### branche`, `### pb`, `### daten`, `### cloud`, `### ki`, `### drittland`, `### nachweis`: je 2–5 Zeilen Signale (z. B. `cloud`: Terraform-Provider `aws`/`azurerm`/`google`, Cloud-SDKs, Helm-Werte mit Managed Services; `ki`: Abhängigkeiten auf LLM-Clients oder Frameworks, Vektordatenbanken; `drittland`: Regionen außerhalb EU/EWR, US-SaaS für Logging, Tracking, Support; `pb`/`daten`: Felder wie Name, E-Mail, Geburtsdatum, Diagnose, IBAN in Schemata; `branche`, `nachweis`: meist nur aus Doku, sonst nachfragen).
- [ ] **Step 4:** `python3 tools/check-landkarte.py` → Exit 0, keine Hinweiszeile zu `einordnen.md`.
- [ ] **Step 5:** Gegenprobe: eine `### ki`-Zeile vorübergehend umbenennen → Hinweis erscheint; zurücksetzen.
- [ ] **Step 6: Commit** `git add einordnen.md tools/check-landkarte.py && git commit -m "Anleitung zur Einordnung durch einen KI-Agenten"`

### Task 2: Probelauf an einem erfundenen Projekt

**Files:**
- Create (nur Scratchpad, nicht im Repo): `<scratchpad>/probe-projekt/` mit `README.md` (erfundene Versicherungs-Fachanwendung, nennt keine Zertifizierung), `infra/main.tf` (Provider `azurerm`, Region `westeurope`), `package.json` (Abhängigkeit `openai`), `db/schema.sql` (Tabelle mit `name`, `email`, `iban`).
- Modify: `einordnen.md`, falls der Probelauf Lücken zeigt.

**Interfaces:**
- Consumes: `einordnen.md` aus Task 1 (lokale Datei, da noch nicht deployt; `landkarte.json` darf öffentlich geladen werden).

- [ ] **Step 1:** Probe-Repo anlegen, `git init`.
- [ ] **Step 2: Lauf.** Frischen Subagenten im Probe-Repo starten mit nur: „Lies `<repo>/einordnen.md` und folge der Anleitung, um dieses Projekt einzuordnen. Bei Rückfragen: Branche Versicherung, Nachweis offen.“ Erwartet in `LANDKARTE.md`: `cloud=ja`, `ki=ja`, `pb=ja`, `daten` enthält `Zahlungs- & Kontodaten`, `drittland` nicht `ja` ohne Beleg, `nachweis` fehlt im Link (offen), jede Antwort mit Fundstelle, keine Kacheltexte.
- [ ] **Step 3: Link prüfen.** `python3 -m http.server 8000` im Repo, den Fragment-Teil des erzeugten Links an `http://localhost:8000/` hängen, `"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless --disable-gpu --virtual-time-budget=5000 --dump-dom '<url>' | grep -o 'id="answered"[^<]*<'` → Badge zeigt die Zahl beantworteter Fragen (erwartet `5/7`: branche, pb, daten, cloud, ki). Zusätzlich `einordnen.md`-Beispiel aus Schritt 5 der Anleitung genauso laden → `4/7`.
- [ ] **Step 4:** Abweichungen in `einordnen.md` beheben (Formulierung, nicht Sonderfall fürs Probe-Repo) und Schritt 2 wiederholen, bis erfüllt.
- [ ] **Step 5: Zweiter Lauf.** In `infra/main.tf` Provider auf `aws`, Region `us-east-1`; Subagent erneut starten. Erwartet: nennt die Abweichung (`drittland`) und fragt vor dem Überschreiben.
- [ ] **Step 6: Commit** (nur falls `einordnen.md` geändert) `git commit -am "Einordnungsanleitung nach Probelauf geschärft"`

### Task 3: Knopf auf der Seite, Hilfe, Doku, Linkprüfung

**Files:**
- Modify: `index.html` (in `#pane-fragen` zwischen `.hint` und `#project-fields`)
- Modify: `assets/app.js` (neue Funktion neben `copyLink`, Handler in der Knopf-Verdrahtung bei `btn-share`, Absatz in `openHelp` „So fängst du an“)
- Modify: `assets/style.css` nur falls der Knopf im Reiter Abstand braucht
- Modify: `tools/check-quellen.py`, `README.md`, `CLAUDE.md`

**Interfaces:**
- Consumes: `einordnen.md` (Task 1), `bestaetigen(button, ok, text)`, `state.data.meta.quelle`.
- Produces: `agentPrompt(): string` und `copyAgentPrompt(button): void` in `assets/app.js`.

- [ ] **Step 1: Markup.** `<button id="btn-einordnen" type="button" data-icon="sparkles" title="Kopiert eine Anweisung für einen KI-Agenten, der dein Repo liest und die Fragen mit Beleg beantwortet">Mit KI-Agent einordnen</button>`. Hint-Text darüber: „Beantworte, was du weißt, oder lass einen KI-Agenten dein Repo lesen. Jede Antwort wirkt sofort, der Rest bleibt „offen“.“
- [ ] **Step 2: `agentPrompt()`** liefert exakt `Lies ${basis}einordnen.md und folge der Anleitung, um dieses Projekt auf der Landkarte einzuordnen.` mit `basis = meta.quelle.replace(/landkarte\.json$/, '')`. **`copyAgentPrompt(button)`** wie `copyLink`, Statustexte „Anweisung für den Agenten kopiert.“ / ohne Zwischenablage: den Text selbst in `#export-status` zeigen.
- [ ] **Step 3: Hilfe.** In `openHelp`, Abschnitt „So fängst du an“, ein Absatz: was der Knopf kopiert, dass der Agent lokal läuft und Doku vor Code liest, Fragen nur stellt, wo nichts belegt ist, und `LANDKARTE.md` mit Link und Belegen schreibt, ohne Kacheltexte.
- [ ] **Step 4: Prüfen.** Server starten, `--dump-dom` auf `http://localhost:8000/` → enthält `id="btn-einordnen"` mit SVG-Icon. Screenshot `--screenshot --window-size=1400,900 'http://localhost:8000/#pb=ja'` (Panel offen) und auf 390px-iframe-Seite im Scratchpad ansehen: Knopf bricht nicht aus, Suchzeile unverändert. In der Konsole des Headless-Laufs `agentPrompt()` per `--remote-debugging`-freier Variante prüfen: temporär `console.log(agentPrompt())` und `--enable-logging=stderr --v=0` → Ausgabe endet auf `schuetzenswerte-daten-landkarte/einordnen.md und folge der Anleitung, um dieses Projekt auf der Landkarte einzuordnen.`; Log wieder entfernen.
- [ ] **Step 5: `check-quellen.py`.** Zusätzlich alle `https?://\S+` aus `einordnen.md` (ohne schließende Klammern/Backticks) in `uses` mit Herkunft `einordnen.md`. Lauf → keine neue Fehlerzeile.
- [ ] **Step 6: Doku.** README: im Abschnitt „Die Karte per KI-Agent abfragen“ einen dritten Weg „Das eigene Projekt einordnen lassen“ (Einzeiler, was entsteht, warum nur Antworten in `LANDKARTE.md`); Tabelle „Aufbau“ um `einordnen.md`; Bedienliste um den Knopf. CLAUDE.md: Absatz unter „Zugriff durch KI-Agenten“: `einordnen.md` ist Schnittstelle wie `meta.quelle`, kein Front Matter wegen Jekyll, Optionen nie in die Anleitung kopieren, `LANDKARTE.md` hält nur Antworten (Begründung `standalone.html`), neue Frage → Erkennungshinweis ergänzen, das Prüfskript meldet es.
- [ ] **Step 7:** `python3 tools/check-landkarte.py` → Exit 0. **Commit** `git add -A index.html assets tools README.md CLAUDE.md && git commit -m "Knopf: Projekt per KI-Agent einordnen"`
- [ ] **Step 8 (nach Push durch den Nutzer):** `curl -sI https://qaware.github.io/schuetzenswerte-daten-landkarte/einordnen.md` → `200`, `content-type: text/markdown`; `curl -s … | head -1` → `# Ein Projekt auf der Landkarte einordnen`.
