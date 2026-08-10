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
