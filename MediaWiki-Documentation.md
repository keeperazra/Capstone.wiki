# Basic MediaWiki install
## Package install
```
apt install php php-apcu php-intl php-mbstring php-mysql mariadb-server apache2
```
## Apache2 initial configuration
```
a2dissite 000-default.conf
a2enmod rewrite
```
Create `/etc/apache2/sites-available/mediawiki.conf` from [mediawiki.conf](https://github.com/keeperazra/Capstone/blob/main/apache2/mediawiki.conf).
```
a2ensite mediawiki.conf
systemctl restart apache2
```
## MediaWiki download and setup
```
cd /srv
wget https://releases.wikimedia.org/mediawiki/1.36/mediawiki-1.36.1.tar.gz
tar -xzf mediawiki-1.36.1.tar.gz
mv mediawiki-1.36.1 mediawiki
```