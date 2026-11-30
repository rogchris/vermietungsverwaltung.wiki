# Updates und betriebliche Freigaben

1. Ermittle den vorgesehenen Commit oder Image-Stand. Identifiziere Änderungen an Umgebungsvariablen, Schema und persistenten Dateien.
2. Prüfe Verschlüsselung, Backup und Wiederherstellbarkeit. Sichere die Zuordnung zum bisherigen Image. Plane für inkompatible Migrationen ein Wartungsfenster.
3. Führe das Update nach Freigabe mit dem dokumentierten Migrationsdienst durch. Prüfe dessen Exit-Status und anschließend Healthcheck, Anmeldung, Upload, Worker und Bericht.
4. Bei Problemen prüfe die Rückfallstrategie. Ein älteres Image ist nur bei bestätigter Kompatibilität zum verbleibenden Schema sinnvoll. Andernfalls stelle Datenbank und Dateien in einem getrennten Ziel wieder her und prüfe sie vor einer Umschaltung.

Der GitHub-Workflow dient der Prüfung. Die Produktivfreigabe und das Deployment erfolgen separat.

## Weiterführende Seiten

- [Self-Hosting, Deployment, Reverse Proxy und TLS](https://github.com/rogchris/vermietungsverwaltung/wiki/Deployment)
- [Backup und Wiederherstellung](https://github.com/rogchris/vermietungsverwaltung/wiki/Backup-und-Wiederherstellung)
- [Git-Workflow, Release-Prozess und Definition of Done](https://github.com/rogchris/vermietungsverwaltung/wiki/Git-Workflow)

## Repository-Referenzen

- [docs/DEPLOYMENT.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/docs/DEPLOYMENT.md)
- [docs/BACKUP_RESTORE.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/docs/BACKUP_RESTORE.md)
- [compose.production.yaml](https://github.com/rogchris/vermietungsverwaltung/blob/main/compose.production.yaml)
- [.github/workflows/verify.yml](https://github.com/rogchris/vermietungsverwaltung/blob/main/.github/workflows/verify.yml)
