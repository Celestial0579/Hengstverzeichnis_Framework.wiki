# Installation und Ersteinrichtung

Diese Seite richtet sich an Betreiber, die eine eigene Instanz des
Hengstverzeichnis Framework aufsetzen möchten. Für alle technischen Details
zu Umgebungsvariablen siehe auch die [README.md](https://github.com/Celestial0579/Hengstverzeichnis_Framework#konfiguration)
im Repository — hier eine praxisorientierte Schritt-für-Schritt-Anleitung.

## Voraussetzungen

- Ein Server mit **Docker & Docker Compose** (empfohlen), *oder*
- Klassisches Webhosting mit **PHP 8.5**, der Erweiterung `pdo_mysql` und
  einer **MySQL-/MariaDB-Datenbank**

**PHP 8.5 ist die geforderte Mindestversion** (`composer.json`: `>=8.5`).
Das offizielle Docker-Image baut auf `php:8.5-apache`, die mitgelieferte
`docker-compose.yml` startet **MariaDB 11**.

Je nach genutzter Funktion kommen weitere PHP-Erweiterungen dazu. Auf
klassischem Webhosting lohnt der Blick ins Panel, bevor man anfängt:

| Erweiterung | wird gebraucht für |
|---|---|
| `pdo_mysql` | **zwingend** — die Datenbankverbindung |
| `mbstring` | **zwingend** — u. a. die Anmeldung und der CSV-Import |
| `openssl` | verschlüsselt gespeicherte Werte (z. B. das SMTP-Passwort) und der SMTP-Versand |
| `curl` | Update-Prüfung, Kern-Update, Addon-Store und Anmeldung über einen externen Anbieter |
| `gd` | nur für [Vorschaubilder](Administration#vorschaubilder-für-pferdefotos) — im offiziellen Docker-Image bewusst **nicht** enthalten |
| `ftp` | nur, wenn FTPS als Backup-Ziel genutzt wird |

Bei Apache müssen **`mod_rewrite`**, **`mod_headers`** und **`mod_expires`**
verfügbar sein; das Docker-Image schaltet alle drei selbst ein. `mod_rewrite`
ist zwingend (ohne es erreicht keine Anfrage die Anwendung), die beiden
anderen liefern Sicherheits-Header und Caching-Regeln und sind in der
`.htaccess` jeweils in einen `IfModule`-Block gefasst.

## Variante A: Installation mit Docker (empfohlen)

1. Repository auf den Server klonen bzw. Release herunterladen.
2. Start-Skript ausführen:
   ```bash
   ./docker-start.sh
   ```
   Das Skript legt beim ersten Aufruf automatisch eine `.env` aus
   `.env.example` an und generiert ein sicheres Datenbank-Passwort
   (`DB_PASS`/`DB_ROOT_PASS`) sowie den `APP_KEY` (wird für die
   Verschlüsselung sensibler Daten, z. B. SMTP-Passwort, benötigt). Baut und
   startet danach die Container. Ein erneuter Aufruf verwendet die
   bestehende `.env` weiter, statt sie zu überschreiben.
3. Im Browser aufrufen: `http://<server>:8080` (Port siehe `docker-compose.yml`).
   Ohne weitere Konfiguration führt der Setup-Wizard durch Verbandsname und
   ersten Admin-Account (Datenbankverbindung ist bereits fertig eingerichtet).
4. **Optional – vollautomatische Ersteinrichtung:** Werden zusätzlich
   `SITE_NAME`, `ADMIN_USERNAME`, `ADMIN_EMAIL` und `ADMIN_PASSWORD` in der
   `.env` gesetzt (vor dem ersten Start), wird beim ersten Aufruf automatisch
   die Datenbank eingerichtet und der erste Admin-Account angelegt — der
   Setup-Wizard entfällt dann komplett.

Nützliche Folgebefehle: `./docker-start.sh logs` (Logs des App-Containers),
`./docker-start.sh down` (Container stoppen).

<details>
<summary>Manuell, ohne Start-Skript</summary>

```bash
cp .env.example .env
```

Ein sicheres Datenbank-Passwort (`DB_PASS`) sowie einen `APP_KEY` setzen
(Generierung z. B. mit `php -r "echo bin2hex(random_bytes(32)) . PHP_EOL;"`),
dann Container starten:

```bash
docker compose up -d --build
```

</details>

## Variante B: Klassisches Webhosting (Setup-Wizard)

1. Dateien auf den Server hochladen. **Wichtig:** Das Docroot des Webservers
   muss auf den Ordner `public/` zeigen (nicht auf das Projekt-Root!), damit
   `src/`, `config/` und `database/` nicht öffentlich erreichbar sind.
2. Der Ordner `config/` muss für den Webserver-Prozess **beschreibbar** sein
   (der Wizard legt dort `db_config.php` mit den Zugangsdaten ab).
3. Die Domain aufrufen — ohne vorhandene Konfiguration leitet die App
   automatisch auf `/setup` weiter.
4. Im Formular Datenbank-Zugangsdaten eintragen (Host, Port, DB-Name,
   Benutzer, Passwort), optional SSL/TLS zur Datenbank aktivieren.
5. Verbandsnamen sowie Benutzername/E-Mail/Passwort für den ersten
   Admin-Account eingeben.
6. Nach dem Absenden wird die Datenbank automatisch angelegt, das Schema
   importiert und der Admin-Account erstellt.

Für Betreiber ohne Root-/SSH-Zugriff auf einem typischen
Managed-Webhosting-Paket (z. B. Hetzner Webhosting, Strato, IONOS) gibt es
eine ausführliche Schritt-für-Schritt-Anleitung inkl. Document-Root-Setup,
Datenbank-Anlage im Kontrollpanel und Troubleshooting:
[Deployment auf klassischem Managed Webhosting](Managed-Webhosting-Deployment).

## Nach der Ersteinrichtung: 2FA-Pflicht

Direkt nach der Einrichtung wird der erste Login mit dem neuen Admin-Konto
zur Einrichtung der **verpflichtenden Zwei-Faktor-Authentifizierung (2FA)**
weitergeleitet (siehe [Benutzerverwaltung, Login & 2FA](Benutzerverwaltung-Login-2FA)).
Erst danach ist das Konto vollständig nutzbar.

## Betrieb hinter einem Reverse Proxy / Load Balancer

Läuft die Anwendung hinter nginx, Traefik, Cloudflare oder einem weiteren
Docker-Container, muss `TRUSTED_PROXIES` gesetzt werden, damit die echte
Besucher-IP (für Audit-Log und Login-Rate-Limiting) sowie HTTPS korrekt
erkannt werden — per Umgebungsvariable:

```env
TRUSTED_PROXIES=172.16.0.0/12
```

**Ohne zuverlässige Umgebungsvariablen** (z. B. auf klassischem
Managed-Webhosting, siehe [Deployment auf klassischem Managed Webhosting](Managed-Webhosting-Deployment))
lässt sich derselbe Wert alternativ unter **Admin → Systemeinstellungen →
„Vertrauenswürdige Reverse-Proxy-IPs"** im Browser setzen.

Ohne diese Einstellung sieht die Anwendung nur die IP des Proxys — Details
und Sicherheitshintergrund siehe README, Abschnitt „Reverse Proxy &
Client-IP-Erkennung“.

## Backups

Für ein vollständiges Backup werden drei Dinge benötigt:

- **Die Datenbank** (enthält alle Pferde-, Kontakt-, Nutzer- und
  Einstellungsdaten) — regulärer `mysqldump`/`mariabackup` der konfigurierten
  Datenbank.
- **Die Pferdefotos** unter `storage/horses` (bei Docker das Volume
  `horses_data`).
- **Der Uploads-Ordner** (`public/uploads`, bei Docker das Volume
  `uploads_data`) — enthält das Logo und weitere hochgeladene Dateien.

> ⚠️ **Wer von einer Anleitung vor 0.8.0 kommt, sichert zu wenig.** Bis
> einschließlich 0.7 lagen die Pferdefotos in `public/uploads/horses`. Seit
> 0.8.0 liegen sie unter **`storage/horses`**, also außerhalb des Webroots —
> ein Backup, das nur `public/uploads` mitnimmt, enthält seitdem **kein
> einziges Pferdefoto mehr**, und das fällt erst beim Zurückspielen auf.

Wer zusätzlich über den Addon-Store installierte Addons behalten will, sichert
auch **`plugins/`** (bei Docker das Volume `plugins_data`) — die Datenbank
merkt sich, welche Addons aktiv sind, den Code dazu aber nicht.

Die eingebaute Sicherung unter **Admin → Backups** nimmt mit der Option
„Hochgeladene Dateien mitsichern" beide Bildverzeichnisse zusammen auf; im
Archiv liegen die Pferdefotos weiterhin unter `uploads/horses`, damit sich
ältere Sicherungen unverändert zurückspielen lassen.

`config/db_config.php` (bei klassischem Hosting) bzw. die `.env`-Datei (bei
Docker) enthalten Zugangsdaten und den `APP_KEY` und sollten getrennt vom
Code, aber **niemals unverschlüsselt öffentlich**, gesichert werden. Ein
Verlust des `APP_KEY` macht bereits verschlüsselt gespeicherte Werte (z. B.
das SMTP-Passwort) unlesbar — diese müssten danach neu eingerichtet werden.

## System-Reset

Im Admin-Bereich unter **Systemeinstellungen** existiert eine Funktion zum
vollständigen Zurücksetzen des Systems: Pferde, Kontakte,
Benutzer, Einstellungen und offene DSGVO-Anfragen werden gelöscht, das
**Audit-Log bleibt erhalten**. Zur Bestätigung muss das Wort `RESET` in ein
Textfeld eingegeben werden. Anschließend wird die Datenbank-Konfigurationsdatei
entfernt und die App startet wieder im Setup-Modus. Dies ist **destruktiv und
nicht umkehrbar** — nur zur Vorbereitung einer Neueinrichtung nutzen, z. B.
beim Wechsel von einer Test- zu einer Produktivinstanz.
