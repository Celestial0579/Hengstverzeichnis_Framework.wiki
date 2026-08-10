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
- **Geburtsdatum** (vollständig; wenn gesetzt, wird das **Geburtsjahr**
  automatisch daraus übernommen — bei Altbestand ohne bekanntes Datum bleibt
  das Jahr direkt befüllbar), **Farbe**
- **Geschlecht** (Hengst / Stute / Wallach; leer = unbekannt) und **Rasse**
  (Freitext). Das Geschlecht steuert die Abstammungs-Validierung: eine Stute
  kann nicht als Vater, ein Hengst/Wallach nicht als Mutter gewählt werden;
  Pferde ohne Geschlechtsangabe bleiben überall wählbar
- **Stockmaß** in cm (50–250)
- **Zuchtstatus** (aktiv / inaktiv) und davon getrennt **Verstorben** mit
  optionalem **Todesjahr** — ein Tier kann verstorben und zu Lebzeiten
  dennoch als aktiv geführt sein. Ein eingetragenes Todesjahr setzt
  „Verstorben" automatisch; ein Todesjahr vor dem Geburtsjahr wird abgelehnt
- **Deckstation**: Auswahl einer erfassten Deckstation oder Freitext
- **Beschreibung**: unterstützt einfache Formatierung (Überschriften, Fett/
  Kursiv, Links, Listen) über eine reduzierte Markdown-Syntax
- **Foto**: JPEG/PNG/WebP, max. 5 MB
- **Züchter/Besitzer/Halter**: mehrere Personen mit Rolle und optionalem
  Zeitraum (von/bis Jahr) können einem Pferd zugeordnet werden — so lässt
  sich z. B. ein Besitzerwechsel über die Jahre dokumentieren

Löschen verschiebt ein Pferd in den [Papierkorb](Papierkorb) (Soft-Delete,
keine sofortige endgültige Löschung).

Der öffentliche Katalog und die Pedigree-Ansicht zeigen nur
**veröffentlichte** Pferde (eigene Checkbox bzw. Massen-Veröffentlichung,
erfordert das Recht „Veröffentlichen"), die nicht im Papierkorb liegen —
Zucht- und Lebensstatus sind rein informativ und beeinflussen die
Sichtbarkeit nicht.

## Pferde per CSV importieren (`/admin/import/horses`)

Bestandslisten (z. B. aus Excel/LibreOffice) lassen sich als CSV mit
Vorschau importieren. Nur die Spalte `name` ist Pflicht; unterstützt werden
u. a. `birth_year`, `birth_date` (ISO oder TT.MM.JJJJ), `color`, `sex`
(auch deutsche Begriffe wie „Stute"), `breed`, `height_cm`, `status`
(Zuchtstatus; der Alt-Wert `deceased` wird automatisch als „inaktiv +
verstorben" übernommen), `deceased` (ja/nein), `death_year` sowie
Abstammungs- und Deckstationsspalten. Fehlerhafte Zeilen werden in der
Vorschau markiert und beim Import übersprungen.

## Personen verwalten (`/admin/persons`)

Züchter, Besitzer und Halter als eigenständige Datensätze mit
strukturierten Feldern: Straße, Hausnummer, PLZ, Ort, Land, E-Mail und
Verbands-Mitgliedsstatus, dazu ein Freitextfeld für sonstige
Kontaktinformationen (z. B. Telefon). **Öffentlich sichtbar sind nur Ort,
Land und Mitgliedsstatus** — Adresse und E-Mail bleiben intern. Personen
werden über die Pferde-Bearbeitungsmaske einem oder mehreren Pferden
zugeordnet. Löschen verschiebt in den Papierkorb.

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
- **Standardsprache** der öffentlichen Seiten (zwölf Sprachen verfügbar;
  Besucher können sie über den Sprachumschalter im Footer für die eigene
  Sitzung übersteuern) und **Aktive Sprachen**: je Sprache abschaltbar, ob
  sie im Umschalter angeboten wird — Deutsch (Quellsprache) und die
  Standardsprache sind immer aktiv. Die Übersetzungen jenseits von
  Deutsch/Englisch sind maschinell erstellt; Korrekturen von
  Muttersprachlern sind willkommen.
- **System-Reset**: siehe [Installation und Ersteinrichtung](Installation-und-Ersteinrichtung#system-reset)
  — destruktiv, erfordert Bestätigung durch Eingabe von `RESET`.

## E-Mail-Digest (`/admin/digest`, nur Admin)

Optionaler periodischer Bericht per E-Mail über offene Punkte (aktuell:
offene Blutlinien-Match-Vorschläge und Papierkorb-Einträge nahe der
30-Tage-Frist). Einstellbar sind Aktivierung, Intervall und die
**Empfängergruppen** (Mehrfachauswahl, mindestens eine; Standard: Admin +
Editor). Versendet wird nur, wenn es etwas zu berichten gibt.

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
