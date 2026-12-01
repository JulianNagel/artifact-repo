# Artefakt-Repository

Übung ex-01: „Artefakte beschreiben und im Repository ablegen“ (Modul 324 DevOps, F-Artefakt Verwaltung, F1).

Die Artefakte sind Platzhalter-Dateien (Textdateien mit den echten Dateinamen). Es sind keine echten Builds.

## Struktur

```
artifact-repo/
├── backend/
│   └── releases/
│       ├── backend-service-1.2.0.jar
│       └── payment-service-3.0.0.jar
├── frontend/
│   └── releases/
│       └── frontend-app-2.3.1.zip
├── docker-images/
│   └── myapp_1.4.0.txt
├── libraries/
│   └── utils-lib-0.9.0.tgz
└── README.md
```

## Beschreibungstabelle

| Dateiname | Typ | Zweck | Version | Zielordner |
|---|---|---|---|---|
| `backend-service-1.2.0.jar` | Java-Build (JAR) | Backend-Service der Anwendung (Spring Boot) | 1.2.0 | `backend/releases/` |
| `frontend-app-2.3.1.zip` | ZIP-Archiv (kompilierte Web-App) | Kompiliertes Angular-Frontend zur Auslieferung | 2.3.1 | `frontend/releases/` |
| `myapp:1.4.0` | Docker-Image | Containerisierte Hauptanwendung für das Deployment | 1.4.0 | `docker-images/` (Notiz `myapp_1.4.0.txt`) |
| `utils-lib-0.9.0.tgz` | npm-Paket (Library) | Gemeinsame Hilfsfunktionen für mehrere Projekte | 0.9.0 | `libraries/` |
| `payment-service-3.0.0.jar` | Java-Build (JAR) | Microservice für die Zahlungsabwicklung | 3.0.0 | `backend/releases/` |

## Begründung (zwei Beispiele)

- **`payment-service-3.0.0.jar` → `backend/releases/`:** Die Endung `.jar` zeigt einen Java-Build. Der Zweck ist ein serverseitiger Service. Typ und Zweck ergeben deshalb einen Backend-Release. Er liegt neben `backend-service-1.2.0.jar`, weil sich die Dateinamen unterscheiden.
- **`myapp:1.4.0` → `docker-images/`:** Der Doppelpunkt mit Tag zeigt ein Docker-Image und keine Datei. Ein Image ist ein fertiges Deployment-Artefakt und gehört weder zum Backend- noch zum Frontend-Build. Darum liegt eine Notiz mit dem Tag im eigenen Ordner `docker-images/`. Das Image selbst würde in einer Registry liegen.
