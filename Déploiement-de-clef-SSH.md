# Déploiement de clef SSH

## L'arborescense du code

* DeployRsaKey\index
    * POST
    * Traitement des variables du formulaire 
       * $this->Deploy2
* * * * * $this->parseUserKey($private, self::KEY_PUBLIC);
* * * * * $this->parseUserKey($public, self::KEY_PRIVATE);
* * * * * Ssh::connect
* * * * * Ssh::put
* * * * * Ssh::$ssh->exec
* * * * $this->testConnection
* * * * * $this->parseUserKey($path_private_key, self::KEY_PRIVATE);
* * * * * $rsa->loadKey
