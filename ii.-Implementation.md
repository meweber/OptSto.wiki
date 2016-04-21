This chapter describes and explains the implementation. First we are going to have a look at the global structure of the code,, followed by an in-detail-description of the algorithm for the initialization of the population as well as for the population evolution.

## Global structure
The implementation is structured using the Model-view-controller pattern. In the following we explain in global which tasks every of these fulfill:

**Model**   
...

**View**   
...

**Controller**   
...

## Initialization of the population
...

## Evolution algorithm
Every next generation is based on its previous generation. We use a set of three techniques to obtain the individuals of the new (respectively next) generation:
+ **Retake best individuals**   
For the next generation we retake all the individuals of the previous Pareto front, respectively the best results of our previous generation.   
[(+) Therefore we don't need an archive to store our best result (e.g. <name algorithms that do so>).]

+ **Produce individuals by crossing**   
...<explain crossing algorithm for the generation of children>

+ **Produce individuals by mutation**   
...<explain mutation algorithm for the generation of children>