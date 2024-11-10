
__PmaControl__ is an high availability solution to manage and monitor MariaDB and MySQL & Percona Server 4.1 or later.

The main features are:
 * Monitoring (replication, cluster)
 * Tools for DBAs
 * Reporting for developer
 * Topology detection
 * Change slave in grap of Master / Slave (without GTID)
 * Replication best practice enforcement
 * Multiple cluster management
 * Proxy integration (ProxySQL, MaxScale, HAProxy, Spider)
 * Tools on databases 


## Installation : 
* [Manuellement](https://github.com/PmaControl/PmaControl/wiki/Install)
* [Debian 10](https://github.com/PmaControl/PmaControl/wiki/New-install-on-Debian-10-(Buster))
* [Debian 11](https://github.com/PmaControl/PmaControl/wiki/New-install-on-Debian-11-(Buster))
* [Debian 12](https://github.com/PmaControl/PmaControl/wiki/New-install-on-Debian-12)

* [Ubuntu 18.04](https://github.com/PmaControl/PmaControl/wiki/New-install-with-Ubuntu-18.04)
* [Ubuntu 20.04](https://github.com/PmaControl/PmaControl/wiki/New-install-with-Ubuntu-20.04)



## Dépannage



## Outils (Développeur) :


## Outils (DBA) : 

* [Purger et archiver les données obsolètes](https://github.com/PmaControl/PmaControl/wiki/Cleaner) 
* [Ajouter les champs par DEFAULT]

## Outils (Interne à PmaControl) : 

* [Déploiement de clef SSH](https://github.com/PmaControl/PmaControl/wiki/D%C3%A9ploiement-de-clef-SSH)
* [Créer un compte super administrateur](https://github.com/PmaControl/PmaControl/wiki/Create-administrator)


## Sauvegarde : 


## Développement : 

* [Greffons](https://github.com/PmaControl/PmaControl/wiki/Plugin-structure)
* [Comment marche le stockage des timeseries](https://github.com/PmaControl/PmaControl/wiki/Les-donn%C3%A9es-brut)
* [Extraire les tables de références pour générer une installation complète](https://github.com/PmaControl/PmaControl/wiki/Extraire-les-tables-de-r%C3%A9f%C3%A9rences-(structure-et-donn%C3%A9es))

## Données de séries chronologiques : 

* [Exportation]
* [Les fichiers pivots]
* [Le moteur]
* [L'intégration]

## Démo : 


./install-docker-mariadb.sh -h 192.168.0.16 -u webservice -p my_secret_password