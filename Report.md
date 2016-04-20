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
 (-) very slow   

 + _Option first half of "Deb 2002 - fast-non-dominated-sort" (NSGA-II)_   
    (+) calculates only first Pareto front   
 (o) iterative calculation   
 (-) compares every individual of the generation with all the other individuals of the generation   
 (-) collects no further used information (pn and Sp)   
 (-) ???O(N²)???   
   
 + _Option "Kung 1975 - Algorithm 4.1"_   
    (+) calculates only first Pareto front   
 (+) O(n(log n)^(d-2)) for d >= 4   
 (+) fast
 (o) recursive calculation

+ **GoalX**   
<GoalDescription>   
   
   
## Implementation
**Global structure**   

**Initialization of the population**   

**Algorithm for "evolution"**   

+ **Reproduction**   

+ **Mutation**

## How we achieved the goals
