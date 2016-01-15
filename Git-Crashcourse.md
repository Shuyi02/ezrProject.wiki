## Allgemein
- niemals in den Master pushen!
- wir mergen zusammen wenn wir physikalisch alle zusammen sind

#### branch wechseln
- git checkout \<branchname\>

#### ich will den Branch wechseln, aber ich hab lokale Änderungen
1. git stash _(speichert die lokalen Änderungen für den aktuellen Branch)_
2. git checkout

#### ich will meine Änderungen aus dem stash aber nicht mehr behalten/ ich will die lokalen Änderungen einfach löschen
1. git stash
2. git stash drop

#### wie pushe ich? 
1. git pull
2. git status _(was hat sich geändert)_
3. git add <datei die sich geändert bzw, man hochladen will>
3. git add . <added einfach alle Dateien die sich geändert haben>
4. git commit -a -m "Kommentar"
5. git push origin \<branch-name\>

#### wenn sich was im master ändert
   -> Änderungen in den eigenenen Branch übernehmen

#### und wie merge ich vom master zu mir rein???
1. git checkout \<meinBranch\>
2. git merge master
3. wenns Konflikte gab, beheben! (wird angezeigt, wo es Konflikte gibt)
4. git add .
5. git commit -a -m "Kommentar"
6. git push origin \<meinBranch\>

#### wie erstelle ich einen neuen Branch?
git checkout -b \<branchname\>
-(neuer Branch wird erstellt und dreikt drauf gewechselt)-