# Benutzerhandbuch: Der öffentliche Hengstkatalog

Diese Seite richtet sich an alle Besucher der öffentlichen Webseite —
kein Login erforderlich.

## Startseite

Zeigt eine kurze Vorstellung des Verbands/der Seite sowie einige ausgewählte
aktive Pferde. Über die Navigation gelangt man in den vollständigen Katalog.

## Der Hengstkatalog (`/katalog`)

Durchsuchbare, filterbare Liste aller im System erfassten Pferde. Verfügbare
Filter:

- **Freitextsuche** — durchsucht gleichzeitig Name, UELN (auch die
  ausländische), Vater/Mutter (Name & UELN, verknüpft oder als Platzhalter),
  Deckstation sowie Züchter-/Besitzernamen
- **Name**, **UELN**
- **Geburtsjahr** (von/bis)
- **Farbe**
- **Status** (aktiv / inaktiv / verstorben)
- **Züchter**, **Besitzer**, **Deckstation**
- **Vater**, **Mutter** (Name)

Die Ergebnisliste aktualisiert sich beim Filtern dynamisch (ohne vollständigen
Seitenneuaufbau).

## Pferde-Detailseite

Zeigt zu einem Pferd:

- Stammdaten (Name, UELN, ausländische UELN, Geburtsjahr, Farbe, Status,
  Foto, Beschreibung)
- Deckstation mit Kontaktdaten (falls hinterlegt)
- **Besitz-/Züchterhistorie**: alle zugeordneten Personen mit Rolle
  (Züchter/Besitzer/Halter) und Zeitraum
- **Abstammungstafel (Pedigree)**: automatisch generierter Stammbaum über
  bis zu **4 Generationen**. Verknüpfte Vorfahren (eigene Datensätze im
  System) sind anklickbar und führen zur jeweiligen Detailseite; noch nicht
  verknüpfte Vorfahren (nur Name/UELN bekannt) werden als solche
  gekennzeichnet.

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
