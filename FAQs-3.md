# FAQs zur 3. Lehrveranstaltung (Adjazenzmatrix berechnen , 19.10.2018 )
## Adjazenzmatrix und -liste (Kap. 2 / Folie 1-8)

1. Was ist ein Graph?  
* Datenstruktur aus Knoten (z.B. Kreuzungen) und Kanten (hier: Verbindungen zw. Knoten)  
* Gewichteter Graph: Gewichtung an den Kanten (z.B. Distanz mit Durchnittsgeschwindigkeit)  
* Gerichteter Graph: Richtung der Verbindung wird angegeben (Einbahnstr., Autobahnauffahrt)  

        1. Wie lässt sich eine Adjazenzmatrix/Liste definieren?  
        Datenstrukturen zum Abspeichern eines (gewichteten, gerichtetem Graphen). 

        2. Welche Aufgabe hat eine Adjazenzmatrix und eine Adjazenzliste?  
        **Adjazenzmatrix:** 
        * Datenstruktur zum Speichern eines Graphen _nxn_ Matrix (n = |G|)  
        * Sei _(i,j)_ eine Kante von Knoten _i_ nach Knoten _j_ und bezeichne _w(i,j)_ das Gewicht der Kante. Dann setze:  
        _A(i,j) = w(i,j)_  
        _A(j,i) = w(i,j)_  
        ![AdjMatrix](Grafiken/AdjMatrix.png)  
        0|1|0|0|0  
        0|1|0|0|0  
        0|0|0|0|1  
        0|1|0|0|0  
        0|0|0|0|0  
        **Adjazenzliste:**  
        * Datenstruktur, die einen Graphen in einer dynamischen Liste (i.A. verkettete Liste) realisiert  
        * Basisstruktur ist die Liste aller Knoten. Für jeden Knoten wird die Liste der Nachbarknoten als verkettete Liste gespeichert.  
        Adj.liste = 1 -> 2; 2 -> 2; 3 -> 5; 4 -> 2; 5 -> []
        3. Wie lauten die Unterschiede (Vor- und Nachteile) zwischen einer Adjazenzmatrix und einer Adjazenzliste?  
        **Adj.matrix:** schneller Zugriff / viel Speicher  
		**Adj.liste:** langsamer Zugriff / weniger Speicher  

2. In Pseudocode: Einen Algorithmus entwickeln, der aus dem Shapefile eine Adjazenzmatrix generiert.   
```MATLAB
% Read Shapefile
roads = shaperead('boston_roads.shp');
N = length(roads);
%   All Shapefile coordinates in one list L like this = ( start1,start2,....startn,end1,end2,....endn )
for i = 1 : N
    x_road = roads(i).X;
    y_road = roads(i).Y;
    x_road(isnan(x_road)) = [];
    y_road(isnan(y_road)) = [];
    x_t(1,1) = x_road(1,1);
    x_t(1,2) = x_road(1,(length(x_road)));
    y_t(1,1) = y_road(1,1);
    y_t(1,2) = y_road(1,(length(y_road)))  
%   Create L Vector 
    L(i).x = x_t(1,1); % Start x
    L(i).y = y_t(1,1); % Start y
    L(N+i).x = x_t(1,2); % End x
    L(N+i).y = y_t(1,2); % End y
    
end
% Create Adjazenzmatrix
A = zeros(N*2,N*2);
for i = 1 : N
    A(i,i+N) = 1;
    A(i+N,i) = 1; 
end
```