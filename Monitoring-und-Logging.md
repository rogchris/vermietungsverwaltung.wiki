# Monitoring und Logging

Der Anwendungs-Healthcheck prüft die Datenbankverbindung. Der Worker schreibt einen Heartbeat. Das Monitorskript berücksichtigt außerdem Auftragsstatus und Speicherplatz. Die Produktionsdienste verwenden je nach Aufgabe Healthchecks oder Neustartregeln. JSON-Containerlogs sind mit 10 MiB und höchstens fünf Dateien je Dienst konfiguriert.

| Beobachtung | Prüffrage |
| --- | --- |
| Healthcheck schlägt fehl | Ist PostgreSQL erreichbar und wurde der Migrationsdienst erfolgreich beendet? |
| Berichte warten | Wird der Heartbeat aktualisiert und verarbeitet der Worker die Warteschlange? |
| Upload wird abgewiesen | Sind ClamAV und Signaturen im vorgesehenen Netz verfügbar? |
| Sicherung fehlt | Lief das Sicherungsintervall und ist das externe Ziel erreichbar? |
| Speicher knapp | Sind PostgreSQL- und Dateivolumes sowie temporäre Verzeichnisse ausreichend dimensioniert? |

Caddy-Zugriffslogs sind standardmäßig aus. Falls zusätzliche Protokolle eingerichtet werden, müssen Suchparameter mit Kontaktdaten und Geheimnisse ausgespart werden.

## Weiterführende Seiten

- [Hintergrundprozesse und Worker](https://github.com/rogchris/vermietungsverwaltung/wiki/Hintergrundprozesse)
- [Notfallhandbuch und Fehlerbehebung](https://github.com/rogchris/vermietungsverwaltung/wiki/Notfallhandbuch)

## Repository-Referenzen

- [infra/monitor.sh](https://github.com/rogchris/vermietungsverwaltung/blob/main/infra/monitor.sh)
- [compose.production.yaml](https://github.com/rogchris/vermietungsverwaltung/blob/main/compose.production.yaml)
- [docs/DEPLOYMENT.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/docs/DEPLOYMENT.md)
- [docs/SECURITY.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/docs/SECURITY.md)
