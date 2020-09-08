```
password=FFSfrsthtTBN

apt-get update
apt-get -y upgrade


wget https://raw.githubusercontent.com/Esysteme/Debian/76bd0a4b77ba8c2abcea0d269c086900b2ec4e49/mariadb.sh

apt-get -y install curl
apt-get -y install bc

chmod +x mariadb.sh

apt install gnupg
apt-get install -y wget gnupg2 lsb-release

./mariadb.sh -v 10.4 -p $password -d /srv/mysql


apt-get install php7.3 apache2 graphviz php7.3-mysql php7.3-ldap php7.3-json php7.3-curl php7.3-cli php7.3-mbstring php7.3-intl php7.3-fpm libapache2-mod-php7.3 php7.3-gd php7.3-xml

apt-get install mariadb-plugin-rocksdb mariadb-plugin-spider



#apt-get install beanstalkd

service mysql restart

mysql -e  "INSTALL SONAME 'ha_spider'"
mysql -e  "INSTALL SONAME 'ha_rocksdb'"


a2enmod proxy_fcgi setenvif
a2enconf php7.3-fpm

a2enmod rewrite


#sed -i 's/\/var\/www/\/srv\/www/g' /etc/apache2/apache2.conf

#sed -i 's/\/var\/www\/html/\/srv\/www/g' /etc/apache2/sites-enabled/000-default.conf

awk '/AllowOverride/ && ++i==3 {sub(/None/,"All")}1' /etc/apache2/apache2.conf > /tmp/xfgh && mv /tmp/xfgh /etc/apache2/apache2.conf


mkdir -p /srv/www/
cd /srv/www/

curl -sS https://getcomposer.org/installer | php --
mv composer.phar /usr/local/bin/composer


cd /srv/www/

git clone https://github.com/PmaControl/PmaControl.git pmacontrol

cd pmacontrol
git config core.fileMode false

composer install

service apache2 restart


./install
```