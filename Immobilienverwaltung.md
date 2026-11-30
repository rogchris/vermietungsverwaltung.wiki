# Immobilienverwaltung und Wohneinheiten

Lege unter **Immobilien** ein Objekt mit Bezeichnung, Anschrift und Typ an. Flächen, Baujahr und Kaufdaten lassen sich entsprechend der Eingabemaske ergänzen. Einheiten werden aus dem Objekt heraus angelegt und erhalten eine Bezeichnung, Nutzungsart, einen Grundstatus und bei Bedarf weitere Merkmale.

1. Öffne das Objekt und wähle die Aktion zum Anlegen einer Einheit.
2. Öffne die neue Einheit, um ihren Status und die Vertragshistorie zu prüfen.
3. Beginne die Vertragserfassung aus der Einheit. Dafür müssen die Vertragsparteien bereits vorhanden sein.

Laufende oder zukünftige Verträge blockieren die Archivierung zugehöriger Objekte und Einheiten. Archivierung erhält vorhandene fachliche Referenzen. Bei Reaktivierung einer Einheit wird ihr Grundstatus auf **Leerstehend** gesetzt. Die sichtbare Vermietung berücksichtigt den laufenden Vertrag.

## Weiterführende Seiten

- [Mieterverwaltung und Mietverträge](https://github.com/rogchris/vermietungsverwaltung/wiki/Mieter-und-Mietvertraege)
- [Dashboard](https://github.com/rogchris/vermietungsverwaltung/wiki/Dashboard)

## Repository-Referenzen

- [src/modules/properties/service.ts](https://github.com/rogchris/vermietungsverwaltung/blob/main/src/modules/properties/service.ts)
- [src/modules/rental-units/service.ts](https://github.com/rogchris/vermietungsverwaltung/blob/main/src/modules/rental-units/service.ts)
- [docs/DATABASE.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/docs/DATABASE.md)
