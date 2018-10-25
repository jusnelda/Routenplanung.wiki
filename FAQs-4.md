# FAQs zur 4. Lehrveranstaltung ( Routenplanung , 26.10.2018  )
## Kap 5
1. Wie lautet die Aufgabenstellung bei der Routenplanung? 
* Dijkstra: 
    * Er berechnet somit einen kürzesten Pfad zwischen dem gegebenen Startknoten und einem der (oder allen) übrigen Knoten in einem kantengewichteten Graphen (sofern dieser keine Negativkanten enthält). 
	* Für unzusammenhängende ungerichtete Graphen ist der Abstand zu denjenigen Knoten unendlich, zu denen kein Pfad vom Startknoten aus existiert. Dasselbe gilt auch für gerichtete nicht stark zusammenhängende Graphen.  
	
Unterschied: A* verwendet zusätzlich eine Heuristik, dies führt zu einem schnelleren Ergebnis  
2. Wie lässt sich das shortestPath Problem definieren?
Ein kürzester Pfad ist in der Graphentheorie ein Pfad zwischen zwei unterschiedlichen Knoten s , t ∈ V eines Graphen, welcher minimale Länge bezüglich einer Kantengewichtsfunktion c : E → R {\displaystyle c\colon E\to \mathbb {R} } {\displaystyle c\colon E\to \mathbb {R} } hat. Haben die Kanten im Graphen alle das Gewicht 1, ist also c ( e ) = 1 {\displaystyle c(e)=1} {\displaystyle c(e)=1} für alle Kanten e ∈ E {\displaystyle e\in E} e \in E, so ist der kürzeste Pfad ein s {\displaystyle s} s– t {\displaystyle t} t-Pfad mit der geringstmöglichen Anzahl von Kanten zwischen s {\displaystyle s} s und t {\displaystyle t} t. 
3. Wie lässt sich mit Breitensuche das shortest path Problem lösen?
4. Wie lautet der Dijkstra Algorithmus [informell]? 
5. Wie lautet die Grundidee vom A* Algorithmus? Wofür werden die Listen unknown, open, closed benötigt?
6. Wie unterscheidet sich der A* vom Dijkstra Algorithmus? 
7. Wie kann der A* Algorithmus variiert werden?
8. In Pseudocode: Wie lautet der A* Algorithmus in einem matlabähnlichen Pseudocode?