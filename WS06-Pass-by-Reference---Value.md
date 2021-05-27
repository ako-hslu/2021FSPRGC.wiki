Hier geht es darum, wie eine Variable von Funktionen aufgerufen wird.

![](https://github.com/SteiSimoHSLU/PRGCFS2021SteiSimoHSLU/blob/master/pass-by-reference-vs-pass-by-value-animation.gif)

## Pass by Value
So wird der Wert der Variablen kopiert und eine neue, unabhängige Variable erstellt. Dies stellt den Normalfall dar.

## Pass by Reference
So wird nichts kopiert, sondern der originale Speicherplatz wird weiterverwendet und auch überschrieben. Somit können zum Beispiel mehrere Werte aus einer Funktion ausgegeben werden.

### Aufruf
// function declaration

void ComputeCircleArea(float radius, float *area);

// function implementation

void ComputeCircleArea(float radius, float *area){
	*area = radius * radius * 3.1415926535;
}

## Wenn was verwenden
Wann macht es Sinn `pass by reference` oder `pass by value` zu einzusetzen?

### Pass by Reference
Wenn die Variable verändert werden soll, muss die Referenz mitgegeben werden

### Pass by Value
Wenn die Variable 