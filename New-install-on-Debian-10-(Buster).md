```
password=FFSfrsthtTBN

apt-get update
apt-get -y upgrade
apt-get -y install lsb-release
apt-get -y install zip unzip
apt-get -y install curl
apt-get -y install bc
apt-get -y install wget
apt install -y gnupg
apt-get install -y wget gnupg2 lsb-release
apt install -y git 

cd /tmp
git clone https://github.com/PmaControl/Toolkit.git

cd Toolkit
chmod +x install-mariadb.sh



./install-mariadb.sh -v 10.5 -p $password -d /srv/mysql


apt-get -y install php7.3 apache2 graphviz php7.3-mysql php7.3-ldap php7.3-json php7.3-curl php7.3-cli php7.3-mbstring php7.3-intl php7.3-fpm libapache2-mod-php7.3 php7.3-gd php7.3-xml

apt-get -y install mariadb-plugin-rocksdb mariadb-plugin-spider



#apt-get install beanstalkd

service mysql restart

mysql -e  "INSTALL SONAME 'ha_spider'"
mysql -e  "INSTALL SONAME 'ha_rocksdb'"


a2enmod proxy_fcgi setenvif
a2enconf php7.3-fpm

a2enmod rewrite


sed -i 's/\/var\/www/\/srv\/www/g' /etc/apache2/apache2.conf

sed -i 's/\/var\/www\/html/\/srv\/www/g' /etc/apache2/sites-enabled/000-default.conf

awk '/AllowOverride/ && ++i==3 {sub(/None/,"All")}1' /etc/apache2/apache2.conf > /tmp/xfgh && mv /tmp/xfgh /etc/apache2/apache2.conf


mkdir -p /srv/www/
cd /srv/www/

curl -sS https://getcomposer.org/installer | php --
mv composer.phar /usr/local/bin/composer


cd /srv/www/

git clone https://github.com/PmaControl/PmaControl.git pmacontrol

cd pmacontrol


git pull origin develop
git config core.fileMode false

composer install

service apache2 restart


./install
```