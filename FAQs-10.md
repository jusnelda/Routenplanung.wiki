# Zur 10. Lehrveranstaltung ( das TSP Problem und der Ameisenalgorithmus , 07.12.2018 )

## Das Traveling Salesman Problem

1. Wie wird das TSP Problem definiert?  
Gegeben seien _n_ Städte, gesucht ist:  
* eine möglichst kurze Gesamtstrecke  
* keine Stadt doppelt  
* am Ende wieder am Ausgang ankommen
2. Warum ist eine exakte Lösung für das TSP Problem oft schwer zu berechnen?  
Es gibt _(n-1)!_ Möglichkeiten, das heißt die Komplexität ist sehr hoch. In der Informatik bezeichnet man ein solches Problem als NP vollständig, das bedeutet, dass es vermutlich nicht effizient zu lösen ist.  

## Der Ameisenalgorithmus

1. Wie lassen sich die Begriffe im Bezug zum Ameisenalgorithmus beschreiben:  
* Pheromon  
Gegeben sei eine Kante (i,j) des Graphen mit der Länge _dij_  
Dann ist: _τij(t)_ wie häufig diese Strecke durchlaufen wird. Dieses Kantenattribut heißt **Pheromon** (der Iteration t). Die zugehörige _(nxn)_ Matrix heißt **Pheromonmatrix**.
* Streckenheuristik  
Setze ![Streckenheuristik](Grafiken/Streckenheuristik.png), mit _dij_ := Strecke (Zeit) von _i_ nach _j_ dann heißt dieses Kantenattribut _Streckenheuristik_ und die zugehörige _nxn_ Matrix heißt *Matrix der Streckenheuristik*.  
* Pheromonenniveau (welche Aufgabe haben hier alpha und beta?)  
Die Wahrscheinlichkeit, dass eine Ameise sich für Weg _x_ entscheidet.   
Gegeben sei eine Ameise **k** in der Iteration **t**, die eine Stadt **i** über eine Kante (m,i) erreicht hat und von dort M = {..., (i,p), (i,q),...} weitere Kanten zur Verfügung hat. Jede weitere Kante werde mit einer Wahrscheinlichkeit  
![Pheromonniveau](Grafiken/Pheromonniveau.png)  
durchlaufen. 
* Evaporation  
= Verdunstung => Reduktion jeder Pheromone in Abhängigkeit der Zeit proportional zum Wert _τij = (1-𝜌)τij_.  
* Intensification  
=> Vergrößerung der Pheromone entlang der besten Tour um einen konstanten Wert _τij = 𝛥 + τij_  

2. Wie lässt sich eine auf dem Ameisenalgorithmus basierende Lösung des TSP in Pseudocode angeben? Implementieren Sie hierbei:
* (Schritt 0): Die benötigten Datenstrukturen für die Ameisen, die Pheromonmatrix und die Adjazenzmatrix und wie diese initialisiert werden  
```MATLAB

```
* (Schritt 1): Wie die Ameisen zu Beginn einer neuen Iteration verteilt werden (Sie können M=n annehmen)  
```MATLAB

```
* (Schritt 2): Wie für jede Ameise **a** eine Tour konstruiert wird (wie und warum wird der Vektor V konstruiert? Welche Aufgabe hat das random?)  
```MATLAB

```
* (Schritt 3): Wie der Pheromon update realisiert wird (welche Aufgabe hat hierbei Rho und Delta? Was bewirkt die Evaporation und was die Intensification?)  
```MATLAB

``` 
* (Schritt 4): Wie die "beste Tour" berechnet wird  
```MATLAB

```
* (Schritt 5): Die Abbruchkriterien/das Abbruchkriterium zum Verlassen  
```MATLAB

```