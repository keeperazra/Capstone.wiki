# Basic MediaWiki install
## Package install
```
apt install php php-apcu php-intl php-mbstring php-mysql mariadb-server apache2 imagemagick git
```
## Apache2 initial configuration
```
a2dissite 000-default.conf
a2enmod rewrite
```
Create `/etc/apache2/sites-available/mediawiki.conf` from [mediawiki.conf](https://github.com/keeperazra/Capstone/blob/eb2340a8845ea82882e91b1e9cdfbe60f8f4181d/apache2/mediawiki.conf).
```
a2ensite mediawiki.conf
systemctl restart apache2
```
## MediaWiki download and setup
```
cd /srv
wget https://releases.wikimedia.org/mediawiki/1.36/mediawiki-1.36.1.tar.gz
tar -xzf mediawiki-1.36.1.tar.gz
mkdir mediawiki
mv mediawiki-1.36.1/ mediawiki/w
```
Proceed through MediaWiki installer, and setup any additional changes to [LocalSettings.php](https://github.com/keeperazra/Capstone/blob/eb2340a8845ea82882e91b1e9cdfbe60f8f4181d/mediawiki/LocalSettings.php)

Add `RewriteRule`s to Apache2 for pretty URLs: [updated mediawiki.conf](https://github.com/keeperazra/Capstone/blob/41a37d6ab64a4e154bb169b7082266f90b7d2b6b/apache2/mediawiki.conf)

## Score Installation
```
apt install lilypond ghostscript fluidsynth lame
cd /srv/mediawiki/w/extensions/
git clone https://github.com/wikimedia/mediawiki-extensions-Score Score
```
Append the following to the bottom of LocalSettings.php:
```php
$wgLoadExtension( 'Score' );
```