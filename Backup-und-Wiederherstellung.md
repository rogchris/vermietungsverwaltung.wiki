# Backup und Wiederherstellung

Das Betriebsbackup besteht aus einem konsistenten PostgreSQL-Dump und einem Archiv privater Dateien. Der Dump entsteht zuerst. Veröffentlichte Dateien bleiben unveränderlich, sodass das nachfolgende Archiv die dort referenzierten Inhalte enthalten kann. SHA-256 schützt die beiden Teile. Restic überträgt sie verschlüsselt an ein externes Ziel.

```mermaid
flowchart TD
  A["PostgreSQL-Dump"] --> B["Private Dateien archivieren"]
  B --> C["SHA-256 und verschlüsselte Restic-Sicherung"]
  C --> D["Snapshot für Restore auswählen"]
  D --> E["Prüfsummen kontrollieren"]
  E --> F["Neue isolierte Datenbank und neues Dateiverzeichnis"]
  F --> G["Dateien, Anmeldung, Salden und PDF prüfen"]
  G --> H["Umschaltung nur nach gesonderter Freigabe"]
```

Der vorgesehene Timer startet vier Sicherungsläufe am Tag. Administratoren legen Aufbewahrung und Pruning ausdrücklich fest. Restic-Schlüssel und Anwendungsgeheimnis werden getrennt verwahrt. Letzteres ist für verschlüsselte MFA-Daten erforderlich.

Ein Restore benötigt einen konkreten Snapshot und ein ausdrücklich vorgesehenes, getrenntes Restore-Projekt. Die Ziel-Datenbank und das Dateiverzeichnis müssen neu sein. Die Betriebsreferenz enthält die Parameter und Prüfschritte. Der lokale Drill verwendet synthetische Daten und dient als Übung für den Ablauf. Das vorgesehene externe Sicherungsziel ist separat zu prüfen.

## Weiterführende Seiten

- [Notfallhandbuch und Fehlerbehebung](https://github.com/rogchris/vermietungsverwaltung/wiki/Notfallhandbuch)
- [Monitoring und Logging](https://github.com/rogchris/vermietungsverwaltung/wiki/Monitoring-und-Logging)
- [Updates und betriebliche Freigaben](https://github.com/rogchris/vermietungsverwaltung/wiki/Updates-und-Freigaben)

## Repository-Referenzen

- [docs/BACKUP_RESTORE.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/docs/BACKUP_RESTORE.md)
- [infra/backup/backup.sh](https://github.com/rogchris/vermietungsverwaltung/blob/main/infra/backup/backup.sh)
- [infra/backup/restore.sh](https://github.com/rogchris/vermietungsverwaltung/blob/main/infra/backup/restore.sh)
- [infra/backup/verify.sh](https://github.com/rogchris/vermietungsverwaltung/blob/main/infra/backup/verify.sh)
- [infra/backup/vermietung-backup.timer](https://github.com/rogchris/vermietungsverwaltung/blob/main/infra/backup/vermietung-backup.timer)
- [scripts/backup-drill.ts](https://github.com/rogchris/vermietungsverwaltung/blob/main/scripts/backup-drill.ts)
- [scripts/check-storage.ts](https://github.com/rogchris/vermietungsverwaltung/blob/main/scripts/check-storage.ts)
