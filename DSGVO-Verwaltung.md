# DSGVO-Verwaltung

Erreichbar unter **Admin → DSGVO** (`/admin/gdpr`, nur Administratoren).

## Eingehende Anfragen

Besucher können über das öffentliche Kontaktformular (`/dsgvo`, siehe
[Benutzerhandbuch](Benutzerhandbuch#dsgvo-anfragen-stellen)) zwei Arten von
Anfragen stellen:

- **Auskunftsanfrage** (`info`): Anfrage, welche Daten zu einer Person
  gespeichert sind.
- **Löschanfrage** (`deletion`): Anfrage auf Löschung personenbezogener Daten.

Bei Eingang wird — sofern SMTP konfiguriert ist — automatisch eine
Benachrichtigung an die hinterlegte Admin-Benachrichtigungsadresse
verschickt (siehe [Administration](Administration#e-mail--smtp-einstellungen)).

## Bearbeitung im Admin-Bereich

Für jede Anfrage zeigt die Übersicht automatisch **mögliche passende
Personen** aus der `Personen`-Tabelle an (Abgleich über Name, Kontaktdaten
und E-Mail-Adresse — Anfragen, die nur eine E-Mail nennen, finden die
Person also ebenfalls), um die Zuordnung zu erleichtern.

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

## Empfehlung zur Vorgehensweise

- Bei einer reinen **Auskunftsanfrage**: Daten der betroffenen Person
  manuell zusammenstellen und außerhalb des Systems beantworten (Status
  danach auf „Bearbeitet“ setzen).
- Bei einer **Löschanfrage**: Abwägen, ob eine vollständige Löschung möglich
  ist oder ob (z. B. wegen bestehender Zuchtdaten-Historie) eine
  Anonymisierung sachgerechter ist. Diese rechtliche Einschätzung obliegt
  dem Verband/Betreiber selbst.
