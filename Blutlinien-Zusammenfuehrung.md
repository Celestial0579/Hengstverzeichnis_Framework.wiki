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

## Eine Entscheidung je Paar

Bis 0.7 ließ sich ein Vorschlag nur **annehmen** — die Aussage „das sind zwei
verschiedene Pferde" wurde nirgends gespeichert. Also erschien dasselbe Paar
bei jedem Aufruf wieder, und der E-Mail-Digest zählte es dauerhaft als offen;
wer einmal geprüft und verworfen hatte, prüfte beim nächsten Mal erneut.

Seit 0.8.0 trägt jedes Paar eine dauerhafte Entscheidung — **zusammengeführt**,
**verschieden** oder **unklar** — mit Urheber, Zeitpunkt und optionalem Beleg.
„Verschieden" blendet das Paar dauerhaft aus und ist **widerrufbar**: Eine
falsch gesetzte Trennung darf nicht endgültig sein. Ein solches Etikett ändert
nichts am Bestand; das Zusammenführen selbst bleibt eine Einbahnstraße mit
Vorschau.

## Dubletten bei Kontakten

Ebenfalls seit 0.8.0 gibt es die Vorschlagssuche **für Kontakte** — für
Personen gab es sie nie und für Deckstationen erst recht nicht. Der Anlass war
handfest: Bei einer Datenbereinigung enthielten 41 Deckstationen acht
Dubletten, die von Hand gefunden werden mussten, weil es im Produkt keine
Stelle gab, die sie zeigt.

Bewertet wird über Namensähnlichkeit, gestützt durch Ort, PLZ und Land.
Zusammengeführt wird unter **`/admin/contacts/merge`**.

- **Platzhalter nehmen bewusst nicht teil.** Einträge wie „Nichtmitglied NO"
  unterscheiden sich nur im Länderkürzel; jede Ähnlichkeitsmetrik hielte sie
  für denselben Kontakt. Wie viele Platzhalter übersprungen wurden, steht auf
  der Seite.
- **Das Ergebnis wird benannt**, nicht nur bestätigt: umgehängte Zuordnungen,
  verworfene Doppel, ergänzte Felder. Ab drei ergänzten Feldern weist die
  Seite ausdrücklich darauf hin, dass die Paarrichtung wahrscheinlich verdreht
  war — wer Quelle und Ziel vertauscht, verliert zwar keine Daten, der
  überlebende Datensatz trägt dann aber den falschen Namen.

> **Für Umsteiger von 0.7:** Die Migration auf die Kontaktliste führt
> namensgleiche Einträge **nicht** automatisch zusammen — sie meldet sie und
> überlässt die Entscheidung einem Menschen. Diese Seite ist der Ort, an dem
> sie abgearbeitet werden. Siehe
> [Upgrade von 0.8 auf 0.9](Upgrade-von-0.8-auf-0.9#die-kontaktliste-wer-von-07-oder-früher-kommt).
