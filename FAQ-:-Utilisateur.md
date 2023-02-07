> **Est-ce que PmaControl est compatible avec Windows? Est-ce que c'est prévue ?**

Non, PmaControl n'est pas compatible avec windows, et ce n'est pas prévu. Par ailleurs PmaControl utilise des fonctions système qu'il serait très compliqué à implémenter sur windows.

***
> **Dans le tableau de bord principale, la version de MySQL ainsi que d'autres variables ne s'affiche plus ?**

Les données récupérer par PmaControl sont stocké à plat dans les tables qui commence par `'ts_%'` qui sont partitioné par jour pour des raisons de volumétrie et de performances, les partitions les plus anciennes sont effacé.

* Les partitions agées de plus de 14 jours
* Quand la partition ou se trouve le datadir de MySQL est occupé à plus de 80%.

Les Variables sont rafraichient uniquement ci ces dernières ont été modifier pour économiser de l'espace disque. Dans un cas où la dernière modification se trouverait dans la partition que l'on vient de DROPER il faut forcer la mise jour des variables. (Ce traitement est automatique, mais dans certain cas ou le serveur redémarre ou a été interrompu pedant plus d'une journée cette état peut survenir.

Ce problème peut survenir sur un PmaControl de test (installé sur un Laptop et que les nouvelles partitions n'ont pas pu être créé)

Pour résoudre ces problèmes il suffit d'aller sur l'écran : 

`Home > Settings > Daemon` et de clicker sur le bouton `Refresh all`


***


> **Erreur : #1286 - Unknown storage engine 'ROCKSDB'**

Ce problème survient généralement lorsque MySQL n'a plus d'espace sur le disque. Il faut s'assurer que le datadir de MySQL à suffisamment d'espace.


il suffit d'éteindre le serveur MySQL : `service mysql stop`

lancer la commande suivante : `mysqld --tc-heuristic-recover=rollback`

enfin redémarrer le serveur MySQL : `service mysql start`



ts_value_slave_int
ts_value_slave_text
ts_value_slave_double
ts_value_general_int
ts_value_general_text
ts_value_general_double
ts_date_by_server


***
> **Sur quel distribution GNU/Linux puis-je installer PmaControl ?**

PmaControl est testé en permanance sur Ubunutu et Debian, néanmoins il est possible de l'installer sur RedHat et CentOS sans trop de difficulté.
