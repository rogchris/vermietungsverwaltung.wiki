# Mietforderungen, Berechnung und Rundung

Forderungen entstehen für einen Mietvertrag und einen Kalendermonat. Der Worker stößt die Erzeugung für den laufenden Monat an. Unter **Finanzen** lassen sich auch andere Monate gezielt erzeugen. Ein wiederholter Lauf erzeugt keine zweite Ursprungsforderung für dieselbe fachliche Kombination.

- Fälligkeit ist der vereinbarte Kalendertag, höchstens der letzte Tag eines kurzen Monats. Bei einem späteren Einzug gilt das Einzugsdatum.
- Für Teilmonate und Konditionswechsel zählen belegte Kalendertage. Pro Bestandteil werden Beträge nach Tagen gewichtet und durch die Tage des Monats geteilt.
- Kaltmiete, Betrieb und Heizung werden jeweils einmal kaufmännisch auf Cent gerundet. Die Summe der gerundeten Teile ergibt die Gesamtforderung. Gerechnet wird mit Decimal und HALF_UP.
- Die gebuchten Beträge und die Fälligkeit bleiben gespeichert. Spätere Änderungen am Vertrag wirken auf neu erzeugte Forderungen.

Beispiel mit künstlichen Zahlen. Gelten in einem Monat mit 30 Tagen 900 € Kaltmiete für 15 und 960 € für 15 Tage, ergibt sich für diesen Bestandteil `(15 × 900 € + 15 × 960 €) ÷ 30 = 930,00 €`. Betrieb und Heizung werden eigenständig berechnet.

## Weiterführende Seiten

- [Zahlungserfassung und Zahlungszuordnung](https://github.com/rogchris/vermietungsverwaltung/wiki/Zahlungserfassung)
- [Korrekturen und Stornierungen](https://github.com/rogchris/vermietungsverwaltung/wiki/Korrekturen-und-Stornos)
- [Datenbankarchitektur und Datenmodell](https://github.com/rogchris/vermietungsverwaltung/wiki/Datenbankarchitektur)

## Repository-Referenzen

- [docs/FINANCE.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/docs/FINANCE.md)
- [src/modules/finance/calculation.ts](https://github.com/rogchris/vermietungsverwaltung/blob/main/src/modules/finance/calculation.ts)
- [src/modules/finance/service.ts](https://github.com/rogchris/vermietungsverwaltung/blob/main/src/modules/finance/service.ts)
- [tests/unit/finance.test.ts](https://github.com/rogchris/vermietungsverwaltung/blob/main/tests/unit/finance.test.ts)
