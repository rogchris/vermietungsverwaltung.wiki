# Bankunterlagen und Bankmappe

Öffne im Kaufprojekt **Bankmappe öffnen**. Wähle Kapitel und ordne Nachweisen geeignete Originaldateien zu. Deckblatt, Inhaltsverzeichnis und Anlagenprüfung sind fest enthalten. Die Finanzkapitel im Detail verwenden das Basisszenario. Szenarienvergleich und Tilgungspläne berücksichtigen alle drei Szenarien.

1. Prüfe Herkunft und Vollständigkeit. **Belegt** bezeichnet eine ausdrücklich zugeordnete Datei. Weitere Angaben sind als **Vom Nutzer angegeben**, **Geschätzt** oder **Berechnet** gekennzeichnet.
2. Erfasse bei Bedarf Mietpositionen, etwa `EG links | vermietet | 800,25 | Angabe`. Bei leerer Eingabe kann die Mappe gültige Nettokaltmieten einer übernommenen Immobilie verwenden. Mieternamen und Kontaktdaten sind dafür entbehrlich.
3. Beauftrage die Version und kontrolliere das PDF samt Anlagenverzeichnis. Originale bleiben separat über die Version abrufbar.

```mermaid
flowchart TD
  A["Kaufprojekt, Szenarien und Dokumente"] --> B["Kapitel und Nachweise auswählen"]
  B --> C["Versionierten Snapshot samt Auftrag speichern"]
  C --> D["Worker rendert aus dem Snapshot"]
  D --> E["Anlagen nach Größe und SHA-256 prüfen"]
  E --> F["PDF und separate Originale für das beauftragende Konto"]
```

Auch unvollständige Projekte sind exportierbar und werden entsprechend gekennzeichnet. Die Zusammenführung ist auf zwölf Dateien, 25 MiB, 80 Seiten und 30 Sekunden begrenzt. Die Summe der Zinsbindungen ist auf 8.000 Tilgungsmonate pro Mappe begrenzt. Prüfe Signaturen, Formulare und Anmerkungen im Original. Die Finanzierungsentscheidung liegt beim Kreditgeber.

## Weiterführende Seiten

- [Immobilienankauf, Wirtschaftlichkeit und Finanzierungsszenarien](https://github.com/rogchris/vermietungsverwaltung/wiki/Ankauf-und-Finanzierung)
- [Hintergrundprozesse und Worker](https://github.com/rogchris/vermietungsverwaltung/wiki/Hintergrundprozesse)
- [Dateispeicherung und Schutz sensibler Dokumente](https://github.com/rogchris/vermietungsverwaltung/wiki/Privater-Dateispeicher)

## Repository-Referenzen

- [docs/BANK_PACKAGE.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/docs/BANK_PACKAGE.md)
- [src/modules/bank-package/service.ts](https://github.com/rogchris/vermietungsverwaltung/blob/main/src/modules/bank-package/service.ts)
- [src/modules/bank-package/snapshot.ts](https://github.com/rogchris/vermietungsverwaltung/blob/main/src/modules/bank-package/snapshot.ts)
- [src/modules/bank-package/attachments.ts](https://github.com/rogchris/vermietungsverwaltung/blob/main/src/modules/bank-package/attachments.ts)
- [worker/bank-attachments.mjs](https://github.com/rogchris/vermietungsverwaltung/blob/main/worker/bank-attachments.mjs)
