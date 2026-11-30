# Hintergrundprozesse und Worker

Der Worker stößt einmal je Berliner Kalendertag die Erzeugung von Forderungen für den laufenden Monat an. Ein persistenter Laufmarker schützt gegen Doppelverarbeitung. Nach einem Fehler wird der Vorgang erneut versucht.

PDF-Aufträge werden atomar übernommen. Eine Verarbeitungsfrist erlaubt die erneute Übernahme liegen gebliebener Aufträge. Der aktuelle Versuch entscheidet, ob ein Ergebnis veröffentlicht werden darf. Chromium verarbeitet HTML ohne JavaScript, Service Worker und Netzanforderungen.

```mermaid
stateDiagram-v2
  [*] --> Wartend
  Wartend --> Laeuft: atomar übernehmen
  Laeuft --> Bereit: aktueller Versuch speichert Ergebnis
  Laeuft --> Wartend: wiederholbarer Fehler
  Laeuft --> Laeuft: Frist abgelaufen, neuer Versuch
  Laeuft --> Fehlgeschlagen: endgültiger Fehler oder Versuche erschöpft
```

Das Artefakt trägt eine versuchsbezogene Kennung. Im Fehlerfall erscheint eine fachliche Meldung in der Oberfläche. Der Heartbeat wird vom Betriebsmonitor ausgewertet. Bei Bankmappen liest der Worker den eingefrorenen Datenstand und fügt ausgewählte, geprüfte Anlagen hinzu.

## Weiterführende Seiten

- [Bankunterlagen und Bankmappe](https://github.com/rogchris/vermietungsverwaltung/wiki/Bankmappe)
- [Monitoring und Logging](https://github.com/rogchris/vermietungsverwaltung/wiki/Monitoring-und-Logging)
- [Notfallhandbuch und Fehlerbehebung](https://github.com/rogchris/vermietungsverwaltung/wiki/Notfallhandbuch)

## Repository-Referenzen

- [worker/reports.ts](https://github.com/rogchris/vermietungsverwaltung/blob/main/worker/reports.ts)
- [src/modules/reports/jobs.ts](https://github.com/rogchris/vermietungsverwaltung/blob/main/src/modules/reports/jobs.ts)
- [src/modules/reports/queue.ts](https://github.com/rogchris/vermietungsverwaltung/blob/main/src/modules/reports/queue.ts)
- [src/modules/reports/pdf.ts](https://github.com/rogchris/vermietungsverwaltung/blob/main/src/modules/reports/pdf.ts)
- [src/modules/finance/service.ts](https://github.com/rogchris/vermietungsverwaltung/blob/main/src/modules/finance/service.ts)
