# Objectif TP1:

### Question: Pourquoi utiliser 2 jeux de données : test et train ?

Un algorithme de machine learning se décompose en deux étapes successives : 

* la phase d'apprentissage : sur le jeux d'entrainement
* la phase de validation : sur le jeux de test. 
Utiliser deux jeux de données différents permets d'éviter le phénomène de sur entrainement -overfitting en anglais - qui constiste construire un alogrithme qui ne repondra correctement que sur des données ressemblant fortement au donnée sur lequel il a été entrainé. 


### Question: Combien d'image dans le jeux de données ?

Avec les informations données précédemment on peut voir que le set de train est de 60 000 images
et le set de test de 10 000 images soit un total de 70 000 images dans le jeux de données.

### Question: Quelle est le type de problème à résoudre ?

Le jeu de donnée contient d'un coté des images de chiffres, d'un autre coté, la valeur du chiffre dans l'image : la réponse attendue. 

La réponse contient un nombre fini le choix : 0, 1, 2, 3, 4, 5, 6, 7, 8, 9. 

Le problème à résoudre est donc le suivant : Pour une image ( photo de chiffre) donnée quel est le numéros représenté dessus ? 
**C'est un problème de classification**


### Question: Pourquoi déclarer une dimension supplémentaire ?
Dans le réseau de neurones que nous allons modéliser nous allons multiplier l'image pour lui appliquer des filtres différents à l'aide du layer "CONV2D" pour cela nous rajoutons 1 nouvelle dimension. 

### Question: Pourquoi diviser par 255 ?
Les nombres contenus dans la matrice sont compris entre 0 et 255, comme ils représentent des pixel. nous simplifier les calcul nous travaillons entre 0 et 1. 

### Question: Que fait le layer Conv2D

Question: Quel est l’intérêt de cette étape ? 
Ce layer permet de à la fois de ... et de ....


### Question: Que fait cette couche ? MaxPooling

### Question: Quelle est l'intéret de cette étape ? MaxPooling


### Question: Que fait la couche Flatten ?

## Les layers

### Question: Rappeler les différents layers que vous avez utiliser jusqu'à présent.

Conv2D / MaxPooling / Flatten / Dense

### Utiliser le layer dropout, que fait-il ? Comment l'utiliser

Le layer dropout permets d'ignorer des neurones choisis au hasard durant la phase d'entrainement.
(C'est une solution pour éviter le sur entrainement (overfitting))
* rate: On peut définir le pourcentage de neurones à ignorer durant la phrase d'entrainement
* noise_shape: On peut définir la forme d'input de notre réseau de neurones
* seed: On peut indiquer un seed pour que le comportement du DropOut soit pré définis (le seed est crée aléatoirement)

Question: Quelles sont les paramètres du model sur lesquels vous pouvez influer votre modèle?


Question: Lesquels permettent de modifier la topologie de votre réseau ?

Question: Lesquels permettent de modifier l'apprentissage du réseau ?


Question: Comment évaluer la qualité d'un modèle ?
 - accuracy score
