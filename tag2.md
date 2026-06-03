# Tag 2 — Erste eigene App mit Next.js (Mi, 03.06.2026)

## Was gelernt?
Wie man ein **Next.js**-Projekt aufsetzt und lokal startet (`npm install`,
`npm run dev`, `localhost:3000`). Ich habe das Wetter-Beispiel zu einer
**Tennis-Wetter-App** umgebaut: Sie zeigt, ob und wann sich der Tennisplatz in den
nächsten Tagen lohnt — auf Basis von Regenwahrscheinlichkeit und Niederschlagsmenge
aus der OpenWeather-API.

## Welches Problem?
Wo gehört der API-Key hin, ohne dass er im Browser landet? Und wie ruft man eine
externe API sicher auf?

## Wie gelöst?
Den Key in eine `.env.local` gelegt und nur **serverseitig** in einer Next.js
API-Route (`app/api/forecast/route.js`) benutzt — also ohne `NEXT_PUBLIC_`-Präfix.
So taucht der Key nie im Frontend-Code auf. Die Seite spricht nur die eigene Route
an, die Route spricht mit OpenWeather.

**Erkenntnis:** Trennung von Frontend (Anzeige) und Backend-Route (Datenholen)
macht die App sicherer und übersichtlicher.
