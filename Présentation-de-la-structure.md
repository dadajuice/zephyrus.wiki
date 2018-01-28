Zephyrus est conçu pour garder une structure très simple et sémantique. Le répertoire racine du projet contient uniquement quatre répertoires :

* `/app` contient le code source *back-end* de l’application, notamment les composantes MVC ainsi que la configuration de la sécurité.
* `/logs` contient les journaux 
* `/public` contient tous les fichiers accessibles publiquement notamment les images, les fichiers CSS et les fichiers JavaScript.
* `/vendor` généré par [Composer](http://getcomposer.org), contient toutes les dépendances du projet.

## /app
Sans nul doute le cœur de votre application, ce répertoire se divise lui-même en trois répertoires obligatoires (et un répertoire optionnel) : `/controllers`, `/models` et `/views`. Représentant, respectivement, chaque composante de l’architecture MVC. Il est également possible d’ajouter un répertoire /routes sous /app pour gérer du routage sans nécessairement utiliser un contrôleur.

Ce répertoire contient également des fichiers qui permettent de gérer la sécurité de l’application soit : `acl.php` qui définit les autorisations, `security.php` qui définit les en-têtes (comme le CSP) et les fichiers `handlers_*.php` qui définissent la gestion des erreurs.

## /logs
Ce répertoire se compose de trois fichiers qui contiennent les journaux de l’application : `errors.log`, `security.log` et `verbose.log`. Le dernier fichier, verbose.log, est sommairement utilisé pour du débogage lors du développement. Les deux autres journaux se remplissent selon les évènements qui surviennent dans l’application. Lorsqu’une erreur est détectée, elle est automatiquement ajoutée dans le fichier errors.log. security.log est utilisé pour isoler les alertes reliées uniquement à la sécurité.

## /public
Il s’agit du répertoire racine du projet accessible publiquement (front-end). Ce répertoire contient un fichier index.php et un fichier .htaccess qui ne doivent pas être modifié, ces fichiers s’assurent que le système de routes prend le relais pour rediriger le trafic au sein des contrôleurs.

Ce répertoire contient également trois répertoires importants qui constituent le *front-end* de l’application, soit les répertoires `/javascripts`, `/stylesheets` et `/assets`. Il est recommandé d’ajouter un répertoire /vendor au sein de /javascripts et /stylesheets pour les modules externes. 

Le répertoire /assets contient tous les fichiers qui doivent être référé dans le code *front-end* (images, document PDF, vidéos, fichiers audios, etc.). Seuls ces trois répertoires sont autorisés comme référencement public pour forcer une certaine uniformité et une sécurité. Tout ce qui se trouve hors de ces répertoires n’est pas accessible directement.

## Fichiers de configuration
Le répertoire racine du projet contient également les configurations globales dans le fichier `config.ini` facile à lire et modifié ainsi que le fichier `.htaccess` qui contient des paramètres en lien avec le serveur Web. On y retrouve notamment, la limite des téléversements.