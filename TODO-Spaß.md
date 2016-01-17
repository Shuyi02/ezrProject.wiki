## Allgemein
- nochmal genauer was da eigentlich passiert
- jeder erstmal Überblick
- zusammen hinsetzen
- Absprechen

------------------------------------------------------------------------------
# Hier sind wir jetzt

## Krümungs-Spaß
- Lapped Textures
   + Flecken erstellen/finden?
- Richtungsfeld berechnen
- 1. Renderpass?
   + Maske mit den Flecken auf dem Model in den Framebuffer
- 2. Renderpass?
   + Farbe entsteht indem Fragmentfarbe * Framebufferfarbe???
- Tangenten?
- Gradienten?

## Schlagschatten
- Schatten auch schraffieren?
- Szene erstellen?
- Shadow Map?


-----------------------------------------------------------------
# Das haben wir jetzt schon
## Setup
- Model Loader (Shuyi)
   + .obj Modelle mit uv Maps bitte
   + Loader schreiben evtl. Bibliothek
   + am besten als Klasse
   + benutzerfreundlich
- Textur Allgemein Laden (Judith)
   + Siehe OpenGl Tutorials (http://www.opengl-tutorial.org/)
   + benutzerfreundlich machen (z.B. nur eine Funktion aufrufen müssen)
- Beleuchtung (Vero)
   + damit man was sieht
   + erstmal ganz normales shading
   + Licht bewegen lassen mit Pfeiltasten

## Systemarchitektur
- ~~so wie auf dem Blatt~~
- wir haben schon alles :D

## TAMs 
- finden/erstellen
   + Achtung auf Nahtlosigkeit
   + pro Graufarbton sind die level im durchschnitt im gleichen Ton
- als OpenGL MipMap laden
- mit der Textur-Lade-Funktion verbinden

## Single-pass-6-way blend
- implementieren yay
- Graustufen
- für das Dreieck
