# FAQs zur 4. Lehrveranstaltung ( Routenplanung , 26.10.2018  )
## Kap 5
1. Wie lautet die Aufgabenstellung bei der Routenplanung? 
2. Wie lässt sich das shortestPath Problem definieren?  
Ein kürzester Pfad ist in der Graphentheorie ein Pfad zwischen zwei unterschiedlichen Knoten s , t ∈ V eines Graphen, welcher minimale Länge bezüglich einer Kantengewichtsfunktion c : E → R hat. 
4. Wie lautet der Dijkstra Algorithmus [informell]? 
* Dijkstra: 
    * Er berechnet somit einen kürzesten Pfad zwischen dem gegebenen Startknoten und einem der (oder allen) übrigen Knoten in einem kantengewichteten Graphen (sofern dieser keine Negativkanten enthält). 
	* Für unzusammenhängende ungerichtete Graphen ist der Abstand zu denjenigen Knoten unendlich, zu denen kein Pfad vom Startknoten aus existiert. Dasselbe gilt auch für gerichtete nicht stark zusammenhängende Graphen.  
5. Wie lautet die Grundidee vom A* Algorithmus? Wofür werden die Listen unknown, open, closed benötigt?
* A*: 
    * Im Gegensatz zu uninformierten Suchalgorithmen verwendet der A*-Algorithmus eine Schätzfunktion (Heuristik), um zielgerichtet zu suchen und damit die Laufzeit zu verringern. Der Algorithmus ist vollständig und optimal. Das heißt, dass immer eine optimale Lösung gefunden wird, falls eine existiert. 
    * Berechnung eines kürzesten Pfades zwischen zwei Knoten in einem Graphen mit positiven Kantengewichten.
6. Wie unterscheidet sich der A* vom Dijkstra Algorithmus?  
Unterschied: A* verwendet zusätzlich eine Heuristik, dies führt zu einem schnelleren Ergebnis  
7. Wie kann der A* Algorithmus variiert werden?
8. In Pseudocode: Wie lautet der A* Algorithmus in einem matlabähnlichen Pseudocode?