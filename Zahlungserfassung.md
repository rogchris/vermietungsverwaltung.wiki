# Zahlungserfassung und Zahlungszuordnung

Erfasse unter **Finanzen** das Objekt, den Betrag und das tatsächliche Eingangsdatum. Ordne den Zahlungseingang bei der Erfassung oder später einer oder mehreren Forderungen desselben Objekts zu. Jede Zuordnung darf den verfügbaren Zahlungsrest und die offene Forderung nur bis zur jeweiligen Grenze ausschöpfen.

Bei 900 € Monatsforderung und 600 € zugeordneter Zahlung beträgt der offene Rest 300 €. Werden zunächst nur 500 € zugeordnet, bleiben 400 € offen und 100 € unverteiltes Guthaben. Der Zahlungseingang im Ist bleibt in beiden Fällen 600 €.

```mermaid
flowchart TD
  A["Zahlung mit Objekt und Eingangsdatum"] --> B["Forderung und Zuordnungsbetrag wählen"]
  B --> C{"Gleiches Objekt und ausreichende Beträge?"}
  C -->|Ja| D["Zuordnung und Audit gemeinsam speichern"]
  D --> E["Offenen Betrag und Guthaben auswerten"]
  C -->|Nein| F["Teiloperation vollständig zurückrollen"]
```

Zuordnungen werden transaktional abgesichert. Prüfe bei einem Konflikt den aktuellen Forderungs- und Zahlungsrest und führe die Zuordnung mit diesen Werten erneut aus.

## Weiterführende Seiten

- [Finanzübersicht und offene Forderungen](https://github.com/rogchris/vermietungsverwaltung/wiki/Finanzuebersicht)
- [Mietforderungen, Berechnung und Rundung](https://github.com/rogchris/vermietungsverwaltung/wiki/Mietforderungen)
- [Korrekturen und Stornierungen](https://github.com/rogchris/vermietungsverwaltung/wiki/Korrekturen-und-Stornos)

## Repository-Referenzen

- [docs/FINANCE.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/docs/FINANCE.md)
- [docs/DEMO.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/docs/DEMO.md)
- [src/modules/finance/service.ts](https://github.com/rogchris/vermietungsverwaltung/blob/main/src/modules/finance/service.ts)
- [tests/integration/finance.test.ts](https://github.com/rogchris/vermietungsverwaltung/blob/main/tests/integration/finance.test.ts)
