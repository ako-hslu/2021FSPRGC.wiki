Hier geht es darum, wie eine Variable von Funktionen aufgerufen wird.

![](https://github.com/SteiSimoHSLU/PRGCFS2021SteiSimoHSLU/blob/master/pass-by-reference-vs-pass-by-value-animation.gif)

Quelle: [blog.penjee.com](https://blog.penjee.com/passing-by-value-vs-by-reference-java-graphical/)

## Pass by Value
So wird der Wert der Variablen kopiert und im Memory an eine neue, unabhängige Stelle gespeichert. Dies stellt den Normalfall dar.

## Pass by Reference
So wird nichts kopiert, sondern der originale Speicherplatz wird weiterverwendet und auch überschrieben. Somit können zum Beispiel mehrere Werte aus einer Funktion ausgegeben werden.

### Aufruf
```
// function declaration

void ComputeCircleArea(float radius, float *area);

// function implementation

void ComputeCircleArea(float radius, float *area){
	*area = radius * radius * 3.1415926535;
}
```
## Wann was verwenden
Wann macht es Sinn `pass by reference` oder `pass by value` zu einzusetzen?

### Pass by Reference
Wenn die Variable verändert werden soll, muss die Referenz mitgegeben werden. Es macht auch bei grossen Variablen (grosse Arrays) Sinn die Referenz mitzugeben, anstatt das gesamte Array zu kopieren.

### Pass by Value
Normalzustand.

Folgender Code beschreibt mithilfe von Pass by Value die Funktionsweise von Pass by Reference zeigt.
Im Main wird die Variable `test` erzeugt. Diese wird mit der Funktion `testFunction` bearbeitet (* 10 gerechnet).
Verglichen mit dem Code gezeigt unter "Aufruf" (Pass by Reference), wird klar, dass die Version mit Pass by Reference deutlich weniger Stack-Memory (RAM) beansprucht als der unten gezeigte Code mit Pass by Value.
```
int testFunction (int x);

int main {

    int test = 5;
    test = testFunction(test);
}

int testFunction (int x){
    
    x = x*10;
    return x;
}
```

