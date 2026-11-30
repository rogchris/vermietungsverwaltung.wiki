# Dokumentenverwaltung

Administratoren können unter **Dokumente** Dateien hochladen. Wähle eine Immobilie oder ein verfügbares Kaufobjekt und einen Dokumenttyp. Bei einer Immobilie ist höchstens eine zusätzliche Zuordnung zu Einheit, Mietvertrag oder Ausgabe möglich. Für Kaufobjekte entfällt diese Zusatzzuordnung.

| Eingabe | Unterstützt |
| --- | --- |
| Allgemeine Dokumente | PDF, JPEG und PNG bis 10 MiB |
| Objektfoto | JPEG und PNG bis 10 MiB |
| Abruf | Über geschützte Anwendungslinks mit gültiger faktorbestätigter Sitzung |

Dateityp und Signatur müssen übereinstimmen. In Produktion muss der Virenscanner verfügbar sein. Prüfe bei einer Ablehnung Format, Größe und fachliche Zuordnung. Wenn alle zulässigen Dateien abgelehnt werden, prüft der Betreiber die Scanner-Erreichbarkeit.

Für die Anlage einer Bankmappe wird ein Dokument zusätzlich einem konkreten Nachweis zugeordnet. Die Zuordnung ersetzt keine inhaltliche Prüfung.

## Weiterführende Seiten

- [Dateispeicherung und Schutz sensibler Dokumente](https://github.com/rogchris/vermietungsverwaltung/wiki/Privater-Dateispeicher)
- [Bankunterlagen und Bankmappe](https://github.com/rogchris/vermietungsverwaltung/wiki/Bankmappe)
- [Notfallhandbuch und Fehlerbehebung](https://github.com/rogchris/vermietungsverwaltung/wiki/Notfallhandbuch)

## Repository-Referenzen

- [src/modules/documents/service.ts](https://github.com/rogchris/vermietungsverwaltung/blob/main/src/modules/documents/service.ts)
- [src/modules/documents/inspection.ts](https://github.com/rogchris/vermietungsverwaltung/blob/main/src/modules/documents/inspection.ts)
- [docs/SECURITY.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/docs/SECURITY.md)
