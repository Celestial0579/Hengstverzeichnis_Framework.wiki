# DSGVO-Verwaltung

Erreichbar unter **Admin → DSGVO** (`/admin/gdpr`, nur Administratoren).

## Eingehende Anfragen

Besucher können über das öffentliche Kontaktformular (`/dsgvo`, siehe
[Benutzerhandbuch](Benutzerhandbuch#dsgvo-anfragen-stellen-dsgvo)) zwei Arten von
Anfragen stellen:

- **Auskunftsanfrage** (`info`): Anfrage, welche Daten zu einer Person
  gespeichert sind.
- **Löschanfrage** (`deletion`): Anfrage auf Löschung personenbezogener Daten.

Bei Eingang wird — sofern SMTP konfiguriert ist — automatisch eine
Benachrichtigung an die hinterlegte Admin-Benachrichtigungsadresse
verschickt (siehe [Administration](Administration#e-mail--smtp-einstellungen-adminmail-settings-nur-admin)).

## Bearbeitung im Admin-Bereich

Für jede Anfrage zeigt die Übersicht automatisch **mögliche passende
Kontakte** aus der [Kontaktliste](Administration#kontakte-verwalten-admincontacts)
an (Abgleich über Name, Kontaktdaten und E-Mail-Adresse — Anfragen, die nur
eine E-Mail nennen, finden den Kontakt also ebenfalls), um die Zuordnung zu
erleichtern. Seit der Zusammenlegung (0.8.0) sind darin auch die früheren
Deckstationen enthalten.

Verfügbare Aktionen pro Anfrage:

- **Status setzen**: `Ausstehend` → `Bearbeitet` / `Abgelehnt`, mit internem
  Vermerk (nur intern sichtbar, nicht für den Anfragenden).
- **Person anonymisieren**: Der Name der Person wird durch
  „Anonymisierte Person (#ID)“ ersetzt, sämtliche Kontakt- und Adressdaten
  (Freitext, Straße, Hausnummer, PLZ, Ort, Land, E-Mail, Mitgliedsstatus)
  werden gelöscht — die
  Zuordnung zu Pferden (Züchter-/Besitzerhistorie) bleibt jedoch bestehen,
  damit die Provenienz der Zuchtdaten nachvollziehbar bleibt, ohne dass die
  Person weiter identifizierbar ist. Empfohlen bei **Löschanfragen**, wenn
  die Person historisch mit Pferde-Datensätzen verknüpft ist.
- **Person vollständig löschen**: Entfernt den Personendatensatz komplett
  aus der Datenbank; alle Zuordnungen zu Pferden werden automatisch
  mitentfernt. Nicht umkehrbar.

Beide Aktionen markieren die zugehörige Anfrage automatisch als
„Bearbeitet“ mit einem entsprechenden internen Vermerk.

## Altbestand aus der Umstellung auf die Kontaktliste

Wurde die Instanz von 0.7 oder früher auf 0.8/0.9 gehoben, liegen die beiden
ursprünglichen Tabellen weiterhin unter neuem Namen in der Datenbank
(`persons_pre_contacts`, `breeding_stations_pre_contacts`). Sie sind der
Rückweg der Migration und werden von der Anwendung nicht mehr angefasst —
**sie enthalten aber weiterhin personenbezogene Daten**.

Eine Anonymisierung oder Löschung über den Adminbereich erreicht sie **nicht**.
Wer sie nicht mehr als Rückweg braucht, nimmt sie in sein Löschkonzept auf und
entfernt sie von Hand. Siehe
[Upgrade von 0.8 auf 0.9](Upgrade-von-0.8-auf-0.9#die-kontaktliste-wer-von-07-oder-früher-kommt).

## Empfehlung zur Vorgehensweise

- Bei einer reinen **Auskunftsanfrage**: Daten der betroffenen Person
  manuell zusammenstellen und außerhalb des Systems beantworten (Status
  danach auf „Bearbeitet“ setzen).
- Bei einer **Löschanfrage**: Abwägen, ob eine vollständige Löschung möglich
  ist oder ob (z. B. wegen bestehender Zuchtdaten-Historie) eine
  Anonymisierung sachgerechter ist. Diese rechtliche Einschätzung obliegt
  dem Verband/Betreiber selbst.
