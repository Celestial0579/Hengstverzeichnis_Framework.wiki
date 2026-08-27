# Papierkorb

Erreichbar unter **Admin → Papierkorb** (`/admin/trash`).

## Funktionsweise

Löschen von Pferden, [Kontakten](Administration#kontakte-verwalten-admincontacts)
oder Benutzern erfolgt niemals sofort endgültig, sondern als **Soft-Delete**:
Der Datensatz wird nur markiert (verschwindet aus allen regulären Ansichten und
dem öffentlichen Katalog) und landet im Papierkorb. Von dort kann er entweder
wiederhergestellt oder endgültig gelöscht werden.

> Seit der Zusammenlegung auf die Kontaktliste (0.8.0) gibt es hier **drei**
> Arten statt vier: Personen und Deckstationen sind gemeinsam „Kontakte".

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
dauerhaft. Bei Pferden mit Fotos bleiben die Bilddateien dabei unter
`storage/horses` liegen und müssen bei Bedarf von Hand aufgeräumt werden.
(Wird dagegen ein **einzelnes Medium** im Bearbeitungsformular des Pferdes
gelöscht, verschwindet die Datei samt etwaiger Vorschaubilder mit.)

Alle Papierkorb-Aktionen (Wiederherstellen, endgültiges Löschen, Leeren)
werden im [Audit-Log](Administration#audit-log-adminlogs-nur-admin) protokolliert.
