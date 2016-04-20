### Projet n°3 : Composition des poules pour un championnat

 
L’idée est d’utiliser un algorithme génétique pour répartir les équipes dans différents groupes d’un championnat. 
 
**Objectif** : La répartition idéale doit être un compromis entre d’une part la distance totale parcourue par les équipes au cours du championnat et l’équité2 sportive (équilibre des deux poules).
 
**Règle** : Les règles d’évolution (mutation, croisement), sont laissées à l’appréciation3 de l’étudiant. 
 
**Evaluation** : On fournit une matrice de distance entre les différentes équipes participant au championnat ainsi que pour chaque équipe, un niveau sportif. Le critère de distance est la distance totale parcourue par les équipes dans le championnat. Le critère d’équité sportive se fait en sommant la force des équipes au sein de chacun des groupes. Des critères plus fins pourront être expérimentés. 
 
**Application** : On envisagera dans un premier temps un cas simple de 18 équipes répartis en deux poules de 9 et jouant une fois chaque adversaire de la poule. Dans un second temps, on envisagera le cas d’un championnat à 12 équipes dont les équipes sont répartis en 2 groupes de 6 et 2 sous-groupes de 3 au sein de chaque groupe de 6. Les équipes se déplacement 2 fois chez chaque adversaire du sous-groupe, 1 fois chez chaque autre adversaires du groupe et 1 fois chez 3 des 6 adversaires de l’autre groupe. 


 
**On souhaite optimiser deux critères** :
La distance totale parcourue dans le cadre du championnat OU le temps total de conduite.
L’équilibre des deux poules.
 
La formule retenue est de diviser les équipes en 2 groupes de 9 ou chaque équipe joue en aller-retour (chaque équipe se déplace 1 fois chez chaque adversaire de la poule).
 
Pour ce qui est de l’estimation du niveau des poules, il y a deux approches possibles :
Soit on somme le niveau des équipes d’une poule et on vérifie que les poules sont équilibrés au global
Soit (mieux), on classe les équipe par niveau au sein de chaque poule et on somme les différences de niveau entre les équipe au même rang.

Par exemple, si on considère 8 équipes, les poules 1-4-5-8 et 2-3-6-7 d’un côté et 1-2-7-8 et 3-4-5-6 sont équivalentes au sens du premier critère (18 pts chacune) mais la première combinaison est plus équilibrée au sens du deuxième critère (4 pts contre 8 pour la deuxième).