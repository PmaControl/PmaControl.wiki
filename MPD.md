mpd
    FactoryController::getRootNode();

    Tablelib::getTableWithFk($param);
    $this->getElemeFromQuery($sql);
    $this->compressDisplay($param);

    $graph .= Graphviz::generateStart(array());

    $graph .= Graphviz::openSubgraph($cluster);
        $graph .= Graphviz::openSubgraph($cluster);
            $graph .= Graphviz::generateTable(array($id_mysql_server,$table_schema, $table_in_struct),$field);
        $graph .= Graphviz::closeSubgraph($param);
    $graph .= Graphviz::closeSubgraph($param);
    $pos1 = Tablelib::findFieldPosition(array($id_mysql_server, $table_schema , $last_colone[$middle], $field1));

    $graph .= Graphviz::generateTable(array($mysql_server_id,$schema, $table_nom),$field['field']);

    $graph .= Graphviz::generateEdge($edge);


