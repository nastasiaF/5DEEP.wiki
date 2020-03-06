# Quelques définitions 

### Perceptron 
Un algorithme, un classifieur linéaire. 
* Entrée : x=(x1,  ,xn)
* Sortie :
  * 1 si sum( x*w ) > seuil où w = (w1, ,wn) appellés les coefficients synaptiques. 
  * 0 sinon

### Loss ou coût : Erreur

#### La fonction de coût 
La fonction qui permet de mesurer l'erreur entre une variable et son estimateur. 

Par exemple : l'erreur quadratique ( square error ), l'entropie conjointe (cross entropy), l'erreur de décision (decision error )...
 
### Une fonction d'activation
Fonction qu'il détermine l'activation d'un neurone. 

* Exemple de fonction d'activation 
  * Linéaire : Pour faire des classifieurs linéaire
  * Fonction indicatrice : 0 ou 1
  * Sigmoid 
  * Relu : Rectified linear unit


