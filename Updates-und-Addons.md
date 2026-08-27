# Updates & Addons

Seit Framework 0.4.0 verwaltet die Update-Seite (**Admin → Updates**,
`/admin/updates`) Kern **und** Addons gemeinsam — damit Kern und Addons nicht
auseinanderlaufen (Version-Drift).

## Kern-Updates

- **Prüfen**: „Auf Updates prüfen" fragt die offiziellen Releases ab
  (Kanal „Stabil" oder „Beta" — Beta bezieht Vorabversionen ein, ein
  Downgrade findet nie statt).
- **Einspielen** (klassische Installation): „Jetzt aktualisieren" führt
  zuerst ein **Pflicht-Backup** aus (Abbruch bei Fehler), lädt dann das
  offizielle Release-Archiv und wendet es an. Konfiguration, Uploads und
  Addons bleiben unangetastet; Datenbank-Migrationen laufen automatisch beim
  nächsten Seitenaufruf.
- **Container-Betrieb**: Die Seite zeigt an, *dass* ein Update vorliegt;
  aktualisiert wird über ein neues Image (`docker compose pull && docker
  compose up -d` oder Watchtower).

## Addon-Übersicht auf der Update-Seite

Unter dem Kern-Status listet die Seite jedes installierte Addon:

| Spalte | Bedeutung |
|---|---|
| installiert | Version laut `plugin.json` des installierten Addons |
| verfügbar | Version im offiziellen Addon-Repo (aus dem Store-Katalog) |
| kompatibel? | Passt das Addon zur laufenden Kern-Version — und, wenn ein Kern-Update ansteht, zur **Ziel**version? |

**Warnung vor dem Kern-Update:** Würde das Update aktive Addons
deaktivieren (weil deren höchste unterstützte Kern-Linie überschritten
würde), steht das **vor** dem Update-Knopf — mit Addon und Begründung.
Das Admin-Dashboard zählt offene Addon-Updates an der Update-Kachel.

## Addon-Updates

- **Automatisch beim Kern-Update**: Addons aus dem offiziellen Repo werden
  nach dem Kern auf den zur neuen Kern-Linie passenden Release-Stand
  mitgezogen (Reihenfolge Backup → Kern → Addons). Fehler einzelner Addons
  brechen das Kern-Update nicht ab und stehen im Audit-Log.
- **Einzeln von der Update-Seite**: Addons mit offenem Update haben einen
  „Aktualisieren"-Knopf (innerhalb der laufenden Kern-Linie).
- **Fremd-Repos bleiben manuell** über den Addon-Store — automatisches
  Einspielen ungeprüften Fremdcodes ist bewusst ausgeschlossen.
- Die Aktivierungs-/Freigabelogik ist unverändert: Ein reguläres Update mit
  neuer Versionsnummer wird automatisch übernommen; veränderter Code ohne
  Versionswechsel verlangt eine erneute Freigabe unter **Admin → Plugins
  verwalten**.

## Woher die Addons kommen: Releases statt Zwischenstände

Das offizielle Addon-Repo wird in benannten Ständen released (`vX.Y.z`,
passend zur Framework-Linie `X.Y`). Store und Autoupdate laden den besten
Release zur laufenden Linie — Zwischenstände des Entwicklungszweigs landen
nicht mehr auf Produktivinstanzen.

## Kompatibilitätsgrenzen im Addon-Manifest

Jedes Addon erklärt, mit welchen Kern-Versionen es läuft:

- `core_compatibility` — Untergrenze (z. B. `">=0.4.0"`).
- `core_supported_max` — **Pflicht**-Obergrenze als höchste unterstützte
  Kern-Linie (z. B. `"0.4"`). Fehlt die Angabe, verweigert das Framework
  Installation und Laden; ein neuerer Kern als angegeben gilt als
  inkompatibel (sichtbar mit Begründung unter Admin → Plugins verwalten).

Für Addon-Entwickler: Details in `docs/plugin-development.md` im
Framework-Repo und `docs/releasing.md` im Addons-Repo.

## Wem welcher Teil des Verzeichnisbaums gehört

Seit 0.9.0 ist ausdrücklich festgelegt, wem welcher Ordner gehört. Für
Betreiber ist das die Antwort auf die Frage, was ein Update anfasst und wohin
eigene Dateien gehören. Es gibt drei Arten:

| Art | Was das ist | Was ein Update damit tut |
|---|---|---|
| **KERN** | Alles, was aus dem Release kommt: `src/`, `vendor/`, `lang/`, `database/`, `docs/`, `public/`, `config/` sowie die Dateien im Wurzelverzeichnis (`.htaccess`, `composer.json`, `README.md` …) | wird **ersetzt** |
| **BETREIBER** | `config/db_config.php`, `public/uploads/`, `storage/horses/`, `plugins/`, `.env` | bleibt **unangetastet** |
| **LAUFZEIT** | `storage/`, `var/` — Protokolle und Ablagen, die im Betrieb entstehen | bleibt unangetastet, wird nie aufgeräumt |

Es gewinnt immer die genauere Angabe: `public/` ist KERN, `public/uploads/`
darin gehört dem Betreiber; `config/` ist KERN, `config/db_config.php` darin
dem Betreiber.

**Wohin eigene Dateien gehören**: Bilder nach `public/uploads/`, Pferdefotos
nach `storage/horses/`, eigene oder fremde Addons nach `plugins/`,
Zugangsdaten und lokale Einstellungen in `config/db_config.php` bzw. `.env`.

> ⚠️ **Nichts Eigenes in KERN-Verzeichnisse legen.** Wer `config/config.php`,
> die `.htaccess` oder eine Datei in `lang/` von Hand anpasst, bekommt sie
> beim nächsten Update **überschrieben**. Für eigene Konfiguration ist
> `config/db_config.php` bzw. `.env` da.

### Ein Update räumt auf — aber nur mit Beweis

Bis 0.8 ließ ein Update abgelöste Dateien einfach liegen. Das hatte eine
unangenehme Folge: Nach dem Sprung auf 0.9.0 blieben die alten
Kern-Sprachdateien stehen und **gewannen gegen die neuen Sprach-Addons** —
zehn Sprachen fielen dadurch auf den Stand von 0.8.0 zurück, während der
Adminbereich sie als korrekt installiert meldete.

Seit 0.9.0 räumt ein Update in KERN-Verzeichnissen auf. Entfernt wird eine
vorgefundene Datei aber **nur mit Beweis**: Ihre Prüfsumme muss in einer vom
Release mitgelieferten Liste abgelöster Dateien stehen — dann ist gezeigt, dass
sie von uns stammt und niemand sie verändert hat. Eine eigene Übersetzung oder
eine `config.php.bak` bleiben damit unangetastet. **Was sich nicht beweisen
lässt, wird gemeldet statt still gelöscht** (im Audit-Log unter „Update:
unklare Dateien in Kern-Verzeichnissen"). Verzeichnisse haben keine Prüfsumme;
ein leeres Verzeichnis verschwindet nur, wenn derselbe Abgleich es geleert hat.

## Unversehrtheit des Codebaums prüfen

**Admin → Updates**, Abschnitt **„Unversehrtheit des Codebaums"**
(`/admin/updates#integritaet`). Die Seite vergleicht die ausgelieferten
Programmdateien mit dem Sollzustand der laufenden Version.

**Geprüft werden nur die Programmdateien (KERN).** Eigene Daten — hochgeladene
Bilder, Einstellungen, installierte Addons — werden dabei weder angefasst noch
geprüft; sie gehören dem Betreiber, nicht dem Release.

### Zwei Prüfquellen, und der Unterschied ist wesentlich

- **„Gegen mitgelieferte Liste prüfen"** — die Liste liegt im selben
  Verzeichnisbaum wie die geprüften Dateien. Sie findet **kaputte Uploads und
  halb eingespielte Updates**, aber niemanden, der Datei *und* Liste ändern
  kann. Braucht kein Internet.
- **„Gegen veröffentlichte Liste prüfen"** — die Liste wird beim Projekt
  abgeholt und liegt damit außerhalb der Reichweite von jemandem, der nur
  Zugriff auf diesen Webspace hat. Findet zusätzlich **absichtliche
  Manipulation**. Braucht eine Internetverbindung.

Das Ergebnis nennt immer, gegen welche der beiden geprüft wurde. Ist die
veröffentlichte Liste nicht erreichbar, wird **nicht** stillschweigend auf die
mitgelieferte ausgewichen — es steht dann „Nicht geprüft", und das ist
ausdrücklich etwas anderes als „geprüft und heil".

### Was ein Fund bedeutet

| Befund | Bedeutung |
|---|---|
| **geändert** | Die Datei ist da, weicht aber vom Release ab |
| **fehlt** | Die Datei gehört zum Release und ist nicht da |
| **zusätzlich** | Eine Datei liegt in einem Programmverzeichnis, gehört aber nicht zum Release |

**„Zusätzlich" gilt nicht als Schaden** und wird nur genannt, nie entfernt —
es kann etwas sein, das der Betreiber selbst dort abgelegt hat. Achtung
allerdings: Diese Dateien beeinflussen das Gesamturteil nicht. Eine
Installation kann also **„Keine Abweichung"** melden und darunter trotzdem
eine Liste zusätzlicher Dateien zeigen. Was Sie nicht selbst dort abgelegt
haben, gehört angesehen.

**Die Prüfung wirkt erst ab 0.9.0.** Ältere Stände bringen keine Liste mit; für
sie meldet die Seite, dass sich der Codebaum an nichts messen lässt.

Sie läuft **nur auf Klick** — es gibt keinen nächtlichen Lauf, keine
Dashboard-Kachel und keine Benachrichtigung per E-Mail. Jeder Lauf steht im
Audit-Log.

### Selbstreparatur

Zu jedem Fund lässt sich **„Ausgewählte aus dem Release wiederherstellen"**
auslösen.

**Was sie tut:** Sie lädt das offizielle Release **der laufenden Version**
(kein Upgrade), prüft dessen Prüfsumme, hasht danach **jede einzelne Datei**
noch einmal gegen die Sollliste und kopiert erst dann. Vorher wird eine
Sicherungskopie angelegt; schlägt etwas fehl, wird der Stand von vorher
wiederhergestellt. Sollwert ist dabei **immer die veröffentlichte Liste** —
ohne Internetverbindung repariert sie nicht.

**Was sie nicht tut:**

- Sie fasst **keine Betreiber- und Laufzeitdaten** an — nicht `config/db_config.php`,
  nicht `public/uploads/`, nicht `storage/horses/`, nicht `plugins/`, nicht `.env`.
- Sie **löscht nichts**. „Zusätzliche" Dateien bleiben liegen; sie kennt nur
  Kopieren.
- Sie repariert **die Datenbank nicht**. Schema-Änderungen laufen einen ganz
  anderen Weg (siehe [Upgrade von 0.8 auf 0.9](Upgrade-von-0.8-auf-0.9)).
- Sie erzwingt **kein Backup** und schaltet **keinen Wartungsmodus** — anders
  als das reguläre Update.

Auch beim Reparieren gilt der doppelte Filter: Wiederhergestellt wird nur, was
in der veröffentlichten Liste steht **und** ein Kern-Pfad ist. Alles andere
wird übersprungen und ausdrücklich genannt.

> **Im Container prüfen, nicht reparieren.** Im offiziellen Docker-Image gehört
> der Code `root`, der Webprozess darf ihn nicht überschreiben — die Prüfung
> funktioniert vollständig, die Reparatur scheitert am Schreibrecht und rollt
> zurück. Das ist kein Fehler, sondern der Zweck dieser Aufteilung. Weicht im
> Container etwas ab, ist die Antwort ein neues Image
> (`docker compose pull && docker compose up -d`), nicht der Reparaturknopf.
