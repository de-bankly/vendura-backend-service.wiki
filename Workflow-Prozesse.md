# Workflow & Prozesse

Diese Seite dokumentiert die Entwicklungsprozesse, Git-Workflows und Jira-Integration für das BankLy X Backend-Projekt. Die Einhaltung dieser Prozesse gewährleistet eine effiziente Zusammenarbeit, Nachverfolgbarkeit und hohe Codequalität.

## Branch-Strategie

Das BankLy X Backend verwendet ein GitFlow-Modell mit den folgenden Hauptbranches:

### Hauptbranches

- **`main`**: Produktions-Branch, der stabile Releases enthält
  - Nur Release-Manager dürfen nach `main` mergen
  - Jeder Merge in `main` stellt einen neuen Release dar
  - Wird durch automatisierte Tests und Qualitätsprüfungen geschützt

- **`dev`**: Haupt-Entwicklungsbranch
  - Enthält die neuesten entwickelten Features
  - Dient als Basis für Feature-Branches
  - Sollte immer in einem kompilierbaren Zustand sein

### Unterstützende Branches

- **Feature-Branches**: Für neue Funktionen (`feature/BLY-XXX`)
- **Bugfix-Branches**: Für Fehlerbehebungen (`bugfix/BLY-XXX`) 
- **Hotfix-Branches**: Für dringende Produktionsfehler (`hotfix/BLY-XXX`)
- **Release-Branches**: Für Release-Vorbereitungen (`release/vX.Y.Z`)

## Jira-Integration

Das BankLy X Backend-Team verwendet Jira für das Projektmanagement und zur Nachverfolgung von Features, Bugs und Tasks.

### Ticket-Workflow

1. **To Do**: Tickets, die noch nicht begonnen wurden
2. **In Progress**: Tickets, an denen aktiv gearbeitet wird
3. **Code Review**: Code ist geschrieben und wartet auf Review
4. **Testing**: Implementierung wird getestet
5. **Done**: Vollständig implementiert, getestet und in `dev` integriert

### Ticket-Referenzierung

- Alle Branches sollten mit dem entsprechenden Jira-Ticket-Präfix benannt werden (z.B. `feature/BLY-123`)
- Commit-Nachrichten sollten mit dem Ticket-Präfix beginnen (z.B. `[BLY-123] Implement user authentication`)
- Pull Requests sollten ebenfalls mit dem Ticket-Präfix benannt werden

### Automatische Statusaktualisierung

- Die Jira-GitHub-Integration aktualisiert Tickets automatisch:
  - Wenn ein Branch mit dem Ticket-Präfix erstellt wird → "In Progress"
  - Wenn ein PR erstellt wird → "Code Review"
  - Wenn der PR zusammengeführt wird → "Testing"

## Entwicklungs-Workflow

### 1. Ticket zuweisen und Branch erstellen

```bash
# Sicherstellen, dass der dev-Branch aktuell ist
git checkout dev
git pull origin dev

# Feature-Branch erstellen
git checkout -b feature/BLY-123-implement-user-authentication
```

**Namenskonventionen für Branches:**
- Features: `feature/BLY-XXX-kurze-beschreibung`
- Bugfixes: `bugfix/BLY-XXX-kurze-beschreibung`
- Hotfixes: `hotfix/BLY-XXX-kurze-beschreibung`
- Releases: `release/vX.Y.Z`

### 2. Entwickeln und Testen

- Implementieren Sie die Änderungen gemäß den [Entwicklungsrichtlinien](./Entwicklungsrichtlinien)
- Schreiben Sie Unit- und Integrationstests
- Verwenden Sie regelmäßige Commits mit aussagekräftigen Nachrichten

### 3. Commit-Konventionen

Commit-Nachrichten sollten folgendem Format entsprechen:

```
[BLY-XXX] Kurze Beschreibung des Commits (max. 50 Zeichen)

- Detailliertere Erklärung, was geändert wurde (optional)
- Weitere Details bei Bedarf
```

Beispiel:
```
[BLY-123] Implement JWT authentication

- Add JWT token generation and validation
- Create authentication controller endpoints
- Implement security configuration
- Add unit tests for authentication service
```

### 4. Lokales Testen

Vor dem Erstellen eines Pull Requests:

- Führen Sie alle Unit- und Integrationstests aus:
  ```bash
  ./mvnw test
  ```

- Führen Sie statische Code-Analyse durch:
  ```bash
  ./mvnw verify
  ```

- Stellen Sie sicher, dass die Anwendung lokal startet und grundlegende Funktionalitäten bietet:
  ```bash
  ./mvnw spring-boot:run -Dspring-boot.run.profiles=dev
  ```

### 5. Feature-Branch aktualisieren

Bevor Sie einen Pull Request erstellen, integrieren Sie die neuesten Änderungen aus dem `dev`-Branch:

```bash
# Zu dev wechseln und aktualisieren
git checkout dev
git pull origin dev

# Zurück zum Feature-Branch wechseln
git checkout feature/BLY-123-implement-user-authentication

# dev in den Feature-Branch integrieren
git merge dev
# ODER
git rebase dev # Bevorzugte Methode für saubere Commit-Historie
```

### 6. Pull Request erstellen

1. Pushen Sie Ihren Branch zum Remote-Repository:
   ```bash
   git push origin feature/BLY-123-implement-user-authentication
   ```

2. Erstellen Sie einen Pull Request im GitHub-Interface:
   - Basis: `dev`
   - Vergleich: `feature/BLY-123-implement-user-authentication`
   - Titel: `[BLY-123] Implement user authentication`

3. Füllen Sie die PR-Vorlage aus:
   - Beschreibung der Änderungen
   - Link zum Jira-Ticket
   - Testabdeckung und durchgeführte Tests
   - Hinweise zu besonderen Überlegungen oder Abhängigkeiten

### 7. Code Review-Prozess

- Mindestens ein anderes Teammitglied muss den Code überprüfen
- Reviewer prüfen den Code anhand der Code-Review-Checkliste
- CI/CD-Pipeline führt automatisierte Tests und statische Code-Analyse durch
- Bei erforderlichen Änderungen:
  1. Implementieren Sie die Änderungen lokal
  2. Führen Sie ein `git commit --amend` durch oder erstellen Sie neue Commits
  3. Pushen Sie die Änderungen (`git push -f origin feature/BLY-123` bei Amend)
  4. Der PR wird automatisch aktualisiert

### 8. Zusammenführen

Nach der Genehmigung des Pull Requests:

- Der PR-Ersteller führt die Änderungen in den `dev`-Branch zusammen
  - Squash & Merge wird empfohlen, um eine übersichtliche Commit-Historie zu behalten
- Nach erfolgreicher Integration werden lokale und Remote-Feature-Branches gelöscht

## Release-Prozess

Der Release-Prozess wird vom Release-Manager koordiniert:

1. Erstellung eines Release-Branches von `dev`:
   ```bash
   git checkout dev
   git pull origin dev
   git checkout -b release/v1.2.0
   ```

2. Release-spezifische Anpassungen:
   - Versionsnummern in POM-Dateien aktualisieren
   - Release Notes erstellen
   - Finale Tests durchführen

3. Nach abgeschlossenen Tests Zusammenführung in `main`:
   ```bash
   git checkout main
   git pull origin main
   git merge release/v1.2.0 --no-ff
   git tag -a v1.2.0 -m "Release v1.2.0"
   git push origin main --tags
   ```

4. Zurückführen des Release in `dev`:
   ```bash
   git checkout dev
   git merge main
   git push origin dev
   ```

## Hotfix-Prozess

Für kritische Bugfixes in der Produktionsumgebung:

1. Erstellen Sie einen Hotfix-Branch von `main`:
   ```bash
   git checkout main
   git pull origin main
   git checkout -b hotfix/BLY-789-fix-critical-auth-bug
   ```

2. Implementieren und testen Sie den Fix

3. Erstellen Sie einen PR für den Hotfix gegen `main`

4. Nach der Genehmigung:
   - Merge in `main`
   - Erstellen Sie einen neuen Tag mit Patch-Version (z.B. v1.2.1)
   - Merge den Hotfix auch in `dev`

## Versionierung

BankLy X Backend folgt der [Semantic Versioning](https://semver.org/) Konvention:

- **Major Version (X.0.0)**: Inkompatible API-Änderungen
- **Minor Version (1.X.0)**: Neue Funktionen (abwärtskompatibel)
- **Patch Version (1.0.X)**: Bugfixes und kleinere Verbesserungen

## Umgang mit Konflikten

Bei Merge-Konflikten:

1. Identifizieren Sie die Konfliktdateien:
   ```bash
   git status
   ```

2. Lösen Sie die Konflikte:
   - Öffnen Sie die betroffenen Dateien in Ihrem IDE
   - Suchen Sie nach Konfliktmarkierungen (`<<<<<<<`, `=======`, `>>>>>>>`)
   - Entscheiden Sie, welche Änderungen beibehalten werden sollen
   - Entfernen Sie die Konfliktmarkierungen

3. Markieren Sie die Dateien als aufgelöst:
   ```bash
   git add <gelöste-datei>
   ```

4. Fahren Sie mit dem Merge- oder Rebase-Prozess fort:
   ```bash
   git merge --continue
   # ODER
   git rebase --continue
   ```

5. Bei komplexen Konflikten konsultieren Sie andere Teammitglieder oder den Hauptentwickler der betreffenden Komponente

## Continuous Integration

Das BankLy X Backend verwendet GitHub Actions für CI/CD:

- **Build**: Kompilierung und Erstellung der Artefakte
- **Test**: Ausführung von Unit- und Integrationstests
- **Analyse**: Statische Code-Analyse mit SonarQube
- **Deploy**: Automatische Bereitstellung in Entwicklungs- und Testumgebungen

Pull Requests können nur zusammengeführt werden, wenn alle CI-Checks erfolgreich sind.

## Best Practices

- **Regelmäßiges Rebasing**: Halten Sie Ihre Feature-Branches aktuell mit `dev`
- **Kleine Commits**: Fokussieren Sie jeden Commit auf eine einzige logische Änderung
- **Beschreibende Branch-Namen**: Der Branch-Name sollte den Zweck klar beschreiben
- **Tests vor Push**: Führen Sie immer Tests lokal aus, bevor Sie Änderungen pushen
- **Commit früh, Commit oft**: Regelmäßige Commits reduzieren die Komplexität bei Konflikten
- **Feature Flags**: Verwenden Sie Feature Flags für größere Funktionen, die inkrementell entwickelt werden
- **Dokumentation aktualisieren**: Halten Sie Javadocs und Wiki-Dokumentation aktuell

## Nützliche Git-Befehle

```bash
# Feature-Branch aufräumen (Commits zusammenfassen)
git rebase -i dev

# Temporäres Speichern von Änderungen
git stash
git stash pop

# Letzte Commits anzeigen
git log --oneline -n 10

# Änderungen in einer Datei anzeigen
git blame filename.java

# Branch löschen (lokal und remote)
git branch -d feature/BLY-123
git push origin --delete feature/BLY-123
```

---

Bei Fragen zum Workflow wenden Sie sich bitte an das Backend-Architekturteam oder erstellen Sie ein Issue im GitHub-Repository.