# Glial le framework

## Pourquoi ?

Le but de cette article est de vous faire comprendre comment marche Glial et d'avoir les bases afin que cela améliorer vos contribution sur PmaControl.

## Introduction

Glial est un framework PHP __HMVC__, dévlopé par le même autheur, le but du framwork de ce Framework sont les suivants : 

* Simple à comprendre (le moteur ne fait pas plus que quelques dizaine de fichiers PHP)
* Facile à prendre en main
* Convention plutôt que de la configuration à outrance
* Ne pas avoir à apprendre un nouveau langage
* Structure en mode BLOC
* Les Bloc peuvent s'inclurent les uns dans les autres, (un même bloc peut-être appeller plusieurs fois)
* Tous ce qui sert à une application métier est déjà inclus (auth, acl, internationalisation, BDD, etc...)

## Fonctionement d'un BLOC

Un bloc (MVC) est composé, d'un controlleur, d'une vue et d'un modèle ; les deux derniers sont optionels.

* Le controller : contient seulement l'intelligence du système
* La vue : contient uniquement l'affichage de la page, mise en forme, etc...
* Le modèle : contient des fonctions logique qui peuvent être utilisé dans toute l'application

Les BLOC sont des 2 types differents : 
* Un root
* Une feuille

Tous les blocs peuvent être l'un et l'autre, la seule difference est quel le BLOC root, c'est lui qui est apeller depuis l'url du navigateur ou depuis la ligne de commande.
Une fois se BLOC executer ce dernier peut apeller depuis sa vue, d'autre BLOC qui eux même peuvent a leur tour en appeller d'autre.
Afin d'habiller la page (en mode graphique), le controller peut selelection un layout (spécifique ou par défault) via 
```php
$this->layout_name = "nom du layout";
```
par default le layout : `_application/layout/default.layout.php_` sera sélectioné


## Fonctionement général


### Les principaux fichiers


```
Glial/Basic.php
Glial/Bootstrap.php
Glial/Router.php
Glial/Synapse/Config.php
Glial/Synapse/Controller.php
Glial/Synapse/FactoryController.php
Glial/Synapse/Validation.php


### Décomposition de l'url

> www.example.com/en/server/main

* www.example.com : le nom de domaine (DNS)
* en : la langue utilisé pour votre application
* Controlleur :`
   * server : le nom du controller, correspond la class <code>Server</code> et au fichier (application/controller/Server.controller.php)
   * main : le nom de la method de la class
 * La vue : 
   * le fichier PHP se trouve ici : application/view/Server/main.view.php

### Hiérarchie

* [your app]> index.php
  * [Glial]> Bootstrap.php
    * [Glial]> Import des fichiers de config (configuration/*.php)
    * [Glial]> Chargement des modules des bases (ACL, AUTH, I18n, Routeur, FactoryController, Monolog)
    * [Glial]> mode ligne de commande ou graphique ?
    * [Glial]> AUTH Test / Login Password
      * [Glial]> 


## Menu

Le menu est stocké dans la base de données par un arbre de représentation intervalaire. c'est a dire que cela  ne marche pas classiquement comme un arbre récurssif (même si cette structure est présente aussi). En effet pour fonctioner celle-ci a besoin de deux colones au lieu d'une, une borne gauche et un borne droite.

L'intéret majeur de cette structure est que la lecture des éléments est très rapide.

exemple: (Avantages)

- Connaître le nombre d'élément en dessous d'une grappe
- Généré un fil d'ariane (un select simple suffit)
- Générer un menu complet (un SELECT trier par la borne de gauche)

Les inconvéniants : 

- Les modifications car ils faut modifier toutes les lignes dans l'interval
- l'ajout en début

> Lors de la première insertion, il est plus intéressant d'insérer les éléments dans l'ordre afin d'avoir le moins possible d'élément à déplacer.








## L'implémentation




