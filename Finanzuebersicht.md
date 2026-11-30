# Finanzübersicht und offene Forderungen

Wähle unter **Finanzen** Monat oder Jahr und bei Bedarf ein Objekt. Soll, Ist und offene Beträge beantworten unterschiedliche Fragen.

| Kennzahl | Auswertung |
| --- | --- |
| Gebuchte Sollmiete | Aktive gebuchte Forderungen des Berichtszeitraums |
| Eingänge und Ausgaben | Buchungen nach Eingangs- beziehungsweise Zahlungsdatum. Stornos wirken am Stornodatum als Gegenbuchung. |
| Offen | Bis zum Stichtag verbleibende Beträge einschließlich älterer Forderungen. Der Stichtag ist das frühere Datum aus Periodenende und heutigem Berliner Kalendertag. |
| Überfällig | Am Stichtag offene, bereits davor fällige Forderungen |
| Cashflow | Ist-Eingänge abzüglich Ist-Ausgaben im Zeitraum |
| Guthaben | Noch unverteilte Zahlungsbeträge aus der Zuordnungsansicht |

Eine Zahlung kann den Cashflow erhöhen, während eine Forderung offen bleibt. Das geschieht, wenn der Zahlungseingang noch keiner Forderung zugeordnet wurde. Ausgaben werden einem Objekt und optional einer Einheit zugeordnet. Belege lassen sich über die Dokumentenverwaltung verknüpfen.

```mermaid
flowchart LR
  A["Mietkonditionen"] --> B["Monatsforderungen"]
  C["Zahlungseingänge"] --> D["Zuordnungen"]
  B --> D
  B --> E["Soll und offene Beträge"]
  D --> E
  C --> F["Ist und Cashflow"]
  G["Ausgaben"] --> F
  E --> H["Dashboard, Finanzen und PDF"]
  F --> H
```

## Weiterführende Seiten

- [Mietforderungen, Berechnung und Rundung](https://github.com/rogchris/vermietungsverwaltung/wiki/Mietforderungen)
- [Zahlungserfassung und Zahlungszuordnung](https://github.com/rogchris/vermietungsverwaltung/wiki/Zahlungserfassung)
- [Korrekturen und Stornierungen](https://github.com/rogchris/vermietungsverwaltung/wiki/Korrekturen-und-Stornos)
- [Auswertungen und Berichte](https://github.com/rogchris/vermietungsverwaltung/wiki/Auswertungen-und-Berichte)

## Repository-Referenzen

- [docs/FINANCE.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/docs/FINANCE.md)
- [src/modules/finance/report.ts](https://github.com/rogchris/vermietungsverwaltung/blob/main/src/modules/finance/report.ts)
- [src/modules/dashboard/service.ts](https://github.com/rogchris/vermietungsverwaltung/blob/main/src/modules/dashboard/service.ts)
