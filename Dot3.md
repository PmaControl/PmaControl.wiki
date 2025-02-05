Le but est de montrer l'arbre de dépendence pour Dot3::run

* $id_dot3_information = $this->generateInformation($param);

* $groups = $this->getGroup(array($id_dot3_information));
   * $dot3_information = self::getInformation($id_dot3_information);
   * $galera = $this->generateGroupGalera($dot3_information['information']);
   * $master_slave = $this->generateGroupMasterSlave($dot3_information['information']);
   * $proxysql = $this->generateGroupProxySQL($dot3_information['information']);
   * $group = $this->array_merge_group(array_merge($galera, $master_slave, $proxysql));

* $this->buildLink(array($id_dot3_information, $group));
   * $dot3_information = self::getInformation($id_dot3_information);

* $this->buildServer(array($id_dot3_information, $group));
   * $dot3_information = self::getInformation($id_dot3_information);

* $this->linkProxySQLAdmin(array($id_dot3_information, $group));
   * $dot3_information = self::getInformation($id_dot3_information);

* $this->linkHostGroup(array($id_dot3_information, $group));
   * $dot3_information = self::getInformation($id_dot3_information);

* $dot = $this->writeDot();
   * $dot .= Graphviz::generateStart();
   * $dot .= Graphviz::generateServer($server);
   * $dot .= Graphviz::generateEdge($edge);
   * $dot .= Graphviz::generateEnd();

* $file_name = Graphviz::generateDot($reference, $dot);

* $this->saveGraph($id_dot3_information, $file_name, $dot, $group);