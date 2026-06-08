# Tag 7 — Reflexion & Ausblick: Deployment (Mo, 08.06.2026)

## Was gelernt?
Den Bogen über die Woche gespannt: Ich kann jetzt eine Idee von der API bis zur
laufenden App umsetzen und die Arbeit mit Git sichern. Als Ausblick auf Session 4
(Deployment & Hosting): Mit `git push` auf `main` kann eine App über Vercel/Netlify
in ~60 Sekunden automatisch live gehen — inklusive CI-Checks (Tests, Linting,
Secret-Scanning).

## Welches Problem?
Bisher läuft meine App nur lokal auf `localhost:3000`. Wie kommt sie ins echte Netz?

## Wie gelöst?
Den Weg verstanden: Repo zu GitHub pushen, mit Vercel verbinden, bei jedem Push
deployt es automatisch. Den eigentlichen Deploy mache ich in Session 4.

## Fazit der Woche
Aus „es funktioniert irgendwie" ist „ich weiß, was ich tue" geworden. Ich habe ein
**mentales Modell**: Web/APIs, Terminal, Projektstruktur und Git greifen ineinander.
Dieser Eintrag entsteht passenderweise auf einem **Feature-Branch** und kommt per
**Pull Request** ins `main` — der Workflow sitzt.
