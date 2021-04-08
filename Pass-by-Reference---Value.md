Hier geht es darum, wie eine Variable von Funktionen aufgerufen wird.

## Pass by Value
So wird der Wert der Variablen kopiert und eine neue, unabhängige Variable erstellt. Dies stellt den Normalfall dar

## Pass by Reference
So wird nichts kopiert, sondern der originale Speicherplatz wird weiterverwendet und auch überschrieben. Aufrufen mit:
int &r = n; 
int& r = n; 
int & r = n;
(alle gleichwertig)