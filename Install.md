# Installation de PmaControl


## Installation de MariaDB 10.3
```
cd /tmp
wget https://raw.githubusercontent.com/Esysteme/Debian/master/mariadb.sh
chmod +x mariadb.sh

./mariadb.sh -p 'secret_password' -v 10.3 -d /var/lib/mysql

apt-get install mariadb-plugin-connect mariadb-plugin-spider mariadb-plugin-rocksdb
```

## Installation des moteurs de stockage
```

MariaDB [(none)]> INSTALL SONAME 'ha_spider';
MariaDB [(none)]> INSTALL SONAME 'ha_rocksdb';
MariaDB [(none)]> INSTALL SONAME 'ha_connect';

```



## Installation de PHP et du serveur Apache
```

apt-get install php7.0-mbstring php7.0-ldap php7.0-cli php7.0-mysql php7.0-gd php7.0-curl curl php7.0-dom
apt-get install apache2
apt install libapache2-mod-php7.0

a2enmod ssl
a2enmod rewrite
```





## Paramétrage
```
cd /etc/ssl/private
openssl genrsa -aes128 -out pmacontrol.key 2048
openssl rsa -in pmacontrol.key -out pmacontrol.key
openssl req -new -days 3650 -key pmacontrol.key -out pmacontrol.csr
openssl x509 -in pmacontrol.csr -out pmacontrol.crt -req -signkey pmacontrol.key -days 3650
```
## Installation de composer
```

curl -sS https://getcomposer.org/installer | php
mv composer.phar /usr/local/bin/composer
```

## Téléchargement des sources de PmaControl
```

mkdir -p /RDC/www
cd /RDC/www
git clone https://github.com/PmaControl/PmaControl.git pmacontrol

cd pmacontrol/
git fetch
git checkout -b develop origin/develop

./install

```

## Paramétrage d'Apache avec SSL

```
cat > /etc/apache2/sites-enabled/default-ssl.conf << EOF

<IfModule mod_ssl.c>
        <VirtualHost *:443>
                #ServerName pmacontrol.prod.wideip
                #ServerAlias localhost

                ServerAdmin systemes.reseaux@rueducommerce.com

                DocumentRoot /RDC/www/pmacontrol/application/webroot

                # Available loglevels: trace8, ..., trace1, debug, info, notice, warn,
                # error, crit, alert, emerg.
                # It is also possible to configure the loglevel for particular
                # modules, e.g.
                #LogLevel info ssl:warn

                ErrorLog ${APACHE_LOG_DIR}/error.log
                CustomLog ${APACHE_LOG_DIR}/access.log combined

                # For most configuration files from conf-available/, which are
                # enabled or disabled at a global level, it is possible to
                # include a line for only one particular virtual host. For example the
                # following line enables the CGI configuration for this host only
                # after it has been globally disabled with "a2disconf".
                #Include conf-available/serve-cgi-bin.conf

                #   SSL Engine Switch:
                #   Enable/Disable SSL for this virtual host.
                SSLEngine on

                #   A self-signed (snakeoil) certificate can be created by installing
                #   the ssl-cert package. See
                #   /usr/share/doc/apache2/README.Debian.gz for more info.
                #   If both key and certificate are stored in the same file, only the
                #   SSLCertificateFile directive is needed.
                SSLCertificateFile      /etc/ssl/private/pmacontrol.crt
                SSLCertificateKeyFile /etc/ssl/private/pmacontrol.key




         <Directory /RDC/www/pmacontrol/application/webroot>
                 Order Allow,Deny
                 Allow from all
                 Options +FollowSymlinks
                 Options -Indexes
                 AllowOverride None
                 <IfModule mod_rewrite.c>
                         RewriteEngine On
                         RewriteCond %{REQUEST_FILENAME} !-d
                         RewriteCond %{REQUEST_FILENAME} !-f
                         RewriteRule ^(.*)$ index.php?glial_path=$1 [QSA,L]
                 </IfModule>

         </Directory>
         <Directory /RDC/www/pmacontrol/application/webroot/image>
                 RemoveHandler .php .phtml .php3
                 RemoveType .php .phtml .php3
                 php_flag engine off
         </Directory>


         <Directory /www/data/pmacontrol/application/webroot/js>
                 RemoveHandler .php .phtml .php3
                 RemoveType .php .phtml .php3
                 php_flag engine off
         </Directory>


         <Directory /www/data/pmacontrol/application/webroot/file>
                 RemoveHandler .php .phtml .php3
                 RemoveType .php .phtml .php3
                 php_flag engine off
         </Directory>


         <Directory /www/data/pmacontrol/application/webroot/video>
                 RemoveHandler .php .phtml .php3
                 RemoveType .php .phtml .php3
                 php_flag engine off
         </Directory>
         <Directory /www/data/pmacontrol/application/webroot/css>
                 RemoveHandler .php .phtml .php3
                 RemoveType .php .phtml .php3
                 php_flag engine off
        </Directory>

                <FilesMatch "\.(cgi|shtml|phtml|php)$">
                                SSLOptions +StdEnvVars
                </FilesMatch>
                <Directory /usr/lib/cgi-bin>
                                SSLOptions +StdEnvVars
                </Directory>


        </VirtualHost>
</IfModule>
EOF
```

<code>
./install
</code>