# FAQs zur 4. Lehrveranstaltung ( Routenplanung , 26.10.2018  )
## Kap 5
1. Wie lautet die Aufgabenstellung bei der Routenplanung?  
Ziel suchen, unter Berücksichtigung von Geometrie, Verkehrslage, Maut, Einbahnstraßenregelung, Straßentyp, Fahrverbote...  
Kriterien: schnellstmöglich, kürzest möglich, kostengünstig  

2. Wie lässt sich das shortestPath Problem definieren?  
(Ein kürzester Pfad ist in der Graphentheorie ein Pfad zwischen zwei unterschiedlichen Knoten s, t ∈ V eines Graphen, welcher minimale Länge bezüglich einer Kantengewichtsfunktion c : E → R hat.)  
Als Graphenproblem: Gesucht ist diejenige lückenlose Folge von Kanten, dessen Kosten minimal sind.  

3. Wie lässt sich mit Breitensuche das shortest path Problem lösen?  
**Knoten:**  
* Pointer auf Vorgänger, Distanz zum Start  
* Ausgehend vom Startknoten untersuche alle abgehenden Knoten  
* Speichere die Knoten in einer Warteschlange (queue) ab  
* Nehme das erste (nächstes) Element in queue und wiederhole die Schritte bis alle Kanten abgearbeitet sind  
Nachteil: Ineffizient  
4. Wie lautet der Dijkstra Algorithmus [informell]?  
* Dijkstra: 
	* Alle Knoten haben Attribute 'Distanz zum Startknoten', 'Vorgängerknoten'  
	* Solange es noch unbesuchte Knoten _k_ um den aktuellen Knoten _cn_ gibt, wähle diejenigen mit **minimaler Distanz**  
	=> Füge den Knoten in 'besucht' ein  
	=> Berechne für Nachknoten Distanz neu, falls Distanz besser als vorheriger Wert  
	Vorteil: Beachtet die Distanz zum Startknoten bei der Suche  
	Nachteil: Beachtet nicht Distanz zum Zielknoten  

5. Wie lautet die Grundidee vom A* Algorithmus? Wofür werden die Listen unknown, open, closed benötigt?  
* A-Star:  
	* Ähnlich wie Dijkstra, jedoch:  
		* Dijkstra wählt als nächsten Knoten denjenigen, der **momentan** den küzesten Weg zum **Start** hat  
		* A-Star wählt als nächsten Knoten denjenigen, der **anscheinend** den kürzesten Weg zum **Ziel** verspricht (Wenn Luftlinie verwendet wird, kann es passieren, dass ein großer Fluss oder Berge im Weg sind)  
	* Kosten = kürzester Weg zum Start + zusätzlich Schätzung der Kosten zum Ziel (z.B. Luftlinie)  
	* _f(i) = g(i) + h(i)_ _g(i)_ = Pfadkosten, _h(i)_ = Luftlinie  
	* Prinzipiell: Dijkstra = A-Star ohne Heuristik
	(Internet)
    * Im Gegensatz zu uninformierten Suchalgorithmen verwendet der A-Star-Algorithmus eine Schätzfunktion (Heuristik), um zielgerichtet zu suchen und damit die Laufzeit zu verringern. Der Algorithmus ist vollständig und optimal. Das heißt, dass immer eine optimale Lösung gefunden wird, falls eine existiert. 
    * Berechnung eines kürzesten Pfades zwischen zwei Knoten in einem Graphen mit positiven Kantengewichten.  
* Verwendung von 'verketten Listen'  
	* UNKNOWN: nur _h_ zum Ziel ist bekannt, aber nicht _g_  
	* OPEN: tatsächliche Strecke _g_ bekannt und _h_ zum Zielknoten => alle Knoten, die ich schon besucht hab, aber von denen noch nicht alle Nachfolger besucht wurden  
	* CLOSED: wenn Nachbarknoten alle in CLOSED oder OPEN, jedoch nicht UNKNOWN  

6. Wie unterscheidet sich der A* vom Dijkstra Algorithmus?  
Unterschied: A* verwendet zusätzlich eine Heuristik, dies führt zu einem schnelleren Ergebnis  

7. Wie kann der A* Algorithmus variiert werden?  
* bidirektionaler A*  
* Wegmitte Heuristik -> Unterscheidung local und highway  
* beschränkte OPEN Liste -> Knoten mit schlechtestem _f_-Wert fliegt raus  

8. In Pseudocode: Wie lautet der A* Algorithmus in einem matlabähnlichen Pseudocode?  
```MATLAB

```