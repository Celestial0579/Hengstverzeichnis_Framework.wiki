# Benutzerhandbuch: Das öffentliche Verzeichnis

Diese Seite richtet sich an alle Besucher der öffentlichen Webseite —
kein Login erforderlich.

## Startseite

Zeigt eine kurze Vorstellung des Verbands/der Seite sowie einige ausgewählte
Pferde. Über die Navigation gelangt man in das vollständige Verzeichnis.

## Das Verzeichnis (`/katalog`)

Durchsuchbare, filterbare Liste aller veröffentlichten Pferde. Verfügbare
Filter:

- **Freitextsuche** — durchsucht gleichzeitig Name, UELN (auch die
  ausländische), Vater/Mutter (Name & UELN, verknüpft oder als Platzhalter),
  Deckstation sowie Züchter-/Besitzernamen
- **Name**, **UELN**
- **Geburtsjahr** (von/bis)
- **Farbe**
- **Geschlecht** (Hengst / Stute / Wallach)
- **Rasse** (Freitext mit Vorschlagsliste)
- **Status** — Zuchtstatus (aktiv / inaktiv) sowie „verstorben"
  (unabhängig vom Zuchtstatus: ein verstorbenes Tier kann zu Lebzeiten
  aktiv geführt worden sein)
- **Züchter**, **Besitzer**, **Deckstation**
- **Vater**, **Mutter** (Name)

Die Ergebnisliste aktualisiert sich beim Filtern dynamisch (ohne vollständigen
Seitenneuaufbau).

## Pferde-Detailseite (`/horse?id=...`)

Zeigt zu einem Pferd:

- Stammdaten (Name, UELN, ausländische UELN, Geburtsdatum, Farbe, Geschlecht,
  Rasse, Stockmaß, Zuchtstatus, ggf. Verstorben-Kennzeichnung mit Todesjahr,
  Foto, Beschreibung). Ist zu einem Pferd nur das **Geburtsjahr** bekannt,
  steht dort auch nur das Jahr und nicht ein erfundener Tag — die Redaktion
  pflegt das je Datensatz.
- **Fotos und Videos**: Unterhalb der Stammdaten steht eine Galerie mit allen
  weiteren hinterlegten Medien (das Hauptbild erscheint bereits oben). Bilder
  lassen sich in einer Großansicht öffnen, Videolinks führen zu YouTube oder
  Vimeo.
- Deckstation mit Kontaktdaten (falls hinterlegt)
- **Besitz-/Züchterhistorie**: alle zugeordneten Kontakte mit Rolle
  (Züchter/Besitzer/Halter), Zeitraum sowie — falls erfasst — Ort und Land.
  Straße, PLZ, Telefonnummern und E-Mail-Adressen werden nur angezeigt, wenn
  der Betreiber sie für diesen Kontakt ausdrücklich freigegeben hat; die
  Vorgabe ist, dass sie intern bleiben.
- **Abstammungstafel (Pedigree)**: automatisch generierter Stammbaum,
  standardmäßig über **3 Generationen**, per Umschalter bis zu
  **6 Generationen**. Verknüpfte Vorfahren (eigene Datensätze im
  System) sind anklickbar und führen zur jeweiligen Detailseite; noch nicht
  verknüpfte Vorfahren (nur Name/UELN bekannt) werden als solche
  gekennzeichnet.

Die frühere Adresse `/hengst?id=...` leitet dauerhaft auf `/horse?id=...`
weiter — alte Links und Lesezeichen funktionieren weiterhin.

## Kontaktseite (`/kontakt?id=...`)

Züchter, Besitzer, Halter und Deckstationen sind seit 0.8.0 **Kontakte** und
haben eine gemeinsame öffentliche Seite. Sie zeigt — sofern der Betreiber den
Kontakt veröffentlicht hat — Name, Ort, Bundesland/Kanton, Land, die Website
und das Züchter-Kennzeichen, dazu die zugeordneten Pferde.

**Anschrift, E-Mail, Telefon und Ansprechpartner erscheinen nur, wenn der
Betreiber sie für diesen Kontakt ausdrücklich freigegeben hat.** Ohne diese
Freigabe bleiben sie intern.

Die früheren Adressen `/person?id=...` und `/station?id=...` leiten dauerhaft
hierher weiter.

## Fußzeile: Sprache, Farbschema, Projekt-Links

- **Sprachumschalter** als Auswahlliste für die öffentlichen Seiten. Deutsch
  und Englisch bringt die Anwendung immer mit; zehn weitere (Dänisch,
  Niederländisch, Französisch, Luxemburgisch, Italienisch, Tschechisch,
  Polnisch, Norwegisch/Bokmål, Schwedisch, Finnisch) kann der Betreiber als
  Zusatzmodul installieren. Angeboten wird nur, was tatsächlich verfügbar und
  freigeschaltet ist. Funktioniert auch ohne JavaScript. Die Übersetzungen
  jenseits von Deutsch/Englisch sind maschinell erstellt — Korrekturen
  willkommen.
- **Farbschema** hell/dunkel über den Umschalter in der Navigation
- Links auf **Handbuch** (dieses Wiki), **Diskussionen**, **Fehler melden**
  (GitHub Issues) und die **Lizenz** (AGPL-3.0)
- Copyright-Zeile mit Betreiber-Copyright und dem Autorenvermerk des
  Frameworks („Framework © 2026 Tim Heyne")

## Rechtliches

- **Impressum** (`/impressum`) und **Datenschutzerklärung** (`/datenschutz`)
  sind über den Footer jeder Seite erreichbar.

## DSGVO-Anfragen stellen (`/dsgvo`)

Über das öffentliche Kontaktformular kann jede Person zwei Arten von
datenschutzrechtlichen Anfragen an den Betreiber stellen:

- **Auskunft über gespeicherte Daten** (Art. 15 DSGVO)
- **Löschung/Anonymisierung von Daten** (Art. 17 DSGVO)

Benötigt werden eine E-Mail-Adresse (Pflichtfeld) sowie optional Name und
eine Nachricht mit weiteren Details zur Anfrage. Die Anfrage geht direkt an
den Betreiber/Verband und wird dort im Admin-Bereich bearbeitet (siehe
[DSGVO-Verwaltung](DSGVO-Verwaltung) für Administratoren). Es erfolgt keine
automatische Bestätigung an den Anfragenden über das System selbst — die
Rückmeldung erfolgt durch den Betreiber persönlich.
