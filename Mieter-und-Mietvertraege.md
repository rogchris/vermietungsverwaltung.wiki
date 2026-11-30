# Mieterverwaltung und Mietverträge

Erfasse unter **Mieter** die Vertragsparteien und lege den Vertrag aus der zugehörigen Einheit an. Ein Vertrag kann mehrere Parteien enthalten. Der erste Mietkonditionssatz gilt ab Vertragsbeginn. Beginn und Ende zählen zum Vertragszeitraum. Ohne Enddatum ist der Vertrag unbefristet.

Bei einer Mietänderung füge eine neue Kondition mit späterem Wirksamkeitsdatum hinzu. Das Datum muss innerhalb des Vertrags liegen. Vorhandene Forderungen behalten ihre gespeicherten Werte. Einheit, Vertragsparteien und Beginn sind nach dem Anlegen fest. Enddatum, Mietmodell, Fälligkeit und Kautionsvereinbarung lassen sich im vorgesehenen Rahmen ändern.

Überschneidende Verträge derselben Einheit werden abgewiesen. Index- und Staffelanpassungen lösen keine automatische Konditionsänderung aus. Ein archivierter Mieterkontakt kann unter den vorgesehenen Voraussetzungen nach ausdrücklicher Bestätigung anonymisiert werden. Prüfe vorher Aufbewahrung und verknüpfte Unterlagen.

## Weiterführende Seiten

- [Mietforderungen, Berechnung und Rundung](https://github.com/rogchris/vermietungsverwaltung/wiki/Mietforderungen)
- [Datenschutz, Audit und Sicherheitsrichtlinien](https://github.com/rogchris/vermietungsverwaltung/wiki/Datenschutz-und-Audit)

## Repository-Referenzen

- [src/modules/tenants/service.ts](https://github.com/rogchris/vermietungsverwaltung/blob/main/src/modules/tenants/service.ts)
- [src/modules/leases/service.ts](https://github.com/rogchris/vermietungsverwaltung/blob/main/src/modules/leases/service.ts)
- [docs/DATABASE.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/docs/DATABASE.md)
- [docs/SECURITY.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/docs/SECURITY.md)
