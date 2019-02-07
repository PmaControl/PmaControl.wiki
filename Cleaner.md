* start
  * SET @@skip_replication = ON;
  * CREATE DATABASE
  * createAllTemporaryTable
    * getOrderBy();
      * getForeignKeys
      * getVirtualForeignKeys
      * removeTableNotImpacted
    * createTemporaryTable($table);
      * getTypeOfPrimaryKey
  *  init
     * getPrimaryKey
     * **FEED temp table from main table**
     * setAffectedRows
     * exportToFile

  * $this->feedDeleteTableWithFk();
    * $this->getOrderBy();
      * getForeignKeys
      * getVirtualForeignKeys
      * removeTableNotImpacted
    * $this->getAffectedTables();
      * $this->getOrderBy();
        * getForeignKeys
        * getVirtualForeignKeys
        * removeTableNotImpacted
     * exportToFile
   * delete
     * $this->getOrderBy();
       * getForeignKeys
       * getVirtualForeignKeys
       * removeTableNotImpacted
