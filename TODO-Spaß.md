## Allgemein
- nochmal genauer was da eigentlich passiert
- jeder erstmal Überblick
- zusammen hinsetzen
- Absprechen

------------------------------------------------------------------------------
# Hier sind wir jetzt

## Krümungs-Spaß
- Lapped Textures Algorithmus Allgemein
   + Flecken erstellen/finden?
      * also einfach erstmal einen Blob oder einfach das Viereck
   + Richtungsfeld berechnen
      * ganz einfache Variante: globales _up_ auf faces projezieren und Tangente berechnen
   + Schleife bis das komplette Mesh voll ist:
      * nimm einen Fleck T und suche irgendeinen Punkt/Ort L, wo man den Fleck T drauf klatschen kann
      * von L ausgesehen gehört der Punkt zu irgendeinem Face
      * Alle Nachbar-Faces holen vom Punkt L aus, bis das entstehende Surface Patch S so groß is wie Fleck T
      * Surface Patch S kriegt eine Parametrisierung (evtl.?^^)
      * Merke wo der Fleck T drauf geklatscht worden ist z.B. mit Textur Atlas oder zur Laufzeit
      

- Lapped Texture angewendet auf Hatching (Hauptpaper)
- 1. Renderpass?
   + Maske mit den Flecken auf dem Model in den Framebuffer
- 2. Renderpass?
   + Farbe entsteht indem Fragmentfarbe * Framebufferfarbe???
- Tangenten?
- Gradienten?


- Richtungsfeld
   + laut Praun et.al. (Lapped Texture) ist es ein Vektorfeld
   + laut Herzman und Zorin ist es kein Vektorfeld
   + -> ??????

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
