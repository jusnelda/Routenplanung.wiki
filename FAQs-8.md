# Zur 8. Lehrveranstaltung ( effiziente Datenstrukturen I - kd Trees - Datenkachelung , 23.11.2018 )

1. Wie lautet die Grundproblematik zur effizienten Suche von Geo-Objekten? (Kap. 2/6)  

2. Warum können 'Geodaten' mit einer relationalen Datenbank nicht effizient gesucht werden? (Kap. 2/6)  
Sehr zeitaufwendig, 

3. Wie lässt sich der Begriff 'räumliche Indizierung' definieren? (Kap. 2/6)  
Indexstruktur, die gerade die räumliche Topologie berücksichtigt; Relationale Datenbanken bieten diese Möglichkeit => Übergang zu Geodatenbanken  

4. Welche Eigenschaft hat ein balancierter Baum (nicht im Skript)?   
Zugriffszeit ist immer maximal _log2 n_, das heisst die Höhe beträgt _log2 n_, es werden also _log2 n_ Schritte zu den Blättern gebraucht.  Bei 8 Blättern sind das 3 Schritte, falls der Baum entartet, muss er rebalanciert werden.  
5. Wie lauten Aufbau und Wirkungsweise eines kd Trees? (Kap. 2/13f)  
    * Was steht in den Knoten?  
    	* Abwechselnd eine x- oder y- Koordinate, die die Punktmenge in 2 disjungte Teilmengen aufteilt.  
    	* Außerdem enthält der Knoten den Verweis auf den linken oder rechten Teilbaum  
    * Was steht in den Wurzeln?  
        Entweder eine x- oder eine y- Koordinate, nach der die Punktmenge in 2 disjungt Teilmengen aufgeteilt werden kann; Verweis auf linken und rechten Teilbaum  
    * Was steht in den Blättern?  
        Koordinate(x,y) (sowie der Index i der Koordinate im L-Vektor in unserem Fall)  

6. Wie wird in einem kd tree gesucht? (Kap. 2/13f)  
**Input**: Punkt Q, Wurzel w  
    * falls w = Blatt, return w  
    * sonst entscheide, ob Q im linken oder rechten _child_ von _w_ liegt und rufe `searchInKdTree` mit diesem _child_ als Wurzel wieder auf  

    **Output**: Punkt(e), der/die am Nächsten zu Q liegt/liegen  

7. Was muss geschehen, falls in einem kd-tree mehrere Elemente gelöscht werden?  
Dann entartet der Baum und muss rebalanciert werden, deswegen eignet er sich besser bei statischen Datenmengen  
8. Inwiefern können Sie einen kd Tree für Ihre NaviApp benötigen?  
Zum p2pMatching  
9. In Pseudocode: Wie wird ein kd Tree erstellt?  
```MATLAB
% Übergabeparameter
Node = create_kd_tree(Points P, Level L)
% Abbruchkriterium => Blatt erreicht
if length(P) == 1
    node.pos = P(1,:);
    node.left = 0;
    node.right = 0;
    return;
% Neuer Teilbaum
else if L mod(2) == 0
    Q = sort(P nach x-Koordinate);
else
    Q = sort(P nach y-Koordinate);
end
node.pos = Q(end/2,:);
node.left = create_kd_tree(Q(1:end/2,:), L+1);
node.right = create_kd_tree(Q(end/2:end,:), L+1);
end
```