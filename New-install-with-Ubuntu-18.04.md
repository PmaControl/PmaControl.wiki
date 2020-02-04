```
password=FFSfrsthtTBN

apt-get update
apt-get -y upgrade


wget https://raw.githubusercontent.com/Esysteme/Debian/76bd0a4b77ba8c2abcea0d269c086900b2ec4e49/mariadb.sh


apt-get -y install bc

chmod +x mariadb.sh



./mariadb.sh -v 10.4 -p $password -d /data/mysql


apt-get install php7.2 apache2 graphviz php7.2-mysql php7.2-ldap php7.2-json php7.2-curl php7.2-cli php7.2-mbstring php7.2-intl php7.2-fpm libapache2-mod-php7.2 php7.2-gd php7.2-xml mariadb-plugin-rocksdb mariadb-plugin-spider


apt-get install beanstalkd

service mysql restart

mysql -e  "INSTALL SONAME 'ha_spider'"
mysql -e  "INSTALL SONAME 'ha_rocksdb'"


a2enmod proxy_fcgi setenvif
a2enconf php7.2-fpm

a2enmod rewrite


sed -i 's/\/var\/www/\/data\/www/g' /etc/apache2/apache2.conf

sed -i 's/\/var\/www\/html/\/data\/www/g' /etc/apache2/sites-enabled/000-default.conf

awk '/AllowOverride/ && ++i==3 {sub(/None/,"All")}1' /etc/apache2/apache2.conf > /tmp/xfgh && mv /tmp/xfgh /etc/apache2/apache2.conf


mkdir -p /data/www/
cd /data/www/

curl -sS https://getcomposer.org/installer | php --
mv composer.phar /usr/local/bin/composer


cd /data/www/

git clone https://github.com/PmaControl/PmaControl.git pmacontrol

cd pmacontrol
git config core.fileMode false

composer install

service apache2 restart


./install
```