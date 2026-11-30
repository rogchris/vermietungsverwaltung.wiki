# Immobilienankauf, Wirtschaftlichkeit und Finanzierungsszenarien

Lege unter **Ankauf** ein Kaufprojekt an und pflege die drei Szenarien **Konservativ**, **Basis** und **Optimistisch** getrennt. Hinterlege Annahmenstand und Quellen, damit der Vergleich nachvollziehbar bleibt.

| Größe | Grundlage |
| --- | --- |
| Erwerbsnebenkosten | Eingegebene Prozentsätze vom Kaufpreis sowie Sanierung und sonstige Kosten |
| Kapitalbedarf | Kaufpreis, Erwerbsnebenkosten und Liquiditätsreserve |
| Finanzierungslücke | Positiver ungedeckter Kapitalbedarf nach Eigenkapital und Erstdarlehen |
| Operativer Jahres-Cashflow | Jahresnettokaltmiete abzüglich Leerstand, danach Mietausfall, Eigentümerkosten und Instandhaltung |
| Cashflow nach Finanzierung | Operativer Cashflow abzüglich Kapitaldienst der ersten zwölf Finanzierungsmonate |

Die monatliche Annuität ergibt sich aus Darlehensbetrag mal der Summe von Sollzins und Anfangstilgung in Prozent geteilt durch 1.200. Monatszinsen beziehen sich auf die Anfangsrestschuld. Sondertilgungen sind auf die verbleibende Restschuld begrenzt. Ein Anschlussdarlehen übernimmt diese Restschuld nach der Zinsbindung und zählt nicht zum ursprünglichen Mittelzufluss.

Vergleiche gespeicherte Szenarien vor einer Entscheidung. Eine Bestandsübernahme erzeugt aus demselben Projekt höchstens eine Immobilie und erhält das Kaufarchiv samt Unterlagen. Die Berechnung dient der Planung.

## Weiterführende Seiten

- [Bankunterlagen und Bankmappe](https://github.com/rogchris/vermietungsverwaltung/wiki/Bankmappe)
- [Immobilienverwaltung und Wohneinheiten](https://github.com/rogchris/vermietungsverwaltung/wiki/Immobilienverwaltung)

## Repository-Referenzen

- [docs/ACQUISITION.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/docs/ACQUISITION.md)
- [src/modules/acquisition/calculation.ts](https://github.com/rogchris/vermietungsverwaltung/blob/main/src/modules/acquisition/calculation.ts)
- [src/modules/acquisition/service.ts](https://github.com/rogchris/vermietungsverwaltung/blob/main/src/modules/acquisition/service.ts)
- [src/modules/financing/amortization.ts](https://github.com/rogchris/vermietungsverwaltung/blob/main/src/modules/financing/amortization.ts)
