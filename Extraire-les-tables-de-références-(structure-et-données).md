Le but de cette sauvegarde est de récupérer les options par defaults et les nouvelles strcuture de tables à ajouter à PmaControl :+1: 

```bash
./glial export generateDump --debug
```


Les tables qui sont exporté avec les données : (avec des INSERT en ligne pour accélerer l'importation)

```
(
    [0] => geolocalisation_city
    [1] => geolocalisation_continent
    [2] => geolocalisation_country
    [3] => translation_main
)
```


Les tables qui sont exporté avec les données : (avec une ligne pour chaque insert afin de pouvoir faire une comparaison)

```
(
    [0] => architecture_legend
    [1] => backup_type
    [2] => daemon_main
    [3] => database_size
    [4] => environment
    [5] => export_option
    [6] => group
    [7] => history_etat
    [8] => home_box
    [9] => menu
    [10] => menu_group
    [11] => sharding
    [12] => ts_file
    [13] => ts_variable
    [14] => version
)

```


et le reste des tables (vide par defaults), à noter que toutes les tables générer automtiquement ne sont pas incluses

```
(
    [0] => activity_events
    [1] => alias_dns
    [2] => architecture
    [4] => archive
    [5] => archive_load
    [6] => archive_load_detail
    [7] => backup_database
    [8] => backup_dump
    [9] => backup_main
    [10] => backup_storage_area
    [11] => backup_storage_space
    [13] => benchmark_config
    [14] => benchmark_main
    [15] => benchmark_run
    [16] => binlog_backup
    [17] => binlog_history
    [18] => binlog_max
    [19] => cleaner_alert
    [20] => cleaner_foreign_key
    [21] => cleaner_main
    [22] => cleaner_table
    [23] => client
    [24] => crontab
    [25] => crontab_history
    [27] => daemon_worker
    [29] => dictionary_port
    [30] => dictionary_serveur
    [31] => dictionary_service
    [38] => ha_proxy_stats
    [39] => haproxy_main
    [40] => haproxy_main_input
    [41] => haproxy_main_output
    [42] => history_action
    [44] => history_main
    [45] => history_table
    [47] => job
    [48] => ldap_group
    [49] => link__architecture__mysql_server
    [50] => link__haproxy_main_output__mysql_server
    [51] => link__master__mysql_server
    [52] => link__mysql_database__mysql_replication_thread
    [53] => link__mysql_server__ssh_key
    [54] => link__mysql_server__tag
    [55] => link__slave__mysql_replication_thread
    [56] => link__slave__mysql_server
    [57] => link__status__mysql_server
    [58] => link__ts_variable__mysql_server
    [59] => link__variables__mysql_server
    [62] => mysql_database
    [63] => mysql_dump
    [64] => mysql_event
    [65] => mysql_node
    [66] => mysql_privilege
    [67] => mysql_replication_stats
    [68] => mysql_replication_thread
    [69] => mysql_server
    [70] => mysql_status
    [71] => mysql_type
    [72] => mysql_variable
    [73] => myxplain
    [74] => objet
    [75] => plugin_file
    [76] => plugin_main
    [77] => plugin_menu
    [78] => pmacli_drain_item
    [79] => pmacli_drain_process
    [80] => proysql_main
    [81] => scan
    [83] => ssh_key
    [84] => tag
    [85] => test_warning
    [151] => ts_max_date
    [159] => user_main
    [160] => user_main_login
    [162] => virtual_ip
    [163] => webservice_history_main
    [164] => webservice_user
)

```


les tables qui sont exclues : 

```

* translation_*
* slave_*
* master_*
* variables_*
* status_*
* ts_value_*
* ts_date_by_server

```
