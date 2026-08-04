# Blutlinien-Zusammenführung (Match-Tool)

Erreichbar unter **Admin → Pferde → Zusammenführen** (`/admin/matches`).

## Hintergrund

Wird bei einem Pferd ein Elternteil (Vater/Mutter) nur als Name/UELN
eingetragen, weil der zugehörige Datensatz noch nicht existiert, entsteht ein
**Platzhalter**. Sobald der eigentliche Elternteil später als eigenes Pferd
angelegt wird, sollen beide Datensätze miteinander verknüpft werden, damit
der Stammbaum (Pedigree) durchgängig ist.

## Automatische Verknüpfung

Beim Anlegen oder Bearbeiten eines Pferdes prüft das System automatisch, ob
bestehende Platzhalter (Name **oder** Haupt-/Ausländische UELN) exakt auf das
neue/geänderte Pferd passen, und verknüpft sie **automatisch** — ohne
manuellen Zwischenschritt. Diese Aktionen erscheinen im Audit-Log unter
„Automatische Zusammenführung“.

## Manuelle Match-Vorschläge

Für alle Fälle, in denen keine exakte automatische Übereinstimmung gefunden
wurde, aber eine **wahrscheinliche** Übereinstimmung vorliegt (z. B. leicht
abweichende Schreibweise), zeigt die Match-Übersicht Vorschläge mit einer
Wahrscheinlichkeits-Bewertung (0–100 %) an, basierend auf:

- **UELN-Übereinstimmung** (stärkstes Signal)
- **Namensähnlichkeit** (Tippfehler-tolerant)
- **Plausibilität des Altersabstands** zwischen vermeintlichem Kind und
  Elternteil (unrealistische Altersabstände senken die Bewertung deutlich)
- **Übereinstimmende Deckstation**
- **Übereinstimmende Fellfarbe**

Zu jedem Vorschlag werden die Gründe angezeigt (z. B. „✓ Haupt-UELN
übereinstimmend“, „⚠️ Unmögliches Alter“). Ein Administrator/Editor
entscheidet pro Vorschlag, ob verknüpft werden soll — es wird **nichts
automatisch verknüpft**, wenn die Übereinstimmung nicht eindeutig war.

> **Hinweis:** Sind Name **und** UELN eines Platzhalters nahezu identisch zu
> einem existierenden Pferd, wird dieser Fall immer als Merge-Vorschlag
> angezeigt, auch wenn andere Kriterien (z. B. Altersabstand) nicht perfekt
> passen — um sicherzustellen, dass offensichtliche Duplikate nicht
> übersehen werden.

## Verknüpfung durchführen

Ein Klick auf einen Vorschlag verknüpft den Platzhalter dauerhaft mit dem
ausgewählten bestehenden Pferd (setzt die entsprechende `sire_id`/`dam_id`-
Fremdschlüsselreferenz, die Freitext-Platzhalterfelder werden geleert). Die
Aktion wird im Audit-Log protokolliert und ist über die normale
Pferde-Bearbeitung wieder änderbar, falls versehentlich falsch verknüpft
wurde.
