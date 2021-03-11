

## 01_Befehle
[Git-Befehle](https://pages.cms.hu-berlin.de/cms-webtech/gitlab-documentation/docs/git-befehle/)

![Workflow](https://ohi-science.org/assets/blog_images/workflow_more_info.jpg)

### git clone Repository-Path
Erstellt das Repository lokal. Muss nur einmalig ausgeführt werden.

### git pull
Holt die Daten aus dem Server-Repository und integriert sie in lokalem Repository oder lokalen Zweig. Es muss immer wieder durchgeführt werden.

### git add Filename
Fügt das File zur Staging Area hinzu. Mit -A anstatt Filename werden alle neuen und geänderten Dateien des Repos dazugefügt.

### git commit -m Kommentar
Mit dem Befehl "git commit" erfasst du einen Snapshot der aktuell bereitgestellten Änderungen des Projekts. Committete Snapshots gelten als "sichere" Versionen eines Projekts – Git nimmt an ihnen nur auf explizite Anweisung hin Änderungen vor. Vor dem Ausführen von git commit wird der Befehl "git add" eingesetzt, um Änderungen, die in einem Commit gespeichert werden sollen, in das Projekt zu befördern oder zu "stagen".

https://www.atlassian.com/de/git/tutorials/saving-changes/git-commit

### git push
Mit dem Befehl "git push" wird der aktuelle Commit vom lokalen Repository auf das Remote-Repository hochgeladen. Ab hier ist es auf dem Server, nicht nur im lokalen Repository.


### git status

Der Befehl git status gibt nur Informationen aus, er ändert keine Übertragungen oder Änderungen im lokalen Repository.
- Gibt es geänderte Dateien im aktuellen Verzeichnis, die noch nicht übertragen wurden
- Sind geänderte Dateien ausgelagert oder nicht
- Wenn der aktuelle lokale Zweig mit einem entfernten Zweig verknüpft ist, zeigt  git status , ob der lokale Zweig hinter oder vor einem Commit liegt
- Bei Zusammenführungskonflikten zeigt git status genau an, welche Dateien die Quelle des Konflikts sind
- "nothing to commit" heisst, dass alles schon im commit ist, NICHT dass nichts commited ist.

https://github.com/git-guides/git-status