## Allgemein
- nochmal genauer was da eigentlich passiert
- jeder erstmal Überblick
- zusammen hinsetzen
- Absprechen

------------------------------------------------------------------------------
# Hier sind wir jetzt

## Vereinfachung von Lapped Textures
- erstmal nix wachsen lassen
- nur ein Dreieck/Face benutzen, was dann unser Patch ist :)
- Tangente bzw. Ausrichtung der Schraffur in eine bestimmte Richtung

## Krümmung
- Principle Curvature + Principle Direction berechnen
   + Herzman und Zorin sagen, dass direction field keine Länge hat (also alles normalisiert)
   + aber das ist ja ok für erste, wir wollen ja, dass es sich zuerst krümmt
- Wie berechnet man am besten Principle Curvature und Direction? :D das wird in keinem Hatching paper gesagt ^^
- selbst nachschauen wie das geht

## Lapped Textures  Theoretisch
- Lapped Textures Algorithmus Allgemein
   + Flecken erstellen/finden?
      * also einfach erstmal einen Blob oder einfach das Viereck
      * Viereck?! Sonst würde es keinen Sinn machen, dass wir diesen fließenden Übergang in der Textur einbauen. 
        (Wie heißt das nochmal? Kann ja hier vllt jemand ersetzen)
   + Richtungsfeld berechnen
      * ganz einfache Variante: globales _up_ auf faces projezieren und Tangente T berechnen
      * Berechnung einer Tangentenbasis (S,T): Skalierungsfaktor S=TxN, dabei ist N die Oberflächennormale 
   + Schleife bis das komplette Mesh voll ist:
      * nimm einen Fleck TP (Texture Patch) und suche irgendeinen Punkt/Ort L, wo man den Fleck T drauf klatschen kann
      * von L ausgesehen gehört der Punkt zu irgendeinem Face (Dreieck)
      * Alle Nachbar-Faces holen vom Punkt L aus, bis das entstehende Surface Patch SP so groß is wie Fleck T 
        (3 Constraints) 
      * Surface Patch SP kriegt eine Parametrisierung (evtl.?^^ -> ist das nicht das Richtungsfeld/Tagentenbasis? 
        Das in den Texturraum übeführt wird?)
      * Durch den Vergleich von Tangentenbasis im Texturraum und den  Texturraumachsen kann das TP besser ausgerichtet werden (Achsen müssen parallel sein)
      * Optimierung der SP Parametrisierung
      * Merke wo der Fleck TP drauf geklatscht worden ist z.B. mit Textur Atlas oder (besser:) zur Laufzeit
      * Überprüfen ob ein Face vollständig bedeckt ist
    

## Lapped Texture angewendet auf Hatching (Hauptpaper)
- 1. Renderpass?
   + Maske mit den Flecken auf dem Model in den Framebuffer
- 2. Renderpass?
   + Farbe entsteht indem Fragmentfarbe * Framebufferfarbe???
- Tangenten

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
