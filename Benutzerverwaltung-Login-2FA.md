# Benutzerverwaltung, Login & Zwei-Faktor-Authentifizierung (2FA)

## Rechte und Gruppen

Rechte hängen nicht am einzelnen Konto, sondern an **Gruppen**
(`/admin/groups`). Je Gruppe wird modulweise festgelegt, was erlaubt ist —
etwa für Pferde, Kontakte oder den Papierkorb, jeweils mit Aktionen wie
Ansehen, Bearbeiten oder Veröffentlichen. Ein Benutzer kann mehreren Gruppen
angehören und hat dann die Summe ihrer Rechte.

Zwei Gruppen sind bei einer frischen Installation vorbelegt:

- **Admin**: voller Zugriff, inkl. Benutzerverwaltung, System-/Mail-Einstellungen,
  DSGVO-Verwaltung, System-Reset, uneingeschränkter Papierkorb-Zugriff.
  Für diese Gruppe ist die Zwei-Faktor-Anmeldung fest verlangt.
- **Editor**: Zugriff auf die fachlichen Bereiche (Pferde, Kontakte,
  Blutlinien-Zusammenführung), eingeschränkter Papierkorb
  (siehe [Papierkorb](Papierkorb)), kein Zugriff auf Benutzerverwaltung,
  System-/Mail-Einstellungen oder DSGVO-Verwaltung.

Wer tatsächlich Mitglied einer Gruppe wird, entscheidet ein Administrator je
Benutzer — die Editor-Gruppe existiert, ihre Mitgliedschaft entsteht aber
nicht von selbst. Zusätzlich lässt sich **je Gruppe** die
Zwei-Faktor-Pflicht einschalten.

## Benutzer anlegen (nur Admin)

Unter **Admin → Benutzer** können Administratoren neue Konten anlegen
(Benutzername, E-Mail, Passwort, Gruppenzugehörigkeit). Der neue Nutzer erhält automatisch
eine Willkommens-E-Mail mit den Zugangsdaten (sofern SMTP konfiguriert ist,
siehe [Administration](Administration#e-mail--smtp-einstellungen-adminmail-settings-nur-admin)) und muss
sein Passwort beim ersten Login ändern (`must_change_password`).

Bestimmte Benutzernamen sind aus Sicherheitsgründen gesperrt (z. B. `admin`,
`root`, `system`, `support`, `api`, `test`), um Verwechslungen mit
Systemkonten zu vermeiden.

**Die E-Mail-Adresse ist seit 0.9.0 keine Pflichtangabe mehr** — allerdings
nur für Konten **ohne** Bearbeitungs- oder Veröffentlichungsrechte (#348).
Gedacht ist das für Verbandsmitglieder mit reinem Einblick, Praktikanten oder
ein gemeinsames Konto der Geschäftsstelle; für die eine Adresse zu erfinden,
ist der schlechteste aller Wege — sie ist entweder falsch oder gehört jemand
anderem. Die Regel greift an zwei Stellen: Auch die **Rechtevergabe an eine
Gruppe** wird abgelehnt, wenn Mitglieder ohne Adresse darin sind, und nennt
sie beim Namen.

> **Konten ohne zweiten Faktor und ohne E-Mail-Adresse werden nach 180 Tagen
> automatisch deaktiviert** (#358) — nicht gelöscht. Vorgewarnt wird 14 Tage
> vorher im E-Mail-Digest an die Administratoren; der Betroffene hat
> definitionsgemäß keine Adresse und ist nicht erreichbar. Das **letzte aktive
> Admin-Konto** wird nie deaktiviert.

**„Gesperrt" ist nicht mehr dasselbe wie „gelöscht"** (#358). Bis 0.8 war
beides derselbe Zustand, und eine Sperre ließ sich weder begründen noch
gezielt aufheben. Jetzt ist die Deaktivierung ein eigener Zustand mit eigenem
Grund, geprüft an allen Türen — Login, Sitzung, die 2FA-Zwischenschritte, SSO,
API-Schlüssel sowie Digest- und Update-Empfänger.

Administratoren können außerdem die Zwei-Faktor-Anmeldung eines Benutzers
zurücksetzen („2FA Reset“ in der Benutzerliste) — z. B. wenn ein Nutzer den
Zugriff auf sein Gerät verloren hat. Zurückgesetzt werden **Authentikator-App
und Einmalcode per E-Mail**; der Nutzer muss danach beim nächsten Login neu
einrichten. Für Passkeys gilt der Hinweis im Abschnitt
[Wenn das Gerät weg ist](#wenn-das-gerät-weg-ist).

## Login-Ablauf

1. **Benutzername *oder* E-Mail-Adresse, dazu das Passwort** unter `/login`.
   Das Feld ist seit 0.9.0 mit „Benutzername oder E-Mail" beschriftet; beides
   führt zum selben Konto (#348).
2. Ist noch keine 2FA eingerichtet, wird der Nutzer **zwingend** zur
   2FA-Einrichtung weitergeleitet — ohne aktive 2FA ist kein produktiver
   Zugriff auf den Admin-Bereich möglich.
3. Ist ein zweiter Faktor aktiv, wird er abgefragt. Es gibt seit 0.9.0 **drei**
   (siehe unten): Passkey, Authentikator-App und Einmalcode per E-Mail. Auf der
   Abfrageseite lässt sich unter „Gerät nicht zur Hand?" auf einen anderen
   eingerichteten Faktor umschalten.
4. Bei fehlgeschlagenen Versuchen (Passwort **und** zweiter Faktor) greift ein
   Rate-Limit: nach 5 Fehlversuchen innerhalb von 15 Minuten wird die weitere
   Anmeldung für dieses Konto vorübergehend blockiert.

> **Für automatisierte Zugriffe:** Das Feld des Anmeldeformulars heißt seit
> 0.9.0 nicht mehr `email`, sondern `kennung`, und ist kein `type="email"`
> mehr. Wer das Formular per Skript oder Monitoring-Check bedient, muss den
> Feldnamen anpassen. Für Menschen ändert sich nur die Beschriftung.

Der Fehlversuchszähler hängt seitdem am **Konto**, nicht an der Schreibweise —
sonst hätte ein Angreifer zwei Töpfe zu je fünf Versuchen. Trifft eine Eingabe
wegen eines Bestandsnamens **zwei** Konten, wird sie abgelehnt statt geraten.

## Die drei zweiten Faktoren

Ein Konto kann alle drei eingerichtet haben. Sie unterscheiden sich in der
Stärke, und der Unterschied ist keine Geschmacksfrage:

| Faktor | Stärke |
|---|---|
| **Passkey** | am stärksten — der einzige, der gegen Phishing trägt |
| **Authentikator-App (TOTP)** | stark; der Code entsteht auf dem Gerät und geht nirgends über das Netz, lässt sich aber abtippen und damit auf eine nachgebaute Seite tragen |
| **Einmalcode per E-Mail** | am schwächsten — wer das Postfach hat, hat den Faktor |

Die Benutzerliste nennt das eingerichtete Verfahren beim Namen (App/Mailcode)
statt nur „Aktiv" — der Unterschied gehört dorthin, wo jemand die Konten
durchsieht.

## Passkeys (#353)

Ein **Passkey** ist ein in Gerät oder Sicherheitsschlüssel hinterlegter
Schlüssel, der mit Fingerabdruck, Gesicht, Geräte-PIN oder einem
Hardware-Token bestätigt wird (WebAuthn/FIDO2).

**Warum er den anderen vorgezogen wird:** Er ist **an die Adresse gebunden**
und lässt sich auf einer nachgebauten Seite gar nicht erst verwenden. Ein
abgetippter Code schon — wer auf eine täuschend echte Anmeldeseite
hereinfällt, gibt dort auch seinen TOTP- oder Mailcode ein. Der Passkey ist
damit der einzige der drei Faktoren, der gegen Phishing trägt.

**Er ersetzt das Passwort nicht.** In dieser Version ist er ausschließlich
zweiter Faktor: Erst Passwort, dann Passkey.

### Einrichten

Jeder angemeldete Benutzer richtet ihn selbst unter **`/profil`** ein,
Abschnitt **„Passkeys"**:

1. Eine **Bezeichnung** vergeben („damit Sie ihn später wiedererkennen", z. B.
   „Diensttelefon"). Ohne Angabe heißt er „Sicherheitsschlüssel".
2. **„Passkey hinzufügen"** — den Rest übernimmt der Browser („Bitte
   bestätigen Sie am Gerät …").

**Mehrere Passkeys je Konto sind ausdrücklich vorgesehen** — ein zweites Gerät
einzurichten ist der beste Schutz gegen den Verlust des ersten. Die Übersicht
im Profil zeigt je Passkey Bezeichnung, Einrichtungsdatum und letzte Benutzung
(„nie", solange er ungenutzt ist); **„Entziehen"** entfernt einen einzelnen.

**Der letzte verbleibende zweite Faktor lässt sich so nicht entfernen** — das
System verlangt, vorher einen weiteren Passkey oder die Authentikator-App
einzurichten.

### Was Betreiber wissen müssen

- **HTTPS ist Voraussetzung.** Über eine ungesicherte Verbindung erscheint statt
  des Knopfes der Hinweis, dass sich so kein Passkey einrichten lässt. Auch
  hinter einem Reverse Proxy funktioniert es, sofern
  [`TRUSTED_PROXIES`](Installation-und-Ersteinrichtung#betrieb-hinter-einem-reverse-proxy--load-balancer)
  gesetzt ist.
- **JavaScript ist Voraussetzung** — ohne bleibt ein entsprechender Hinweis
  stehen.
- **Es gibt nichts zu konfigurieren.** Keine Einstellung, kein Schalter: Liegt
  HTTPS an, ist die Funktion da.
- **Ein Passkey gilt nur für die Adresse, unter der er eingerichtet wurde.**
  Welche das ist, leitet die Anwendung aus der **Stamm-URL** ab (Admin →
  Systemeinstellungen). Ein Domainwechsel ist deshalb kein reiner Umzug:
  Vorher sicherstellen, dass jedes Konto einen zweiten Weg hinein hat.

### Wenn das Gerät weg ist

Der Reihe nach:

1. **Ein zweiter Passkey**, falls eingerichtet — deshalb die Empfehlung, zwei
   Geräte zu hinterlegen.
2. **Ein anderer Faktor** — Authentikator-App oder Einmalcode per E-Mail, über
   „Gerät nicht zur Hand?" auf der Anmeldeseite.
3. **Ein Backup-Code** (siehe unten).

> ⚠️ **Backup-Codes entstehen nicht von selbst.** Sie werden bei der
> Einrichtung der **Authentikator-App** ausgegeben und lassen sich im Profil
> neu erzeugen — ein Konto, das **ausschließlich** einen Passkey hat, besitzt
> also keine. Und die Schaltfläche „2FA Reset" in der Benutzerverwaltung
> setzt ausdrücklich **App und Mailcode** zurück. Planen Sie deshalb je Konto
> einen zweiten Weg ein: einen zweiten Passkey, die Authentikator-App oder
> hinterlegte Backup-Codes. Ein Konto, dessen einziger Faktor ein verlorener
> Passkey ist, kommt sonst nicht mehr hinein.

## Einmalcode per E-Mail (#354)

Als Wahlmöglichkeit neben der Authentikator-App: sechsstelliger Einmalcode,
**zehn Minuten gültig**, **fünf Versuche**, danach verbraucht. Neuanforderungen
sind gedrosselt (höchstens drei je Viertelstunde), damit sich die
Fünf-Fehlversuche-Sperre nicht durch schlichtes Nachfordern aushebeln lässt.

Einzurichten unter **`/profil`**, Abschnitt **„Einmalcode per E-Mail"**. Zum
Einschalten wird zuerst ein **Probecode** verschickt, der einmal richtig
eingegeben werden muss — eine falsch eingetragene Adresse sperrte das Konto
sonst in genau dem Moment aus, in dem der Faktor scharf wird.

Zwei Einschränkungen:

- Es muss eine **E-Mail-Adresse hinterlegt** sein.
- **Für Administratoren ist er gesperrt.** Ein Konto mit allen Rechten soll
  nicht an einem Postfach hängen. Wird ein Konto später Administrator, verlangt
  die Anmeldung zusätzlich die Authentikator-App.

Die Seite benennt die Schwäche selbst: Er schützt gut gegen gestohlene
Passwortlisten, kaum gegen einen übernommenen Mailzugang.

## Profilseite (`/profil`)

Seit 0.9.0 hat **jeder angemeldete Benutzer** eine eigene Profilseite. Vorher
konnte niemand sein eigenes Passwort ändern — es blieb der Umweg über
„Passwort vergessen" und eine E-Mail, und Konten ohne Adresse hatten diesen
Umweg nicht. Dort finden sich:

- **Passwort ändern.** Der Wechsel beendet **alle** Sitzungen des Kontos und
  widerruft alle API-Schlüssel.
- **Zweite Faktoren** verwalten (Passkeys, Authentikator-App, Mailcode).
- **Backup-Codes**: Restzahl und Neuerzeugung.
- **E-Mail-Adresse** hinterlegen oder ändern (mit Bestätigung).
- Verweis auf die eigenen **API-Schlüssel**.

## Authentikator-App einrichten (TOTP)

Die erzwungene Ersteinrichtung nach dem ersten Login führt auf die
Authentikator-App. Bei der Ersteinrichtung zeigt die App:

- einen **QR-Code** zum Scannen mit einer TOTP-Authenticator-App (z. B.
  Google Authenticator, Microsoft Authenticator, Authy, 1Password),
- alternativ den Secret-Key zum manuellen Eintragen,
- **10 Einmal-Backup-Codes**, die an einem sicheren Ort aufbewahrt werden
  müssen (z. B. Passwort-Manager, ausgedruckt im Safe) — sie werden **nur
  einmal angezeigt**.

Die Einrichtung muss durch Eingabe eines gültigen 6-stelligen Codes aus der
App **und** durch explizite Bestätigung, dass die Backup-Codes gespeichert
wurden, abgeschlossen werden.

## Backup-Codes nutzen

Ist die Authenticator-App nicht verfügbar (Gerät verloren, App gelöscht),
kann beim Login stattdessen ein **einzelner Backup-Code** eingegeben werden
(„Backup-Code stattdessen verwenden“). Jeder Code funktioniert nur **einmal**
und wird danach automatisch entfaltet/entwertet. Sind alle 10 Codes
verbraucht, muss ein Administrator die 2FA des Kontos zurücksetzen.

**Neu erzeugen lassen sich die Codes mit jedem eingerichteten zweiten
Faktor**, nicht mehr nur mit der Authentikator-App — ein Konto, dessen
einziger Faktor der Mailcode ist, käme sonst nie wieder an frische und wäre
nach dem letzten verbrauchten ausgesperrt, sobald einmal keine Mail ankommt.
Die Restzahl steht unter [`/profil`](#profilseite-profil).

## Passwort vergessen

Über „Passwort vergessen?“ auf der Login-Seite kann per E-Mail-Adresse ein
Reset-Link angefordert werden. Der Link ist **15 Minuten** gültig und
verfällt sofort nach Nutzung. Aus Sicherheitsgründen bleibt die 2FA dabei
weiterhin aktiv — ein zurückgesetztes Passwort allein reicht nicht für einen
Login. Voraussetzung: SMTP/E-Mail-Versand muss konfiguriert sein (siehe
[Administration](Administration#e-mail--smtp-einstellungen-adminmail-settings-nur-admin)).

## Automatischer Logout & Sitzungssicherheit

- Nach **2 Stunden Inaktivität** wird automatisch abgemeldet.
- Wird die Sitzung von einem anderen Gerät/Browser übernommen (erkannt über
  eine Abweichung im Browser-Fingerabdruck), wird sie sofort beendet und der
  Vorfall im Audit-Log vermerkt.
- Ein aktives Konto kann nur von **einem** Administrator gleichzeitig auf
  „muss Passwort ändern“ gesetzt werden; danach ist bis zur Änderung nur noch
  die Passwort-Änderungs-Seite erreichbar.

## API-Schlüssel

Im Bearbeitungsformular eines Benutzers sieht der Administrator alle für
dieses Konto ausgestellten API-Schlüssel (Bezeichnung, Anzeige-Präfix,
Ausstellungs- und letzter Nutzungszeitpunkt) und kann sie gesammelt
widerrufen (auditiert). Jede **Passwort-Änderung oder -Rücksetzung entzieht
automatisch auch allen zuvor ausgestellten API-Schlüsseln des Kontos die
Gültigkeit** — dieselbe Sicherheitskette, die bestehende Sitzungen beendet.

**Seit 0.9.0 haben API-Schlüssel ein Pflicht-Ablaufdatum** (#340), höchstens
zwei Jahre ab Ausstellung, serverseitig durchgesetzt. Die Frist verlängert
sich **nicht** durch Benutzung — sonst hielte gerade der vergessene, aber noch
laufende Schlüssel sich selbst am Leben. Läuft einer in weniger als 30 Tagen
ab, weisen die API-Antworten darauf hin; danach antwortet die API mit
demselben `401` wie auf einen unbekannten Schlüssel.

> ⚠️ **Beim Update auf 0.9.0 laufen alle Bestandsschlüssel ab**, ohne
> Übergangsfrist. Laufende Anbindungen brechen ab, bis unter `/api-keys` ein
> neuer Schlüssel ausgestellt und eingetragen ist — siehe
> [Upgrade von 0.8 auf 0.9](Upgrade-von-0.8-auf-0.9).
