# Tag 4 — Debugging: API-Keys & HTTP-Fehler (Fr, 05.06.2026)

## Was gelernt?
Dass Fehler beim Arbeiten mit APIs normal sind — und dass die HTTP-Statuscodes
genau sagen, was los ist. Zwei Klassiker selbst erlebt:

- **403 Forbidden** — mein Python-Skript wurde abgewiesen, weil kein
  `User-Agent`-Header gesetzt war. `curl` setzt den automatisch, `urllib` nicht.
- **401 Unauthorized** — die Wetter-App bekam keine Daten, obwohl der Key richtig
  eingetragen war.

## Welches Problem?
Beim 401 dachte ich zuerst, ich hätte den Key falsch kopiert.

## Wie gelöst?
Den Key direkt gegen die API getestet (gleiches Ergebnis) und den Key im Dashboard
verglichen — er stimmte. Ursache: **frisch erstellte OpenWeather-Keys brauchen bis
zu ~2 Stunden, bis sie aktiv sind.** Nach dem Warten lief alles. Beim 403 habe ich
einen `User-Agent`-Header ergänzt.

**Lektion:** Erst die Fehlermeldung lesen und systematisch eingrenzen, statt blind
zu raten. 401 = Auth-Problem, 403 = Zugriff verweigert, 404 = nicht gefunden.
