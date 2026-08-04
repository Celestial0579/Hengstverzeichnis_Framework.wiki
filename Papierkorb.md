# Papierkorb

Erreichbar unter **Admin → Papierkorb** (`/admin/trash`).

## Funktionsweise

Löschen von Pferden, Personen, Deckstationen oder Benutzern erfolgt niemals
sofort endgültig, sondern als **Soft-Delete**: Der Datensatz wird nur
markiert (verschwindet aus allen regulären Ansichten und dem öffentlichen
Katalog) und landet im Papierkorb. Von dort kann er entweder wiederhergestellt
oder endgültig gelöscht werden.

## Wiederherstellen

Jeder Eintrag im Papierkorb kann mit einem Klick wiederhergestellt werden —
alle Verknüpfungen (z. B. Zuordnung zu Pferden über `horse_persons`) bleiben
erhalten, da beim Soft-Delete keine Beziehungen entfernt werden.

## Endgültig löschen

- **Administratoren** können jederzeit einzelne Einträge endgültig löschen
  oder den kompletten Papierkorb leeren.
- **Editoren** dürfen einzelne Einträge nur endgültig löschen bzw. den
  Papierkorb nur leeren, wenn diese **seit mehr als 30 Tagen** im Papierkorb
  liegen — eine Aufbewahrungsfrist als Schutz vor versehentlichem
  Datenverlust durch nicht-administrative Nutzer.
- **Benutzerkonten** können nur von Administratoren wiederhergestellt oder
  endgültig gelöscht werden — unabhängig von der Aufbewahrungsfrist.

Endgültiges Löschen ist **nicht umkehrbar** und entfernt den Datenbank-Eintrag
dauerhaft (bei Pferden mit Foto bleibt die Bilddatei aktuell im
`uploads`-Ordner liegen und muss bei Bedarf manuell aufgeräumt werden).

Alle Papierkorb-Aktionen (Wiederherstellen, endgültiges Löschen, Leeren)
werden im [Audit-Log](Administration#audit-log-nur-admin) protokolliert.
