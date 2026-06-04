# Tag 3 — Terminal & Anatomie eines Projekts (Do, 04.06.2026)

## Was gelernt?
Mich sicher im Terminal bewegen: `pwd`, `cd`, `ls`, `mkdir`, `cp`, `mv`, `rm`. Und
was die Teile eines Projekts bedeuten:

- `package.json` — Name, Skripte (`dev`, `build`) und Abhängigkeiten des Projekts
- `node_modules/` — die installierten Pakete (wird nicht eingecheckt)
- `.env.local` — lokale Geheimnisse wie API-Keys
- der `app/`-Ordner — Seiten und Routen der Next.js-App

## Welches Problem?
Ich war unsicher, welche Dateien ins Projekt gehören und welche man besser nicht
anfasst oder teilt (z. B. `node_modules` und `.env`).

## Wie gelöst?
Verstanden, dass `node_modules` jederzeit per `npm install` neu entsteht und
deshalb nicht ins Repo muss. `.env.local` bleibt lokal. Beides gehört in die
`.gitignore`.

**Aha-Moment:** Das Terminal ist kein Hexenwerk — ein paar Befehle reichen, um sich
durch jedes Projekt zu navigieren.
