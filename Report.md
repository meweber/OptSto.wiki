## Goals
+ **GoalX**   
<GoalDescription>   

+ **Calculate Pareto-front**   
For knowing the best results for our two-dimensional problem, we need to estimate the set of elements that are the Pareto-front.
    + _Option "Deb 2002 - fast-non-dominated-sort" (NSGA-II)_   
    (+) calculates all fronts   
 (o) iterative calculation   
 (-) compares every individual of the generation with all the other individuals of the generation   
 (-) collects no further used information (pn and Sp)   
 (-) O(N²)   

 + _Option first half of "Deb 2002 - fast-non-dominated-sort" (NSGA-II)_   
    (+) calculates all fronts   
 (o) iterative calculation   
 (-) compares every individual of the generation with all the other individuals of the generation   
 (-) collects no further used information (pn and Sp)   
 (-) O(N²)   
 + _Option "Kung 1975 - Algorithm 4.1"_   
    (+) calculates only first Pareto front   
 (+) O(n(log n)^(d-2)) for d >= 4   
 (o) recursive calculation
* Goal 2   
...
* Goal n



NSGA2 --> alle Fronten berechnen (- lange Dauer)

Algo4.1 --> schnell, nur 1.Front

**Was ich gemacht habe (initialisierung / algo erklären) [opt.: mögliche Alternativen]**

**wie die arbeiten die ziele erfüllen**

**Ergebnis beschreiben**