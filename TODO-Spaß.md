## git crashcourse
	- niemals in den Master pushen
	- wir mergen zusammen wenn wir physikalisch alle zusammen sind

##### branch wechseln
	git checkout <branchname>

##### wie commite ich? im sinne von svn
	1. git fetch
	2. git status (was hat sich geändert)
	3. git add <datei die sich geändert bzw, man hochladen will>
	4. git commit -m "Kommentar"
	5. git push origin <branch-name>

##### wenn sich was im master ändert
	-> Änderungen in den eigenenen branch übernehmen
## miau
- Model Loader (Shuyi)
	- Blender Modelle oder sonst was
	- Loader schreiben evtl. Bibliothek
	- am besten als Klasse
	- benutzerfreundlich
- Textur Allgemein Laden (Judith)
	- Siehe OpenGl Tutorials (http://www.opengl-tutorial.org/)
	- benutzerfreundlich machen (z.B. nur eine Funktion aufrufen müssen)
- Beleuchtung (Vero)
	- damit man was sieht
	- erstmal ganz normales shading
	- Licht auf nem Kreis bewegen lassen mit Pfeiltasten
## miau
- nochmal genauer was da eigentlich passiert
- jeder erstmal Überblick
- zusammen hinsetzen
- Absprechen

## miau
- Systemarchitektur
	- so wie auf dem Blatt
- TAMs 
	- finden
	- erstellen (Wir brauchen Striche)
	- nochmal etwas genauer verstehen was das paper meint
	- als OpenGL MipMap???
	- mit der Textur-Lade-Funktion verbinden?
- Single-pass-6-way blend
	- implementieren yay
	- Graustufen
	- für das Dreieck
	- evtl. ist das aber schon allgemein
## miau
- Krümungs-Spaß
	- Tangenten?
	- Gradienten?
- Schlagschatten


## ADD ONs
- keine Striche sondern z.B. Punkte, Kommas
- Outline
- für parametrisierte Sachen (sollte einfacher sein)

## VORTRAG FREITAG 18.12.
- Haching wie VL + Paper
- Aufgabe: 
	- (Schatten und) Krümmung
	- 3D Modell laden & drin bewegen
	- Lichtquelle Bewegen

## Programm Guide
- _memberVariablen

- VAO sind pro Modell

- VBO (Vertex Buffer Object)
- 0 vertices
- 1 normalen
- 2 textur
- 3 tiefe
- 4 