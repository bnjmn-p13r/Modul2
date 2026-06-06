# Tag 5 — Ein Feature verfeinern (Sa, 06.06.2026)

## Was gelernt?
Wie man aus einer rohen API-Antwort eine nützliche, schöne Darstellung macht. Ich
habe die Tennis-Wetter-App von einer simplen Liste zu einem **Stundenplan-Raster**
umgebaut (Tage als Spalten, Spielstunden als Zeilen) und die Logik verfeinert:

- Grenzwerte für „Platz nass" (mm Niederschlag) und „hohe Wahrscheinlichkeit"
- eine spaßige Regel: hohe Regenwahrscheinlichkeit, aber kaum Menge → „Du bist ja
  nicht aus Zucker, da wird weitergespielt!"
- Öffnungszeiten: vor 8 und ab 21 Uhr ist der Platz zu

## Welches Problem?
Die API liefert nur alle **3 Stunden** einen Wert. Im Stundenplan sollte aber jede
Stunde sichtbar sein.

## Wie gelöst?
Jeden 3-Stunden-Block auf drei einzelne Stundenzellen aufgeteilt (z. B. 17–18,
18–19, 19–20), die denselben Vorhersagewert teilen. Ein Hinweis unter der Tabelle
erklärt das ehrlich.

**Erkenntnis:** Gute Software steckt oft in den Details der Aufbereitung, nicht nur
im Datenholen.
