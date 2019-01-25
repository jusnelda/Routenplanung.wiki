# Zur 6. Lehrveranstaltung ( MapMatching I ) (09.11.2018 )
* Welche Problemstellung wird allgemein mit MapMatching behandelt? Welche Einflussfaktoren gibt es? (Kap. 4/74)  
Die Ortung eines Objektes auf einer digitalen Karte.  Einflussfaktoren sind Messfehler/Abweichungen beim digitalisieren der Karte, sowie Messungenauigkeiten seitens der Ortung des Objektes (Bsp. GPS Genauigkeit von 15m).  
Ziel: Probleme der Positionsbestimmung ausgleichen, hervorgerufen durch: Maßstab Generalisierung und Güte der Karte  
Frage: Wo befinde ich mich? Auf welchem Wegstück?

* Wie lässt sich MapMatching definieren? (Kap. 4/75)  
Abgleich der gemessenen Position eines Objektes mit der Ortsinformation einer digitalen karte.    

* An welcher Stelle wird MapMatching im Projekt NaviApp benötigt?  
Bei der Wahl von Start (Startstraßensegment) und Ziel (Endstraßensegment)  

* In Pseudocode: Wie lautet ein einfacher Algorithmus für Point-To-Point Matching? (Kap. 4/76)  
Version 1
```MATLAB
idx = p2pMatching(L,x,y)
d_min = inf;
% fuer alle Knoten aus L
for i = 1 : length(L)
	d = sqrt( (L(i).x - x)^2 + (L(i).y - y)^2 );
	if d < d_min
		d_min = d;
		idx = i;
	end
end
return idx % idx ist index in L-Vektor
end
```
Version 2  
```MATLAB
idx = p2p_matching(shapefile)
d_min = inf;
for i = 1 : length(shapefile)
	for j = 1 : length(shapefile)
		d = sqrt( (shapefile(i).x(j) - x)^2 + (shapefile(i).y(j) - y)^2 );
		if d < d_min
			idx = i;
			d_min = d;
		end
	end
end
end
```
* Wie lauten die Schritte des korrelationsbasierten CurveToCurve Matchings? (Kap. 4/83f )   
Ziel: Gegeben sei eine Route R, (hier in Form von mehreren zusammenhängenden Formpunkten) sowie eine mit GPS aufgenommene Trajektorie T.  
	* **Schritt 0:** Aus Route **R** und Trajektorie **T** berechne neue Trajektorie **T'** und neue Route **R'**, sodass der Abstand zwischen zwei Koordinaten immer äquidistant z.B. 1m ist.  
	* **Schritt 1: Transformation in Winkel-Strecken Darstellung** Für **R'** und **T'** Berechnung der Änderung der Azimutwinkel in Abhängigkeit der zurückgelegten Strecke. (Feature extraction) -> Kurvencharakteristik => zwei neue Vektoren vek_T; vek_R  
	* **Schritt 2: Kreuzkorrelation** Schiebe vek_T über vek_R und berechne einen Gütewert durch Bildung des Skalarproduktes; Zurückgegeben wird Position mit bestem Gütewert.  
* Wie lässt sich das korrelationsbasierte CurveToCurve Matching in Pseudocode formulieren?  
```MATLAB
% idx ist an welcher Stelle die Uebereinstimmung am groessten ist
idx = corr(vek_T, vek_R, T')
for i = length(vek_T)/2 : (length(vek_R) - length(vekt_T)/2)
	tmp = vek_R( i-length(vek_T)/2 : i + length(vekt_T)/2 );
	corr(i) + dot(vek_T, tmp) / [norm(vek_T) * norm(tmp)]
	%              	^ Skalarprodukt
end
[max_corr,i] = max(corr(1), corr(end));
end
```