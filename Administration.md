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
- **Deckstation**: Auswahl eines erfassten [Kontakts](#kontakte-verwalten-admincontacts)
  oder Freitext
- **Beschreibung**: unterstützt einfache Formatierung (Überschriften, Fett/
  Kursiv, Links, Listen) über eine reduzierte Markdown-Syntax
- **Geburtsdatum-Genauigkeit**: „tagesgenau" oder „nur das Jahr". Steht die
  Angabe auf „nur das Jahr", zeigt die öffentliche Detailseite das
  Geburts**jahr** statt eines Datums, und der Datumsbereichsfilter überspringt
  den Datensatz. Vorgabe ist „tagesgenau", damit ein Bestand nach dem Update
  aussieht wie vorher — die Pflege ist eine Entscheidung je Datensatz (#379)
- **Foto**: JPEG/PNG/WebP, max. 5 MB. Das Feld erscheint **nur beim Anlegen**
  eines Pferdes und wird zum Hauptbild; danach übernimmt der Medien-Abschnitt
  (siehe unten)
- **Züchter/Besitzer/Halter**: mehrere Kontakte mit Rolle und optionalem
  Zeitraum (von/bis Jahr) können einem Pferd zugeordnet werden — so lässt
  sich z. B. ein Besitzerwechsel über die Jahre dokumentieren. Je Zeile lässt
  sich zusätzlich die Deckstation angeben, an der das Pferd in diesem Zeitraum
  stand

Die Liste hat eine **Suche**, einen aufklappbaren Block mit Detailfiltern und
blättert bei **50 Zeilen je Seite** um. Bei den Pferden sind es dieselben
Filter wie im öffentlichen Katalog, mit einem Unterschied: Die Verwaltung
zeigt auch **unveröffentlichte** verknüpfte Kontakte und Elterntiere — wer
freigeben soll, muss das Unveröffentlichte auch finden.

Löschen verschiebt ein Pferd in den [Papierkorb](Papierkorb) (Soft-Delete,
keine sofortige endgültige Löschung).

### Fotos und Videos (Galerie)

Seit 0.9.0 ist die Galerie **Kernbestandteil** — das frühere Addon `galerie`
wird beim Update entfernt, seine Bilder wandern mit (siehe
[Upgrade von 0.8 auf 0.9](Upgrade-von-0.8-auf-0.9)).

Im Bearbeitungsformular eines Pferdes liegt unter den Stammdaten die Karte
**„🖼️ Fotos und Videos"**. Sie speichert eigenständig — Änderungen an den
Stammdaten darüber also zuerst sichern. Je Eintrag:

- **Bilddatei** (JPEG, PNG, WebP, GIF; max. 5 MB) **oder** ein **Video-Link**.
  Wird beides ausgefüllt, gewinnt der Upload.
- **Bildunterschrift** und **Reihenfolge**.
- Ein Eintrag lässt sich per **„Als Hauptbild"** auszeichnen (Kennzeichen
  „★ Hauptbild"). Das Hauptbild ist es, das in Katalogkarte, Verwaltungsliste,
  Startseite und JSON-API erscheint; die öffentliche Detailseite zeigt darunter
  alle übrigen Medien.

**Video-Links nur von YouTube und Vimeo und nur über `https`.** Andere Hosts
werden abgewiesen; die Adresse wird aus den geprüften Bestandteilen neu
zusammengesetzt statt durchgereicht.

Für die Medienpflege genügt das Recht **„Pferde bearbeiten"** — ein eigenes
Galerie-Recht gibt es nicht. Ausgeliefert werden die Medien ausschließlich über
eine geprüfte Route: Für sie gelten dieselben Sichtbarkeitsregeln wie für die
Detailseite, ein Medium eines unveröffentlichten Pferdes ist also nicht
abrufbar. Die Dateien liegen unter `storage/horses`, außerhalb des Webroots.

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

## Kontakte verwalten (`/admin/contacts`)

**Seit 0.8.0 gibt es eine einzige Kontaktliste.** Was vorher zwei getrennte
Verwaltungen waren — Personen und Deckstationen —, ist zu **Kontakten**
zusammengelegt. Die alten Adressen `/admin/persons` und
`/admin/breeding-stations` leiten dauerhaft hierher um; wer von 0.7 oder
früher kommt, findet die Einzelheiten unter
[Upgrade von 0.8 auf 0.9](Upgrade-von-0.8-auf-0.9).

Der Grund ist praktisch: Ein Hof, den zwei Privatleute betreiben, ist beides.
**Was ein Kontakt für ein bestimmtes Pferd *ist* — Züchter, Besitzer, Halter
oder Deckstation —, steht seitdem an der Zuordnung**, nicht mehr in der Wahl
der Tabelle. Ein und derselbe Kontakt kann bei einem Pferd Züchter und bei
einem anderen Deckstation sein.

Felder: Name, **Ansprechpartner / Leiter** (nur bei Betrieben), Straße,
Hausnummer, PLZ, Ort, Bundesland/Kanton, Land, E-Mail, Telefon, Mobil,
Website, eine **interne Notiz** sowie ein Freitextfeld „Anschrift als
Freitext" für Altbestand, dessen Adresse nie in Einzelfelder zerlegt wurde.

### Was von einem Kontakt öffentlich wird

Drei Stufen, im Formular sichtbar erklärt:

| | |
|---|---|
| **Immer** (sobald der Kontakt veröffentlicht ist) | Name, Ort, Bundesland/Kanton, Land, Website, Züchter-Kennzeichen |
| **Nur mit „📇 Kontaktdaten öffentlich zeigen"** | E-Mail, Telefon, Mobil, Straße, Hausnummer, PLZ, Anschrift-Freitext, Ansprechpartner |
| **Nie** | die interne Notiz |

Die Freigabe ist eine Entscheidung **je Kontakt**, und die **Vorgabe ist
„aus" — auch für Deckstationen**. Bei einem Betrieb ist die Freigabe üblich,
es ist eine Geschäftsadresse; bei einer Privatperson braucht es ihr
Einverständnis, und das Häkchen ist die Stelle, an der es dokumentiert wird.

Davon getrennt steuert **„🌐 Öffentlich sichtbar"**, ob der Kontakt überhaupt
eine öffentliche Detailseite (`/kontakt?id=…`) hat und in den Katalogfiltern
auftaucht — dafür wird das Recht „Veröffentlichen" benötigt. Das Kennzeichen
**„🐴 Dieser Kontakt züchtet"** markiert Züchter unabhängig davon, ob ihnen
schon Pferde zugeordnet sind.

Die Liste hat wie die Pferdeliste Suche, Detailfilter und 50 Zeilen je Seite.
Löschen verschiebt in den [Papierkorb](Papierkorb). Dubletten lassen sich
unter **Zusammenführen** (`/admin/contacts/merge`) bereinigen — siehe
[Blutlinien-Zusammenführung](Blutlinien-Zusammenfuehrung#dubletten-bei-kontakten).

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
- **Standardsprache** der öffentlichen Seiten und **Aktive Sprachen**: je
  Sprache abschaltbar, ob sie im Umschalter angeboten wird — Deutsch
  (Quellsprache) und die Standardsprache sind immer aktiv. Die Übersetzungen
  jenseits von Deutsch/Englisch sind maschinell erstellt; Korrekturen von
  Muttersprachlern sind willkommen. Welche Sprachen zur Auswahl stehen, hängt
  seit 0.9.0 davon ab, welche Sprach-Addons installiert sind (siehe unten).
- **Vorschaubilder für Pferdefotos** — siehe eigenen Abschnitt unten.
- **Captcha-Anbieter je Formular**: Welcher Anbieter ein öffentliches Formular
  schützt, lässt sich einzeln wählen. Das ist mehr als Bequemlichkeit: Im
  DSGVO-Formular machen Betroffene ihre Rechte geltend, und ihre IP-Adresse
  dabei an einen Drittanbieter zu übertragen, ist ausgerechnet dort kaum zu
  rechtfertigen — anderswo dagegen schon.
- **System-Reset**: siehe [Installation und Ersteinrichtung](Installation-und-Ersteinrichtung#system-reset)
  — destruktiv, erfordert Bestätigung durch Eingabe von `RESET`.

### Sprachen: zwei im Kern, zehn als Addon

Seit 0.9.0 liefert der Kern nur noch **Deutsch** (Quellsprache) und
**Englisch** mit. Die übrigen zehn — Tschechisch, Dänisch, Finnisch,
Französisch, Italienisch, Luxemburgisch, Norwegisch/Bokmål, Niederländisch,
Polnisch und Schwedisch — sind je ein Addon `sprache-<code>`, zu installieren
über den **Addon-Store** (`/admin/plugins/store`) und danach zu aktivieren
unter **Plugins verwalten** (`/admin/plugins`).

Der Grund ist Pflegbarkeit: Zwölf vollständige Sprachdateien mit je über
dreihundert Schlüsseln machten jeden neuen Text im Kern zu einer
Übersetzungsaufgabe in elf Fremdsprachen.

Ein aufklappbarer Block **„Woher kommt welche Sprache?"** zeigt je Sprache, ob
sie im Kern liegt oder aus einem Addon kommt — samt **Abdeckung** („287 von
302 Schlüsseln"), damit eine Übersetzung nicht unbemerkt verrottet. Fehlt zu
einer eingestellten Sprache das Addon, steht ein Hinweis mit Namen und Slug
sowohl hier als auch auf dem Dashboard. Der Umschalter bietet dann gar keine
Sprache mehr an, die auf Deutsch zurückfiele.

Wer von 0.8 kommt, findet die Umstellung unter
[Upgrade von 0.8 auf 0.9](Upgrade-von-0.8-auf-0.9#zehn-sprachen-sind-addons-geworden).

### Vorschaubilder für Pferdefotos

**Vorgabe: aus.** Ohne diese Einstellung liefert das Verzeichnis überall das
Originalfoto aus und verkleinert es nur per CSS — ein Foto aus einer
Handykamera geht dann mit mehreren Megabyte über die Leitung, um als
Briefmarke dargestellt zu werden.

Eingeschaltet erzeugt die Anwendung verkleinerte Fassungen in zwei Größen und
liefert sie in Galeriekachel, Medientabelle, Verwaltungsliste, Katalogkarte
und Hero-Bild aus. Sie entstehen **beim ersten Abruf** und werden danach
wiederverwendet — einen Stapellauf gibt es nicht, der jeweils erste Aufruf
eines Bildes ist also etwas teurer. **Die Großansicht zeigt weiterhin das
Original**, ebenso der Download; das Original bleibt in jedem Fall erhalten.

Ausgeliefert wird über dieselbe Route mit denselben Prüfungen: Die
Verkleinerung passiert erst *nach* Sichtbarkeits- und Rechteprüfung. Die
Vorschau eines unveröffentlichten Pferdes ist genauso wenig abrufbar wie
dessen Original. Jeder Fehlschlag endet beim Original.

> **Es braucht die PHP-Erweiterung `gd`.** Die ist im offiziellen Docker-Image
> **bewusst nicht enthalten** — ein Bilddecoder liest fremde Binärdaten und
> ist damit zusätzliche Angriffsfläche. Fehlt sie, bleibt der Schalter
> sichtbar, ist aber gesperrt und nennt den Grund. Wer die Vorschaubilder
> will, ergänzt `gd` im eigenen Image.

Dass die Vorgabe „aus" ist, hat einen zweiten Grund: **Ein Update darf das
Verhalten eines Bestands nicht ändern.** Ohne den Schalter liefert dieselbe
Adresse Byte für Byte dasselbe wie vorher.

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
verweigerte Zugriffe (403), Anlegen/Ändern/Löschen von Pferden, Kontakten
und Benutzern, Einstellungsänderungen, E-Mail-Versand,
Papierkorb-Aktionen sowie automatische Blutlinien-Verknüpfungen. Nach
Kategorie und Benutzer filterbar. Bleibt auch bei einem [System-Reset](Installation-und-Ersteinrichtung#system-reset)
erhalten.
