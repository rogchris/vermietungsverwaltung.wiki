# Korrekturen und Stornierungen

Korrigiere Fehlbuchungen über die vorgesehenen Aktionen. Stornos erhalten den ursprünglichen Betrag und dokumentieren Datum und Begründung.

| Ausgangslage | Vorgehen und Wirkung |
| --- | --- |
| Zahlung falsch | Zahlung stornieren. Aktive Zuordnungen werden gelöst. |
| Nur Zuordnung falsch | Zuordnung stornieren und den frei gewordenen Betrag korrekt zuordnen. |
| Forderungsbetrag falsch | Aktive Zuordnungen zuerst lösen. Die Korrektur storniert die alte Forderung und legt eine Ersatzrevision an. |
| Ausgabe falsch | Ausgabe stornieren. Der Storno wirkt in der Auswertung als Gegenbuchung. |

Prüfe anschließend den Zeitraum der Originalbuchung und des Stornos sowie den aktuellen offenen Betrag. Berichtsstichtage können dazu führen, dass eine Gegenbuchung in einem anderen Zeitraum erscheint.

## Weiterführende Seiten

- [Finanzübersicht und offene Forderungen](https://github.com/rogchris/vermietungsverwaltung/wiki/Finanzuebersicht)
- [Zahlungserfassung und Zahlungszuordnung](https://github.com/rogchris/vermietungsverwaltung/wiki/Zahlungserfassung)

## Repository-Referenzen

- [docs/FINANCE.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/docs/FINANCE.md)
- [src/modules/finance/service.ts](https://github.com/rogchris/vermietungsverwaltung/blob/main/src/modules/finance/service.ts)
- [src/modules/finance/report.ts](https://github.com/rogchris/vermietungsverwaltung/blob/main/src/modules/finance/report.ts)
