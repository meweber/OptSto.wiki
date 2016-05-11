+ **Use of a genetic algorithm for the distribution of the teams**   
<GoalDescription>   

+ **Use of evolution rules (e.g. mutation or crossing)**
<GoalDescription>   

+ **Find optimal solutions for the given two-criteria problem**   
To estimate the optimal solutions for a multi-criteria problem, one approach is to calculate which solutions are Pareto optimal. For the calculation, different algorithms exist. Following we list some of the advantages and disadvantages of the Pareto-front algorithms NSGA-II (Deb, 2002) and Algorithm 4.1 (Kung, 1975):
    + _Option "Deb 2002 - fast-non-dominated-sort" (NSGA-II)_   
    (+) calculates all fronts   
 (o) iterative calculation   
 (-) compares every individual of the generation with all the other individuals of the generation   
 (-) collects information that is no further used (pn and Sp)   
 (-) O(N²)   
 (-) very slow   

 + _Option "Kung 1975 - Algorithm 4.1"_   
    (+) calculates only first Pareto front   
 (+) O(n(log n)^(d-2)) for d >= 4   
 (+) fast
 (o) recursive calculation

+ **GoalX**   
<GoalDescription>   