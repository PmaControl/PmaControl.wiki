> ./glial Webservice addAccount /path/to/config.json --debug


Une fois excuter vous devez voir la ligne dans la table :


```

MariaDB [pmacontrol]> SELECT * FROM `webservice_user`;
+----+-----------+------+------+------------------------------------------------------------------------------------------+------------+
| id | id_client | user | host | password                                                                                 | is_enabled |
+----+-----------+------+------+------------------------------------------------------------------------------------------+------------+
|  1 |         2 | salt | %    | 3mVA2E0_DjWzECMA9uRmVMAPiVXdVCIjTfNHOGc3YLSkx8dc83tDZe9wnK3YhJMWTmpkMZMxSnZTVFZrZUV3Mz,, |          1 |
+----+-----------+------+------+------------------------------------------------------------------------------------------+------------+
1 row in set (0.000 sec)


```