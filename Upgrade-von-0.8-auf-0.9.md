# Upgrade von 0.8 auf 0.9

Diese Seite begleitet den Sprung einer **bestehenden Installation** von der
0.8er- auf die 0.9er-Linie. Sie nennt, was vorher zu sichern ist, was die
Datenbank-Migration tut, welche Änderungen brechen — und woran Sie merken,
dass es geklappt hat.

> **Wer von 0.7 oder früher kommt**, geht durch dieselben Schritte, hat aber
> zusätzlich die Umstellung auf die [Kontaktliste](#die-kontaktliste-wer-von-07-oder-früher-kommt)
> vor sich. Lesen Sie in dem Fall auch diesen Abschnitt.

## 1. Vorher sichern — und zwar wirklich vorher

**Gesichert werden muss:**

- **Die Datenbank** — vollständiger Dump.
- **`storage/horses/`** — die Pferdefotos.
- **`public/uploads/`** — Logo und weitere hochgeladene Dateien.
- **`plugins/`** — der Code der installierten Addons.
- **`config/db_config.php`** bzw. die `.env` — Zugangsdaten und `APP_KEY`.

> ⚠️ **Das Pflicht-Backup greift nur auf einem der drei Update-Wege.**
> Wer über **Admin → Updates** aktualisiert, wird von der Anwendung zum Backup
> gezwungen: Ohne eingerichtetes Backup-Ziel bricht das Update ab, bevor eine
> einzige Datei angefasst wird. **Wer die Dateien per FTP hochlädt oder im
> Container ein neues Image zieht, umgeht diese Sicherung vollständig** — dort
> ist das Backup allein Ihre Sache, und es muss **vor dem ersten
> Seitenaufruf** nach dem Dateiwechsel liegen. Denn dieser erste Aufruf
> startet die Migration.

Die Reihenfolge beim regulären Update lautet: **Backup → Dateien ersetzen →
Wartungsmodus aus → der nächste Seitenaufruf zieht die Datenbank nach.** Die
Schema-Migration liegt also *außerhalb* des Wartungsfensters und *nach* dem
Backup.

## 2. Was die Migration tut

Die Datenbank trägt eine eigene Versionsnummer. Beim Sprung von 0.8.0 auf
0.9.0 steigt sie **von 12 auf 20** (wer noch auf `0.8.0-beta.1` steht,
kommt von 11). Sie läuft **automatisch beim ersten Datenbankzugriff nach dem
Dateiwechsel** — kein Cronjob, kein Knopf, kein manueller Schritt.

Was dabei passiert, der Reihe nach:

| Schritt | Was er tut |
|---|---|
| **13** | API-Schlüssel bekommen ein Pflicht-Ablaufdatum — **alle bestehenden laufen sofort ab** |
| **14** | Konten dürfen ohne E-Mail-Adresse bestehen; „gesperrt" wird ein eigener Zustand neben „gelöscht" |
| **15** | Vorbereitung für den Adresswechsel im Profil |
| **16** | Einmalcode per E-Mail als zweiter Faktor |
| **17** | Medientabelle für die Galerie; Übernahme der Daten aus dem Addon `galerie` |
| **18** | Neues Feld „Geburtsdatum-Genauigkeit" (tagesgenau/nur Jahr), Vorgabe **tagesgenau** — ein Bestand sieht danach aus wie vorher |
| **19** | Tabelle für Passkeys; eine ungenutzte Altspalte fällt weg (geprüft: nur wenn sie leer ist) |
| **20** | Zwei Indizes für die Filterlisten des öffentlichen Katalogs |

**Zusätzlich, unabhängig von der Versionsnummer:** Alle offenen
Passwort-Reset-Links werden verworfen. Wer gerade einen angefordert hat, muss
ihn nach dem Update neu anfordern.

Bis auf die API-Schlüssel und die weggefallene Altspalte ist die Migration
**ergänzend** — sie legt Tabellen, Spalten und Indizes an, ohne bestehende
Inhalte umzuschreiben.

### Wie lange das dauert

Auf üblichen Beständen: Sekunden. Die Schritte, die überhaupt eine große
Tabelle anfassen, sind das neue Feld an den Pferden und die beiden Indizes;
beides bleibt auch bei einigen zehntausend Datensätzen im Sekundenbereich.

Eine Ausnahme verdient Aufmerksamkeit: Die **Übernahme aus dem Addon
`galerie`** läuft Datei für Datei und Zeile für Zeile. Sie startet **nur,
wenn das Addon tatsächlich installiert war**. Wer es nie benutzt hat, merkt
von diesem Schritt nichts. Wer eine große Mediensammlung hat, sollte den
ersten Seitenaufruf nach dem Update bewusst selbst auslösen, statt ihn einem
Besucher zu überlassen.

## 3. Was bricht

### Alle Addons brauchen die Linie 0.9

Ein Addon mit der Obergrenze `"0.8"` ist auf diesem Kern **unsichtbar** —
nicht kaputt, sondern absichtlich abgeschaltet. Das ist die
Kompatibilitätsmechanik und kein Fehler. Spielen Sie den zur Kern-Version
passenden Addons-Release ein; beim Update über **Admin → Updates** zieht die
Anwendung die passenden Fassungen aus dem offiziellen Repo von selbst nach.

### Alle API-Schlüssel laufen ab

Ohne Übergangsfrist. Laufende Anbindungen brechen ab, bis unter `/api-keys`
ein neuer Schlüssel ausgestellt und beim jeweiligen Abnehmer eingetragen ist.
Das ist Absicht: Ein Schlüssel unbekannten Alters, der unbegrenzt weiterläuft,
ist genau der Zustand, den die neue Pflicht-Frist beendet.

**Planen Sie das ein**, wenn externe Systeme das Verzeichnis abfragen.

### Das Addon `galerie` verschwindet — die Bilder bleiben

Die Foto- und Video-Galerie ist **Kernbestandteil** geworden. Beim Update wird
das Addon deaktiviert und sein Verzeichnis gelöscht. Die Daten wandern vorher
in den Kern: Zeilen und Dateien werden übernommen, Einträge ohne vorhandene
Datei werden übersprungen — mit Meldung, nicht schweigend.

**Zu tun ist nichts.** Gepflegt werden die Medien danach direkt am Pferd
(siehe [Administration](Administration#fotos-und-videos-galerie)).

### Zehn Sprachen sind Addons geworden

Im Kern bleiben **Deutsch** und **Englisch**. `cs`, `da`, `fi`, `fr`, `it`,
`lb`, `nb`, `nl`, `pl` und `sv` liegen jetzt in je einem Addon
`sprache-<code>`.

**Wer eine dieser Sprachen benutzt, muss das passende Addon installieren** —
es gibt keine Migration, die das automatisch tut. Ohne das Addon fällt die
Oberfläche auf Deutsch zurück.

**Stumm passiert das nicht:** Der Sprachumschalter bietet keine Sprache mehr
an, die auf Deutsch zurückfiele, und der Adminbereich sagt es — auf dem
Dashboard und in den Systemeinstellungen, jeweils mit Namen der Sprache und
dem Slug des fehlenden Addons.

Installiert werden sie unter **Admin → Plugins → Addon-Store**
(`/admin/plugins/store`), danach aktivieren unter **Admin → Plugins verwalten**
(`/admin/plugins`).

> ⚠️ **Beim Update per FTP droht hier eine stille Falle.** Wenn Sie die neuen
> Dateien einfach über die alten kopieren, bleiben die **alten
> Kern-Sprachdateien** liegen — und sie gewinnen gegen das Sprach-Addon. Die
> Oberfläche zeigt dann die Übersetzungen von 0.8.0, während der Adminbereich
> die Sprache als korrekt installiert meldet. Das Update über **Admin →
> Updates** räumt diese Dateien selbst weg; beim FTP-Weg müssen Sie in `lang/`
> alles außer `de.php` und `en.php` **von Hand löschen**.

### Das Feld „Mitgliedsstatus beim Verband" ist raus

Der Kern zeigt es nicht mehr an, nimmt es nicht mehr entgegen und sucht nicht
mehr darin. Der Grund ist doppelt: Die Mitgliedschaft wird nicht mehr im
Verzeichnis geführt, und das Feld war Freitext ohne Vokabular — und trotzdem
bedingungslos öffentlich. „X ist kein Mitglied" ist eine Aussage über einen
Menschen.

Die Fähigkeit verschwindet nicht, sie wandert: Das Addon `mitgliedsstatus`
führt die Angabe mit fester Werteliste statt Freitext und mit einer Freigabe
**je Kontakt** (Vorgabe: nicht öffentlich).

> ⚠️ **Wer die Werte behalten will, installiert `mitgliedsstatus`, BEVOR er
> auf die Version *nach* der 0.9er-Linie hebt.** Die Spalte steht in 0.9.0
> **noch** in der Datenbank — genau dafür: damit die Übernahme ihre
> Eingangsgröße vorfindet. Sie fällt im darauffolgenden Release. In 0.9.0
> selbst ist also noch nichts verloren.

### Das Anmeldeformular hat ein anderes Feld

Angemeldet wird jetzt mit **Benutzername oder E-Mail-Adresse**. Das Feld heißt
nicht mehr `email`, sondern `kennung`. Für Menschen ändert sich nur die
Beschriftung — **wer das Formular automatisiert bedient** (eigene Skripte,
Monitoring-Checks), muss den Feldnamen anpassen.

### Für Betreiber mit eigenen Addons

Die alten Erweiterungspunkte `person.*` und `station.*` sind mit 0.9.0
**entfallen**; sie hießen seit 0.8 zusätzlich `contact.*`. Ebenso werden die
alten Feldnamen `person_id` und `breeding_station_id` am Pferdeformular nicht
mehr angenommen. Fremde Addons, die das noch nutzen, brauchen eine neue
Fassung.

## Die Kontaktliste (wer von 0.7 oder früher kommt)

Der Umbau kam mit **0.8.0** und trifft jeden, der diese Linie überspringt:
`persons` und `breeding_stations` sind zu **`contacts`** zusammengelegt. Was
ein Kontakt für ein bestimmtes Pferd *ist* — Züchter, Halter, Besitzer,
Deckstation —, steht seitdem an der Zuordnung, nicht mehr in der Wahl der
Tabelle.

Was Sie davon merken:

- **Die Verwaltung liegt unter `/admin/contacts`.** Die alten Adressen leiten
  dauerhaft dorthin um, ebenso die öffentlichen Seiten `/person?id=` und
  `/station?id=` auf `/kontakt?id=` — alte Links und Suchmaschinen-Treffer
  bleiben gültig.
- **Rechte wandern als Schnittmenge, nicht als Vereinigung.** Wer nur Personen
  *oder* nur Deckstationen sehen durfte, darf Kontakte **nicht** sehen. Die
  andere Richtung hätte Gruppen Zugriff auf personenbezogene Daten gegeben,
  den sie nie hatten. **Prüfen Sie die Gruppenrechte nach dem Update** — das
  betrifft auch die Sichtbarkeit für nicht angemeldete Besucher.
- **Namensgleiche Kontakte werden NICHT automatisch zusammengeführt.** Die
  Migration meldet solche Fälle und übergibt sie einem Menschen;
  Zusammenführen ist nicht umkehrbar. Bereinigen lässt sich das unter
  `/admin/contacts/merge`.
- **Die Datenschutz-Grenze ist strenger geworden.** Bis 0.7 schützte die
  Trennung der Tabellen selbst; jetzt ist der Schutz ein Feld je Datensatz.
  Deshalb gilt für **alle** Kontakte die strengere der beiden alten Regeln.
  Migrierte Deckstationen behalten allerdings ihren Bestandswert — eine
  Migration darf nichts wegnehmen, was vorher da war.
- **Die alten Tabellen bleiben unter neuem Namen liegen**
  (`persons_pre_contacts`, `breeding_stations_pre_contacts`). Sie sind der
  Rückweg. Bedenken Sie dabei: **Sie enthalten weiterhin personenbezogene
  Daten** und gehören in Ihre Löschkonzepte, auch wenn die Anwendung sie nicht
  mehr anfasst.

Ebenfalls aus 0.8.0 und leicht zu übersehen: **Die Pferdefotos sind aus dem
Webroot gewandert** (`public/uploads/horses` → `storage/horses`). Passen Sie
Ihre Backup-Skripte an. Im Docker-Betrieb bringt die `docker-compose.yml` dafür
ein neues Volume `horses_data` mit — fahren Sie nach dem Image-Wechsel einmal
`docker compose up -d` mit der **neuen** Datei, **bevor** die Migration läuft,
sonst landen die Fotos in einem Pfad ohne Volume.

## 4. Woran Sie merken, dass es geklappt hat

Nach dem Update der Reihe nach prüfen:

1. **Admin → Updates** zeigt als laufende Version **0.9.0**.
2. **Das Dashboard meldet keine fehlende Sprache.** Steht dort ein Hinweis,
   fehlt ein Sprach-Addon (siehe oben) — er nennt Sprache und Slug.
3. **Admin → Plugins verwalten**: Alle Addons, die Sie brauchen, sind sichtbar
   und aktiv. Fehlt eines, ist es die Kompatibilitätsgrenze — Addons-Release
   der Linie 0.9 einspielen.
4. **Admin → Updates → „Unversehrtheit des Codebaums"**, „Gegen veröffentlichte
   Liste prüfen": „Keine Abweichung". Das ist zugleich die beste Kontrolle, ob
   ein FTP-Upload vollständig durchgelaufen ist. Sehen Sie sich die Liste
   „zusätzlicher" Dateien an — dort stehen nach einem FTP-Update die
   Altbestände, die liegen geblieben sind.
5. **Ein Kontakt und ein Pferd** lassen sich öffnen, die Fotos werden
   angezeigt.
6. **Anmelden mit Benutzername** funktioniert.

Wer es genau wissen will, liest die Schema-Version direkt aus der Datenbank —
eine Anzeige dafür im Adminbereich gibt es nicht:

```sql
SELECT setting_value FROM settings WHERE setting_key = 'schema_version';
```

Der erwartete Wert ist **20**.

## 5. Wenn etwas nicht stimmt

> ⚠️ **Eine fehlgeschlagene Migration meldet sich nicht.** Bricht ein Schritt
> ab, bleibt die alte Schema-Version stehen und der Versuch wiederholt sich
> bei jedem Seitenaufruf — **ohne Fehlermeldung, ohne Eintrag im Audit-Log**.
> Nach außen sieht es aus, als wäre das Update nie passiert: Funktionen
> fehlen, die Oberfläche wirkt unverändert.

Bleibt die Schema-Version unter 20, holen Sie sich die Meldungen sichtbar auf
die Konsole — dieser Weg gibt aus, was die Migration tut und woran sie
scheitert:

```bash
php database/migrate.php
```

Dort erscheinen auch die Hinweise, die die Anwendung im Web-Betrieb nicht
anzeigt: doppeldeutige Anmeldekennungen, liegen gebliebene Bilddateien,
übersprungene Galerie-Einträge.

Kommen Sie nicht weiter, spielen Sie das Backup aus Schritt 1 zurück —
**Datenbank und Dateien gemeinsam**, denn beide gehören nach einem
Teil-Update nicht mehr zusammen.
