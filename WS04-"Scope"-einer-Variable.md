## Scope of a Variable

Das Scope beschreibt die Sichtbarkeit der Variable, bzw. für welche Unterteile diese definiert sind. Falls sie auf dem obersten Level definiert worden sind, sind sie auch in allen Unterteilen abruf- und veränderbar. 

Falls sie aber in einem Unterteil wie einem Loop definiert sind, können sie auch nur in diesem und den Unterteilen davon abgerufen werden. Somit muss man genau darauf achten, auf welchem Level die Variablen definiert sind. Dies kann nützlich sein, da man nicht für jeden Loop auf der gleichen Stufe ein anderes "i" braucht. Wenn die Loops aber auf unterschiedlichen Levels sind, braucht es wiederum unterschiedliche Variablen.

Beispiel:

![scope example](https://github.com/ako-hslu/2021FSPRGC/blob/main/50_WikiImages/scopeExample.PNG)