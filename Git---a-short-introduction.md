**Was ist Git?**

Git ist eine Werkzeug zur Verwaltung von Quellcode (SCM = Source code management). Alternativen sind Mercurial und Subversion.


**Was ist Github?**

Github ist eine Collaboration Plattform. Es bietet neben der Verwaltung von Code auch ein Wiki zur Dokumentation und ein Ticketing System zur Planung an. Jeder Entwickler hat darauf Zugriff und kann so die Planung des Projekts beeinflussen. Github setzt Git als SCM ein, könnte theoretisch aber auch SVN benutzen. Ein Vorteil von Github ist die Tatsache, dass es im einfachsten Fall nichts kostet. Kostenpflichtige und mächtigere Alternative bietet zum Beispiel Atlassian.


**Was ist der Unterschied zwischen Git und SVN?**

Bei Git hat jeder Nutzer lokal eine Kopie des gesamten Repositorys. Somit kann bei einem Ausfall des zentralen Servers weitergearbeitet werden. Das ist bei SVN nicht der Fall, hier gibt es nur einen zentralen Server. Fällt dieser aus, so kann der Entwickler nicht weiterarbeiten.


**Was ist ein Repository?**

Ein Repository oder kurz Repo genannt ist die Ansammlung von Quellcode und benötigten Hilfsdateien eines Projektes. Hier sind alle auch alle verschiedenen Softwarestände (Branches, Tags, etc) enthalten. Will man sich bei einem Projekt in die Entwicklung einbringen, muss man sich zunächst das Repository vom zentralen Server auf die Platte kopieren. Dieser Schritt wird auch klonen genannt. In der Welt der Kommandozeile navigiert man in den gewünschen Ordner und führt dann folgenden Befehl aus:

    git clone <Url des Repos>

In graphischen Programmen klickt man auf Repository hinzufügen und folgt dann einem Dialog.

Will man seinen aktuellen Stand mit dem zentralen Server synchronisieren. So verwendet man die Befehle "push" und "pull". Hier muss man sich im Repository befinden.

    git push  
Überträgt Änderungen von lokal nach zentral.

    git pull 
Übertragt Änderungen von zentral nach lokal.
Die Ausgabe zeigt kurz an, welche Dateien gelöscht, hinzugefügt oder geändert wurden.

Es empfiehlt sich also zu Beginn "git pull" auszuführen. Ebenso ist es hilfreich, wenn nach erfolgreichem Abschluss einer Programmieraufgabe der Befehl "git push" ausgeführt wird. Ein weiterer hilfreicher Befehl ist "git status" dieser prüft auf Unterschiede und gibt eine Kurzfassung davon aus.

Welche Dateien finden sich in einem Repository?

1. Ein Ordner mit dem Namen **.git** . Hier speichert git seine Informationen, für den Anwender ist der Ordner allerdings nicht wichtig. In der Unixwelt bedeutet ein führender Punkt, dass der Ordner versteckt ist.

2. Eine Datei mit dem Namen **.gitignore**. Diese ist optional und für den Anwender ebenfalls ebenfalls versteckt. Hier kann man vermerken, ob git irgendwelche Dateien nicht versionieren soll. Mögliches Beispiel: Beim Erstellen eines einfachen Latex Dokumentes ist nur die .tex Datei entscheidend. Wird diese kompiliert, so werden .aux , .log , .synctex.gz Dateien generiert. Diese hängen nur von der .tex Datei ab und müssen nicht unbedingt synchronisert werden. Will man diese ausschließen, so fügt man in der .gitignore folgende Zeile ein.

    *.aux 

3. Der Quellcode des Projekts. Hier sind die Nutzer völlig frei.


**Arbeiten mit Git:**

Zunächst bringt man mit "git pull" sein Repo auf den aktuellen Stand. Hier muss man sich im Repository befinden.

Man arbeitet auf welche Weise auch immer am Quellcode.


Hat man nun einen neuen **funktionierenden und nach bestem Wissen und Gewissen getesteten** Softwarestand auf seinem Rechner, so nimmt man zunächst den Befehl "git status". Dieser gibt eine kurze Übersicht über Änderungen Z.B. Folgendes:
     

    On branch master
    Your branch is up-to-date with 'origin/master'. 
    Changes not staged for commit:
     (use "git add <file>..." to update what will be committed)
     (use "git checkout -- <file>..." to discard changes in working directory)
	modified:   Document1.tex
        deleted:    Formulas.tex
    Untracked files:
     (use "git add <file>..." to include in what will be committed)
	someFile
    no changes added to commit (use "git add" and/or "git commit -a")

Diese Ausgabe ist sehr hilfreich, denn sie gibt eine gute Hilfestellung für das weitere Vorgehen. Bei graphischen Programmen kann man sich diesen Schritt sparen, denn das wird meistens durch irgendwelche Symbole gekennzeichnet.

**Neue Dateien/Dateien mit sinnvollen Änderungen**

Diese können wir mit dem Befehl

    git add <Pfad zur Datei>
in die Versionierung mitaufnehmen/aktualisieren. D.h. die Dateien werden **gestaged**.


**Gelöschte Dateien**

Diese kann man mit dem Befehl

    git rm <Pfad zur Datei>
aus der Versionierung entfernen.


**Dateien mit Änderungen, die man gerne rückgängig machen würde:**

Diese kann man mit dem Befehl

    git checkout -- <Name der Datei>
auf den letzten Commit zurücksetzen. "--" kann man auch durch einen weiter zurückliegenden Commit ersetzen.


**Hilfreiche Tricks**

In der Kommandozeile bedeutet "." das aktuelle und ".." das übergeordnete Verzeichnis und "/" ist das Wurzelverzeichnis. "*" ist eine beliebige Zeichenkette. Das Argument hinter add, checkout oder remove wird immer wie eine RegEx ausgewertet. So kann man z.B. mit

    git add .
alle Dateien, die sich im aktuellen Ordner oder einem Unterordner befinden stagen.

    git add someFolder/*.tex

staged alle Dateien, die im Ordner someFolder liegen einen beliebigen Namen (*) haben und auf .tex enden.

**ACHTUNG** Werden gestagte Dateien erneut geändert, muss die Datei erneut gestaged werden!!!


Hat man nun einen neuen **funktionierenden und nach bestem Wissen und Gewissen getesteten** Softwarestand auf seinem Rechner und diesen mit Hilfe der obigen Befehle gestaged, so ergibt "git status" folgende Ausgabe:

    On branch master
    Your branch is up-to-date with 'origin/master'.
    Changes to be committed:
     (use "git reset HEAD <file>..." to unstage)
      modified:   Document1.tex
      deleted:    Formulas.tex
      new file:   someFile

Man sieht eine Übersicht überalle Dateien und kann mit dem Befehl

    git commit -m "M1 Interface für den SQL Solver implementiert." 

einen Commit ausführen. In die Commitmessage kommt zuerst der entsprechende Milestone und dann eine Beschreibung, was ihr am Code geändert habt. Der Commit wird dann abgespeichert und bekommt eine ID. 

Anschließend aktualisiert man sein Repo mit "git pull" und kann dann mit dann mit 
    
    git push 
den Commit auf den zentralen Server schieben.

Mit 

    git log

kann man sich die letzten Commits ausgeben lassen. Die Commit ID kann man dann verwenden um mit

    git checkout <gitID> 

die Software auf den Stand dieses Commits zu setzen.


**Unterschiede erkennen**

    git diff <commitID>

Zeigt die Unterschiede zwischen der aktuellen Version und dem entsprechenden Commit an. 

**Konflikte lösen**

Arbeiten mehrere Leute an der Datei und commiten parallel ihre Ergebnisse, so kann es zu Überscheidungen kommen. Schafft es git nicht diese Aufzulösen, so erscheint eine Meldung und man muss den Konflikt händisch entfernen. Im folgenden sehen wir eine Latextabelle, bei der der Eintrag Doro von zwei Personen (Dorothee,Dietrich) geändert wurde. Die Änderung von Dietrich erfolgte früher und konnte noch problemlos auf den Server gepusht werden. Will nun jedoch Dorothee ihren Commit auf den Server pushen, so führt das zu einem Konflikt und dieser Fehlermeldung.



      Alfons & x & 1 & 0 &1 & 5\\
      Berta & 1 & x & 2 & 4& 3 \\
      Caesar & 2&2& x & 2& 1 \\
    - Dora & 2& 1& 4& x & 1\\
    +<<<<<<< HEAD
    + Dorothee & 2& 1& 4& x & 1\\
    +=======
    + Dietrich & 2& 1& 4& x & 1\\
    +>>>>>>> branch 'master' of git@github.com:Laetus/LaTeX.git
    Emil & 1&1&1&1&x\\

Die entsprechende Zeile ist durch <<<< >>>> gekennzeichnet. Dieser wird von Dorothee gelöst durch:

      Alfons & x & 1 & 0 &1 & 5\\
      Berta & 1 & x & 2 & 4& 3 \\
      Caesar & 2&2& x & 2& 1 \\
    - Dora & 2& 1& 4& x & 1\\
    + Dörte & 2& 1& 4& x & 1\\
      Emil & 1&1&1&1&x\\

Anschließend kann die Datei gestaged werden und wenn alle Konflikte gelöst sind erfolgt ein Commit. Hier muss keine Commit Message angegeben werden, diese wird von git generiert:

    Merge branch 'master' of git@github.com:Laetus/LaTeX.git

    Conflicts:
	Document1.tex

**Branches**

Ein weiters nützliches Feature von SCM ist die Möglichkeit Software zu branchen. D.h. verschiedene Softwarestände zu verwalten. Es gibt immer einen Branch, welcher Masterbranch genannt wird. Möchte man nun ein neues Feature implementieren, so erstellt man dafür einen neuen Branch

    git branch someFeature
Dieser Befehl erzeugt einen Branch mit dem Namen someFeature. Dieser ist zunächst mit dem Master identisch. Die Arbeit an diesem Feature wird nun wie oben beschreiben in diesen Branch commited. Ist die Implementierung des Features abgeschlossen, kann man nun die Änderungen wieder mit

    git merge someFeature
in den Masterbranch wechseln. Möchte man von einem Branch zu einem anderen wechseln so benutzt man

    git checkout nameOfBranch
Git setzt dann die Dateien im Repo auf den entsprechenden Stand. 

