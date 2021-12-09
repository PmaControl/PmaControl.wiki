# Introduction 

Afin d'améliorer les performances et d'avoir le maximum des données, les données sont stockées par type (int, float et text), cela permet de minimiser au maximum la base sur le serveur MySQL.

# Les tables

## La liste des tables utilisées pour le système : 

* ts_date_by_server
* ts_file
* ts_max_date
* ts_value_general_double
* ts_value_general_int
* ts_value_general_text
* ts_value_slave_double
* ts_value_slave_int
* ts_value_slave_text
* ts_variable


## les données brut sont stockées sur 6 tables : 

* ts_value_general_double
* ts_value_general_int
* ts_value_general_text
* ts_value_slave_double
* ts_value_slave_int
* ts_value_slave_text

Elles sont subdivisé par type de valeurs. Il y aura un seul `aria_block_size` par serveur, en revenche un serveur peux avoir plusieurs masters, du coup toutes les valeurs de 'SHOW SLAVE STATUS' seront seront dupliqué autant de fois que le serveur aura de master.


## Les type de fichiers

* ts_file

```
MariaDB [pma_new]> select * from ts_file;
+----+-----------+
| id | file_name |
+----+-----------+
|  3 | answer    | <-- correspond à SHOW GLOBAL STATUS
|  5 | database  |
|  2 | hardware  |
|  6 | service   |
|  1 | ssh_stats |
|  4 | variable  | <-- correspond à SHOW GLOBAL VARIABLES
+----+-----------+
```

A chaque run, on demande un "SHOW GLOBAL VARIABLES" on retire les valeurs qui change constamment, comme `gtid_binlog_pos`, avec ceux qui reste on génère un MD5 et on le compare à celui du précédent run.
Si les valeurs sont differentes on insert toutes les nouvelles valeurs dans les tables brut. Cela permet de minimiser l'espace de stockage.

## Les differentes valeurs : 

* ts_variable

```
MariaDB [pma_new]> select * from ts_variable limit 10;
+----+------------+------------------------------------------+--------+-----------+---------+------------+------------+
| id | id_ts_file | name                                     | type   | from      | radical | is_derived | is_dynamic |
+----+------------+------------------------------------------+--------+-----------+---------+------------+------------+
|  1 |          3 | ping                                     | DOUBLE | server    | general |          1 |          1 |
|  2 |          4 | aria_block_size                          | INT    | variables | general |          1 |          1 |
|  3 |          4 | aria_checkpoint_interval                 | INT    | variables | general |          1 |          1 |
|  4 |          4 | aria_checkpoint_log_activity             | INT    | variables | general |          1 |          1 |
|  5 |          4 | aria_force_start_after_recovery_failures | INT    | variables | general |          1 |          1 |
|  6 |          4 | aria_group_commit                        | TEXT   | variables | general |          1 |          1 |
|  7 |          4 | aria_group_commit_interval               | INT    | variables | general |          1 |          1 |
|  8 |          4 | aria_log_file_size                       | INT    | variables | general |          1 |          1 |
|  9 |          4 | aria_log_purge_type                      | TEXT   | variables | general |          1 |          1 |
| 10 |          4 | aria_max_sort_file_size                  | INT    | variables | general |          1 |          1 |
+----+------------+------------------------------------------+--------+-----------+---------+------------+------------+
```

## Les 5 dernières valeurs pour chaque serveur / fichier

* ts_max_date

Afin d'accéder rapidemment aux données nous stockons un index qui contient les 5 dernières réference par serveur et par type de fichier.
Cela permet d'effectuer des tests très rapidement sur tout changement de comportement sur un serveur.

l'index est fait sur la/le date/time du dernier enregistrement pour le type de fichier (`ts_file`).


## Toutes les dates d'exécution

* ts_date_by_server

```
MariaDB [pma_new]> select * from ts_date_by_server limit 10;
+---------+-----------------+------------+---------------------+
| id      | id_mysql_server | id_ts_file | date                |
+---------+-----------------+------------+---------------------+
| 6044821 |               1 |          3 | 2019-02-04 00:00:00 |
| 6044914 |               1 |          3 | 2019-02-04 00:00:20 |
| 6045007 |               1 |          3 | 2019-02-04 00:00:40 |
| 6045098 |               1 |          3 | 2019-02-04 00:01:00 |
| 6045188 |               1 |          3 | 2019-02-04 00:01:20 |
| 6045282 |               1 |          3 | 2019-02-04 00:01:41 |
| 6045375 |               1 |          3 | 2019-02-04 00:02:01 |
| 6045468 |               1 |          3 | 2019-02-04 00:02:21 |
| 6045558 |               1 |          3 | 2019-02-04 00:02:41 |
| 6045650 |               1 |          3 | 2019-02-04 00:03:01 |
+---------+-----------------+------------+---------------------+
10 rows in set (0.018 sec)
```

A chaque fois que l'on va enregistrer un jeu de données par type de fichier (`ts_file`) nous enregistrons la date correspondante aux tables : `ts_value_(general|slave)_TYPE` le but est de grouper les données par RUN plus facilement, toujours avec la notion d'index afin d'y récupérer les éléments le plus rapidement possible.


# Le moteur

## La queue

la queue est testable via la commande suivante :

<code>
./glial agent check_queue 21671
</code>


## Les worker

Lancement des worker en mode manuel avec la commande : 

<code>
./glial agent check_queue 21671
</code>



## l'intégration

# Extraction des données

## Introduction
Afin d'extraire facilement les données une librairie `Extraction` a été créer. Celle si à pour but d'éviter les erreurs et de simplifier grandement la recherche dans ces tables ou les données sont stocké à plat.

Par ailleurs cette bibliothèque à été optimisé à l'extrême afin d'utiliser les bons index, et d'améliorer les temps de reponses au maximum. Pour information pour une centaines de serveurs monitoré pendant un mois nous arrivons à une centaine de Go, soit 20 000 000 000 de lignes dans la table : `ts_value_general_int`.

la bibliothèque se trouve ici :  `use App\Library\Extraction;` à inclure en début de controller


## Utilisation

### Liste des méthodes

* display
* extract
* getIdVariable
* getServerList
* graph

#### display

* **variable** _array_ : un tableau qui contient toutes les données qui vont rechercher (elles doivent correspondre avec la liste dans `ts_variable`, si une valeur à le même nom il faut la prefixer en fonction de la provenance en la concaténant avec '::'. exemple : "serveur::ping"
* **id_mysql_server** _array_ : (optionel) un tableau qui  contient la liste des id serveur (voir `mysql_server`), si cette élément est vide nous alons récupérer la liste complète des serveurs
* **date** _(optionel) _
  * _array_ : on va chercher entre les 2 dates, la première étant la date la plus ancienne et la seconde la date la plus récente (si **range** est à false)
  * _array_ : on va chercher toutes les dates lister (si **range** est à true)
  * _string_ : pour chercher tous les éléments depuis un période 
    * 1 DAY
    * 15 MINUTE
    * 1 WEEK
* **range** _boolean_ _(optionel)_ : voir les impactes avec le champs **date**
* **graph** _boolean_ _(optionel)_ : si c'est a true on va automatiquement regrouper les données par variable, pour générer automatiquement les données au format JSON directement exploitable par `Chart.js`.
* ****
  

Utilise la méthode `extract` qui va remettre en forme les données à plat sous forme d'un tableau par serveur

#### extract

