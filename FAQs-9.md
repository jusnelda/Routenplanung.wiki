# Zur 9. Lehrveranstaltung (die Laplace Matrix und ihre Eigenschaften , 30.11.2018 )  
1. Wie kann die Laplace Matrix in Ihrer Anwendung sinnvoll eingesetzt werden?  
    * Check, ob Matrix zusammenhängend  
    * Falls Autobahnstück gesperrt: Ist Start- und Zielknoten noch zusammenhängend  
    * Wieviele Autobahnauffahrten gibt es  
2. Wie wird die Laplacematrix definiert?  
    * Gegeben sei ein Graph (V,E)  
    * deg(V) gibt an, wieviele Kanten von V abgehen  
    Setze L:= D - A  
    Wobei **A** die Adjazenzmatrix bezeichnet und **D** wie folgt definiert wird:  
    
3. Welche Eigenschaften hat die Laplacematrix?  
Sei die Laplace Matrix **L** mit ihren Eigenwerten _phi0,...,phi(n-1)_  
dann gilt: für Vektor _e = (1,...,1)_ gilt _L * e = 0_  
=> _L * e = 0_ => _L * e = phi * e_ falls _phi = 0_  
Damit ist **e** ein Eigenvektor zum Eigenwert _phi = 0_ von **L**.  
Alle Eigentwerte sind positiv.  
**Anmerkung:** Die o.g. Eigenschaften sind notwendige Bedingungen an eine Laplace Matrix.  

4. Wie lautet der Satz von Fiedler i?  
* Gegeben sei eine beliebige Partition (Teil eines Graphen)  
_V = V1 + V2_ in einem Graphen _G = (V,E)_  
* Konstruiere einen Vektor wie folgt:  
        _x = (x0,...,x(n-1)_ mit _xi = 1  vi ∈ V1_ und _xi = -1  vi ∈ V2_  
Dann gilt, dass die Anzahl der Kanten zwischen V1 & V2 = **n**  
_n = 1/4*x'*L*x_

5. Wie lässt sich der Satz von Fiedler herleiten?  
Seeeeehr lange Formel!  

6. Wie lautet der Satz von Fiedler ii? Wie das Korollar?  
Die Anzahl an zusammenhängenden Komponenten in einem Graph **G** ist identisch zu der Anzahl an Eigenwerten _λi = 0_  
![Satz von Fiedler ii](Grafiken/SatzvonFiedlerii.png)
Korollar: Ein Graph **G** ist genau dann zusammenhängend, falls der zweite Eigenwert > 0