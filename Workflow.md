 # Get Project Localy
1. `git clone https://github.com/bilgeedem/nora.git `
2. `cd nora`
3. In Unity Hub : Add project from Disk 
> ![image](https://github.com/user-attachments/assets/c51d0f8b-9691-4f24-9128-52de7d907346)
### GIT Workflow: 
> !Im Terminal im Projekt Verzeichnis sein z.B. `C:\Users\Anwender\nora>` 
4. `git checkout -b branchName` //erstelle eigene Branch (lokal)
5. //An eigenen Aufgaben auf eigener branch arbeiten (z.B. Scenen erstellen; 3D Modelle in Assets Folder hinzufügen...)
6. `git add .` // **Alle** gemachten Änderungen für den Commit hinzufügen
7. `git commit -m "Commit Message"` //Änderungen speichern und diese Änderungen mit einer kurzen Commit Message beschreiben
8. `git push origin branchName` //Änderungen vom lokalen (PC) zum remote (GitHub) branch
9. (Wenn man auf der Branch keine Änderungen mehr machen will) **Auf Github** unter Branches ein `Pull request` öffnen
10. **NUR** Wenn mit der Branch alles in Ordnung ist (meist muss noch `git rebase master` + `git push origin branchName -f` durchgeführt werden), kann die Branch `branchName`in den `master`gemerged werden 
11. // **Nachdem kontrolliert wurde, dass alles in Ordnung ist** wird der merge ausgeführt ( ausgeführt direkt auf **Auf Github**)
12. `git checkout master`//wechsel wieder in den master branch
13.  `git pull origin master` //zieh dir die neuesten Änderungen (die durch das mergen enstanden sind) auf deinen lokalen master
14. //Wieder beim 4. Punkt anfangen

### Helpful Git Commands:
* `git status` //Zeigt geänderte Dateien im Arbeitsverzeichnis an, die für das nächste Commit bereitgestellt werden und zeigt an auf welcher Branch man sich aktuell befindet
* `git log` //Zeigt alle Commits im Verlauf des aktuellen Branches an

### Helpful Link:
> [Git Cheat Sheet](https://education.github.com/git-cheat-sheet-education.pdf) <br>

# Import Blender Models into Unity
* [Export 3D models to Unity | Blender FBX settings](https://www.youtube.com/watch?v=dQWHU8yDpAo&list=LL&index=3&t=71s)
* [How to EXPORT MATERIALS from Blender to Unity 2023 ](https://www.youtube.com/watch?v=yloupOUjMOA)

