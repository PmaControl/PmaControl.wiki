Editer le fichier suivant avec vi ou votre éditeur favoris : 
```bash
vi configuration/db.config.ini.php
```
remplir la configuration minimal pour PmaControl comme ce qui suit : 

```ini
;[name_of_connection] => will be acceded in framework with $this->di['db']->sql('name_of_connection')->method()
;driver => list of SGBD avaible {mysql, pgsql, sybase, oracle}
;hostname => server_name of ip of server SGBD (better to put localhost or real IP)
;user => user who will be used to connect to the SGBD
;password => password who will be used to connect to the SGBD
;database => database / schema witch will be used to access to datas`


[pmacontrol]
driver=mysql
hostname=127.0.0.1`
user=root
password='my_secret_password'
database=pmacontrol
```

Afin de regénérer l'intégralité du fichier vous devez lancer la commande suivante : 

 

```bash
./glial control updateConfig`
```








