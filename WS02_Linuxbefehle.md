## Linuxbefehle

<table>
<tr><th>Befehl </th><th>English </th><th>Funktion </th><th>Beispiel</th></tr>
<tr><td>bla</td><td>blubb</td><td>bla</td><td>blubb</td></tr>
</table>




| Befehl | English 	Funktion	Beispiel
cd	Change directory	Ordner wechseln	cd 
cd ..		Ordner nach oben	
mkdir	Make directory	Ordner erstellen	
rm	Remove	File oder Ordner löschen	rm 40_Exercises
cp	Copy	File oder Ordner kopieren	cp /home/user/test.txt /tmp/
Kopiert die Datei „test.txt“ von „/home/user/“ nach „/tmp/“
mv	Move	mv verschiebt Dateien und Verzeichnisse, dadurch können Dateien oder Verzeichnisse auch ganz einfach umbenannt werden. Es wird immer erst die Quelle und dann das Ziel angegeben.	mv /home/user/test.txt /tmp/
Verschiebt die Datei „test.txt“ von „/home/user/“ nach „/tmp/“
ls	list content of directory	Ordnerinhalt auflisten	
more	more few file content one page at a time	Der Aufruf von more erfolgt im Terminal mit folgender Syntax:

more [OPTIONEN] DATEI 

Dabei stellt more standardmäßig eine volle Bildschirmseite der anzuzeigenden Datei dar.

Des Weiteren beherrscht more auch noch einen interaktiven Modus, z.B. zum Blättern innerhalb der angezeigten Datei	more [OPTIONEN] DATEI
find	search for a file	Das Kommandozeilenprogramm find dient der Dateisuche in ganzen Verzeichniszweigen ab definierten Startpunkten.
	find -L .
sucht im aktuellen Verzeichnis, und schließt in die Suche auch Funde aus verlinkten Verzeichnissen mit ein.
grep	print lines matching patterns	Mit grep lassen sich Dateien nach bestimmten Textstücken durchsuche	grep "hallo" xyz.txt
zeige mir alle Zeilen aus Datei xyz.txt, die das Wort “hallo” enthalten.
diff	file compare, line by line		
			
			
			
			
			
			
