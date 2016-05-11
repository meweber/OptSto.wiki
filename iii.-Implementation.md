This chapter describes and explains the implementation. <First we are going to have a look at the global structure of the code, followed by an in-detail-description of the algorithm for the initialization of the population as well as for the population evolution.>

## Global structure
The implementation is structured using the Model-view-controller pattern:
+ **Model:**
   + Definition of the data structure: individual, generation and evolution.
   + Definition of functions for the evaluation of the total distance and the total standing difference for individuals as well as generations.
   + A sorting function for the individuals of a generation.
   + Patterns for comparing two individuals.
+ **View:** 
Implementation of the majority of the text-based user interface as well as the visualization in form of diagrams:
   + Show the individuals of one generation in a diagram, distinguishing by color the individuals of the first Pareto front (in red), those of the second (in blue) and the rest (in green).

+ **Controller** 


## Modeling the problem
+ **DNA**   
In the code, the distribution of the given teams into two groups is represented as a one-dimensional matrix (i.e. a vector) of Boolean values. Following the genetic approach, we call it "DNA" <TODO: code citation>. As each team has to have the same number of members, each DNA has the same number of True- and False-values. For the matrix representation, we use the python numpy-library. We chose to represent the DNA as a numpy-matrix to later use the tactics of the numpy-library to calculate the total distances etc.

+ **Data input**   
As for the DNA, the distances as well as the team names and standing information are each represented as a numpy-matrix. They are global program values.

+ **Evaluation of the total distance**   
The total distance of one distribution (i.e. individual) is the total distance for the first group plus the total distance of the second group. For a group, the total distance is the sum of the distances that each group member has to cover to play once against each other member of the group. We calculate the total distance of a group by multiplying the DNA with the distance-matrix (i.e. "Dm") and the transposed DNA (i.e. "DNA.T"). Therefore we calculate the total distance of a individual as followed:   
_totalDistance = (DNA * Dm * DNA.T) + ((-DNA) * Dm * (-DNA).T)_

+ **Evaluation of the standing difference**   


## Genetic algorithm

### Evolution
Every next generation is based on its previous generation. We use a set of three techniques to obtain the individuals of the new (respectively next) generation:
+ **Retake best individuals**   
For the next generation we retake all the individuals of the previous Pareto front, respectively the best results of our previous generation.   
We have decided to do so (<im Gegensatz zu bspw. NSGA-II>), as we  [(+) Therefore we don't need an archive to store our best result (e.g. <name algorithms that do so>).]
   
+ **Produce individuals by mutation**   
In addition we create individuals by mutating the individuals of our last Pareto front.   
In detail, the mutation-algorithm works as followed: We calculate for each individual of the last Pareto front two random positions where its DNA is going to "mutate". Those two positions have to be of opposite value (therefore one position's value is "false" one is "true"). The next step is to create an individual with the same DNA with the exception of these two positions. If the position's value of the original had been "True", the copy's value at that position is "False" etc.   
In a nutshell, we create copies of the last Pareto individuals that have a "defect" compared to the original at two positions in the DNA (i.e. it's coding has swapped from "False" to "True" or from "True" to "False").
   
+ **Produce individuals by crossing**   
Last but not least, we create the rest of the individuals (...<information that there is a wished/defined amount of individuals per generation>) by crossing. We have three different crossing algorithms: First we cross all the members of the last Pareto front with each other. Second we cross the members of the last Pareto front with at least one random individual not being member of the last Pareto front. Third we cross randomly individuals with each other.

### Selection

## Visualization and text-based user interface

## Heuristic experience

## Solution / Results






## Initialization of the population
...

## Evolution algorithm ("genetic algorithm")

## Result
...