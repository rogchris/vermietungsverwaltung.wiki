# Schnittstellen und Fehlerbehandlung

Seiten und Server Actions sind die primären Einstiegspunkte. Die folgenden HTTP-Routen stützen die Oberfläche und den Betriebscheck. Eine eigenständige öffentliche Integrations-API ist im Projekt nicht dokumentiert.

| Route | Zweck und Zugriff |
| --- | --- |
| `GET /api/health` | Datenbank-Erreichbarkeit, 200 oder 503, ohne Fachdaten |
| `GET/POST /api/auth/…` | Freigegebene Anmelde-, Sitzungs- und MFA-Endpunkte |
| `POST /api/dokumente` | Multipart-Upload mit Administratorrolle und Origin-Prüfung |
| `GET /api/dokumente/{id}` | Geschützter Dokumentdownload |
| `GET /api/berichte/{id}` | Fertiges PDF des beauftragenden Kontos, optional Druckansicht |
| `GET /api/berichte/{id}/anlagen/{documentId}` | Geprüfte Originalanlage einer eigenen Bankmappenversion |
| `GET /api/verwaltung/export` | Administrativer TAR-Export |

Server Actions validieren externe Eingaben mit Zod und geben bei erwarteten Fachfehlern verständliche Meldungen zurück. Versionskonflikte erfordern erneutes Öffnen des Datensatzes. Serialisierungskonflikte werden begrenzt wiederholt. Beim Upload unterscheiden die Antworten beispielsweise fehlende Berechtigung, ungültige Anfrage, Größenüberschreitung und fachlich abgewiesene Datei.

## Weiterführende Seiten

- [Rollen und Berechtigungen](https://github.com/rogchris/vermietungsverwaltung/wiki/Rollen-und-Berechtigungen)
- [Dateispeicherung und Schutz sensibler Dokumente](https://github.com/rogchris/vermietungsverwaltung/wiki/Privater-Dateispeicher)
- [Notfallhandbuch und Fehlerbehebung](https://github.com/rogchris/vermietungsverwaltung/wiki/Notfallhandbuch)

## Repository-Referenzen

- [src/app/api](https://github.com/rogchris/vermietungsverwaltung/tree/main/src/app/api)
- [src/modules/stammdaten/mutations.ts](https://github.com/rogchris/vermietungsverwaltung/blob/main/src/modules/stammdaten/mutations.ts)
- [src/modules/stammdaten/form-state.ts](https://github.com/rogchris/vermietungsverwaltung/blob/main/src/modules/stammdaten/form-state.ts)
- [src/lib/http.ts](https://github.com/rogchris/vermietungsverwaltung/blob/main/src/lib/http.ts)
