# Objectif TP1:

### Question: Pourquoi utiliser 2 jeux de données : test et train ?

Un algorithme de machine learning se décompose en deux étapes successives : 
    * la phase d'apprentissage : sur le jeux d'entrainement
    * la phase de validation : sur le jeux de test. 
Utiliser deux jeux de données différents permets d'éviter le phénomène de sur entrainement -over fitting en anglais - qui constiste construire un alogrithme qui ne repondra correctement que sur des données ressemblant fortement au donnée sur lequel il a été entrainé. 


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

Question: Que fait le layer Conv2D
La couche Conv2D permets de découper l'image en une série de sous image de 5x5 px (configurable avec le kernel-size)
L'algorithme va se déplacer a la manière d'un curseur de gauche a droite et de haut en bas. Il va se déplacer pixel par pixel

Question: Quel est l'intéret de cette étape ? Conv2D

-

Question: Que fait cette couche ? MaxPooling
La couche MaxPooling va récupéré la valeur la plus forte parmis les pixels de notre image.

Question: Quelle est l'intéret de cette étape ? MaxPooling
L'intéret et de retirer les données parasites de notre image pour avoir un contenu plus facilement interprétable pour la suite

Question: Que fait la couche Flatten ?
La couche Flatten permets d'applatir les différentes couches en une.

## Les layers

Question: Rappeler les différents layers que vous avez utiliser jusqu'a présent.
Utiliser le layer dropout, que fait-il ? Comment l'utiliser

Conv2D / MaxPooling / Flatten / Dense

Le layer dropout permets d'ignorer des neurones choisis au hasard durant la phase d'entrainement.
(C'est une solution pour éviter le sur entrainement (overfitting))

Question: Quelles sont les paramètres du model sur lesquel vous pouvez influer ?

rate: On peut définir le pourcentage de neurones a ignorer durant la phrase d'entrainement
noise_shape: On peut définir la forme d'input de notre réseau de neurones
seed: On peut indiquer un seed pour que le comportement du DropOut soit pré définis (le seed est crée aléatoirement)

Question: Lesquels permettent de modifier la topologie de votre réseau ?
Le rate/seed

Question: Lesquels permettent de modifier l'apprentisage du réseau ?
noise_shape/seed/rate

Question: Comment évaluer la qualité d'un modèle ?
Avec une liste de suite de paramètre et un jeu de données de test on calcul son accuracy score
(En testant automatiquement les différentes valeurs des paramètres et en calculant l'accuracy score pour chaqu'un permettra de définir les paramètres les plus adaptés
# Objectif TP1:

Question: Pourquoi utiliser 2 jeux de données : test et train
On peux décomposer un algorithme de machine learning en deux étapes successives . 
Un set de train permet d'entrainer le réseau de neuronne pour
qui possède une base pour donner des prédictions sur les prochains jeux de données.

Le set de test permet de tester le réseau de neuronne pour obtenir un score de précision
et ainsi le comparer avec d'autre réseau de neuronne

Question: Combien d'image dans le jeux de données ?

Avec les informations données précédements on peut voir que le set de train et de 60 000 images
et le set de test est de 10 000 images soit un total de 70 000 images dans le jeux de données

Question: Quelle est le type de problème à résoudre ?
Ici notre réseau de neuronne devra s'occuper d'identifié un numéro dans une image (plus ou moins parazité)

Question: Pourquoi déclarer une dimension supplémentaire ?

-

Question: Pourquoi diviser par 255 ?
Les nombres contenu dans la matrice sont compris entre 0 et 255 donc cela permets d'obtenir un pourcentage

Question: Que fait cette couche ? Conv2D
La couche Conv2D permets de découper l'image en une série de sous image de 5x5 px (configurable avec le kernel-size)
L'algorithme va se déplacer a la manière d'un curseur de gauche a droite et de haut en bas. Il va se déplacer pixel par pixel

Question: Quel est l'intéret de cette étape ? Conv2D

-

Question: Que fait cette couche ? MaxPooling
La couche MaxPooling va récupéré la valeur la plus forte parmis les pixels de notre image.

Question: Quelle est l'intéret de cette étape ? MaxPooling
L'intéret et de retirer les données parasites de notre image pour avoir un contenu plus facilement interprétable pour la suite

Question: Que fait la couche Flatten ?
La couche Flatten permets d'applatir les différentes couches en une.

## Les layers

Question: Rappeler les différents layers que vous avez utiliser jusqu'a présent.
Utiliser le layer dropout, que fait-il ? Comment l'utiliser

Conv2D / MaxPooling / Flatten / Dense

Le layer dropout permets d'ignorer des neurones choisis au hasard durant la phase d'entrainement.
(C'est une solution pour éviter le sur entrainement (overfitting))

Question: Quelles sont les paramètres du model sur lesquel vous pouvez influer ?

rate: On peut définir le pourcentage de neurones a ignorer durant la phrase d'entrainement
noise_shape: On peut définir la forme d'input de notre réseau de neurones
seed: On peut indiquer un seed pour que le comportement du DropOut soit pré définis (le seed est crée aléatoirement)

Question: Lesquels permettent de modifier la topologie de votre réseau ?
Le rate/seed

Question: Lesquels permettent de modifier l'apprentisage du réseau ?
noise_shape/seed/rate

Question: Comment évaluer la qualité d'un modèle ?
Avec une liste de suite de paramètre et un jeu de données de test on calcul son accuracy score
(En testant automatiquement les différentes valeurs des paramètres et en calculant l'accuracy score pour chaqu'un permettra de définir les paramètres les plus adaptés
