# Dump et load d'une base de données :

Recupérer les bons IDs des serveurs sur PmaControl, le premier correspond à la base source le deuxieme à la base à rafraîchir.

> Ce système utilise mydumper et myloader.


* le 1er paramètre : int, le serveur où on va effectuer le backup
* le 2er paramètre : int, le serveur où on va effectuer la restauration du backup précédent
* le 3eme paramètre : le nom de la base ou des bases à rafraichir. ("ALL" => toutes les bases)
* le 4eme paramètre : le répertoire où va être stocké le backup de manière temporaire sur le serveur ou se trouve PmaControl


```
./glial database databaseRefresh 162 5110 jira '/mysql/backup' --debug
./glial database databaseRefresh 162 5110 confluence '/mysql/backup' --debug
```
Ou la commande suivantes, mais comme il y a 2 DB pour avoir les metadata cohérente on va dumper toutes les bases et faire le restore que pour les 2 base de données spécifié. Mais cette dernière va prendre beaucoup plus de temps que les 2 précédentes, si les autres bases sont beaucoup plus grosses.

`./glial database databaseRefresh 62 110 'confluence,jira' '/mysql/backup' --debug`


> Il faut prendre en consideration que myloader désactive les binlogs pour importer les données donc si vous importer les données un Galera Cluster avec MariaDB cela marchera parfaitement et tous vos noeuds seront à jour, par contre si vous Galera Cluster avec MySQL 5.7, les autres nodes n'aurons que la définition des tables sans les données et votre cluster sera inconsitant.



***
# Savegarder spécifiquement une base de données 

`./glial database databaseDump 74 'jira' '/mysql/backup/jira' --debug`

***

# Réstaurer spécifiquement une base de données

`./glial database databaseLoad 74 'jira' '/mysql/backup/jira' --debug`



