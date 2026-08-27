# Deployment auf klassischem Managed Webhosting (z. B. Hetzner, Strato, IONOS)

Diese Seite richtet sich an Betreiber, die **keinen Root-/SSH-Zugriff und
kein Docker** zur Verfügung haben, sondern ein "normales" Webhosting-Paket
mit Kontrollpanel (Plesk, providereigenes Panel o. Ä.), FTP/SFTP-Zugang,
einer Datenbankverwaltung (häufig phpMyAdmin) und einer PHP-Versionsauswahl —
wie sie z. B. Hetzner Webhosting, Strato, IONOS und vergleichbare Anbieter
im deutschsprachigen Raum anbieten.

Die genaue Bezeichnung der Menüpunkte unterscheidet sich von Anbieter zu
Anbieter — die grundsätzlichen Schritte sind aber bei praktisch allen
Managed-Webhosting-Angeboten identisch. Für Docker-Deployment siehe stattdessen
[Installation und Ersteinrichtung](Installation-und-Ersteinrichtung).

## Voraussetzungen

Vor dem Start im Kontrollpanel des Hosters prüfen/einrichten:

- **PHP 8.5** (die vom Projekt geforderte Mindestversion) mit aktivierter
  **`pdo_mysql`-Erweiterung**. Die PHP-Version lässt sich bei praktisch allen
  Hostern pro Domain im Panel umstellen — `pdo_mysql` ist bei den meisten
  Standard-PHP-Profilen bereits aktiviert. **Bietet der Hoster PHP 8.5 noch
  nicht an, ist das Paket für diese Version nicht geeignet**; eine ältere
  Auswahl zu treffen und zu hoffen, ist der schlechteste Weg — die
  Anwendung wird ausschließlich gegen 8.5 gebaut und geprüft.
- Weitere Erweiterungen, je nach genutzter Funktion: `mbstring` (zwingend),
  `openssl` (verschlüsselte Einstellungen und SMTP-Versand), `curl`
  (Update-Prüfung, Kern-Update, Addon-Store), optional `gd` für
  [Vorschaubilder](Administration#vorschaubilder-für-pferdefotos) und `ftp`
  für FTPS als Backup-Ziel. Die vollständige Übersicht steht unter
  [Installation und Ersteinrichtung](Installation-und-Ersteinrichtung#voraussetzungen).
- Eine **MySQL-/MariaDB-Datenbank** samt eigenem Datenbank-Benutzer (im Panel
  anlegen, Zugangsdaten notieren — siehe Schritt 3). Das offizielle
  Docker-Compose des Projekts fährt MariaDB 11; getestet wird gegen MariaDB.
- **mod_rewrite** aktiv (bei Apache-basiertem Shared-Hosting in Deutschland
  praktisch immer Standard). `mod_headers` und `mod_expires` werden zusätzlich
  genutzt, sind aber nicht zwingend — fehlt eines, entfallen lediglich die
  darüber gesetzten Sicherheits-Header bzw. Caching-Regeln.
- Ein **FTP-/SFTP-Client** (z. B. FileZilla) oder der Datei-Manager im Panel.
- Die Domain/Subdomain ist bereits im Hosting-Account eingerichtet (DNS zeigt
  auf das Hosting-Paket).

## Schritt 1: Release herunterladen

Die aktuellste veröffentlichte Version von der
[Releases-Seite](https://github.com/Celestial0579/Hengstverzeichnis_Framework/releases)
als ZIP herunterladen (kein `git clone` nötig — die meisten Managed-Hoster
haben kein Git verfügbar).

## Schritt 2: Dateien hochladen & Document Root setzen

Das Framework erwartet, dass der Webserver auf den Ordner `public/`
zeigt, damit `src/`, `config/` und `database/` **nicht** öffentlich
erreichbar sind. Je nach Hoster gibt es zwei Wege:

**Variante A — Panel erlaubt ein Unterverzeichnis als Document Root
(empfohlen, z. B. bei Hetzner Webhosting, Plesk-basierten Panels, IONOS):**

1. Gesamtes Projekt in ein Verzeichnis außerhalb des Docroots hochladen,
   z. B. `/hengstverzeichnis-app/`.
2. Im Panel für die Domain/Subdomain als Document Root
   `/hengstverzeichnis-app/public` eintragen.

**Variante B — Panel erlaubt nur einen festen Docroot-Ordner (z. B.
`htdocs/`, `httpdocs/`, `htdocs/domainname/`):**

1. Das **gesamte Projekt** (inkl. der versteckten Datei `.htaccess` im
   Projekt-Root!) direkt in diesen Ordner hochladen.
2. Die mitgelieferte Root-`.htaccess` leitet alle Anfragen automatisch nach
   `public/` weiter und blockiert direkten Zugriff auf `src/`, `config/`,
   `database/`. **Wichtig:** Viele FTP-Clients/Downloads blenden Dateien, die
   mit einem Punkt beginnen, standardmäßig aus — sicherstellen, dass
   `.htaccess` (Projekt-Root) tatsächlich mit hochgeladen wurde
   („Versteckte Dateien anzeigen" im FTP-Client aktivieren).
3. Voraussetzung: `mod_rewrite` muss aktiv sein (siehe Voraussetzungen).

Variante A ist vorzuziehen, da dort `src/`, `config/`, `database/` erst gar
nicht im ausgelieferten Verzeichnisbaum liegen — Variante B verlässt sich
zusätzlich auf die korrekte Auswertung der `.htaccess`.

## Schritt 3: Schreibrechte setzen

Der PHP-Prozess braucht Schreibzugriff auf diese Ordner:

- `config/` — der Setup-Wizard legt hier `db_config.php` mit den
  Zugangsdaten ab.
- `storage/horses/` — die Pferdefotos. **Seit 0.8.0 liegen sie hier**,
  ausserhalb des Webroots, und nicht mehr unter `public/uploads/horses`.
- `storage/logs/` — das Fehlerprotokoll.
- `public/uploads/` — Logo und weitere hochgeladene Dateien.
- `plugins/` — nur nötig, wenn Addons über den Store installiert werden
  sollen; ohne Schreibrecht bleibt nur das manuelle Hochladen per FTP.

Bei den meisten Managed-Hostern läuft PHP bereits unter dem eigenen
Account-Benutzer (z. B. über PHP-FPM oder `suexec`), sodass die Standard-
Upload-Rechte (i. d. R. `755`/`750`) bereits ausreichen. Meldet der
Setup-Wizard, dass `config/db_config.php` nicht geschrieben werden kann, im
FTP-Client die Dateiattribute (`chmod`) von `config/` testweise auf `775`
setzen.

## Schritt 4: Datenbank anlegen

Im Kontrollpanel eine neue MySQL-/MariaDB-Datenbank sowie einen
Datenbank-Benutzer mit vollen Rechten auf diese Datenbank anlegen.
Datenbankname, Benutzername, Passwort und **Datenbank-Host** notieren —
Letzterer ist bei vielen Hostern **nicht** `localhost` oder `127.0.0.1`,
sondern ein vom Provider vorgegebener interner Hostname. Den korrekten Wert
findet man im Panel direkt bei den Zugangsdaten der neu angelegten
Datenbank bzw. in der Dokumentation des jeweiligen Hosters.

## Schritt 5: Setup-Wizard aufrufen

1. Die Domain im Browser aufrufen — ohne vorhandene Konfiguration leitet die
   App automatisch auf `/setup` weiter.
2. Datenbank-Zugangsdaten aus Schritt 4 eintragen (Host, Port, Datenbankname,
   Benutzer, Passwort), optional SSL/TLS zur Datenbank aktivieren, falls vom
   Hoster unterstützt/benötigt.
3. Verbandsnamen sowie Benutzername/E-Mail/Passwort für den ersten
   Admin-Account eingeben.
4. Nach dem Absenden wird die Datenbank automatisch angelegt (Schema-Import),
   das Schema importiert und der Admin-Account erstellt.

Details zum Ablauf und zur verpflichtenden 2FA-Einrichtung direkt danach
siehe [Installation und Ersteinrichtung](Installation-und-Ersteinrichtung#nach-der-ersteinrichtung-2fa-pflicht).

## Schritt 6: SSL/HTTPS aktivieren

Die meisten Managed-Hoster stellen kostenlose Let's-Encrypt-Zertifikate
per Klick im Panel bereit ("SSL/TLS", "Let's Encrypt" o. Ä.) — das sollte
vor oder direkt nach der Ersteinrichtung aktiviert werden. Über HTTPS nutzt
die Anwendung automatisch das strengere `__Host-`-Cookie-Präfix für die
Session (siehe [docs/security.md](https://github.com/Celestial0579/Hengstverzeichnis_Framework/blob/main/docs/security.md)) —
ein nachträglicher Wechsel von HTTP auf HTTPS ist unproblematisch, invalidiert
lediglich bestehende Sessions.

## Schritt 7: Vertrauenswürdige Reverse-Proxy-IPs (nur falls nötig)

Terminiert der Webserver des Hosters TLS **direkt** (der Normalfall bei den
meisten Managed-Webhosting-Paketen), ist dieser Schritt **nicht nötig** —
überspringen.

Setzt der Hoster dagegen intern einen eigenen Reverse Proxy, Load Balancer
oder ein CDN vor die eigentliche PHP-Ausführung (z. B. bei manchen
Cloud-/Skalierungs-Tarifen), sieht die Anwendung sonst nur die IP dieses
internen Proxys statt der echten Besucher-IP — das verfälscht Login-
Rate-Limiting und Audit-Log-Einträge, und Sessions bekommen fälschlich das
schwächere Cookie ohne `Secure`-Flag, obwohl der Besucher über HTTPS
zugreift. Da auf diesem Deployment-Weg keine zuverlässigen Umgebungsvariablen
zur Verfügung stehen (siehe oben), lässt sich der vom Hoster genutzte
interne Proxy/IP-Bereich stattdessen direkt im Admin-Bereich eintragen:
**Admin → Systemeinstellungen → „Vertrauenswürdige Reverse-Proxy-IPs"**
(kommagetrennte IPs/CIDR-Netze). Den korrekten Wert liefert der
Hoster-Support bzw. die Hoster-Dokumentation. **Ohne** vorgeschalteten
Reverse Proxy dieses Feld unbedingt leer lassen — siehe Warnhinweis direkt
im Formular.

## Cronjobs

Nicht erforderlich. Schema-Änderungen (neue Spalten/Tabellen bei Updates)
werden automatisch bei jedem ersten Verbindungsaufbau pro Request
nachgezogen — es ist **kein** manueller Cronjob für Migrationen nötig.

## E-Mail-Versand (Passwort-Reset, DSGVO-Benachrichtigungen)

Unter **Admin → E-Mail & SMTP Einstellungen** die SMTP-Zugangsdaten
hinterlegen. Das Framework verbietet unverschlüsselten SMTP-Versand
bewusst (`ssl`/`tls` ist Pflicht, siehe [docs/security.md](https://github.com/Celestial0579/Hengstverzeichnis_Framework/blob/main/docs/security.md)) —
manche Hoster stellen dafür einen eigenen SMTP-Relay bereit, der ggf.
zuverlässiger funktioniert als der Versand über einen externen
SMTP-Anbieter. Details und genaue Hostnamen/Ports beim jeweiligen Hoster
erfragen. Nach dem Speichern lässt sich der Versand über die
Testmail-Funktion direkt im Admin-Bereich prüfen.

## Backup

- **Datenbank:** Export über phpMyAdmin (oder das Datenbank-Tool im Panel)
  bzw. automatisierte Backups des Hosters, falls vorhanden.
- **`storage/horses/`:** enthält die **Pferdefotos**, regelmäßig per FTP
  sichern. **Seit 0.8.0 liegen sie hier** und nicht mehr in
  `public/uploads/horses` — wer noch nach der alten Anleitung sichert, hat
  keine Pferdefotos im Backup.
- **`public/uploads/`:** enthält das Logo und weitere hochgeladene Dateien.
- **`plugins/`:** der Code der installierten Addons. Ohne diesen Ordner zeigt
  die Datenbank nach einer Wiederherstellung aktivierte Addons an, deren
  Dateien fehlen.
- **`config/db_config.php`:** enthält Zugangsdaten und den `APP_KEY`.
  Getrennt vom übrigen Code, aber **niemals unverschlüsselt öffentlich**
  sichern. Ein Verlust des `APP_KEY` macht bereits verschlüsselt gespeicherte
  Werte (z. B. das SMTP-Passwort) unlesbar.

## Update auf eine neue Version

> ⚠️ **Beim Update per FTP sichern Sie selbst.** Das Pflicht-Backup, das die
> Anwendung sonst erzwingt, greift nur beim Update über **Admin → Updates**.
> Beim Hochladen per FTP läuft kein Update-Code der Anwendung — die
> Datenbank-Migration startet trotzdem, und zwar beim **ersten Seitenaufruf**
> nach dem Upload. Das Backup muss also vorher liegen.

1. **Sichern** — Datenbank, `storage/horses/`, `public/uploads/`, `plugins/`
   und `config/db_config.php` (siehe [Backup](#backup)).
2. Neues Release als ZIP herunterladen.
3. Per FTP hochladen und bestehende Dateien überschreiben — dabei
   **`config/db_config.php`**, **`public/uploads/`**, **`storage/horses/`**
   und **`plugins/`** aussparen bzw. nicht überschreiben: Sie enthalten lokale
   Zugangsdaten, hochgeladene Bilder und die installierten Addons.
4. Schema-Änderungen werden automatisch beim nächsten Seitenaufruf
   nachgezogen — kein manueller Migrationsschritt nötig. Rufen Sie diesen
   ersten Aufruf **selbst** auf, statt ihn einem Besucher zu überlassen.
5. **Nachkontrolle:** unter **Admin → Updates → „Unversehrtheit des
   Codebaums"** gegen die veröffentlichte Liste prüfen. Das ist der
   zuverlässigste Weg festzustellen, ob der Upload vollständig durchgelaufen
   ist (siehe [Updates & Addons](Updates-und-Addons#unversehrtheit-des-codebaums-prüfen)).

> ⚠️ **Ein FTP-Upload löscht nichts.** Dateien, die eine neue Version nicht
> mehr mitbringt, bleiben liegen — und in einem Fall gewinnen sie sogar gegen
> die neue Fassung: Beim Sprung auf 0.9.0 überschatten die alten
> Kern-Sprachdateien die neuen Sprach-Addons, und die Oberfläche zeigt
> stillschweigend die Übersetzungen der Vorversion. Die Integritätsprüfung
> listet solche Reste unter „zusätzliche Dateien" auf. Einzelheiten unter
> [Upgrade von 0.8 auf 0.9](Upgrade-von-0.8-auf-0.9).

## Troubleshooting

- **500 Internal Server Error direkt nach dem Upload:** Meist `mod_rewrite`
  nicht aktiv oder falscher Document Root (siehe Schritt 2) — im Zweifel
  beim Provider-Support nachfragen, ob `mod_rewrite`/`.htaccess`-Overrides
  für das gebuchte Paket aktiv sind.
- **Setup-Wizard-Loop / "Konfiguration konnte nicht gespeichert werden":**
  `config/` ist nicht beschreibbar, siehe Schritt 3.
- **Datenbankverbindung fehlgeschlagen:** den vom Hoster vorgegebenen
  Datenbank-Host prüfen (siehe Schritt 4) — `localhost`/`127.0.0.1` ist bei
  vielen Managed-Hostern **nicht** korrekt.
- **E-Mail-Versand schlägt fehl:** Viele Hoster blockieren ausgehenden
  SMTP-Versand über externe Anbieter/Ports; ggf. den hostereigenen
  SMTP-Relay verwenden (siehe oben) und die Testmail-Funktion im
  Admin-Bereich zur Diagnose nutzen.
