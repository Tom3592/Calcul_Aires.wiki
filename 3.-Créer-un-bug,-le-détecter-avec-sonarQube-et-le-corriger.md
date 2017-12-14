## Objectifs

* simuler à travers un scénario simple l'utilisation "au quotidien" de sonarQube
* les étapes de ce scénario sont:
  - créer une branche dans git 
  - simuler une correction de code
  - débuter le développement d'une fonctionnalité
  - créer ensuite un bug de fuite mémoire
  - le détecter avec les messages de sonarQube
  - corriger le bug et s'assurer de la qualité du code final

## Pre-requis

* la branche master de [Calcul_Aires](https://github.com/ExemplesDev/Calcul_Aires.git) a été téléchargée 
* la compilation et les outils qualité fonctionnent
* le tableau sonarQube a été deja crée


## Creation d'une branche temporaire et correction d'un bug

S'assurer que l'environnement git est à jour: `git status`
Créer une branche et s'y placer: `git checkout -b des_corrections`

Afin que le test unitaire TEST_F(TriangleTest, test_aire) se termine avec succes,
mofifier la fonction Triangle::aire () dans triangle.cpp:

``` c++
int Triangle::aire () const {
	int aire;

	// Calcul corrigé !	
	aire = largeur * hauteur / 2;

	return aire; 
};
```
S'assurer que la génération est OK et que tous les tests unitaires se terminent avec succès:

```
$ make
$ ./build/test_Triangle
$ ./build/test_Rectangle
```

Vérifier qu'il n'y a pas de bugs majeurs dans le tableau de bord SonarQube:

` make sonar`

![](https://user-images.githubusercontent.com/34059576/33943362-2dc47132-e019-11e7-8cde-14b746c6c317.png)

Etiquetter cette configuration de fichiers dans une version "0.1" (qui sera "poussée" dans GitHub):
```
$ git commit -a -m "correction de l aire du triangle"
$ git push

$ git tag -a 0.1 -m 'tous les tests unitaires fonctionnent et aucun bug majeur !'
$ git push --set-upstream origin des_corrections
$ git push origin 0.1

```

## Creation d'une fuite mémoire

Imaginons le développement d'une nouvelle fonctionnalité:

ecrire le test unitaire: la fonction devrait retourner la valeur "0":

_test_Triangle.cpp_:

``` c++
TEST_F(TriangleTest, test_nouvelleFonction) {
	Triangle T1(0,0);
	EXPECT_EQ(T1.nouvelleFonction(), 0);
}
```

Implémentation avec bugs liés à la mémoire

_Triangle.h_:
``` c++
    int nouvelleFonction () const;
```

_Triangle.cpp_

``` c++
int Triangle::nouvelleFonction () const {

	int a;
	int* p = new int[10000];
	// delete [] p;
	
	return a*largeur;

};
```

Répéter les commandes ci-dessus: tous les tests unitaires sont OK !

S'assurer que la génération est OK et que tous les tests unitaires se terminent avec succès:

```
$ make
$ ./build/test_Triangle
$ ./build/test_Rectangle
$ make sonar
```

## Détection du bug dans sonarQube

Le tableau de bord de sonarQube affiche 3 bugs majeurs:

![](https://user-images.githubusercontent.com/34059576/33943378-35504d22-e019-11e7-88cb-90b330d5e04f.png)

## Résolution du bug

Il suffit d'initialiser la variable _a_ et de supprimer le tableau _p_:

_Triangle.cpp_

``` c++
int Triangle::nouvelleFonction () const {

	int a=0;
	int* p = new int[10000];
	delete [] p;
	
	return a*largeur;

};
```
Marquer le code correspondant apres s etre assuré que tous les tests unitaires se terminent avec succès et qu'il n'y a plus de bugs majeurs:


```
 $ git commit -a -m "corrections de la nouvelle fonction pour le triangle" 
 $ git push
 $ git tag -a 0.2 -m 'ajout d une nouvelle fonction'
 $ git push origin 0.2
```
