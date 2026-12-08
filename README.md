# Landkarte: Umgang mit besonders schützenswerten Daten

**https://qaware.github.io/schuetzenswerte-daten-landkarte/**

Eine hexagonale Landkarte zur Orientierung in Projekten, in denen besonders schützenswerte Daten
verarbeitet werden. Sie soll einordnen helfen, nicht standardisieren: wenn es etwas gibt, das man
kennen sollte, ist es gut, wenn es auf der Karte steht.

Das Ziel ist Orientierung und Wissensaufbau, kein Prozess und kein Framework.

**Für wen:** Projektmitglieder bei QAware, von Entwicklung über Business-Analyse und Architektur bis
Projektleitung. Die Karte setzt kein Vorwissen in Datenschutz oder Informationssicherheit voraus.
Der Text dazu steht in `meta.zielgruppe` und erscheint in der Hilfe.

**Kein Rechtsrat.** Verbindliche Aussagen kommen von Datenschutzbeauftragten, Legal und den
zuständigen Aufsichtsbehörden. Regulatorik veraltet, Stand und Fristen bitte an der Quelle prüfen.

Inspiriert von und gedacht als Ergänzung zur
[T-Landkarte](https://qa-thomas-kothmayr.github.io/t-landkarte/), die allgemeine
Engineering-Kompetenzen abdeckt. Wo sich Themen überschneiden, verweist diese Karte dorthin,
statt sie zu doppeln.

## Bedienung

- Ziehen verschiebt die Karte von jeder Stelle aus, auch von einer Kachel, Mausrad zoomt, `+` und `-` ebenfalls
- Drei Zoomstufen: ganz herausgezoomt die Inselnamen, dann die Bereichsnamen, dann die Kacheltitel
- Weiter heraus als die Gesamtansicht geht nicht, und die Karte lässt sich nicht aus dem Bild schieben
- Klick oder Enter auf eine Kachel öffnet die Details
- „Hilfe“ erklärt die drei Achsen: was die Farben, die Inseln und die Bereiche bedeuten
- Die Suche findet Titel, Synonyme und Kacheltexte und zeigt die Treffer als Liste unter dem Suchfeld, Enter öffnet den ersten
- „Auf der Karte zeigen“ in der Detailansicht zoomt auf die Kachel und lässt sie aufleuchten
- „Mein Projekt“ hebt die Kacheln hervor, die für ein Vorhaben zu klären sind, listet sie nach Projektphase und gibt sie als Markdown heraus: als Checkliste für Menschen oder als Kontext für einen KI-Agenten, siehe unten
- „Mit KI-Agent einordnen“ kopiert eine Anweisung, mit der ein Agent die Fragen aus dem eigenen Repo beantwortet, siehe unten
- Jede Frage dort steht anfangs auf „offen“, ist also noch nicht beantwortet und engt nichts ein. Ein Klick auf die gewählte Antwort führt dorthin zurück
- Aus den Antworten ergeben sich drei Zustände: kräftig heißt gesichert relevant, halb zurückgenommen heißt offen, weil noch eine unbeantwortete Frage darüber entscheidet, blass heißt ausgeschlossen. „nein“ schließt aus und ist deshalb nicht dasselbe wie „offen“
- Die Adresse enthält die Antworten und die geöffnete Kachel, etwa `#branche=Versicherung&pb=ja&kachel=testdaten`. Wer sie weitergibt, gibt die Sicht mit

## Lokal starten

```
python3 -m http.server 8000
```

Dann `http://localhost:8000` öffnen. Ein Webserver ist nötig, weil der Viewer
`landkarte.json` per `fetch` holt.

## Aufbau

| Pfad | Inhalt |
| --- | --- |
| `landkarte.json` | die Daten, einzige Quelle der Wahrheit |
| `index.html` | die Seite |
| `einordnen.md` | Anleitung für einen KI-Agenten, der ein Projekt-Repo einordnet |
| `assets/app.js`, `assets/style.css` | der Viewer |
| | darin `layer-sea`: Wellen, von denen einige langsam atmen, Schiffe und eine Windrose, gesät gestreut, unter der Küste und ohne Ereignisse |
| `tools/check-landkarte.py` | prüft die Daten, von Hand laufen lassen |
| `tools/check-quellen.py` | ruft alle Quellen ab und meldet tote Adressen, von Hand laufen lassen |

`index.html` und `landkarte.json` liegen absichtlich im Wurzelverzeichnis: GitHub Pages liefert
von dort aus, und der Pfad zu den Daten ist Teil der Schnittstelle, siehe „Für Agenten". Der
Viewer holt `landkarte.json` relativ zum Dokument, nicht relativ zum Skript.

## Datenmodell

Drei unabhängige Achsen ordnen jede Kachel ein.

**Dimension** bestimmt die Farbe und beantwortet eine Frage: welche Daten habe ich, was gilt dafür,
wie baue ich es sicher, wie halte ich es sicher und weise es nach, wie gehe ich vor.
Die Grenze zwischen Architektur und Betrieb verläuft an der Frage, ob es eine Entwurfsentscheidung
ist oder etwas, das wiederkehren und nachweisbar sein muss.

**Insel** ist der fachliche Bereich. Der Kern ist branchenneutral, die Archipele enthalten nur
Domänenspezifisches. Was allgemein gilt, bleibt im Kern und wird von dort referenziert.

**Bereich** ist die zweite Ebene innerhalb einer Insel und gruppiert zusammengehörende Kacheln.

```json
"pseudonymisierung": {
  "title": "Pseudonymisierung",
  "area": "maskierung",
  "dimension": "architektur",
  "triggers": ["pb:ja"],
  "aliases": ["pseudonymization", "Ersetzen von Kennungen"],
  "what": "...",
  "why": "...",
  "when": "...",
  "tlandkarte": "Verschlüsselung"
}
```

Die Fragen im Projektfilter stehen selbst in `filters`, und der Viewer liest sie von dort. Eine
neue Frage ist deshalb eine reine Datenänderung, ohne Eingriff in den Code.

`phase` ist Pflicht und sagt, in welcher Projektphase eine Kachel zuerst zu klären ist. Die Phasen
stehen in `phases`. Sie sind kein weiterer Filter, sondern ordnen nur die Ergebnisliste und die
Checkliste, damit man sieht, was jetzt dran ist. Eine Kachel hat genau eine Phase, die früheste.

`kundenfrage` ist optional: eine Frage, die man dem Kunden zu dieser Kachel stellt. Sie steht
nur dort, wo die Antwort tatsächlich beim Kunden liegt, und erscheint in der Detailansicht und
in beiden Exporten.

`triggers` steuert den Projektfilter, mehrere Tags wirken als Oder-Verknüpfung. Ausnahme sind
die Brancheninseln, die in `islands` `voraussetzung: "branche"` tragen: dort entscheidet allein
das Branchen-Tag, siehe die Filterregel unten. `immer` heißt, dass
die Kachel in jedem Projekt mit schützenswerten Daten zu klären ist. `aliases` ist für die Suche da
und der Grund, warum jemand die Kachel auch findet, wenn er ein anderes Wort benutzt.

`qaware` ist optional und verweist auf die Seiten im internen Confluence, in denen QAware das
Thema regelt, etwa die Richtlinie zur Informationsklassifizierung. Es stehen nur Titel und
Adresse darin, kein Inhalt; ohne QAware-Zugang führen die Links ins Leere.

```json
"qaware": [
  { "label": "Richtlinie Informationsklassifizierung", "url": "https://qaware-confluence.atlassian.net/wiki/spaces/..." }
]
```

`quellen` und `stand` sind optional. `quellen` verweist auf die Primärquelle, also Gesetzestext,
Behörde oder Herausgeber, nicht auf Kommentare. `stand` ist der Monat, in dem der Kacheltext
zuletzt gegen die Quelle geprüft wurde, als `2026-11`. Beides erscheint in der Detailansicht
und im Agenten-Kontext.

```json
"quellen": [{ "label": "Verordnung (EU) 2016/679 (EUR-Lex)", "url": "https://eur-lex.europa.eu/eli/reg/2016/679/oj" }],
"stand": "2026-11"
```

In `meta` steht neben Titel und Disclaimer die Adresse `quelle`, unter der die Datei öffentlich
liegt. Sie ist Teil der Schnittstelle: der Agenten-Kontext gibt sie mit, damit ein Modell bei
Bedarf die vollständigen Daten nachladen kann.

## Kacheln ergänzen

Eine Kachel steht für einen Begriff, den jemand tatsächlich nachschlagen würde. Varianten gehören
in den Text, nicht in eigene Kacheln, sonst wird die Karte unlesbar.

1. Eintrag in `tiles` ergänzen, `area` und `dimension` müssen zu vorhandenen Einträgen passen
2. Neue Bereiche brauchen einen Eintrag in `areas` mit `island` und `lattice`
3. `python3 tools/check-landkarte.py` laufen lassen
4. Die Kachel auf der Karte ansehen. Bricht der Titel mitten im Wort, ein weiches
   Trennzeichen `\u00ad` an die Wortgrenze setzen, etwa `Geschäfts\u00adgeheimnisse`

Zwei Regeln, die sich nicht prüfen lassen und deshalb hier stehen:

**`immer` heißt immer.** Eine Kachel mit diesem Trigger erscheint in jedem Projekt. Wenn ihr
`when` eine Bedingung nennt, ist entweder der Trigger falsch oder der Text. Das war bei DSGVO,
Auftragsverarbeitung und Art. 32 der Fall: sie trugen `immer` und schrieben daneben, dass sie
personenbezogene Daten voraussetzen. Ein Projekt ohne Personenbezug bekam sie trotzdem.

**Ein Trigger reicht selten.** Eine Kachel gehört an jede Projekteigenschaft, wegen der man sie
klären muss, nicht nur an die eine, die sie benennt. Die Option „Analytische Daten" wählte lange
genau eine Kachel aus, nämlich die, die so hieß; sinnvoll sind auch Anonymisierung,
Pseudonymisierung, Data Masking und Testdaten.

Das Layout wird aus den Daten berechnet und steht nicht in der JSON. `lattice` ist die Position
eines Bereichs im groben Raster seiner Insel, die Kacheln ordnen sich in Ringen um den Bereich an.

**Ein Bereich fasst sechs Kacheln.** Die Bereichs-Mittelpunkte liegen drei Hexzellen auseinander,
damit reicht ein Bereich genau einen Ring weit. Ein siebter Eintrag landet im zweiten Ring, und
dessen Zelle ist die Ring-1-Zelle des Nachbarn. Ob dabei wirklich zwei Kacheln übereinander
liegen, hängt von der Reihenfolge in `landkarte.json` ab, fällt also nicht zuverlässig auf.
`tools/check-landkarte.py` prüft genau das, zusammen mit Pflichtfeldern, Referenzen und
Insel-Abständen.
Wer mehr als sechs Kacheln in einem Bereich braucht, teilt den Bereich.

## Die Karte per KI-Agent abfragen

Die Karte ist bewusst eine einzelne offene Datei, damit ein Agent sie ohne Umweg lesen kann.
Es gibt drei Wege. Die ersten beiden unterscheiden sich darin, wer filtert, der dritte darin,
wer die Fragen beantwortet.

### Den Agenten selbst lesen lassen

Die Daten liegen ohne Anmeldung unter einer stabilen Adresse:

```
https://qaware.github.io/schuetzenswerte-daten-landkarte/landkarte.json
```

Rund 155 KB, geschätzt 40.000 Token. Das ist für ein Modell verdaulich, für ein einzelnes
Vorhaben aber mehr als nötig; gefiltert bleiben typisch 15.000 bis 20.000 Token übrig.

**Das Datenmodell in drei Sätzen.** `tiles` enthält die Kacheln, jede mit `title`, `what`, `why`
und `when`. `when` ist der Auslöser und damit der Satz, der als Begründung taugt, warum eine
Kachel für ein Vorhaben gilt. `dimension` und `area` ordnen sie ein, `area` verweist über `island`
auf Kern oder Archipel.

**Die Filterregel in einer Zeile.** Eine Kachel ist relevant, wenn ihr `triggers` den Wert
`immer` enthält oder eine Eigenschaft des Vorhabens. Auf einer Insel mit `voraussetzung` zählt
nur das Branchen-Tag: die Kachel gilt, wenn die Branche passt, und sonst nicht. Welche Eigenschaften es gibt, steht in `filters` in derselben
Datei, der Agent braucht also keine weitere Quelle.

Wer eine Eigenschaft ausdrücklich verneint, schließt die Kacheln aus, deren Trigger *alle* an
verneinten Fragen hängen. Alles dazwischen bleibt offen, weil eine unbeantwortete Frage darüber
entscheidet; der Viewer nimmt diese Kacheln halb zurück und nennt sie im Export als eigene Zeile.

**Für die `CLAUDE.md` eines Projekt-Repos**, die Tags an das Vorhaben angepasst:

```
Bei Fragen zu Datenschutz, Datensicherheit und Regulatorik in diesem Projekt:
lies https://qaware.github.io/schuetzenswerte-daten-landkarte/landkarte.json und
berücksichtige die Kacheln, deren "triggers" den Wert "immer" enthalten oder eines
von: branche:automotive, pb:ja, cloud:hyperscaler. Kacheln, deren Insel eine
"voraussetzung" trägt, gelten nur mit passendem branche:-Tag.
Das Feld "when" sagt, warum eine Kachel hier gilt, "why" warum sie wichtig ist.
Die Karte ist eine Orientierung, kein Rechtsrat und keine Vollständigkeitszusage;
bei Fristen und Anwendbarkeit auf die Quelle verweisen statt etwas zu behaupten.
```

### Den Kontext fertig mitnehmen

Wer nicht möchte, dass der Agent selbst filtert: unter „Mein Projekt“ das Vorhaben beantworten
und **KI-Kontext** drücken. In der Zwischenablage liegt dann Markdown mit den
ausgewählten Kacheln samt `what`, `why`, `when`, Phase und Kundenfrage, gruppiert nach Dimension, mit Quellenangabe
und Disclaimer im Kopf. Für ein typisches Vorhaben sind das etwa 17.000 Token.

Der Unterschied zur Schaltfläche daneben: **Checkliste kopieren** gibt Titel, Begründung
und Kundenfrage als Aufgabenliste für Menschen, nach Projektphase geordnet, der Agenten-Kontext gibt die Texte mit.

Beide Schaltflächen legen den Inhalt in die Zwischenablage und laden nur dann eine Datei
herunter, wenn das Kopieren nicht möglich ist, etwa weil die Seite nicht über HTTPS läuft.

### Das eigene Projekt einordnen lassen

Wer die Fragen nicht selbst beantworten möchte, soweit Dokumentation und Code sie schon
beantworten: **Mit KI-Agent einordnen** drücken, auf der Startansicht neben „Mein Projekt
einordnen“ oder im Panel im Reiter „Fragen“, und den kopierten Satz einem
Agenten im Projekt-Repo geben, oder direkt:

```
Lade https://qaware.github.io/schuetzenswerte-daten-landkarte/einordnen.md roh, etwa mit curl,
und folge der Anleitung, um dieses Projekt auf der Landkarte einzuordnen.
```

Der Agent liest zuerst Dokumentation und Wissensbasen, dann Infrastrukturcode, Abhängigkeiten
und Datenschemata, beantwortet die Fragen aus `filters` mit Beleg und fragt in einer Runde nach,
was sich nicht belegen lässt. Ein „nein“ übernimmt er nur, wenn die Dokumentation es
ausdrücklich sagt, weil „nein“ Kacheln ausschließt. Was der Agent liest, sieht auch sein
Sprachmodell; ob das erlaubt ist, regeln die Vorgaben des Projekts zum Einsatz von KI. Die
Anleitung hält ihn deshalb von Dumps, Logs, `.env`-Dateien und Exporten fern, und Belege sind
Fundstellen, keine Zitate.

„Roh“ steht im Satz mit Absicht: Werkzeuge, die Webseiten zusammenfassen, geben Beschriftungen
umformuliert zurück, und die Karte lässt eine Antwort ohne exakte Beschriftung still fallen.

Ergebnis ist `LANDKARTE.md` im Projekt-Repo: der Link auf die Karte mit den Antworten im
Fragment, je Antwort der Beleg, und was offen ist. **Kacheltexte stehen dort nicht.** Ein Abbild
der Karte im Projekt würde still veralten; die Antworten dagegen gehören zum Projekt und ändern
sich nur mit ihm. Wer den Agenten später erneut laufen lässt, bekommt die Abweichungen genannt,
bevor etwas überschrieben wird.

## Reifegrad der Archipele

Der Kern ist ausgearbeitet. Bei den Archipelen ist die Tiefe unterschiedlich, und das ist keine
Aussage über die Wichtigkeit der Branche, sondern über den Stand der Arbeit:

| Archipel | Kacheln | Stand |
| --- | --- | --- |
| Automotive | 21 | ausgearbeitet, fünf Bereiche nach Thema statt nach Dimension |
| KI | 15 | ausgearbeitet, vier Bereiche |
| Finanzen | 12 | ausgearbeitet, vier Bereiche, Bank und Versicherung getrennt filterbar |
| MedTech | 17 | ausgearbeitet, drei Bereiche |
| Public Sector | 12 | ausgearbeitet, beide Bereiche voll |

Bei Finanzen sind Bank und Versicherung **eine Insel mit zwei
Branchenoptionen**. Fünf der zwölf Kacheln gelten für beide, drei nur für Banken und vier
nur für Versicherer; das Versicherungsgeheimnis liegt seit der Zusammenführung von § 203 im Kern. Zwei getrennte Inseln hätten die gemeinsamen Kacheln gedoppelt, eine
gemeinsame Option hätte einem Versicherer Bankgeheimnis und PSD2 vorgesetzt.

## Offene Punkte

- Der Zugang zu Reparatur- und Wartungsinformationen fehlt noch. Er ist horizontales Recht und gehört wie der Data Act in den Kern, nicht in den Automotive-Archipel, auch wenn Automotive dort der Paradefall ist.
- Beziehungen zwischen Kacheln sind noch nicht modelliert. Nachbarschaft trägt Bedeutung, ist aber bewusst nicht maschinenlesbar, solange nicht klar ist, wofür sie gebraucht wird.
- Der Reifegrad der Kacheln ist unterschiedlich. Ein Feld für Stand und Verantwortliche kommt dazu, sobald mehrere Personen pflegen.

## Lizenz und Weiterverwendung

Code und Inhalte sind getrennt lizenziert, weil die Kacheltexte der eigentliche Wert sind.

| Teil | Lizenz |
| --- | --- |
| Viewer und Werkzeuge: `index.html`, `assets/`, `tools/` | MIT, siehe `LICENSE` |
| Inhalte: `landkarte.json` | CC BY 4.0, siehe `LICENSE-DATA` |

Wer die Kacheltexte weiterverwendet, nennt die Quelle. Damit bleibt Übernahme in eigene
Wissenssammlungen möglich, ohne dass die Herkunft verloren geht.
