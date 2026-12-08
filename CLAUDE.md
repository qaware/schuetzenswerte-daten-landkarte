# Arbeitskontext für diese Landkarte

## Was das ist und was es nicht ist

Eine Landkarte zur Orientierung in Projekten mit besonders schützenswerten Daten. Ziel ist
Einordnen, Beurteilen lernen und Kompetenz aufbauen.

Es ist ausdrücklich **kein** Framework, kein Prozess und keine Standardisierung. Es soll auch kein
Regal an Artefakten werden, also keine Terraform-Blueprints, Code-Bibliotheken oder Templates
hinter den Kacheln. Diese Idee wurde nach Feedback verworfen, weil ein wartungspflichtiges
Artefakt hinter jeder Kachel zur Bauruine wird. Wenn ein Vorschlag in diese Richtung geht,
widersprich.

Das Repo ist öffentlich. Es enthält deshalb keine Kundennamen, keine Projektdetails und keine
echten ADRs aus Projekten. Interne War Stories bleiben im Miro-Board und in Vorträgen.

Kein Rechtsrat. Regulatorik veraltet, bei Fristen und Anwendbarkeit auf die Quelle verweisen statt
etwas zu behaupten.

## Die drei Achsen

Jede Kachel wird von drei unabhängigen Achsen eingeordnet. Das ist der Kern des Modells und der
Unterschied zur T-Landkarte, wo Insel, Kategorie und Farbe dasselbe sind.

**Dimension** bestimmt die Farbe:

1. Klassifizierung, welche Daten habe ich
2. Regulatorik, was gilt dafür
3. Architektur, wie baue ich es sicher
4. Betrieb und Nachweise, wie halte ich es sicher und weise es nach
5. Methodik und Quellen, wie gehe ich vor und wo lese ich nach

Die Grenze zwischen 3 und 4 verläuft an einer Testfrage: Entwurfsentscheidung gehört zu 3, etwas
das wiederkehren und nachweisbar sein muss gehört zu 4. Deshalb liegt Audit Logging in 3 und die
Rechte-Rezertifizierung in 4. Rechtliche Pflichten liegen immer in 2, der Prozess dazu in 4, siehe
Meldepflicht nach Art. 33 gegenüber Incident Response.

Dimension 5 ist übergreifend, nicht gleichrangig. Sie liegt als Insel-Bereich auf der Karte, weil
ein Ring um alles zu teuer war, ist in der Legende aber als Vorgehensfrage formuliert.

**Insel** ist der fachliche Bereich. Der Kern ist branchenneutral, Archipele enthalten nur
Domänenspezifisches. Was allgemein gilt, bleibt im Kern und wird von dort referenziert, statt im
Archipel gedoppelt zu werden.

**Bereich** ist die zweite Ebene innerhalb einer Insel.

## Regeln für Kacheln

Eine Kachel steht für einen Begriff, den jemand tatsächlich nachschlagen würde. Varianten gehören
in den Text. Aus Access Control, RBAC, ABAC und Need-to-Know wurde deshalb eine Kachel.

Keine Gruppen-Kacheln, die eine Liste verstecken. Die Hierarchie steckt in `area`, nicht in
Ober- und Unterkacheln. Die Karte bleibt bei zwei Ebenen, Tiefe kommt in den Kacheltext.

`aliases` immer füllen, das ist der Grund, warum jemand eine Kachel auch mit einem anderen Wort
findet.

`what` und `why` sind Pflicht, `when` beschreibt den konkreten Auslöser und ist das Feld, das im
Checklisten-Export als Begründung erscheint.

## Abgrenzung zur T-Landkarte

https://github.com/qa-thomas-kothmayr/t-landkarte deckt allgemeines Engineering-Handwerk ab,
einschließlich einer Insel Security und Compliance mit Threat Modeling, Verschlüsselung, Secret
Management, IAM und Auditability.

Diese Karte deckt nur ab, was durch schützenswerte Daten spezifisch wird. Bei Überschneidung wird
über das Feld `tlandkarte` dorthin verwiesen und der eigene Text kurz gehalten. Generische
Architekturthemen wie Resilienz, Separation of Concerns oder Defense in Depth wurden bewusst nicht
aufgenommen.

## Layout

Das Layout wird zur Laufzeit aus den Daten berechnet, in `landkarte.json` stehen keine Koordinaten.
Eine Insel hat einen Ursprung im axialen Hexraster, ein Bereich sitzt auf einem groben Raster mit
Abstand `LATTICE` darin, die Kacheln legen sich in Ringen um ihr Bereichs-Sechseck.

`LATTICE` steht auf 3, und daraus folgt die wichtigste Regel: **ein Bereich fasst sechs Kacheln.**
Bei Abstand 3 reicht ein Bereich genau einen Ring weit. Die siebte Kachel landet im zweiten Ring,
und deren Zelle ist die Ring-1-Zelle des Nachbarn. Ob dort tatsächlich zwei Kacheln übereinander
liegen, hängt von der Reihenfolge in `landkarte.json` ab, fällt also nicht zuverlässig auf. Wer
mehr als sechs Kacheln braucht, teilt den Bereich, statt `LATTICE` zu erhöhen. Genau deshalb wurde
`Gesetze & Verordnungen` mit 14 Kacheln in Datenschutzrecht, Pflichten aus der DSGVO, Übermittlung
und Drittland sowie Sicherheits- und Geheimnisschutzrecht aufgeteilt.

Der Abstand war vorher 4 und passte nicht zum Inhalt: fast alle Bereiche haben drei bis fünf
Kacheln und belegten damit nur Ring 1, während das Raster Platz für Ring 2 freihielt. Zwischen den
Bereichen standen dadurch zwei leere Zellen, und der Kern wirkte als Ansammlung von Klecksen statt
als eine Insel. Kein Küstenfaktor konnte das reparieren, weil ein kleiner Faktor Kanäle offen lässt
und ein großer alles zur merkmalslosen Platte verschmilzt.

Die Küstenlinie entsteht daraus, dass unter jeder belegten Zelle ein vergrößertes Sechseck in
Sandfarbe liegt und diese verschmelzen. Die Faktoren stehen in `assets/app.js` in `build`, 2.15 für die
Küste und 3.0 für das Flachwasser. Die Küste behält bei 2.15 ihre Lappen, lässt im Kern aber drei
kleine Lücken zwischen Bereichen offen. Das Flachwasser reicht mit 3.0 darunter hinweg, damit
erscheinen die Lücken als Seen und nicht als Ozeanflecken im Land. Das ist so gewollt, nicht
übersehen.

Die Dimensionsfarben bilden im Kern zusammenhängende Regionen: Klassifizierung im Westen,
Regulatorik im Norden, Betrieb im Nordosten, Architektur in der Mitte und im Süden, Methodik im
Osten. Das ergibt sich aus den `lattice`-Positionen der Bereiche und muss beim Ergänzen erhalten
bleiben. Ein neuer Bereich gehört an eine Position, die an die eigene Farbregion angrenzt.

`fit()` reserviert den Rand in Bildschirmpixeln und nicht in Nutzereinheiten, weil die Inselnamen
in der Übersicht eine feste Bildschirmgröße haben und über `state.bounds` hinausragen. Sonst
schneidet der Rand die Namen der Randinseln ab.

## Beschriftung und Zoomstufen

Es gibt drei Stufen, und beide Schwellen sind abgeleitet und nicht geschätzt.

Unter `AREA_LABELS_ABOVE`, also 0.5, tragen nur die Inselnamen. Die Bereichsnamen behalten in der
Übersicht eine feste Bildschirmgröße von 15px, ihre längste Zeile ist nach dem Umbruch 15 Zeichen
und damit rund 117px breit. Zwei Bereichs-Mittelpunkte liegen 239 Nutzereinheiten auseinander,
117 durch 239 ergibt 0.49. Darunter überschreiben sich die Bereichsnamen gegenseitig.

Zwischen 0.5 und `OVERVIEW_BELOW`, also 0.9, tragen die Bereichsnamen. Darüber die Kacheltitel:
bei 0.9 sind sie 9.2px groß in einem 83px breiten Sechseck, darunter passt der Text nicht mehr
hinein.

Die Bereichsnamen liegen in `layer-area-labels` **über** `layer-tiles`, sonst verdecken die
Kacheln genau die Namen, für die die Kacheltitel ausgeblendet werden. Die gestrichelten
Bereichsringe bleiben in `layer-areas` unter den Kacheln. Die Namen tragen eine Kontur in
Sandfarbe, damit sie sich von der Kachelfarbe darunter lösen.

`--font-map` in `assets/style.css` hält die Kartenschrift an einer Stelle. Eine klassische
Textserife, keine Display-Schrift: die Namen stehen klein und müssen lesbar bleiben. Wer sie
tauscht, ändert diese Variable und den Schriftlink in `index.html`.

## Belebtes Wasser

`layer-sea` liegt als unterste Ebene im `#viewport` und trägt Wellenstriche und Schiffe. Zwei
Eigenschaften sind dabei nicht verhandelbar: die Ebene liegt **unter** der Küste, damit Deko
niemals Inhalt verdeckt, und sie ist `pointer-events: none`, damit sie Klick und Ziehen nicht
abfängt.

Die Streuung ist **gesät** und nicht echt zufällig, `SEA_SEED`. Sonst wandert die Deko bei jedem
Laden, und das wirkt unruhig. Jede Wellenmarke
wird verworfen, wenn sie näher als `SEA_MARGIN` an einer belegten Zelle liegt; das Flachwasser
reicht bis 3.0, die Marken bleiben also im offenen Wasser. Dichte über `WAVE_STEP` und `WAVE_KEEP`.

Das Wellenfeld `state.sea` ist deutlich größer als `state.bounds`. Der Grund steckt in `fit()`:
dort bestimmt die Höhe die Skalierung, waagerecht sieht man deshalb immer über die Karte hinaus.
Auf 3440x1440 sind das 7047 Nutzereinheiten Breite bei 2866 Kartenbreite. `SEA_PAD_X` und
`SEA_PAD_Y` decken jedes Fenster bis 3440 Breite ab, auf noch breiteren kann am linken und
rechten Rand blanker Ozean auftauchen.

**Diese Werte hängen an der Kartenhöhe.** Wächst die Karte, sinkt die Skalierung der
Gesamtansicht, und der sichtbare Bereich wird breiter. Als der Automotive-Archipel eine
Rasterzeile nach Norden wuchs, ragte der sichtbare Bereich auf 3440x1440 aus dem Feld heraus. Wer
eine Insel vergrößert, rechnet die Zuschläge nach. Innerhalb von `bounds` gilt `WAVE_KEEP`, außerhalb das
dünnere `WAVE_KEEP_OUTER`.

Dazu gehören zwei Grenzen. `zoomAt` klemmt nach außen bei `state.minScale`, und das ist die
Skalierung der Gesamtansicht, die `fit()` setzt: weiter heraus gibt es nichts zu sehen. Und
`clampPan` hält den sichtbaren Bereich im Wellenfeld, ist das Fenster auf einer Achse breiter als
das Feld, wird dort zentriert. Ohne diese beiden Grenzen landet man auf blankem Ozean.

Die Schiffskurse werden zur Laufzeit aus den Inselmitten berechnet, nicht hinterlegt: der Endpunkt
wird aus der Inselmitte heraus geschoben, bis er im Wasser liegt, dann wird ein leichter Bogen
gesucht, dessen Abtastpunkte alle im Wasser liegen. Findet sich keiner, fährt dort kein Schiff.
Damit bleiben die Kurse gültig, wenn sich Insel-Ursprünge ändern. Alle Schiffe fahren mit
`SHIP_SPEED`, die Fahrtdauer folgt aus der Kurslänge, es gibt also keine Laufzeit von Hand.

**Kein `rotate="auto"` an der Fahrt.** Dessen Winkel folgt der Pfadtangente und nicht der
Fahrtrichtung. Das Schiff ist von der Seite gezeichnet, auf einem westlichen Kurs stünde der Mast
damit nach unten, und auf einer Rückfahrt über denselben Kurs führe es rückwärts. Es bleibt
deshalb immer aufrecht, und die Richtung zeigt eine Spiegelung der inneren Gruppe, so wie Schiffe
auf gezeichneten Karten gehalten werden. Aus demselben Grund fährt es nur in eine Richtung; den
Sprung am Kursende verdeckt ein Ein- und Ausblenden, das über `dur` und `begin` an derselben
Zeitachse hängt und damit synchron ist. Die Deckkraft steht als Attribut am Element, denn eine
CSS-Regel würde die Animation überschreiben. Welche Richtung ein Schiff fährt, wird gesät
ausgelost und nicht aus der Lage der Insel abgeleitet: "jede zweite umgekehrt" traf genau die
westlichen Inseln, dann fuhren alle vier nach Osten.

Die Kurse selbst sind unsichtbar. Eine sichtbare Linie zwischen zwei Inseln würde als modellierte
Beziehung gelesen, und Beziehungen sind hier bewusst nicht modelliert.

Die meisten Wellen bewegen sich nicht. **Jede achte atmet**, `SWELL_EVERY`: ihre
`stroke-opacity` schwillt über sieben bis dreizehn Sekunden an und ab, mit gesäter Dauer und
gesätem Versatz, und nur innerhalb von `bounds`. Das sind rund zwanzig Striche. Mehr wird
unruhig und kostet Zeichenzeit, siehe unten; es soll ein Detail am Rand des Blicks bleiben
und kein Blickfang. Form und Atmen ziehen aus einem eigenen Zufallsstrom, `SEA_SEED + 1`,
damit die Lage der Wellen und die Schiffskurse davon unberührt bleiben.

Die Schiffe stampfen leicht um ihre Wasserlinie, ein `animateTransform` an der inneren
Gruppe, und ziehen zwei kurze Striche Kielwasser hinter sich her. Das Kielwasser hängt an der
gespiegelten Gruppe und liegt deshalb immer hinter dem Heck.

`buildCompass` setzt eine Windrose ins offene Wasser. Sie steht still. Ihr Platz wird gesucht
und nicht hinterlegt: der Punkt innerhalb der Karte mit dem größten Abstand zu jeder Insel,
ohne das linke Drittel, das Titel und Legende gehört, und ohne das oberste Fünftel unter der
Werkzeugleiste. Wächst eine Insel, wandert die Rose; findet sich kein Platz, gibt es keine.
Ihre Deckkraft sitzt an den einzelnen Formen, nicht an der Gruppe. Bei `prefers-reduced-motion` atmet keine Welle, und auch die
Schiffe bleiben stehen; sie müssen dafür in `buildSea` ohne `animateMotion` gebaut werden, weil SMIL
nicht auf CSS hört, und liegen dann auf der Kursmitte.

Ein Fehler in `buildSea` bricht `build` ab, und der Aufruf steht nicht in einem try. Wer dort
etwas ändert, führt den Aufbau danach aus, sonst bleibt die Karte im Fehlerfall stumm leer.

## Warum das Zoomen flüssig bleibt

Beim Zoomen mit dem Trackpad kommen mehr Ereignisse als es Bilder gibt, und unter
`#viewport` hängen rund 1200 Elemente, die bei jeder Änderung der Transformation neu
gezeichnet werden. Sieben Dinge hatten daran gedreht, alle sieben sind behoben und dürfen
nicht zurückkommen:

`.area-label` hatte einen Übergang auf `font-size`. Die Größe ist aber eine Funktion der
Skalierung und wird beim Zoomen bei jedem Rad-Ereignis neu gesetzt. Der Übergang startete
dann jedes Mal eine neue Interpolation, die Beschriftung hing sichtbar hinter dem Zoom her,
und der Text musste dabei je Bild neu umbrochen werden. Auf `font-size` gehört hier kein
Übergang.

`clampPan` las `clientWidth` und der Rad-Empfänger `getBoundingClientRect`, jeweils direkt
vor dem Schreiben der Transformation. Das erzwingt bei jedem Ereignis ein Layout. Die Maße
stehen jetzt in `view` und werden nur in `measure()` geholt, das `fit()` aufruft.

Die Wellen trugen jede eine eigene CSS-Animation. Bei gut 360 Strichen sind das 360
Deckkräfte je Bild.

Der Versuch, das zu retten, indem die Animation an acht Gruppen wanderte, war schlimmer.
Eine Gruppe mit `opacity` unter 1 muss der Browser in einen eigenen Puffer zeichnen, und
die Marken einer Gruppe lagen über das ganze Wellenfeld gestreut. Der Puffer war damit
7466 x 3763 Einheiten groß, bei Skalierung 2.6 rund 19400 x 9780 Pixel, achtmal. Das liegt
über den üblichen Texturgrenzen, der Browser verwirft die Ebene und baut sie neu, und dabei
blitzt der Inselhintergrund weg. **Keine Gruppe über dem Wellenfeld darf eine Deckkraft
unter 1 tragen.** Die Wellen stehen jetzt still und liegen flach in `layer-sea`, ihre
Deckkraft sitzt als `stroke-opacity` am einzelnen Strich. Wer einen Schimmer möchte,
animiert `stroke-opacity` an einer kleinen Teilmenge der Striche.

`vector-effect: non-scaling-stroke` hielt die Striche am Schirm gleich dick, erzwingt aber
je Element eine neue Strichgeometrie, sobald sich die Transformation ändert. Bei 360
Strichen heißt das 360 Neuberechnungen je Zoomschritt. Die Strichbreite steht jetzt in
Nutzereinheiten und ist für das untere Ende des Zoombereichs gewählt.

Die Zahl der Striche selbst zählt, weil jeder Pfad bei jedem Zoomschritt mitgezeichnet
wird. `WAVE_KEEP` und `WAVE_KEEP_OUTER` sind deshalb keine reine Geschmacksfrage.

`applyTransform` lief bei jedem Ereignis. Zoomen und Verschieben gehen jetzt über
`scheduleTransform`, das auf ein Bild bündelt. Das Flag wird **vor** dem Anmelden gesetzt,
sonst käme die Zuweisung erst nach dem Callback zurück und bliebe hängen.

Die Schriftvariablen wurden bei jedem Ereignis geschrieben, auch beim Verschieben, wo sich
die Skalierung gar nicht ändert. Sie werden jetzt nur bei echter Änderung geschrieben.

Dazu wertet der Rad-Empfänger `deltaMode` aus. Ohne das zoomt ein Mausrad, das drei Zeilen
meldet, so gut wie nicht, während ein Trackpad in Pixelschritten zappelt. `WHEEL_MAX`
begrenzt den Betrag je Ereignis, damit eine schnelle Wischbewegung nicht springt.

## Zeilenumbruch in den Beschriftungen

Der Umbruch steckt in `wrap` und `labelFor` in `assets/app.js`. Vier Dinge machen ihn aus, und
alle vier hatten einen sichtbaren Grund:

**Gemessen wird Breite, nicht Zeichenzahl.** `EM` hält grobe Vorschussbreiten in em. Zeichen zu
zählen war zu ungenau: "Zusammenarbeit" mit 14 Zeichen ist schmaler als "Schulungsnachweise" mit
18. Ein Limit in Zeichen ließ deshalb entweder Platz liegen oder lief aus dem Sechseck heraus.
Die Limits sind damit die tatsächliche Geometrie, `TILE_EM` aus der Sechseckbreite und `AREA_EM`
aus dem Bereichsabstand.

**Gebrochen wird an vorhandenen Bindestrichen.** "Architektur-Prinzipien" bricht hinter dem
Bindestrich, statt mitten im zweiten Wort getrennt zu werden, und hinter einen Bindestrich kommt
nie ein zweiter Trennstrich.

**Zeilen werden ausgeglichen, nicht von links vollgefüllt.** Vollfüllen ergab Zeilen wie nur "&"
hinter einer randvollen ersten Zeile. Gesucht ist die kleinste Zeilenzahl, die passt, und darin
die kleinste mögliche längste Zeile.

**Die enge Variante vermeidet Trennungen.** Ein Titel, der in normaler Größe getrennt werden
müsste, wird lieber eine Spur kleiner gesetzt. Das brachte die Zahl der getrennten Kacheltitel
von 55 auf 16.

Was übrig bleibt, sind lange deutsche Zusammensetzungen. Der Notschnitt geht so weit nach rechts
wie die Breite zulässt und lässt mindestens `MIN_FRAG` Zeichen stehen; bei Zusammensetzungen
trifft das die Wortgrenze oft, aber nicht immer. **Wer einen Umbruch erzwingen will, setzt in
`landkarte.json` ein weiches Trennzeichen an die Stelle**, als JSON-Escape `\u00ad` geschrieben,
damit es im Quelltext sichtbar bleibt. Es erscheint nur, wenn dort wirklich umbrochen wird.
`plain()` entfernt es überall sonst: in der Suche würde es sonst mitten im Wort die
Übereinstimmung verhindern, und im Checklisten-Export landete ein unsichtbares Zeichen in der
Datei.

## Bereichsnamen dürfen nicht die Dimension wiederholen

Eine Prüfung aller Bereiche hat einen Konstruktionsfehler gefunden: im Kern sagen **18 von 20**
Bereichsnamen etwas, was die Farbe nicht schon sagt, in den Archipelen nur **3 von 17**. Dort
hießen die Bereiche `Daten`, `Regulatorik`, `Architektur` und `Nachweise`, also genau wie die
Dimensionen. Damit trugen zwei der drei Achsen dasselbe, und das ist der Zustand, den diese Karte
gegenüber der T-Landkarte gerade vermeiden soll.

Die Ursache: die Archipele wurden als ein Bereich je Dimension gebaut. Dann kann kein Name der
Dimension entkommen, und Umbenennen allein behebt nur das Symptom.

**Regel: ein Bereichsname muss sagen, um welchen Teil der Domäne es geht, nicht welche Art von
Frage.** `Zahlungsverkehr` ist gut, `Regulatorik` nicht. Wer einen Archipel anlegt, gruppiert nach
Thema und schaut danach, welche Farben dabei herauskommen, nicht umgekehrt.

**Ein Bereich darf mehrere Dimensionen spannen.** Die Regel zu zusammenhängenden Farbregionen gilt
nur für den Kern, siehe Layout. In einem Archipel ist ein Thema wie `Software im Feld` mit UNECE
R156 als Pflicht, signierten OTA-Updates als Entwurf und der Schwachstellenbeobachtung als
laufendem Nachweis genau richtig: ein Thema, drei Farben. Erst so sagt die Lage, worum es geht,
und die Farbe, welche Art von Frage es ist.

Der Preis ist sichtbar: die Farben bilden im Archipel keine Blöcke mehr, und thematische Bereiche
sind ungleich groß, wodurch die Ringe teils halb leer bleiben und mehr Sand zu sehen ist. Bei
Automotive ist das umgesetzt, die übrigen Archipele sind noch nach Dimension gruppiert.

## Berufsgeheimnisse liegen im Kern

§ 203 StGB stand zweimal in Archipelen, als ärztliche Schweigepflicht bei MedTech und als
Versicherungsgeheimnis bei Finanzen. Es ist aber ein Paragraf, und er trifft
ebenso Rechtsanwaltschaft, Steuerberatung und Wirtschaftsprüfung. Er liegt deshalb als eine
Kachel im Kern und wird über die Datenart „Daten von Berufsgeheimnisträgern" sowie die Branchen
MedTech und Versicherung ausgelöst.

## Zielgruppe und das eigene Managementsystem

Die Zielgruppe steht in `meta.zielgruppe` und erscheint in der Hilfe: Projektmitglieder bei QAware,
von Entwicklung bis Projektleitung. Kacheln zu Normen, Schutzbedarf und Klassifizierung verweisen
deshalb auf das Modell des eigenen Unternehmens, nennen dessen Inhalte aber nicht, weil das Repo
öffentlich ist.

Die Brücke ins IMS ist das Feld `qaware`, eine Liste aus `label` und `url` je Kachel. Es zeigt in
der Detailansicht unter „Bei QAware" und in beiden Exporten auf die Richtlinien und Leitfäden im
internen Confluence. **Nur Seitentitel und Adresse, nie Inhalt aus diesen Seiten**, und keine
Seiten, deren Titel einen Kunden nennt; davon gibt es im GRC-Bereich mehrere. Das Prüfskript
lässt nur Adressen unter `qaware-confluence.atlassian.net/wiki/` zu. Verlinkt wird, was ein
Projektmitglied tatsächlich befolgen muss, also Richtlinien, Leitfäden und Prozesse, nicht
Notfallkontakte oder Risikoregister.

## Insel oder Filter, wenn eine Branche zwei Rollen hat

Bank und Versicherung sind **eine Insel mit zwei Branchenoptionen**, nicht zwei Inseln und nicht
eine Option. Die Entscheidung war nicht Geschmack, sie folgt aus den Zahlen: von damals vierzehn
Kacheln galten fünf für beide, drei nur für Banken, sechs nur für Versicherer. Seit § 203 im
Kern liegt und die VAIT in DORA aufgegangen sind, sind es zwölf, vier davon nur für Versicherer.

Zwei Inseln hätten die fünf gemeinsamen Kacheln gedoppelt, also DORA, Auslagerung, Zahlungs- und
Kontodaten, Bonitätsdaten und PCI-DSS. Dopplung zwischen Inseln ist genau das, was die Regel
„was allgemein gilt, bleibt im Kern" verhindern soll. Eine gemeinsame Option hätte einem
Versicherer Bankgeheimnis, BAIT und PSD2 vorgesetzt, also dieselbe Fehlerklasse wie die vier
falschen `immer`.

**Die Insel gruppiert nach Domäne, der Filter unterscheidet nach Rolle.** Diese Trennung ist auf
weitere Fälle übertragbar: wenn zwei Rollen sich den größeren Teil des Stoffs teilen, gehören sie
auf eine Insel und bekommen zwei Optionen, deren Tags die geteilten Kacheln beide tragen.

Die Insel heißt `finance` im Datenmodell und „Finanzen" in der Anzeige. Der
Schlüssel blieb, weil er nur ein interner Handgriff ist und ein Umbenennen alle Bereiche
angefasst hätte.

## Der Projektfilter

Die Fragen stehen in `landkarte.json` unter `filters`, und `initFilters`, `answers` und
`filterActive` lesen sie von dort. **Eine neue Frage ist eine reine Datenänderung.** Vorher stand
jede Frage an vier Stellen im Code, und drei davon vergisst man beim Ergänzen.

**Jede Frage hat eine neutrale Antwort**, `neutral: true`, die von Anfang an gewählt ist und
nichts einengt. Vorher war überhaupt nichts gewählt, und dann war nicht zu sehen, ob die Karte
alles zeigt oder ob die Auswahl nur noch nicht gewirkt hat.

**Sie heißt „offen", nicht „Alle" und nicht „egal".** Beide früheren Beschriftungen behaupteten
etwas Falsches. „Alle" liest sich als Mengenversprechen, und das hielt es nicht: bei „Branche
offen" sind 155 Kacheln unmarkiert, bei „Branche MedTech" sind 55 hervorgehoben, und
hervorgehoben ist die Farbe, die man als Auswahl liest. Wer „Alle" wählte, sah also weniger als
wer eine einzelne Branche wählte. „egal" wiederum ist eine Aussage über die Frage, während die
neutrale Antwort in Wahrheit sagt: **diese Frage ist noch nicht beantwortet.** Genau das heißt
„offen", und dasselbe Wort steht für den mittleren der drei Kachelzustände darunter.

**Die neutrale Antwort trägt keine Tags.** Die naheliegende Lesart eines „Alle" wäre, alle Tags
des Abschnitts zu aktivieren. Gemessen brachte das aber für „Branche Automotive" **128 von 155**
Kacheln statt 55, weil die übrigen sechs Fragen weiter alles zuließen: der Filter hätte erst
gewirkt, wenn alle sieben Fragen beantwortet sind. So wirkt jede einzelne Antwort sofort.

**Der Zustand ist ein Index in `options`, keine Tag-Liste.** Die Antwort „andere" bei der Branche
trägt nämlich auch keine Tags und wäre von der neutralen Antwort nicht zu unterscheiden, obwohl
sie etwas anderes bedeutet: „meine Branche ist keine davon", also keine branchenspezifische
Kachel. Der Test prüft beides gegeneinander.

Ein Klick auf die schon gewählte Antwort führt zurück auf die neutrale, sonst gäbe es keinen Weg
zurück. Es gibt keinen Typ `toggle` mehr; eine Ja-Nein-Frage ist eine Auswahl mit den drei
Antworten „offen", „ja" und „nein".

### Drei Zustände, nicht zwei

„nein" und „offen" sahen auf der Karte lange gleich aus. Der Hinweis kam von außen, und die
Messung gab ihm recht: von 15 Antwortkombinationen zeigten **10 dieselben Kacheln**, egal ob eine
Frage mit „nein" oder neutral beantwortet war. Der Grund war die Auswahl selbst. Sie kannte nur
„trifft zu" und „trifft nicht zu", und eine Kachel traf zu, wenn einer ihrer Trigger gewählt war.
„nein" wählt keinen Trigger, also war es wirkungslos, solange irgendeine andere Frage schon etwas
ausgewählt hatte.

Deshalb beantwortet `answers()` jetzt pro Trigger drei Fragen und nicht eine: **ja**, wenn eine
gewählte Antwort ihn trägt; **nein**, wenn die Frage beantwortet ist und eine andere Antwort ihn
trägt; sonst **offen**. Die Antwort „nein" bei einer Ja-Nein-Frage trägt selbst keine Tags und
setzt darum alle Tags ihrer Frage auf nein, genauso „andere" bei der Branche. `classify()` ordnet
daraus jede Kachel ein:

- **gesichert**, wenn sie `immer` trägt oder einer ihrer Trigger auf ja steht. Hervorgehoben.
- **ausgeschlossen**, wenn *alle* ihre Trigger auf nein stehen. Blass.
- **offen** sonst, also wenn noch eine unbeantwortete Frage über sie entscheidet. Halb
  zurückgenommen, solange ein Filter wirkt. Vorher stand offen normal da, und eine gesicherte
  Kachel sah dann aus wie jede Kachel auf der unberührten Karte: die Hervorhebung war nur am
  dickeren Rand zu erkennen und in der Gesamtansicht gar nicht.

Gemessen: „Branche Automotive" allein ergibt 55 gesichert, 73 offen, 27 ausgeschlossen. Kommt
„personenbezogene Daten: nein" dazu, bleiben es 55 gesicherte, aber die Ausgeschlossenen steigen
von 27 auf 48. „nein" tut jetzt sichtbar etwas, und es tut das Richtige: es räumt weg, statt
hinzuzufügen.

**Solange keine Frage beantwortet ist, ist alles offen**, nicht alles gesichert. `classify()`
fragt dafür zuerst `filterActive()`. Sonst wäre die unberührte Karte vollständig hervorgehoben,
und Hervorhebung hätte keine Bedeutung mehr.

„ausgeschlossen" schlägt einen Suchtreffer. Wer nach einem Wort sucht und die Kachel für sein
Projekt ausgeschlossen hat, soll nicht beides gleichzeitig behaupten bekommen.

`matching()` blieb, wie es war: es liefert genau die gesicherten Kacheln, und die beiden Exporte
nennen die offenen als eigene Zeile „Weitere N Kacheln hängen an Fragen, die noch nicht
beantwortet sind". Die Zeile ist der Ersatz für das, was der Export vorher stillschweigend
weggelassen hat.

### Die Branche ist eine Voraussetzung, kein weiterer Grund

Trigger wirken als Oder. Ein Versicherungsprojekt mit Nachweispflicht bekam damit TISAX,
ISO 13485, IT-Grundschutz und weitere Kacheln anderer Branchen, gemessen **11 von 108**, weil
diese neben ihrem Branchen-Tag `nachweis:ja` oder `daten:art9` tragen. Selbst „Branche andere"
zeigte TISAX, obwohl „andere" ausdrücklich heißt: keine branchenspezifische Kachel.

Die vier Brancheninseln tragen deshalb in `islands` `voraussetzung: "branche"`. Dort
entscheidet allein das Branchen-Tag einer Kachel: steht eines auf ja, ist sie gesichert, stehen
alle auf nein, ausgeschlossen, sonst offen. Die übrigen Trigger zählen dort nicht mehr.

**Die Voraussetzung hängt an der Insel, nicht an der Frage.** Die erste Fassung hing sie an die
Frage und traf damit auch den Kern: § 203 trägt dort `branche:medtech` und
`branche:versicherung` neben der Datenart, und eine Kanzlei mit „Branche andere" bekam die
Kachel ausgeschlossen, obwohl sie Daten von Berufsgeheimnisträgern angegeben hatte. Im Kern ist
ein Branchen-Tag ein Grund unter mehreren, auf einer Brancheninsel die Bedingung. `matching()` fragt jetzt `classify()`, statt die Regel
ein zweites Mal nachzubilden; vorher liefen beide getrennt und hätten auseinanderlaufen können.

Zwei Regeln zu den Triggern, die aus einer Prüfung der Daten hervorgingen:

**`immer` heißt immer.** DSGVO, Auftragsverarbeitung und Art.-32-Maßnahmen trugen `immer` und
nannten im eigenen `when` die Bedingung, dass es um personenbezogene Daten geht. Ein Projekt mit
nur Geschäftsgeheimnissen bekam damit drei Kacheln vorgesetzt, die für es nicht gelten. Wer eine
Kachel auf `immer` setzt, liest ihr `when` daneben.

Zwei Kacheln behalten `immer` mit Absicht: NIS-2 und der Cyber Resilience Act gelten nicht
überall, aber ob sie gelten, muss jedes Projekt beantworten. Ihr `when` sagt das ausdrücklich.
Ich habe versucht, diese Regel im Prüfskript zu automatisieren, über Signalwörter wie „wenn" und
„sobald" im `when`. Das Ergebnis waren fünf Treffer und kein einziger Fehler; die Prüfung ist
deshalb nicht im Skript, sondern hier. Eine Prüfung, die nur Fehlalarme liefert, macht die
echten Hinweise unsichtbar.

Bei einer Durchsicht aller 34 `immer`-Kacheln fielen sechs heraus, weil Titel oder `when` eine
Bedingung nennen: Privacy by Design, Alerting auf Datenschutzvorfälle und Testdaten hängen an
personenbezogenen oder vergleichbar heiklen Daten, Monitoring sensibler Datenflüsse und Zero
Trust an bestimmten Datenarten oder der Cloud, Schulungsnachweise an der Nachweispflicht. Es
bleiben 28. Für ein Projekt, das ohnehin personenbezogene Daten und Nachweispflicht angibt,
ändert das die Zahl kaum; es entlastet die Projekte ohne Personenbezug.

**Ein Trigger reicht selten.** Die Datenart-Optionen zeigten fast nur auf die Kachel, die die
Datenart benennt: „Analytische Daten" wählte genau eine von damals 124 Kacheln aus. Eine Kachel
gehört an jede Eigenschaft, wegen der man sie klären muss.

## Durchsicht der übrigen Kategorien

Nach der Regulatorik wurden Datenarten, Architektur, Betrieb und die Archipele durchgesehen.
Vier Lücken kamen dazu, alle aus der Sicht eines Dienstleisters im Projekt: Beschäftigtendaten,
Rechtsgrundlage und Zweckbindung, privilegierte und Notfallzugriffe, und das Projektende mit
Rückgabe und Löschung. Die Phase hieß schon „Betrieb & Projektende", ohne dass eine Kachel das
Ende behandelte.

Dafür gingen drei Kacheln in Nachbarn auf, nach der Regel, dass Varianten in den Text gehören:
Biometrische Daten in Besondere Kategorien, Alerting in Monitoring, das TISAX-Label in TISAX.
Die alten Titel stehen dort als `aliases`. Wer ergänzt, sucht zuerst nach einer Kachel, die
dafür weichen kann.

## Quellen und Stand

`quellen` trägt nur Primärquellen: EUR-Lex über die ELI-Adresse, gesetze-im-internet.de,
die Behörde oder den Herausgeber einer Liste. Keine Kanzlei- oder Presseartikel, die
verschwinden oder veralten. `stand` ist der Monat, in dem der Kacheltext zuletzt **gegen die
Quelle** geprüft wurde, nicht der Monat der letzten Textänderung. Fehlt er, ist die Kachel
nicht geprüft; das ist die ehrliche Auskunft und kein Mangel. Wer einen Text nur umformuliert,
setzt den Stand nicht hoch.

Beides steht an Regulatorik und an den Quellen-Kacheln der Methodik. Architektur und
Datenarten ändern sich langsam; dort steht eine Quelle nur, wo es eine einzelne maßgebliche
gibt, etwa der BSI-Standard 200-2 zum Schutzbedarf, die TR-02102 zur Kryptografie oder NIST
SP 800-207 zu Zero Trust, und kein Stand.

Zwei Sicherungen gegen das Veralten: `tools/check-quellen.py` ruft alle Adressen ab und meldet
tote, und `tools/check-landkarte.py` nennt in einer Zeile die Regulatorik-Kacheln, deren Stand
fehlt oder älter als zwölf Monate ist. Das ist ein Hinweis und kein Fehler; er verschwindet
nicht, indem man das Datum hochsetzt, sondern indem jemand den Text gegen die Quelle liest.

Der Abgleich im November 2026 fand in 22 Kacheln drei Ungenauigkeiten: bei Art. 9 fehlte die
sexuelle Orientierung, die OWASP-API-Liste wird nur von der Objektebene angeführt, und § 203
nennt Berufspsychologen und Heilberufe, nicht „Psychotherapie". Kleine Fehler, aber genau die
Art, die nur beim Lesen der Quelle auffällt.

Geprüft wurden die Verweise so: EU-Rechtsakte über die Datenbank des Amts für
Veröffentlichungen, Abfrage der CELEX-Nummer gegen den Titel, weil EUR-Lex selbst
automatische Abrufe mit einer Prüfseite beantwortet. Deutsche Gesetze und Behördenseiten per
Abruf mit Blick auf den Seitentitel. **ISO, EUR-Lex, das US-Gesundheitsministerium und
cio.bund.de sperren einfache Abrufe**, lassen aber ein lokales Chrome im Headless-Betrieb
mit gewöhnlicher Browserkennung durch; so sind diese Verweise geprüft. `check-quellen.py`
meldet sie weiter als „nicht prüfbar". UNECE sperrt auch das; die beiden UN-Regelungen
verweisen deshalb auf ihre Veröffentlichung im Amtsblatt der EU. Ohne Quelle bleiben vier
Kacheln, für die sich keine erreichbare Primärquelle fand: Landesdatenschutzgesetze,
Bankgeheimnis, GDV-Verhaltensregeln, und für MaRisk fehlt die Seite der BaFin.

## Phase und Kundenfrage

Für die Projektleitung fehlte die Frage „was ist jetzt dran", für die Analyse die Frage „was
frage ich den Kunden". Beides ist bewusst klein gehalten, damit die Karte nicht kippt.

`phase` ist **kein weiterer Filter**. Eine achte Frage hätte einen vierten Kachelzustand
gebraucht, „gilt, aber nicht jetzt", und den hätte niemand auf Anhieb verstanden. Die Phase
ordnet nur die Ergebnisliste und die Checkliste. Jede Kachel hat genau eine, die früheste, in
der sie zu klären ist. Grundregel ist Klassifizierung und Regulatorik zum Projektstart,
Architektur und Methodik in den Entwurf, Betrieb in den Betrieb, mit Ausnahmen. Die erste
Fassung legte 89 von 157 Kacheln auf den Start und half damit niemandem; Datenarten, die erst
im Entwurf auftauchen, wie Logs oder Embeddings, liegen deshalb im Entwurf.

`kundenfrage` steht nur dort, wo die Antwort beim Kunden liegt, derzeit an 28 Kacheln. Wer
eine ergänzt, prüft, ob die Frage wirklich nur der Kunde beantworten kann; sonst gehört der
Gedanke in `when`. Das Prüfskript verlangt ein Fragezeichen.

## Adresse und Weitergabe

Antworten und geöffnete Kachel stehen im Fragment der Adresse, mit den Beschriftungen der
Antworten statt Indizes: ein Link bleibt gültig, wenn sich die Reihenfolge der Optionen ändert,
und er ist lesbar. Wer eine Antwort umbenennt, bricht damit alte Links auf diese Antwort; sie
fallen dann still auf „offen" zurück. Geschrieben wird mit `replaceState`, sonst füllt jeder
Klick den Verlauf.

## Trennhinweise in den Titeln

Lange deutsche Zusammensetzungen brauchen im Titel ein weiches Trennzeichen an der Wortgrenze,
sonst schneidet der Umbruch nach Breite und trifft die Fuge nur zufällig. Vorher stand auf der
Karte `Geschäftsgehei-mnisse`, `Auftragsverarbe-itung` und `Schlüsselverwa-ltung`.

**Zugesichert ist: jeder Trennstrich sitzt an einer in den Daten markierten Stelle.** Die
Zusicherung liegt im JS-Test und nicht im Prüfskript, weil nur dort die echte Umbruchlogik läuft;
eine Nachbildung in Python wäre auseinandergelaufen. Wer eine Kachel mit einem langen Wort
ergänzt, sieht sie anschlagen und legt die Fuge selbst fest.

Diese Zusicherung ist scharf formuliert, weil eine weichere zwei echte Fehler durchgelassen hat.
Die erste Fassung zählte nur, ob ein Titel überhaupt getrennt wurde, und wertete jeden Titel mit
Hinweis als in Ordnung. Beide Fehler landeten den Strich trotzdem mitten im Wort:

`pieceEm` misst ein Stück, das auf ein weiches Trennzeichen endet, unterschiedlich: am Zeilenende
mit Trennstrich, mitten in der Zeile ohne. Vorher zählte das unsichtbare Zeichen als normal
breit. „Zahlungsdienste" plus Hinweis kam damit auf 8.14 em gegen ein Limit von 8.04 und wurde zu
`Zahlungsdie-nsterecht`. **Das unsichtbare Zeichen hat Breite null**, `EM[SHY] = 0`.

`pack` zählt in `hart`, wie oft gegen den Text geschnitten wurde, und `labelFor` entscheidet
danach. Vorher entschied nur, ob überhaupt ein Trennstrich vorkam, und dann verlor die enge
Variante gegen die normale, obwohl sie an der Fuge brach und die normale mitten im Wort:
`Feinabstimm-ungsdaten` statt `Feinabstimmungs-daten`.

Gefunden habe ich den ersten Fehler im gerenderten Bild, nicht im Test. Wer hier etwas ändert,
sieht sich eine Insel als Bild an und liest nicht nur die Zusicherungen.

## Zugriff durch KI-Agenten

Das ist ein erwarteter Hauptfall, nicht ein Nebenweg: jemand gibt der KI den ganzen oder den
gefilterten Kontext, damit sie die Punkte mitdenkt. Zwei Dinge folgen daraus.

`meta.quelle` in `landkarte.json` hält die öffentliche Adresse der Datei. Sie ist damit Teil der
Schnittstelle und keine Beigabe, denn der Agenten-Kontext gibt sie mit, damit ein Modell bei
Bedarf nachladen kann. Wer die Datei umbenennt oder verschiebt, ändert eine Schnittstelle.

`exportAgentContext` benutzt `matching()`, dieselbe Auswahl wie die Karte und der
Checklisten-Export. **Die Filterregel darf es nur einmal geben.** Ein zweites Werkzeug, das
denselben Filter nachbildet, war die verworfene Variante: es hätte still auseinanderlaufen können.
Wer den Kontext ohne Browser braucht, liest `landkarte.json` und wendet die Regel selbst an; sie
steht dafür im README in einer Zeile.

`plain()` läuft über jeden Text, der in den Export geht, sonst landen die weichen Trennzeichen aus
den Daten im Prompt.

## Einordnung durch einen Agenten

`einordnen.md` ist die Anleitung für einen Agenten, der ein Projekt-Repo einordnet: Fragen mit
Beleg aus Doku und Code beantworten, den Rest nachfragen, `LANDKARTE.md` schreiben. Der Knopf
„Mit KI-Agent einordnen“ kopiert nur einen Satz, der auf die Datei zeigt. Vorbild war der
Installations-Wizard von PostHog; ein `npx`-Werkzeug wurde verworfen, weil es API-Schlüssel und
einen Build bräuchte und die Filterregel ein zweites Mal nachbilden würde.

Die Datei ist Schnittstelle wie `meta.quelle`: ihre Adresse steht im kopierten Satz und in jeder
`LANDKARTE.md` da draußen. Die Regeln:

**Kein Front Matter.** Pages setzt Markdown mit Front Matter über Jekyll zu HTML um, der Agent
bekäme dann keine Rohdatei. Das Prüfskript meldet es als Fehler.

**Keine Optionen in der Anleitung.** Der Agent liest Fragen und Beschriftungen aus `filters`.
Eine neue Frage bleibt damit eine Datenänderung; ergänzt wird nur ein Abschnitt `### <id>` unter
„Erkennungshinweise“. Fehlt er, meldet das Prüfskript einen Hinweis.

**`LANDKARTE.md` hält nur Antworten**, keine Kacheltexte, aus demselben Grund, aus dem
`standalone.html` entfernt wurde. Gefiltert wird allein auf der Seite hinter dem Link.

**Kein Versprechen, dass nichts das Projekt verlässt.** Die Agenten schicken, was sie lesen, an
ihr Modell. Die Anleitung hält sie von echten Daten fern, die Hilfe sagt das ehrlich.

**„nein" nur aus einer Aussage, nie aus einem Fehlen.** „nein" schließt Kacheln aus, ein
Agent, der nichts findet, darf es deshalb nicht als belegt eintragen.

**Roh laden.** Der kopierte Satz sagt „roh, etwa mit curl", weil zusammenfassende Webwerkzeuge
Beschriftungen umformulieren und `readHash` nur exakte Beschriftungen annimmt.

**Der Link wird kodiert, nicht von Hand gebaut.** „Zahlungs- & Kontodaten“ verliert sonst alles
hinter dem `&`; gemessen fiel die Antwort dann still weg.

**Änderungen an `einordnen.md` werden geprüft wie Code.** Die Datei wird zur Laufzeit geladen
und als Anweisung ausgeführt, in jedem Projekt-Repo, das den Satz verwendet. Wer `main`
beschreiben kann, steuert damit fremde Agenten; die Grenze „nur `LANDKARTE.md` schreiben" steht
nur im Text.

„Mit KI-Agent einordnen" steht zweimal: im Titelblock neben „Mein Projekt einordnen", weil
dort alle anfangen, und im Reiter „Fragen". Im Panel allein hat ihn niemand gefunden. Er trägt
Ordner mit Lupe, nicht die Funken: die gehören dem Export „KI-Kontext" im Fuß, und zwei
gleich aussehende KI-Knöpfe mit verschiedener Aufgabe wurden verwechselt. Der Unterschied steckt
auch im Verb: einordnen heißt, der Agent liest dein Repo; kopieren heißt, die Karte gibt dir
Text. Der Export heißt nur „KI-Kontext", mit „kopieren" brach der Fuß in eine zweite Zeile. Jeder der beiden Einordnen-Knöpfe meldet an seiner eigenen Stelle, im Titelblock in
`#start-status`, weil eine Meldung im geschlossenen Panel niemand sieht.

Das Prüfskript zerlegt den Beispiel-Link in `einordnen.md` und vergleicht ihn mit `filters`.
Wird eine Beschriftung darin umbenannt, schlägt es an; Agenten übernehmen das Muster des
Beispiels.

Erprobt wurde die Anleitung an einem erfundenen Repo, nicht an einem echten Projekt: zwei Läufe
eines frischen Agenten, der zweite nach einer Änderung, die eine Abweichung erzeugen sollte. Die
Unklarheiten, die er meldete, stehen jetzt in der Anleitung. Wer sie ändert, wiederholt das.

## Beschriftungen über der Karte

`#titleblock`, `#legend` und `#count` liegen über der Karte und standen deshalb mal auf dem
dunklen Ozean und mal auf einer sandfarbenen Insel. Auf Sand waren sie unlesbar, gemessen in
Kontrastverhältnissen: die Überschrift kam mit `#f4f0e6` auf `#e8dcc0` auf **1.20 zu 1**, die
Legendeneinträge auf 1.02. Alle sieben Textfarben lagen unter 3.

Sie tragen jetzt die Klasse `scrim`, einen Schleier aus `--ocean-deep` bei 82 Prozent. Damit
liegt der schlechteste Wert bei 4.6 zu 1. Drei Farben mussten zusätzlich angehoben werden, weil
sie bewusst dunkel gesetzt waren und selbst hinter dem Schleier nicht reichten: `#subtitle`,
`.frage` und `#disclaimer`. **Wer eine Textfarbe dort ändert, rechnet den Kontrast gegen
`#323d3e` nach**, das ist der Schleier über Sand.

`#titleblock` behält `pointer-events: none`, damit man die Karte auch unter dem Titel greifen und
ziehen kann. Der Knopf „Mein Projekt einordnen" darin nimmt Zeiger wieder an; er ist der
Einstieg für alle, die die Karte zum ersten Mal sehen, und verschwindet, solange das Panel
offen ist.

## Das Panel „Mein Projekt“

Ein Seitenpanel über die volle Höhe mit festem Kopf und Fuß, auf dem Telefon ein Blatt von
unten. Vorher war es eine Spalte von 340px, gut doppelt so hoch wie sichtbar, und die Exporte
standen erst nach zwei Bildschirmen Scrollen. Drei Regeln halten es lesbar:

**Fragen und Ergebnis sind Reiter, keine gemeinsame Spalte.** Die Zähler daran, etwa „4/7“ und
„78“, zeigen den Stand, ohne dass man wechseln muss.

**Der Fuß trägt nur Exporte und ist immer sichtbar**, mit genau einer Hauptaktion, der
Checkliste. Zurücksetzen steht in der Reiterzeile, weil es zu den Antworten gehört; im Fuß
brach es bei 420px in eine zweite Zeile um.

**Erklärender Text gehört in die Hilfe.** Der Absatz zum Agenten-Kontext stand unten im Panel,
wo ihn niemand las; er steht jetzt in der Hilfe, und der Knopf trägt einen title.

## Icons

Wenige, und nur wo es ein eingeführtes Zeichen gibt: Kette für Link, Klemmbrett für die
Checkliste, Funken für den KI-Kontext, Ordner mit Lupe für „Agent liest dein Repo“, Pfeil zurück, Lupe, Fragezeichen, Zoom, Pfeil nach draußen für
Links, die die Karte verlassen. Sie stehen als Pfade in `ICONS` in `assets/app.js`, nach
Lucide (ISC), und werden über `data-icon` gesetzt; kein Icon-Font und keine Bibliothek, weil
es keinen Build-Schritt gibt. **Ein Icon ersetzt keine Beschriftung**, außer bei den
Zoomknöpfen und dem Link-Knopf im Fuß, und die tragen `title` und `aria-label`. Nach dem
Kopieren wird das Icon kurz zum Haken, weil eine Meldung an anderer Stelle niemand sieht.
Safari fokussiert Knöpfe beim Klick nicht, deshalb wird der auslösende Knopf übergeben und
nicht aus `activeElement` gelesen.

## Suche und der Weg zurück auf die Karte

Die Suche zeigt ihre Treffer als Liste unter dem Feld, höchstens acht, Treffer in Titel und
Synonymen vor Treffern im Text. Vorher hob sie nur Sechsecke hervor, die man dann finden
musste. Die Liste folgt nur der Suche und nicht dem Projektfilter: wer ein Wort sucht, will
die Kachel finden, auch wenn sie für sein Vorhaben ausgeschlossen ist.

`locate()` hinter „Auf der Karte zeigen" ist der Rückweg von Ergebnis- und Trefferliste auf
die Karte. Ohne ihn blieben Insel, Bereich und Nachbarschaft im Hauptweg ungenutzt. Die Kachel
leuchtet dreimal auf; das ist eine Animation an genau einem Element und deshalb unbedenklich,
anders als bei den Wellen.

## Die Hilfe

`openHelp` benutzt dieselbe Karte wie die Kacheldetails, `#overlay` und `#detail`. Damit gelten
Escape, Klick daneben, Fokusrückgabe und das Scrollen ohne zweite Umsetzung. Dafür versteckt sie
Dimensionschip, Ortsangabe und Trigger-Zeile, und `openDetail` zeigt sie wieder; beides ist
zugesichert, weil sonst eine Kachel nach einem Blick in die Hilfe unvollständig aussähe.

Die Aufzählungen der Dimensionen und Inseln kommen aus den Daten. Eine neue Insel oder Dimension
steht damit automatisch in der Hilfe, und der Test prüft das: jede Dimension muss dort mit ihrer
`frage` auftauchen und jede Insel mit ihrem Namen.

## Bedienung

Auf schmalen Schirmen unter 600px stehen die Inselnamen mit 14 statt 21px, sonst laufen sie
ineinander. Bei offenem Panel wird dort die Suchzeile ausgeblendet, sonst schiebt der Zähler
die Leiste unter das Panel. **Headless Chrome rendert nie schmaler als 500px** und schneidet
den Screenshot nur ab; wer das Telefon prüfen will, lädt die Seite in einen 390px breiten
iframe, sonst sieht man Fehler, die es nicht gibt.

`#map` trägt `user-select: none`. Die Karte enthält Text, und beim Ziehen mit der Maus würde
der Browser ihn sonst markieren, was den Zug unterbricht. Die Regel gilt nur für die Karte, in
den Panels und in der Detailkarte bleibt Text auswählbar.

Verschieben geht von jeder Stelle aus, auch von einer Kachel. Als Ziehen gilt es erst ab
`DRAG_SLOP`, und erst dann übernimmt die Karte den Zeiger. Darunter bleibt es ein Klick und öffnet
die Kachel. Ohne diese Unterscheidung war die Karte an jeder Kachel unbeweglich, ohne dass sich
dafür etwas geöffnet hätte.

**Vor jedem Commit an den Daten `python3 tools/check-landkarte.py` laufen lassen.** Es prüft
Pflichtfelder, Referenzen, die Sechs-Kachel-Grenze, doppelt belegte Zellen und Insel-Abstände.
Die Geometrie im Skript muss zu `assets/app.js` passen, `LATTICE` steht an beiden Stellen.

## Struktur

`index.html` und `landkarte.json` bleiben im Wurzelverzeichnis, weil Pages von dort ausliefert und
der Datenpfad Teil der Schnittstelle für andere Repos ist. Der Viewer liegt in `assets`, die
Werkzeuge in `tools`. Kein `src`-Verzeichnis und kein Build-Schritt, die Seite besteht aus drei
ausgelieferten Dateien und liegt unter
https://qaware.github.io/schuetzenswerte-daten-landkarte/ auf GitHub Pages, aus `main` und dem
Wurzelverzeichnis.

Es gab einmal ein generiertes `standalone.html` samt Bauskript, damit die Karte ohne Webserver
anzusehen war. Beides ist mit dem Livegang entfernt worden. Ein generiertes Abbild im Repo
veraltet still, und genau das war passiert: nach der Layout-Änderung stand dort noch die alte
Karte. Wer so etwas wieder braucht, baut es außerhalb des Repos.

Der Zweig `window.LANDKARTE_DATA` in `start()` stammt aus diesem Bau, ist aber kein Rest. Er ist
die Naht, über die sich `app.js` ohne Browser prüfen lässt: Daten hineingeben, Aufbau laufen
lassen, Ergebnis auslesen. Bitte stehen lassen.

## Offen und bewusst nicht gebaut

Beziehungen zwischen Kacheln, also `requires` oder `mitigates`. Nachbarschaft trägt Bedeutung,
wird aber erst modelliert, wenn klar ist, wofür.

Das echte Auflösen eines Bereichs-Sechsecks in seine Kacheln beim Hineinzoomen. Aktuell blenden
nur die Beschriftungen um. Mit berechneten Koordinaten ist der Schritt nachträglich möglich.

Der Zugang zu Reparatur- und Wartungsinformationen fehlt noch. Er ist horizontales Recht und
gehört deshalb in den Kern, nicht in den Automotive-Archipel, auch wenn Automotive dort der
Paradefall ist. `Sicherheits- & Geheimnisschutzrecht` ist seit dem Data Act mit sechs Kacheln
voll; wer dort ergänzt, teilt den Bereich.

Regulatorik veraltet schneller als der Rest. Bei einer Durchsicht im November 2026 waren acht
von 55 Regulatorik-Kacheln überholt, darunter eine ganze Kachel, die VAIT. Kacheltexte nennen
deshalb möglichst keine Termine, sondern sagen, dass gestaffelt wird und wo der Stand steht.
Eine Kachel, die ein abgelöstes Regelwerk benennt, behält dessen Namen in `aliases`, damit die
Suche weiter dorthin führt: wer „VAIT" sucht, landet bei DORA.

Reifegrad und Verantwortliche pro Kachel, sobald mehrere Personen pflegen.

## Ton

Keine Werbephrasen und keine Catchy Titles, das war explizites Feedback. Sachlich formulieren,
Kachelnamen nüchtern halten.
