Hier geht es darum, wie eine Variable von Funktionen aufgerufen wird.

![](https://github.com/SteiSimoHSLU/PRGCFS2021SteiSimoHSLU/blob/master/pass-by-reference-vs-pass-by-value-animation.gif)

## Pass by Value
So wird der Wert der Variablen kopiert und eine neue, unabhängige Variable erstellt. Dies stellt den Normalfall dar.

### Aufruf
//function declaration!
float ComputeCircleArea(float radius);

// function implementation
float ComputeCircleArea(float radius, ){
	return area = radius*radius*3.1415926535;
}

## Pass by Reference
So wird nichts kopiert, sondern der originale Speicherplatz wird weiterverwendet und auch überschrieben. Somit können zum Beispiel mehrere Werte aus einem Unterprogramm ausgegeben werden.

### Aufruf
//function declaration!
void ComputeCircleArea(float radius, float *area);

// function implementation
void ComputeCircleArea(float radius, float *area){
	*area = radius*radius*3.1415926535;
}