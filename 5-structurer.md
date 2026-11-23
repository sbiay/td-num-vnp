---
mainfont: Alegreya
title: Structurer les données en plusieurs tables
date: 1^er^ semestre 2026-2027
author: sebastien.biay@univ-nantes.fr
---

Structurer les données en plusieurs tables
=====

Plan :

1. [Principes des données relationnelles](#t1)
	1. [Les formes de structurations ](#t1-1)
	2. [Modèle en tables ](#t1-2)
	3. [Avantages et inconvénients du modèle en table ](#t1-3)
2. [Relation multiple par une table de relation](#t2)
	1. [Table des matériaux ](#t2-1)
	2. [1. Transformer les données ](#t2-2)
	3. [2. Identifier chaque matériau ](#t2-3)
	4. [Créer de nouvelles tables ](#t2-4)

<!--FINET-->



<a id='t1'/>

# Principes des données relationnelles
[comment1]: <1> (TITRE1)

<a id='t1-1'/>

## Les formes de structurations 

### <2>

De la structuration des données dépendent les possibilités d'exploitation **3 modèles logiques** de structuration des données existent :

1. Modèles en tables
2. Modèle en arbre
3. Modèle en graphe


<a id='t1-2'/>

## Modèle en tables 

### <3>

- *Mode de structuration* :

	- **Entité** : prend la forme d'une *table* (*feuille* dans les logiciels de tableur)
	- **Enregistrement** : prend la forme d'une ligne : 
	- **Attribut** ou *champ* : prend la forme d'une colonne

- *Formats de fichiers* :

	- **CSV** --- *comma separated values*

	- **SQL** --- *Structured query language* (format professionnel pour la structuration, les requêtes)


### <4>

- *Mode de structuration* : parent-enfant(s)

- *Format de fichier fréquemment associé* :

	- **XML**
	- **Json**

- *Langage de requête (recherche, modification)* :

	- XML	=> XSLT, Xquery
	- Json	=> Javascript

- Exemple de [fichier XML](https://madoc.univ-nantes.fr/mod/resource/view.php?id=3177550) (chercher l'id. `P25564518`)


### <5>

- *Mode de structuration* : triplet sujet-prédicat-objet
- *Format de fichier fréquemment associé* : **XML-RDF**
- *Langage de requête* : Sparql


![](/home/sbiay/illustrations-cours/documents-divers/bdd/exemple_graphe_1.jpg)


Données en graphe de la BnF


-->


<a id='t1-3'/>

## Avantages et inconvénients du modèle en table 

### <6>

- Simplicité de conception et d'utilisation :skip 

	- Facile à comprendre, structuration de données lisible
			- Facile à créer, compléter, modifier
			- Les logiciels de tableur suffisent
			- Formats de fichiers très partagés
		
- Risque majeur : déstructurer ses données

- Pour les projets importants, privilégier le transfert vers un système de type SQL comme [Heurist](https://heuristnetwork.org/5417/10746)


<a id='t2'/>

# Relation multiple par une table de relation
[comment5]: <6> (TITRE1)


<a id='t2-1'/>

## Table des matériaux 

### <7>


[comment7]: <7> (**Passons aux matériaux** : ils sont regroupés dans un seul champ --C--, mais on voit que les valeurs sont multiples.)

[comment8]: <7> (Tous les ponts de ces exemples sont constitués de plusieurs matériaux. Est-ce un problème de les organiser ainsi ? Cela permet de trouver l'information, mais si l'on veut porter une attention particulière aux matériaux dans notre corpus, si on a pour objectif de permettre de trier des résultats de notre base par facettes selon les matériaux, alors il faut leur donner une table séparée.)

[comment9]: <7> (Maintenant, comment mettre en relation plusieurs ponts avec plusieurs matériaux ?)

[comment10]: <7> (Il sera nécessaire de créer une **table de relation**.)

Commencer par isoler les données dans une nouvelle feuille brouillon :

1. Filtrer la colonne **materiau_du_gros_oeuvre** (N) pour ne pas avoir de donnée vide

2. Copier dans une nouvelle feuille brouillon :

	- identifiant
	- materiau_du_gros_oeuvre


### <8>

Pour créer la relation multiple entre pont et matériaux, il faut procéder en trois étapes :

1. Transformer les données pour parvenir à des **relations 1-1** : *1 identifiant de pont pour 1 matériau*

2. Créer un **identifiant** pour chaque matériau

3. Créer la **table** des matériaux


<a id='t2-2'/>

## 1. Transformer les données 

### <9>

Pour avoir sur chaque ligne un identifiant et un seul matériau, on fait appel aux **expressions régulières**

- Copier toutes les données (sans les en-têtes) dans [Sublime Text](https://www.sublimetext.com/download)

- On veut remplacer chaque point-virgule par l'identifiant du début de la ligne

- Find : `([IP]A\d+)(\t[^;\n]+);\s?` 
- Replace with : `$1$2\n$1\t`


<span info="coupure">

<!--Version avec Notepad-->

Pour avoir sur chaque ligne un identifiant et un seul matériau, on fait appel aux **expressions régulières**

- Copier toutes les données (sans les en-têtes) dans [Sublime Text](https://www.sublimetext.com/download)

- On veut remplacer chaque point-virgule par l'identifiant du début de la ligne

- Find : `([IP]A\d+)(\t[^;\r]+);\s?` **NB** : ne pas copier-coller le signe `^` dans Notepad++ ; il faut le retaper à la main

- Replace with : `$1$2\r\n$1\t`

</span>


### <10>

- Vérifier la propreté du résultat (nettoyer à la main si besoin)
- Il y a des espaces invisibles en fin de ligne

	- Find : `\s\n`
	- Replace All : `\n`

<span info="coupure">

<!--Version avec Notepad-->

- Vérifier la propreté du résultat (nettoyer à la main si besoin)
- Il y a des espaces invisibles en fin de ligne

	- Find : `\s\r`
	- Replace All : `\r`

</span>


<a id='t2-3'/>

## 2. Identifier chaque matériau 

### <11>

La feuille obtenue est une **table de relations** ; on la renomme : `Relations_matérialité`

À présent, on souhaite créer le thésaurus des matériaux, qui ne devra contenir aucun doublon et où chaque matériau aura son identifiant.

On doit donc trouver une méthode pour créer des identifiants


### <12>

- Trier la colonne des matériaux
- Dans une nouvelle colonne **id_matériau** inscrire la première valeur pour le premier matériau : `1`

- Pour générer l'identifiant de l'enregistrement suivant j'écris la formule : `=SI(B3=B2;C2;C2+1)`


### <13>

- Renommer la colonne A : `id Pont`
- Insérer une nouvelle colonne en B
- Y copier-coller le contenu de la colonne `id_matériau` pour transformer les formules en **valeurs** (copier-coller avec un **Ctrl + Maj + V** et cliquer sur valeurs seulement)
- Supprimer la colonne D


### <14>

- Dans une feuille brouillon, copier-coller tous les matériaux avec leurs identifiants
- Supprimer les doublons

	- Sélectionner toutes les données
	- **Données** > Plus de filtres > Filtre standard
	- Nom de champ : aucun(e)
	- Options : sans doublon

- Copier le résultat dans une nouvelle feuille à nommer : `Matériaux`

- Remplacer la colonne C de la feuille **Relation matérialité** par une formule RECHERCHEV permettant d'afficher le matériau selon son identifiant


### <15>


Félicitations !!!

Vous êtes devenus de véritables ingénieurs de la donnée patrimoniale !

Et avez d'ores-et-déjà obtenu **14 points** pour l'évaluation !
 à condition d'avoir bien accompli les tâches précédentes et de remettre un fichier propre (supprimer les tables ayant servi de brouillon, par exemple).


<a id='t2-4'/>

## Créer de nouvelles tables 

### <16>

- Filtrer les données pour les limiter au département de la **Sarthe**

- Pour avoir 17/20 : créer une table spécifique pour les **Personnes** :
	
	- *Attention* : la même personne a pu intervenir sur plusieurs ponts, c'est donc une relation multiple, comme les matériaux
	
	- *Conseil* : travailler à la main sera plus efficace qu'avec des expressions régulières

- Pour avoir 20/20 : créer une table pour les **Datations**


### <17>


Vous pouvez me poser des questions à tout moment si vous avez un doute sur la marche à suivre.

Il faut me remettre les fichiers le **14 décembre au plus tard**.