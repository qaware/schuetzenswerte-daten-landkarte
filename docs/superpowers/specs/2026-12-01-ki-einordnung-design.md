# Einordnung eines Projekts durch einen KI-Agenten

## Absicht

Projektmitglieder sollen ihr Vorhaben auf der Karte einordnen, ohne Fragen zu beantworten, die
Dokumentation oder Code schon beantworten. Vorbild ist der Installations-Wizard von PostHog: ein
Agent untersucht das Repo, fragt nur nach, was er nicht belegen kann, und liefert die Sicht des
Projekts auf der Karte.

## Ziele, Nicht-Ziele, Anti-Ziele

- Ziel: ein Agent beantwortet die Fragen aus `filters` mit Beleg, fragt den Rest nach und liefert
  den Link mit den Antworten im Fragment.
- Ziel: eine kleine Antwortdatei `LANDKARTE.md` im Projekt, die man erneut prüfen lassen kann.
- Nicht-Ziel: eine eigene Auswertung der Kacheln. Die Filterregel bleibt allein in `assets/app.js`.
- Anti-Ziel: Kacheltexte oder eine Kopie der Karte im Projekt-Repo. Das veraltet still, siehe
  `standalone.html`.
- Anti-Ziel: geratene Antworten. Ohne Beleg bleibt eine Frage „offen“ oder wird nachgefragt.

## Ansätze

1. **Eine Anleitung `einordnen.md`, auf Pages ausgeliefert, plus Kopierknopf auf der Seite.**
   Gewählt. Läuft mit jedem Agenten, kein Build, keine Installation, liest die Fragen zur Laufzeit.
2. Ein Claude-Code-Plugin mit `/landkarte`. Bessere Rückfragen, aber nur ein Werkzeug und etwas
   zu installieren und zu versionieren. Später als dünne Hülle um 1 möglich.
3. Ein `npx`-CLI wie bei PostHog. Verworfen: API-Schlüssel, Build-Schritt, und es bildet die
   Filterregel ein zweites Mal nach.

Für die lokale Landkarte wurde die Antwortdatei gewählt, nicht ein Checklisten-Abbild und nicht
eine Offline-Kopie, weil nur die Antworten zum Projekt gehören und nur sie nicht veralten, solange
sich das Projekt nicht ändert.

## Entwurf

**`einordnen.md` im Wurzelverzeichnis**, neben `landkarte.json` und wie diese Teil der
Schnittstelle. Deutsch, an einen Agenten gerichtet. Inhalt:

1. Rahmen: kein Rechtsrat; nur lesen, einzige Schreibaktion ist `LANDKARTE.md`; keine
   Projektinhalte an Dritte senden.
2. `landkarte.json` von `meta.quelle` laden und die Fragen aus `filters` nehmen, nicht aus der
   Anleitung. Eine neue Frage bleibt damit eine reine Datenänderung.
3. Quellen in dieser Reihenfolge: Dokumentation und Wissensbasen (README, `docs/`, ADRs, Wikis,
   Confluence, falls der Agent Zugriff hat), dann Infrastrukturcode, Abhängigkeiten,
   Datenschemata, Konfiguration.
4. Je Frage: Antwort exakt als Beschriftung einer Option, Beleg als Fundstelle (Datei, Seite),
   Sicherheit. Hinweise je Frage-ID, woran man eine Antwort erkennt, etwa Provider in Terraform
   für `cloud`, LLM-Clients für `ki`, Regionen und US-SaaS für `drittland`, Schemafelder für `pb`
   und `daten`. Fehlt zu einer Frage ein Hinweis, arbeitet der Agent mit ihrem Text.
5. Was nicht belegt ist, in einer Runde nachfragen, mit den Optionen zur Auswahl; „offen“ ist
   eine zulässige Antwort. Branche und Nachweis werden meist nachgefragt.
6. Link bauen: Adresse der Seite aus `meta.quelle`, Fragment wie in `writeHash`, also
   Beschriftungen, URL-kodiert, bei `multi` der Schlüssel wiederholt, neutrale Antworten weglassen.
7. `LANDKARTE.md` schreiben: Link, Datum, Tabelle Frage, Antwort, Beleg; offene Fragen; ein
   Satz, dass die Inhalte auf der Karte stehen und die Datei nur Antworten hält.
8. Gibt es `LANDKARTE.md` schon, die Belege neu prüfen und Abweichungen nennen, statt still zu
   überschreiben.

**Auf der Seite:** im Reiter „Fragen“ von „Mein Projekt“ ein Knopf „Mit KI-Agent einordnen“
(Icon Funken), der einen Einzeiler kopiert: „Lies <Adresse>/einordnen.md und folge der Anleitung,
um dieses Projekt einzuordnen.“ Die Adresse kommt aus `meta.quelle`. Der Knopf trägt einen
`title`, die Erklärung steht in der Hilfe, nicht im Panel. Der Fuß bleibt den Exporten.

**Dazu:** README-Abschnitt, Absatz in CLAUDE.md, `check-quellen.py` prüft Adressen in
`einordnen.md` mit.

## Dem Umsetzenden überlassen

Genaue Formulierung der Anleitung und der Erkennungshinweise, Platz des Knopfs im Reiter,
Testabdeckung im bestehenden JS-Test (Knopf kopiert eine Adresse, die auf `einordnen.md` endet).
