## Dokumentieren des Codes
Link zu detaillierter Beschreibung: [C – Kurs Header und main](http://www.peacesoftware.de/ckurs2.html)

## Was bedeutet #include? Wo im "Code Generation Process" passiert das?
#include bedeutet, hier wird etwas eingefügt und zwar der Inhalt der Header Datei stdio.h . Header Dateien erkennt man an der Endung ".h". Stellen Sie sich einfach vor, hier würde mit Copy & Paste der Inhalt der Datei stdio.h eingefügt werden. Muß #include am Anfang des Programmes stehen? Im Prinzip nicht, es könnte überall stehen, aber vor der ersten Benutzung einer Funktion oder Variablen aus einem Header File müssen deren Definitionen "included" sein. Deshalb stehen die #include Anweisungen meist doch am Anfang eines Programmes oder Programmteiles.

Import vs include: Import fügt den bereits kompilierten Code ein, Include fügt noch nicht kompilierten Code ein.
Ohne Quelle --> Eigenüberlegung: Wird der Code kompiliert, holt sich der Compiler das angegebene Header Dokument (in unserem Fall <stdio.h>) und kompiliert es zusammen mit dem restlichen Code gleich mit.

## Präprozessor
'#' im Code sind Anweisungen für den sogenannten Präprozessor. **Dieses Programm durchläuft den Code bevor er überhaupt kompiliert wird.** So können z.B. Codeabschnitte eingefügt (z.B. #include ) oder ausgelassen werden:

#define USE_THIS_CODE <br>
#ifdef (USE_THIS_CODE) <br>
  // This code is only compiled when USE_THIS_CODE defined <br>
#else <br>
  // this code is compiled every time when USE_THIS_COSE is not defined<br>
#endif<br>

So kann sehr spezifisch die Codeerzeugung gesteuert werden. Typische Anwendung: Kompilieren für verschiedene Plattformen.

#ifdef LINUX

oder 

#ifdef WINDOWS
...
 


