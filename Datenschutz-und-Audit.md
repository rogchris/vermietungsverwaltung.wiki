# Datenschutz, Audit und Sicherheitsrichtlinien

Auditergebnisse speichern Aktionen mit Akteur, Zeitpunkt und gegebenenfalls Entitätstyp und Referenz. Fachmutationen und zugehörige Auditereignisse werden gemeinsam festgeschrieben. Wichtige Kontosicherheitsereignisse wie bestätigte MFA-Sitzungen und Passwortänderungen werden protokolliert. Passwörter, Tokens, MFA-Geheimnisse, Wiederherstellungscodes und Dokumentinhalte gehören nicht in Logs.

Vor der Anonymisierung eines archivierten Kontakts sind laufende Vorgänge, Verträge, Aufbewahrungspflichten und Unterlagen zu prüfen. Die Anonymisierung entfernt die vorgesehenen Kontaktfelder und erhält fachliche Referenzen. Dateien, Berichte und Backups werden gesondert behandelt.

Der administrative TAR-Export enthält Fachdatensätze, Dateien, Berichte und Kontoprofile ohne Zugangsdaten. Das Betriebsbackup hat einen anderen Schutzbedarf und muss verschlüsselt behandelt werden. Für Tests, Vorführungen und Dokumentation sind synthetische Beispiele zu verwenden. Die Sicherheitsdokumentation erläutert die Schutzmechanismen und ihre betrieblichen Voraussetzungen.

## Weiterführende Seiten

- [Dateispeicherung und Schutz sensibler Dokumente](https://github.com/rogchris/vermietungsverwaltung/wiki/Privater-Dateispeicher)
- [Rollen und Berechtigungen](https://github.com/rogchris/vermietungsverwaltung/wiki/Rollen-und-Berechtigungen)
- [Backup und Wiederherstellung](https://github.com/rogchris/vermietungsverwaltung/wiki/Backup-und-Wiederherstellung)

## Repository-Referenzen

- [docs/SECURITY.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/docs/SECURITY.md)
- [src/modules/stammdaten/mutations.ts](https://github.com/rogchris/vermietungsverwaltung/blob/main/src/modules/stammdaten/mutations.ts)
- [src/modules/tenants/service.ts](https://github.com/rogchris/vermietungsverwaltung/blob/main/src/modules/tenants/service.ts)
- [src/modules/administration/export.ts](https://github.com/rogchris/vermietungsverwaltung/blob/main/src/modules/administration/export.ts)
- [AGENTS.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/AGENTS.md)
