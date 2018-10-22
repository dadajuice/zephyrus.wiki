## Prérequis
Zephyrus nécessite **PHP 7.1** et, présentement, supporte uniquement **Apache** comme serveur web. Pour utiliser le framework sur un autre type de serveur web, il est nécessaire d’adapter les fichiers .htaccess. Le gestionnaire de dépendance [Composer](getcomposer.org) est également requis.

### Installation globale de Composer
```
$ php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
$ php composer-setup.php
$ php -r "unlink('composer-setup.php');"
$ mv composer.phar /usr/local/bin/composer
```

Pour d'autres options d'installation, référez-vous à la [documentation officielle](https://getcomposer.org/download/) de Composer.

### Dépendance Apache
Zephyrus utilise le module `mod_rewrite` de Apache, pour l'activer lancer la commande suivante: 
```
$ a2enmod rewrite
```

### Dépendance PHP
Assurez-vous d'avoir tous les modules suivants dans votre installation de PHP
```
$ apt-get -y install libapache2-mod-php7.1 php7.1-mysql php7.1-curl php7.1-json php7.1-gd php7.1-mcrypt php7.1-msgpack php7.1-memcached php7.1-intl php7.1-sqlite3 php7.1-gmp php7.1-geoip php7.1-mbstring php7.1-xml php7.1-zip
```


## Installation de Zephyrus
La structure initiale inclut plusieurs exemples documentés pour faciliter les premiers pas.

### Option 1 : Installation depuis composer (recommandé)
```
$ composer create-project zephyrus/framework nom_projet
```

### Option 2 : Depuis une archive
```
$ mkdir nom_projet
$ cd nom_projet
$ wget https://github.com/dadajuice/zephyrus-framework/archive/v[version à installer].tar.gz
$ tar -xvf v[version à installer].tar.gz --strip 1
$ composer install
```

### Option 3 : Depuis les sources (version de développement)
```
$ git clone https://github.com/dadajuice/zephyrus-framework.git
$ composer install  
```