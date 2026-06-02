# Tag 1 — Wie das Web funktioniert (Di, 02.06.2026)

## Was gelernt?
Wie das Web grundsätzlich tickt: der Request-Response-Zyklus, REST-APIs, JSON als
Datenformat und wozu API-Keys da sind. Zur Übung habe ich einen API-Steckbrief
für die **Rick & Morty API** erstellt — eine öffentliche API ganz ohne Key.

Wichtigste Erkenntnis: Eine API-Antwort ist nur strukturierter Text (JSON), den
man im Browser direkt anschauen kann, z. B. unter
`https://rickandmortyapi.com/api/character/1`.

## Welches Problem?
Ich wusste anfangs nicht, was die verschachtelten Felder in der JSON-Antwort
bedeuten — z. B. dass `origin` ein eigenes Objekt mit `name` und `url` ist und
`episode` nur Links statt der vollen Daten enthält.

## Wie gelöst?
Felder einzeln durchgegangen und in einer Tabelle dokumentiert. Gemerkt: REST gibt
bewusst kleine Antworten zurück und verlinkt weitere Ressourcen, die man bei Bedarf
mit einem zweiten Request nachlädt.

**Mini-Erfolg:** ein Python-Skript geschrieben, das die API aufruft und Name,
Status, Spezies und Anzahl der Episoden eines Charakters ausgibt.
