# Git-Workflow, Release-Prozess und Definition of Done

Größere Änderungen erhalten einen eigenen Branch. Commits sollten klar abgegrenzte fachliche Änderungen enthalten. Vor einer Zusammenführung prüfe Diff, Berechtigungsgrenzen, fachliche Auswirkungen und die betroffenen Tests. Direkte Pushes auf den Hauptbranch und Force-Pushes bedürfen ausdrücklicher Freigabe.

Eine Änderung ist zur Abnahme vorbereitet, wenn Auftrag, fachliche Historie und Sicherheitsgrenzen geprüft sind, die relevanten Tests gelaufen sind und betroffene Referenzen aktualisiert wurden. Dokumentiere übersprungene oder fehlgeschlagene Prüfungen mit Auswirkung. Vor Meilensteinen gilt die vollständige Prüfliste der Agentenregeln.

Der vorhandene GitHub-Workflow prüft Änderungen. Im geprüften Stand gibt es keinen automatischen Veröffentlichungs- oder Deployment-Workflow. Für eine betriebliche Freigabe sind identifizierbarer Image-Stand, Migrationsverträglichkeit, Sicherung und Zielumgebungsprüfung anhand der Betriebsreferenz maßgeblich.

## Weiterführende Seiten

- [Teststrategie, Teststufen und GitHub Actions](https://github.com/rogchris/vermietungsverwaltung/wiki/Teststrategie)
- [Updates und betriebliche Freigaben](https://github.com/rogchris/vermietungsverwaltung/wiki/Updates-und-Freigaben)
- [Implementierungsstand, Roadmap und bekannte Grenzen](https://github.com/rogchris/vermietungsverwaltung/wiki/Implementierungsstand)

## Repository-Referenzen

- [AGENTS.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/AGENTS.md)
- [.github/workflows/verify.yml](https://github.com/rogchris/vermietungsverwaltung/blob/main/.github/workflows/verify.yml)
- [docs/TESTING.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/docs/TESTING.md)
- [docs/DEPLOYMENT.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/docs/DEPLOYMENT.md)
