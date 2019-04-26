# Introduction 

Afin d'améliorer les performances et d'avoir le maximum des données, les données sont stockées par type (int, float et text), cela permet de minimiser au maximum la base sur le serveur MySQL.

## La luste des tables utilisé pour les systèmes : 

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

## Les type de fichiers

* ts_file

```
MariaDB [pma_new]> select * from ts_file;
+----+-----------+
| id | file_name |
+----+-----------+
|  3 | answer    |  <-- correspond à SHOW GLOBAL STATUS
|  2 | hardware  |
|  1 | ssh_stats |
|  4 | variable  |  <-- correspond à SHOW GLOBAL VARIABLES
+----+-----------+
```gtid_binlog_pos

A chaque run, on demande un "SHOW GLOBAL VARIABLES" on retire les valeurs qui change constammenet, comme `gtid_binlog_pos`, avec ceux qui reste on génère un MD5 et on le compare à celui du précédent run.
Si les valeurs sont differentes on insert toutes les nouvelles valeurs dans les tables brut. Cela permet de minimiser l'espace de stockage.

## Les differentes valeurs : 

* ts_variable

```MariaDB [pma_new]> select * from ts_variable limit 10;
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




