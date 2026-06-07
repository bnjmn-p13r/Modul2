# Tag 6 — Git & GitHub: Versionskontrolle (So, 07.06.2026)

## Was gelernt?
Das mentale Modell von Git: die drei Zonen **Working Directory → Staging → Repo**
und der lokale Workflow:

```bash
git init                  # Repo anlegen
git add .                 # Änderungen stagen
git commit -m "feat: ..." # Snapshot speichern
git log --oneline         # History ansehen
```

Dazu Branches als „parallele Universen" (`git checkout -b feature/xyz`), das
Pushen zu GitHub (`git push`) und der Pull-Request-Workflow für Reviews.

## Welches Problem?
Mir war der Unterschied zwischen `add` und `commit` unklar — warum zwei Schritte?

## Wie gelöst?
Verstanden: `add` wählt aus, *was* in den nächsten Snapshot kommt (Staging),
`commit` speichert ihn dann dauerhaft. So kann man gezielt einzelne Änderungen
zusammenfassen, statt immer alles auf einmal.

**Wichtig fürs Vibe-Coding:** Nach *jeder* funktionierenden Änderung committen —
und `.env` immer in die `.gitignore`, damit keine API-Keys ins Repo geraten.
