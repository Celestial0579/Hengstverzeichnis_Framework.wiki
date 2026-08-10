# Benutzerverwaltung, Login & Zwei-Faktor-Authentifizierung (2FA)

## Rollen

Es gibt zwei Rollen für Admin-Bereich-Konten:

- **Admin**: voller Zugriff, inkl. Benutzerverwaltung, System-/Mail-Einstellungen,
  DSGVO-Verwaltung, System-Reset, uneingeschränkter Papierkorb-Zugriff.
- **Editor**: Zugriff auf die fachlichen Bereiche (Pferde, Personen,
  Deckstationen, Blutlinien-Zusammenführung), eingeschränkter Papierkorb
  (siehe [Papierkorb](Papierkorb)), kein Zugriff auf Benutzerverwaltung,
  System-/Mail-Einstellungen oder DSGVO-Verwaltung.

## Benutzer anlegen (nur Admin)

Unter **Admin → Benutzer** können Administratoren neue Konten anlegen
(Benutzername, E-Mail, Passwort, Rolle). Der neue Nutzer erhält automatisch
eine Willkommens-E-Mail mit den Zugangsdaten (sofern SMTP konfiguriert ist,
siehe [Administration](Administration#e-mail--smtp-einstellungen)) und muss
sein Passwort beim ersten Login ändern (`must_change_password`).

Bestimmte Benutzernamen sind aus Sicherheitsgründen gesperrt (z. B. `admin`,
`root`, `system`, `support`, `api`, `test`), um Verwechslungen mit
Systemkonten zu vermeiden.

Administratoren können außerdem die 2FA eines Benutzers zurücksetzen
(„2FA zurücksetzen“ in der Benutzerliste) — z. B. wenn ein Nutzer den Zugriff
auf sein Authenticator-Gerät verloren hat. Der Nutzer muss danach beim
nächsten Login die 2FA neu einrichten.

## Login-Ablauf

1. **E-Mail + Passwort** unter `/login`.
2. Ist noch keine 2FA eingerichtet, wird der Nutzer **zwingend** zur
   2FA-Einrichtung weitergeleitet — ohne aktive 2FA ist kein produktiver
   Zugriff auf den Admin-Bereich möglich.
3. Ist 2FA bereits aktiv, wird ein 6-stelliger Code aus der Authenticator-App
   abgefragt (`/login/2fa`).
4. Bei fehlgeschlagenen Versuchen (Passwort **und** 2FA-Code) greift ein
   Rate-Limit: nach 5 Fehlversuchen innerhalb von 15 Minuten wird die weitere
   Anmeldung für dieses Konto vorübergehend blockiert.

## 2FA einrichten

Bei der Ersteinrichtung zeigt die App:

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

## Passwort vergessen

Über „Passwort vergessen?“ auf der Login-Seite kann per E-Mail-Adresse ein
Reset-Link angefordert werden. Der Link ist **15 Minuten** gültig und
verfällt sofort nach Nutzung. Aus Sicherheitsgründen bleibt die 2FA dabei
weiterhin aktiv — ein zurückgesetztes Passwort allein reicht nicht für einen
Login. Voraussetzung: SMTP/E-Mail-Versand muss konfiguriert sein (siehe
[Administration](Administration#e-mail--smtp-einstellungen)).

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
