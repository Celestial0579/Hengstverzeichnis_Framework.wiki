# Administration

Übersicht über den Admin-Bereich (`/admin`), erreichbar nach Login (siehe
[Benutzerverwaltung, Login & 2FA](Benutzerverwaltung-Login-2FA)).

## Dashboard

Startseite des Admin-Bereichs mit Kurzübersicht. Von hier aus sind alle
weiteren Bereiche über die Navigation erreichbar.

## Pferde verwalten (`/admin/horses`)

Kern-Datenverwaltung. Jedes Pferd hat folgende Felder:

- **Name**, **UELN** (Unique Equine Life Number, deutsche/Haupt-Lebensnummer,
  muss eindeutig sein), **Ausländische UELN** (falls das Pferd im Ausland
  registriert wurde)
- **Vater/Mutter**: entweder als Verknüpfung zu einem bestehenden
  Pferde-Datensatz auswählen, **oder** falls der Elternteil noch nicht im
  System erfasst ist, nur Name/UELN als Platzhalter eintragen — sobald der
  Elternteil später selbst angelegt wird, schlägt das System die
  Verknüpfung automatisch vor (siehe [Blutlinien-Zusammenführung](Blutlinien-Zusammenfuehrung))
- **Geburtsjahr**, **Farbe**, **Status** (aktiv / inaktiv / verstorben)
- **Deckstation**: Auswahl einer erfassten Deckstation oder Freitext
- **Beschreibung**: unterstützt einfache Formatierung (Überschriften, Fett/
  Kursiv, Links, Listen) über eine reduzierte Markdown-Syntax
- **Foto**: JPEG/PNG/WebP, max. 5 MB
- **Züchter/Besitzer/Halter**: mehrere Personen mit Rolle und optionalem
  Zeitraum (von/bis Jahr) können einem Pferd zugeordnet werden — so lässt
  sich z. B. ein Besitzerwechsel über die Jahre dokumentieren

Löschen verschiebt ein Pferd in den [Papierkorb](Papierkorb) (Soft-Delete,
keine sofortige endgültige Löschung).

Der öffentliche Katalog und die Pedigree-Ansicht zeigen nur Pferde mit
`status = active`/`inactive`/`deceased`, die nicht im Papierkorb liegen.

## Personen verwalten (`/admin/persons`)

Züchter, Besitzer und Halter als eigenständige Datensätze (Name,
Kontaktinformationen als Freitext). Personen werden über die
Pferde-Bearbeitungsmaske einem oder mehreren Pferden zugeordnet. Löschen
verschiebt in den Papierkorb.

## Deckstationen verwalten (`/admin/breeding-stations`)

Gestüte/Deckstationen als eigene Entität (Name, Ansprechpartner, Adresse,
Telefon, E-Mail, Website). Können Pferden als strukturierte Verknüpfung
zugeordnet werden (statt nur als Freitext).

## Branding-Einstellungen (`/admin/settings`, nur Admin)

- Verbandsname, Copyright-Inhaber
- Primär-/Sekundärfarbe (beeinflusst das Erscheinungsbild der gesamten Seite)
- Logo-Upload (JPEG/PNG/WebP, max. 5 MB — **SVG ist bewusst nicht erlaubt**,
  da SVG-Dateien eingebetteten JavaScript-Code enthalten könnten)
- Texte für Startseite, Impressum und Datenschutzerklärung

## Systemeinstellungen (`/admin/system-settings`, nur Admin)

- **Stamm-URL** der Instanz (überschreibt die automatische Erkennung, z. B.
  wichtig für Links in versendeten E-Mails). Eine Warnung erscheint, falls
  eine unverschlüsselte `http://`-URL eingetragen wird.
- **System-Reset**: siehe [Installation und Ersteinrichtung](Installation-und-Ersteinrichtung#system-reset)
  — destruktiv, erfordert Bestätigung durch Eingabe von `RESET`.

## E-Mail / SMTP-Einstellungen (`/admin/mail-settings`, nur Admin)

Konfiguration des E-Mail-Versands (Willkommens-Mails, Passwort-Reset,
DSGVO-Benachrichtigungen):

- **Mail-Treiber**: SMTP (empfohlen) oder PHP `mail()`
- SMTP-Host, Port, **Verschlüsselung** (nur `SSL` oder `TLS` — unverschlüsselter
  Versand ist aus Sicherheitsgründen technisch gesperrt), Benutzer, Passwort
  (wird verschlüsselt in der Datenbank gespeichert)
- Absenderadresse/-name, Benachrichtigungsadresse für eingehende
  DSGVO-Anfragen
- **Test-E-Mail versenden**-Funktion, um die Konfiguration direkt zu prüfen

## Audit-Log (`/admin/logs`, nur Admin)

Chronologisches, nicht editierbares Protokoll aller sicherheits- und
datenrelevanten Aktionen im System: Logins/Logouts, 2FA-Ereignisse,
verweigerte Zugriffe (403), Anlegen/Ändern/Löschen von Pferden, Personen,
Deckstationen und Benutzern, Einstellungsänderungen, E-Mail-Versand,
Papierkorb-Aktionen sowie automatische Blutlinien-Verknüpfungen. Nach
Kategorie und Benutzer filterbar. Bleibt auch bei einem [System-Reset](Installation-und-Ersteinrichtung#system-reset)
erhalten.
