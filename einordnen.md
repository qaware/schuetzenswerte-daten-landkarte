# Ein Projekt auf der Landkarte einordnen

Diese Anleitung richtet sich an einen KI-Agenten, der in einem Projekt-Repo arbeitet. Sie führt
dazu, die Fragen der Landkarte „Umgang mit besonders schützenswerten Daten" für dieses Projekt zu
beantworten, und zwar vorrangig aus der Dokumentation und dem Code. Die Person, die dich
beauftragt hat, fragst du nur nach dem, was sich dort nicht belegen lässt.

Das Ergebnis ist ein Link auf die Karte, in dem die Antworten stehen, und eine kurze Datei
`LANDKARTE.md` im Repo mit diesen Antworten und ihren Belegen. Welche Kacheln daraus folgen,
berechnet die Karte selbst. Werte die Kacheln nicht nach einer eigenen Regel aus.

## Rahmen

- Das ist Orientierung, kein Rechtsrat. Formuliere keine rechtlichen Bewertungen.
- Du liest nur. Die einzige Datei, die du schreibst, ist `LANDKARTE.md` im Wurzelverzeichnis
  des Repos. Was du herunterlädst, legst du in ein temporäres Verzeichnis außerhalb des Repos.
- **Gibt es `LANDKARTE.md` schon, gilt Schritt 7 und nicht Schritt 6.** Dann schreibst du nichts
  ohne Zustimmung.
- Aus dem Netz lädst du nur diese Anleitung und `landkarte.json`. Wissensbasen, an die du
  angebunden bist, etwa Confluence, darfst du lesen.
- Lies nichts, was echte Daten enthält: Datenbank-Dumps, Exporte, Testdaten aus der Produktion,
  Logs, `.env`-Dateien und andere Dateien mit Geheimnissen. Dein Modell sieht alles, was du
  liest. Für die Einordnung reichen Schemata, Code und Dokumentation.
- Ein Beleg ist eine Fundstelle, also Pfad und Zeile oder Seitentitel, kein zitierter Inhalt.
- Rate nicht. Eine Antwort ohne Beleg bleibt „offen" oder wird nachgefragt. Eine offene Frage
  ist ein brauchbares Ergebnis, eine geratene Antwort nicht.
- Kannst du niemanden fragen, etwa weil du ohne Dialog läufst, bleibt alles Unbelegte „offen"
  und steht in `LANDKARTE.md` unter „Offen". Du nimmst nichts an.

## 1. Fragen laden

Lade die Daten der Karte **roh**, etwa mit `curl -s`, und lies `filters` mit `jq` oder einem
kurzen Skript aus:

```
https://qaware.github.io/schuetzenswerte-daten-landkarte/landkarte.json
```

Nimm dafür kein Werkzeug, das Webseiten zusammenfasst. Es gibt die Beschriftungen womöglich
umformuliert zurück, und eine Antwort, deren Beschriftung nicht exakt stimmt, lässt die Karte
ohne Meldung fallen. Dasselbe gilt für diese Anleitung.

Die Fragen stehen unter `filters`. Jede hat eine `id`, einen Fragetext in `label`, einen `type`
(`single` heißt eine Antwort, `multi` heißt mehrere) und `options`. Jede Option hat ein `label`;
die Option mit `neutral: true` heißt „offen" und bedeutet: nicht beantwortet.

Nimm die Fragen und Antwortmöglichkeiten **nur von dort**, nicht aus dieser Anleitung und nicht
aus dem Gedächtnis. Sie ändern sich, und der Link funktioniert nur mit den exakten Beschriftungen.

## 2. Quellen

Suche in dieser Reihenfolge, weil Dokumentation die Absicht nennt und Code nur den Stand:

1. Dokumentation und Wissensbasen: README, `docs/`, Architekturentscheidungen (ADRs),
   Betriebshandbücher, Wikis im Repo. Hast du Zugriff auf eine angebundene Wissensbasis wie
   Confluence, lies dort die Seiten zu diesem Projekt.
   Lies keine Seiten, die erkennbar echte Daten enthalten, etwa Exporte oder Fallakten.
2. Infrastrukturcode: Terraform, Pulumi, CloudFormation, Bicep, Helm, Kubernetes-Manifeste.
3. Abhängigkeiten: `package.json`, `pom.xml`, `build.gradle`, `requirements.txt`,
   `pyproject.toml`, `go.mod` und ähnliche.
4. Datenschemata und Migrationen, API-Spezifikationen, Domänenmodelle.
5. Konfiguration: Anwendungskonfiguration, Vorlagen wie `.env.example`, CI. Keine `.env` und
   keine Dateien, deren Name auf Geheimnisse deutet.

Widersprechen sich Dokumentation und Code, nenne beides und frage nach.

## 3. Antworten mit Beleg

Halte je Frage fest:

- die Antwort, exakt als `label` einer Option, bei `multi` gegebenenfalls mehrere,
- den Beleg: Dateipfad mit Zeile oder Seitentitel der Wissensbasis,
- die Sicherheit: **belegt**, wenn die Fundstelle die Sache selbst zeigt, oder **Hinweis**, wenn
  man sie erst daraus schließen muss.

Die Sache selbst zeigt etwa ein Feld `iban` im Schema für Zahlungsdaten, ein Provider `azurerm`
für die Cloud, oder eine Beschreibung, dass ein Assistent Texte zusammenfasst, zusammen mit
einem LLM-Client in den Abhängigkeiten: das belegt KI und zugleich, dass diese Texte als Prompts
an ein Modell gehen. **Dieselbe Fundstelle wiegt für jede Antwort gleich.** Belegt sie die eine,
belegt sie auch die andere, die sie ebenso direkt zeigt. Ein Hinweis ist dagegen ein Fachbegriff
im Domänenmodell oder ein Dienst, der je nach Konfiguration so oder anders arbeitet.

Nur belegte Antworten übernimmst du ohne Rückfrage. Hinweise legst du der Person zur
Bestätigung vor. Was du gar nicht findest, fragst du nach.

**„nein" braucht eine Aussage, kein Fehlen.** Dass du keine KI-Bibliothek oder keine Felder mit
Personenbezug findest, belegt nicht „nein", denn das Repo zeigt selten alles. Belegt ist „nein"
nur durch eine ausdrückliche Aussage, etwa „keine personenbezogenen Daten" oder „Betrieb nur im
eigenen Rechenzentrum" in der Dokumentation. Sonst fragst du nach. Das ist wichtig, weil „nein"
auf der Karte Kacheln ausschließt und damit stärker wirkt als jede andere Antwort.

Bei einer `multi`-Frage wählst du nur die Optionen, die du belegen kannst oder die bestätigt
werden. Eine nicht gewählte Option heißt dort „nicht angegeben", nicht „kommt nicht vor". Ist
eine weitere Option denkbar, aber weder belegt noch bestätigt, wählst du sie nicht und nennst
sie in `LANDKARTE.md` unter „Offen".

## 4. Nachfragen

Stelle alle verbleibenden Fragen in **einer** Runde, nicht einzeln. Nenne je Frage die
Antwortmöglichkeiten aus `options`, deine Hinweise mit Beleg, falls es welche gibt, und sage
ausdrücklich, dass „offen" eine zulässige Antwort ist. Wer etwas nicht weiß, soll nicht raten
müssen.

Bei einer `multi`-Frage nennst du die belegten Optionen als gesetzt, jeden Hinweis als eigenen
Unterpunkt zum Bestätigen, und fragst am Ende, ob weitere Optionen zutreffen.

## 5. Link bauen

Die Adresse der Karte ist:

```
https://qaware.github.io/schuetzenswerte-daten-landkarte/
```

Die Antworten stehen im Fragment hinter `#`, kodiert wie ein Formular-Query
(`application/x-www-form-urlencoded`, etwa mit `URLSearchParams` oder `urllib.parse.urlencode`
über eine Liste von Paaren; mit einem Wörterbuch braucht `urlencode` `doseq=True`, sonst landet
eine Liste als Text im Link):

- Schlüssel ist die `id` der Frage, Wert das `label` der Option.
- Bei `multi` steht der Schlüssel je gewählter Option einmal.
- Unbeantwortete Fragen, also „offen", lässt du weg.

Ein erfundenes Beispiel, Branche Bank, personenbezogene Daten, zwei Datenarten, Cloud:

```
https://qaware.github.io/schuetzenswerte-daten-landkarte/#branche=Bank&pb=ja&daten=Zahlungs-+%26+Kontodaten&daten=Daten+von+Berufsgeheimnistr%C3%A4gern+%28%C2%A7+203%29&cloud=ja
```

Kodiere nicht von Hand. Das `&` in „Zahlungs- & Kontodaten" würde sonst den Wert abschneiden.

**Prüfe den Link, bevor du ihn weitergibst.** Zerlege das Fragment wieder, etwa mit
`urllib.parse.parse_qsl` oder `URLSearchParams`, und vergleiche jeden Schlüssel mit einer `id`
aus `filters` und jeden Wert mit einem `label` dieser Frage, Zeichen für Zeichen. Nenne der
Person die Zahl der beantworteten Fragen, etwa „5/7". Dieselbe Zahl zeigt die Karte am Reiter
„Fragen"; weicht sie ab, ist eine Antwort verloren gegangen.

## 6. LANDKARTE.md schreiben

Schreibe die Datei nach dieser Vorlage. Sie enthält **keine Kacheltexte**: die stehen auf der
Karte und werden dort gepflegt, eine Kopie im Repo würde still veralten.

```markdown
# Einordnung auf der Landkarte schützenswerter Daten

[Karte mit den Antworten dieses Projekts öffnen](<Link aus Schritt 5>)

Stand: <JJJJ-MM-TT>, eingeordnet von einem KI-Agenten nach
https://qaware.github.io/schuetzenswerte-daten-landkarte/einordnen.md

| Frage | Antwort | Beleg |
| --- | --- | --- |
| <label der Frage> | <Antwort oder „offen"> | <Fundstelle> |
| <label der Frage> | <Antwort> | <Fundstelle>, bestätigt |
| <label der Frage> | <Antwort> | nachgefragt |
| <label der Frage> | offen | nachgefragt |
| <label der Frage> | offen | – |

## Offen

- <Frage>: <was fehlt, wen man fragen könnte>

Diese Datei hält nur die Antworten. Was daraus folgt, steht auf der Karte hinter dem Link.
Kein Rechtsrat.
```

Die Belegspalte nennt die Fundstelle, bei einem bestätigten Hinweis zusätzlich „bestätigt", bei
einer Antwort allein aus der Rückfrage „nachgefragt", auch wenn die Antwort darauf „offen" war.
„–" steht nur, wo weder etwas gefunden noch gefragt wurde. Bei einer `multi`-Frage steht je gewählter
Option eine Zeile, die Fragespalte bleibt in den Folgezeilen leer.

Nenne der Person danach den Link und sage, dass dort unter „Mein Projekt", Reiter „Ergebnis",
die Kacheln nach Projektphase stehen und sich als Checkliste exportieren lassen.

## 7. Erneut ausführen

Gibt es `LANDKARTE.md` schon, lies sie zuerst. Prüfe jeden Beleg gegen den heutigen Stand und
nenne die Abweichungen als Liste: welche Antwort sich ändern würde und warum, und welcher Beleg
nicht mehr an seiner Stelle steht. Antworten, die damals nachgefragt wurden, übernimmst du,
solange nichts dagegen spricht.

Jede Änderung an der Datei braucht die Zustimmung der Person, auch wenn sich nur ein Beleg
verschoben hat. Ohne Zustimmung schreibst du nichts und meldest nur die Abweichungen. Mit
Zustimmung schreibst du die Datei neu, mit dem heutigen Datum als Stand.

## Erkennungshinweise

Woran man eine Antwort erkennt. Das sind Hinweise, keine Regeln: ein Treffer ist ein Beleg nur,
wenn er tatsächlich für dieses Projekt gilt und nicht etwa aus einem Beispiel oder Test stammt.

### branche

Steht fast nur in der Dokumentation: Auftraggeber, Fachdomäne, Regulierung, die dort genannt
wird. Nennt die Dokumentation ausdrücklich, wessen Geschäft die Anwendung betreibt, etwa „für
Versicherungsnehmer einer Sachversicherung", ist das ein Beleg. Fachbegriffe im Domänenmodell
(Police, Schaden, Konto, Patient, Fahrzeug, Behörde) sind nur ein Hinweis. Nennt die
Dokumentation einen Vermittler, Makler oder Dienstleister als Betreiber, nachfragen, welche
Branchenantwort gilt; sonst nicht.

### pb

Felder in Schemata, Modellen oder APIs wie Name, E-Mail, Telefon, Anschrift, Geburtsdatum,
Kunden- oder Versichertennummer, IP-Adresse, Gerätekennung. Anmeldung von Endnutzern. Eine
Erwähnung der DSGVO oder einer Auftragsverarbeitung in der Dokumentation.

### daten

Je Option nach dem suchen, was sie benennt: Diagnosen, Gesundheit, Religion oder Biometrie für
die besonderen Kategorien; Personal- oder Gehaltsdaten; IBAN, Kartennummern, Kontostände;
Konstruktionsdaten oder Quellcode des Kunden; Mandanten- oder Patientenakten; Verschlusssachen
oder Daten kritischer Infrastruktur; Kunden- und Produktstammdaten; Log- und Tracing-Pipelines;
Data Warehouse oder Auswertungen; Prompts, Embeddings, Vektorspeicher. Eine Tabelle mit Kunden,
Versicherten oder Patienten selbst, also mit Name, Kontakt- oder Kontodaten, belegt Stammdaten.

### cloud

Terraform-Provider `aws`, `azurerm`, `google` und entsprechende Module, Cloud-SDKs in den
Abhängigkeiten, Managed Services in Helm-Werten oder Konfiguration, Hinweise auf eine Landing
Zone. Eine reine On-Premises- oder Rechenzentrumsbeschreibung in der Doku belegt „nein".

### ki

Abhängigkeiten auf LLM-Clients oder Frameworks (etwa OpenAI, Anthropic, Bedrock, Azure OpenAI,
Vertex AI, LangChain, LlamaIndex, Spring AI), Vektordatenbanken, Modelldateien, Trainings- oder
Feinabstimmungsskripte. KI-Werkzeuge nur in der Entwicklung, etwa Code-Assistenten, zählen nur,
wenn die Dokumentation sie ausdrücklich zum Projekt rechnet; im Zweifel nachfragen.

### drittland

Regionen außerhalb von EU und EWR in Infrastrukturcode oder Konfiguration. Dienste von Anbietern
mit Sitz außerhalb der EU für Logging, Monitoring, Fehlerberichte, Tracking, Support oder E-Mail
sind ein Hinweis, kein Beleg, weil viele eine EU-Region anbieten; nachsehen, welche konfiguriert
ist. Das gilt auch für KI-Schnittstellen: ein Client wie `openai` spricht je nach Konfiguration
die Anbieter-API direkt oder einen Endpunkt in einer EU-Cloudregion an. Ohne konfigurierten
Endpunkt nachfragen. Eine EU-Region allein belegt nicht „nein", wenn der Anbieter Fernzugriff aus dem Drittland
hat; dann nachfragen.

### nachweis

Steht in der Dokumentation oder im Vertrag, selten im Code: geforderte Zertifizierungen
(ISO 27001, TISAX, BSI C5, SOC 2), Audits durch den Kunden, Nachweispflichten aus Ausschreibung
oder Vertrag. Meist nachfragen.
