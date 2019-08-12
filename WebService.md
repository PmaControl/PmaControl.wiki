# Ajouter un utilisateur pour le webservice


```
cat > /tmp/webservice.json << EOF

{
"webservice": [{
    "user": "webservice",
    "host": "%",
    "password": "my_secret_password",
    "organization": "68Koncept"
  }]
}
EOF

```



> ./glial Webservice addAccount /tmp/webservice.json --debug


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


# Ajouter automatiquement un server MySQL via le webservice



