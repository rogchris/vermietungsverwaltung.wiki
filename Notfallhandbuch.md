# Notfallhandbuch und Fehlerbehebung

Bei einem Ausfall erfasse Zeitpunkt, Auswirkung und betroffene Umgebung. Prüfe zuerst Healthcheck, Dienstzustand, Worker-Heartbeat und die letzte nachgewiesene Sicherung. Nutze interne Meldungen ohne Zugangsdaten, personenbezogene Inhalte oder Produktionsdumps. Vor Eingriffen an laufenden Systemen gelten die betrieblichen Freigaben.

| Symptom | Nächster Prüfschritt |
| --- | --- |
| Keine Anmeldung nach MFA-Einrichtung | Erneut anmelden. Bei TOTP-Problemen Gerätezeit prüfen und bei Bedarf einen verfügbaren Wiederherstellungscode verwenden. |
| HTTP 503 am Healthcheck | Datenbankverbindung und Migrationsdienst prüfen. |
| PDF bleibt wartend oder schlägt fehl | Heartbeat, Jobstatus, Chromium und Dateispeicher prüfen. Bei Bankmappen zusätzlich Anlagenintegrität und Grenzen prüfen. |
| Gültiges Dokument wird abgelehnt | Origin, Format, Größe, Objektzuordnung und Scanner-Erreichbarkeit prüfen. |
| Datensatz wurde inzwischen geändert | Detailansicht neu öffnen und Änderungen gegen den neuen Stand abgleichen. |
| Datei fehlt oder Datenbestand ist beschädigt | Betroffene Referenzen bestimmen. Einen geprüften Snapshot in ein separates Restore-Ziel einspielen. |

Bei einer Wiederherstellung prüfe Dateien und PDFs, Anmeldung, Salden und Berichterstellung in der isolierten Instanz. Dokumentiere Ergebnis und Freigabe vor einer Umschaltung. Die Betriebsdokumentation definiert die technischen Restore-Schritte.

## Weiterführende Seiten

- [Monitoring und Logging](https://github.com/rogchris/vermietungsverwaltung/wiki/Monitoring-und-Logging)
- [Backup und Wiederherstellung](https://github.com/rogchris/vermietungsverwaltung/wiki/Backup-und-Wiederherstellung)
- [Anmeldung und Benutzerkonto](https://github.com/rogchris/vermietungsverwaltung/wiki/Anmeldung-und-Benutzerkonto)

## Repository-Referenzen

- [docs/DEPLOYMENT.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/docs/DEPLOYMENT.md)
- [docs/BACKUP_RESTORE.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/docs/BACKUP_RESTORE.md)
- [docs/SECURITY.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/docs/SECURITY.md)
- [infra/monitor.sh](https://github.com/rogchris/vermietungsverwaltung/blob/main/infra/monitor.sh)
- [src/modules/stammdaten/mutations.ts](https://github.com/rogchris/vermietungsverwaltung/blob/main/src/modules/stammdaten/mutations.ts)
