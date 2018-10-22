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