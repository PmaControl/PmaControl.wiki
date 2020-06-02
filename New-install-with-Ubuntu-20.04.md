```
password=FFSfrsthtTBN

apt-get update
apt-get -y upgrade


wget https://raw.githubusercontent.com/Esysteme/Debian/76bd0a4b77ba8c2abcea0d269c086900b2ec4e49/mariadb.sh

apt-get -y install git
apt-get -y install bc curl


chmod +x mariadb.sh



./mariadb.sh -v 10.4 -p $password -d /srv/mysql


apt-get install php7.4 apache2 graphviz php7.4-mysql php7.4-ldap php7.4-json php7.4-curl php7.4-cli php7.4-mbstring php7.4-intl php7.4-fpm libapache2-mod-php7.4 php7.4-gd php7.4-xml 

apt-get install mariadb-plugin-rocksdb mariadb-plugin-spider

#apt-get install beanstalkd

service mysql restart

mysql -e  "INSTALL SONAME 'ha_spider'"
mysql -e  "INSTALL SONAME 'ha_rocksdb'"


a2enmod proxy_fcgi setenvif
a2enconf php7.4-fpm

a2enmod rewrite



awk '/AllowOverride/ && ++i==3 {sub(/None/,"All")}1' /etc/apache2/apache2.conf > /tmp/xfgh && mv /tmp/xfgh /etc/apache2/apache2.conf


mkdir -p /var/www/
cd /var/www/

curl -sS https://getcomposer.org/installer | php --
mv composer.phar /usr/local/bin/composer


cd /var/www/

git clone https://github.com/PmaControl/PmaControl.git pmacontrol

cd pmacontrol
git config core.fileMode false

composer install

service apache2 restart


./install
```