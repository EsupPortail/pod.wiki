### Pré-requis:
* Système exploitation: Installation effectuée sur Debian 7.8 64bits
* Matériel: 
 * Lille1: serveur dédié 8coeur/8go de ram
 * Valenciennes: VM 4vcpu et 8g RAM
 * CNAM (Paris) : VM Debian(wheezy) - Ram 16Go ajustable et CPU 2x2 cores ajustable
 * Nice : ...

### Creation d'un nouvel utilisateur
```sh
$ adduser pod
$ apt-get install sudo
$ adduser pod sudo
```

### Mise en place de l'environnement système
_En tant que root_
```sh
root@podvm:$ su
root@podvm:$ aptitude update￼￼
root@podvm:$ aptitude install python-pip python-dev build-essential git libmysqlclient-dev graphviz libgraphviz-dev pkg-config libldap2-dev libsasl2-dev libssl-dev libjpeg-dev
```
Installation complémentaire pour python : 
- python-chardet : Détecteur universel d'encodage de caractères pour Python2
- python-fpconst : Utilities for handling IEEE 754 floating point special values
- python-apt : Interface Python pour libapt-pkg
- python-debian : modules python pour travailler avec des formats de données utilisés dans Debian
- python-debianbts : Python interface to Debian's Bug Tracking System
- python-reportbug : modules Python pour interagir avec des systèmes de gestion de bogues
- python-soappy : SOAP Support for Python

```sh
root@podvm:$ aptitude install python-chardet python-fpconst python-apt python-debian python-debianbts python-reportbug python-reportbug python-soappy
```

### Mise en place de l'environnement virtuel
_En tant qu'utilisateur pod_
```sh
pod@podvm:$ sudo pip install virtualenvwrapper
pod@podvm:$ vim .bashrc
```
_Ajouter ces deux lignes à la fin :_
    
    <file .bashrc>
    ...
    export WORKON_HOME=$HOME/.virtualenvs
    source /usr/local/bin/virtualenvwrapper.sh
    </file>
    

_prendre en compte les modifications :_
```sh
pod@podvm:$ source .bashrc
```
_Et créer un nouvel environnement virtuel :_
```sh
pod@podvm:$ mkvirtualenv --system-site-packages django_pod
  New python executable in django_pod/bin/python
  Installing setuptools, pip...done.
(django_pod)pod@podvm:$
```
Verification de la présence du répertoire .virtualenvs
```sh
(django_pod)pod@podvm:$ ls -al
...
  drwxr-xr-x 3 pod pod 4096 mai   19 14:54 .virtualenvs
...
```

### Récupération des sources

_Concernant l'emplacement du projet, je conseille de le mettre dans **/usr/local/django_projects**_
```sh
(django_pod)pod@podvm:~$ sudo mkdir /usr/local/django_projects
```
_Vous pouvez faire un lien symbolique dans votre home pour arriver plus vite dans le répertoire django_projects:_
```sh
(django_pod)pod@podvm:~$ ln -s /usr/local/django_projects django_projects
```
_Placez vous dans le répertoire django_projects_
```sh
(django_pod)pod@podvm:~$ cd django_projects
(django_pod)pod@podvm:~/django_projects$
```
_on récupère les sources https://github.com/ptitloup/pod:_
```sh
(django_pod)pod@podvm:~$ sudo chown pod:pod /usr/local/django_projects
(django_pod)pod@podvm:~$ ls -ld /usr/local/django_projects
drwxr-sr-x 2 pod pod 4096 mars  13 10:02 /usr/local/django_projects
(django_pod)pod@podvm:~$ cd django_projects
(django_pod)pod@podvm:~/django_projects$ git clone https://github.com/ptitloup/pod.git

Cloning into 'pod'...
remote: Counting objects: 350, done.
remote: Compressing objects: 100% (277/277), done.
remote: Total 350 (delta 66), reused 336 (delta 58), pack-reused 0
Receiving objects: 100% (350/350), 2.07 MiB | 972 KiB/s, done.
Resolving deltas: 100% (66/66), done.
```

### Installation de toutes les librairies python :
```sh
(django_pod)pod@podvm:~/django_projects/pod$ pip install -r requirements.txt
```

### Paramétrage
_il faut faire une copie des fichiers de configuration._
```sh
(django_pod)pod@podvm:~/django_projects/pod$ cd pod_project/pod_project/
(django_pod)pod@podvm:~/django_projects/pod/pod_project/pod_project$ ls -l
  total 32
  -rwxr-xr-x 1 pod pod 1990 avril 25 17:24 ckeditor.py
  -rwxr-xr-x 1 pod pod    0 avril 25 17:24 __init__.py
  -rwxr-xr-x 1 pod pod 4945 avril 25 17:24 ISOLanguageCodes.py
  -rwxr-xr-x 1 pod pod 8173 avril 25 17:24 settings-sample.py
  -rwxr-xr-x 1 pod pod 4612 avril 25 17:24 urls.py
  -rwxr-xr-x 1 pod pod  899 avril 25 17:24 wsgi-sample.py
```

_On commence par le fichier **wsgi-sample.py**_
```sh
(django_pod)pod@podvm:~/django_projects/pod/pod_project/pod_project$ cp wsgi-sample.py wsgi.py
```

_Pour ce fichier, si vous avez suivi cette documentation et que vous n'avez ni changé les répertoires ni le nom de l'environnement virtuel, alors vous n'aez rien a changé dans ce fichier_

_Ensuite, on fait de même pour le fichier de configuration principal_
```sh
(django_pod)pod@podvm:~/django_projects/pod/pod_project/pod_project$ cp settings-sample.py settings.py
```
Dans ce fichier, il faut renseigner les noms et adresses mail des administrateurs. Ensuite, la variable DEBUG doit etre laissé à True en mode developpement, ca permet d'afficher les erreurs dans le navigateur lors de la navigation. Par contre, il faut la mettre à False en production.
Allowed hosts doit contenir la ou les adresses de connexion à la plateforme.
media_root est le chemin pour acceder aux fichiers media. C'est dans ce repertore que vont etre stoqués les videos et leur encodage.
Il faut ensuite configurer le mail, le cas et eventuellement le ldpa.
Pour finir, il faut personnaliser les variables de template et d'etablissement.

### Validation de la configuration et lancement du serveur

```sh
(django_pod)pod@podvm:~/django_projects/pod/pod_project/pod_project$ cd ..
(django_pod)pod@podvm:~/django_projects/pod/pod_project$ python manage.py runserver
Validating models...
0 errors found
March 13, 2015 - 10:36:25
Django version 1.6.2, using settings 'pod_project.settings'
Starting development server at http://127.0.0.1:8000/
Quit the server with CONTROL-C.
```

### Base de données

En développement, la base de données est en sqlite, elle va nous permettre de tester le fonctionnement de la plateforme avant sa mise en production

En production, il faudra utiliser du MySql ou du PostgreSql (voir ci-apres pour cette mise en place).

Lors de la creation de la bdd avec la ligne ci-apres, l'invite de commande va demander de créer un super utilisateur, il faut le créer mais le username doit etre **"root"**

```sh
(django_pod)pod@podvm:~/django_projects/pod/pod_project$  python manage.py syncdb

Syncing...
Creating tables ...
Creating table django_admin_log
Creating table auth_permission
Creating table auth_group_permissions
Creating table auth_group
Creating table auth_user_groups
Creating table auth_user_user_permissions
Creating table auth_user
Creating table django_content_type
Creating table django_session
Creating table south_migrationhistory
Creating table django_site
Creating table django_flatpage_sites
Creating table django_flatpage
Creating table taggit_templatetags_amodel
You just installed Django's auth system, which means you don't have any
superusers defined.
Would you like to create one now? (yes/no): yes
Username (leave blank to use 'pod'): root
Email address: nicolas.can@univ-lille1.fr
Password:
Password (again):
No handlers could be found for logger "core.models"
*****Unexpected error link :<class 'django.db.utils.OperationalError'> - no
such table: filer_folder
Superuser created successfully.
Installing custom SQL ...
Installing indexes ...
Installed 0 object(s) from 0 fixture(s)
Synced:
> django.contrib.admin
> django.contrib.auth
> django.contrib.contenttypes
> django.contrib.sessions
> django.contrib.messages
> django.contrib.staticfiles
> south
> django.contrib.sites
> django.contrib.flatpages
> ckeditor
> django_cas_gateway
> taggit_templatetags
> jquery
> haystack
> bootstrap3
> modeltranslation
Not synced (use migrations):
 - filer
 - easy_thumbnails
 - taggit
 - pods
 - core
(use ./manage.py migrate to migrate these)
```

le message *Unexpected error link :<class 'django.db.utils.OperationalError'> - no such table: filer_folder est normal… la table sera créée avec le migrate.

_Migration des tables :_

```sh
(django_pod)pod@podvm:~/django_projects/pod/pod_project$ ./manage.py migrate
Running migrations for filer:
 - Migrating forwards to
0014_auto__add_field_image_related_url__chg_field_file_name.
 > filer:0001_initial
 > filer:0002_rename_file_field
 > filer:0003_add_description_field
...
 > easy_thumbnails:0016_auto__add_thumbnaildimensions
 - Loading initial data for easy_thumbnails.
Installed 0 object(s) from 0 fixture(s)
Running migrations for taggit:
...￼￼
 > pods:0001_initial
 > ...
 - Loading initial data for pods.
Installed 0 object(s) from 0 fixture(s)
Running migrations for core:
 - Migrating forwards to 0001_initial.
 > core:0001_initial
 - Loading initial data for core.
Installed 9 object(s) from 1 fixture(s)
```
_On relance le serveur de test pour vérifier le fonctionnement._
vous pouvez indiquer soit l'adresse IP de la machine soit son nom DNS.
```sh
(django_pod)pod@podvm:~/django_projects/pod/pod_project$ python manage.py runserver ADRESSE_IP/NOM_DNS:8080
```

Vérifier l'acces à la plateforme en saisissant les paramètres fournis http://ADRESSE_IP:8080 ou http://NOM_DNS:8080

## Installation tierce

### FFMPEG

_Utilisé pour l'encodage des vidéos._

```sh
(django_pod)pod@podvm:~/django_projects/pod/pod_project$ su
  Mot de passe :
root:/home/pod/django_projects/pod/pod_project# cd /usr/local/
root:/usr/local# mkdir ffmpeg && cd ffmpeg
root:/usr/local/ffmpeg# wget
http://ffmpeg.gusari.org/static/64bit/ffmpeg.static.64bit.latest.tar.gz
root:/usr/local/ffmpeg# tar xvzf ffmpeg.static.64bit.latest.tar.gz
root:/usr/local/ffmpeg# ls -l
  total 63180
  -rwxr-xr-x 1 root root  23366216 mai  18 06:10 ffmpeg
  -rw-r--r-- 1 root staff 18014862 mai  19 06:07 ffmpeg.static.64bit.latest.tar.gz
  -rwxr-xr-x 1 root root  23307336 mai  18 06:10 ffprobe

```
_Si “ffmpeg” et “ffprobe” n'ont pas les droits d'éxecution pour tout le monde mettez à jour les droits_

```sh
￼root@:/usr/local/ffmpeg# chmod 755 ffmpeg
root@:/usr/local/ffmpeg# chmod 755 ffprobe
```

### Elasticsearch

_Moteur de recherche_

Nécessite java pour etre lancé. Si votre machine n'a pas de version 7 ou supérieur, vous pouvez l'installer.
```sh
root:~# aptitude install openjdk-7-jre-headless
```
Il faut se rendre sur cette page et suivre les instructions pour son installation :
[Elasticsearch setup repository](http://www.elastic.co/guide/en/elasticsearch/reference/current/setup-repositories.html)

Il faut ensuite modifier le fichier de configuration d'elastic search pour le paramétrer.
Exemple de parametres :
```
# Unicast Discovery (disable multicast)
discovery.zen.ping.multicast.enabled: false
discovery.zen.ping.unicast.hosts: ["127.0.0.1"]

# Name your cluster here to whatever.
# Machine is called "Pod", so...
cluster.name: pod

node.name: "Pod1"

discovery.zen.ping.multicast.enabled: false
discovery.zen.ping.unicast.hosts: ["127.0.0.1"]

Vous pouvez egalement changer les paths :

  logs: /usr/local/var/log
  data: /usr/local/var/data
```

### Optionnel : Memcached
```sh
root@podvm:~# aptitude install memcached
```

## Traduction

_la plateforme est par défaut seulement en anglais mais il est possible de la traduire en francais_
```sh
root@podvm:~# aptitude install gettext
```
revenir ensuite en tant qu'utilisateur pod (ctrl+d)
```sh
(django_pod)pod@podvm:~/django_projects/pod/pod_project$ mkdir locale
(django_pod)pod@podvm:~/django_projects/pod/pod_project$ ls -l
  total 956
  drwxr-xr-x 7 pod pod   4096 mai   19 16:00 core
  -rw-r--r-- 1 pod pod 215040 mai   19 16:02 db.sqlite3
  drwxr-xr-x 2 pod pod   4096 mai   19 15:59 django_cas_gateway
  drwxr-xr-x 2 pod pod   4096 mai   19 16:42 locale
  -rwxr-xr-x 1 pod pod    254 avril 25 17:24 manage.py
  drwxr-xr-x 2 pod pod   4096 mai   19 16:04 pod_project
  drwxr-xr-x 5 pod pod   4096 mai   19 16:00 pods
  -rwxr-xr-x 1 pod pod 730429 avril 25 17:24 schema_bdd.jpg
```

la commande ci-après va créer un fichier nommé django.po avec toutes les phrases clés de la plateforme qu'il faut traduire.
```sh
(django_pod)pod@podvm:~/django_projects/pod/pod_project$ django-admin.py makemessages -l fr
  processing locale fr
(django_pod)pod@podvm:~/django_projects/pod/pod_project$ cd locale/fr/LC_MESSAGES/
(django_pod)pod@podvm:~/django_projects/pod/pod_project/locale/fr/LC_MESSAGES$ ls -l
  total 64
  -rw-r--r-- 1 pod pod 61855 mai   19 16:43 django.po
```
Ce fichier peut etre édité directement (avec vim ou poedit).
Sinon, une version traduite peut etre téléchargée directement sur sourcesup dans la partie document. Voici le lien :
[https://sourcesup.renater.fr/docman/?group_id=1405&view=listfile&dirid=1651](https://sourcesup.renater.fr/docman/?group_id=1405&view=listfile&dirid=1651)

Une fois le fichier renseigné avec les traductions, il faut le compiler.

```sh
(django_pod)pod@podvm:~/django_projects/pod/pod_project/locale/fr/LC_MESSAGES$ cd ../../..
(django_pod)pod@podvm:~/django_projects/pod/pod_project$ django-admin.py compilemessages
  processing file django.po in /home/pod/django_projects/pod/pod_project/locale/fr/LC_MESSAGES
```

## Thème

### Ajouter un nouveau theme

La plateforme est fournie avec un thème par défaut nommé « LILLE1 », si vous souhaitez le personnaliser, il faut le copier ce thème et renseigner le nom du thème dans le settings.py
```sh
pod@podvm:~/django_projects/pod/pod_project$ cd core/static/
pod@podvm:~/django_projects/pod/pod_project/core/static$ ll
total 20
drwxr-sr-x 2 pod pod 4096 mars  11 17:05 images
drwxr-sr-x 4 pod pod 4096 mars  16 15:47 JS
drwxr-sr-x 7 pod pod 4096 mars  11 17:14 LILLE1
drwxr-sr-x 5 pod pod 4096 mars  11 17:14 rangeslider-videojs
drwxr-sr-x 4 pod pod 4096 mars  11 17:14 video-js
pod@podvm:~/django_projects/pod/pod_project/core/static$ cp -r LILLE1 NEW_THEME
pod@podvm:~/django_projects/pod/pod_project/core/static$ ll
total 24
drwxr-sr-x 2 pod pod 4096 mars  11 17:05 images
drwxr-sr-x 4 pod pod 4096 mars  16 15:47 JS
drwxr-sr-x 7 pod pod 4096 mars  11 17:14 LILLE1
drwxr-sr-x 7 pod pod 4096 mars  21 15:44 NEW_THEME
drwxr-sr-x 5 pod pod 4096 mars  11 17:14 rangeslider-videojs
drwxr-sr-x 4 pod pod 4096 mars  11 17:14 video-js
```
Vous pouvez ensuite le modifier, remplacer les images par défaut et renseigner au fur et à mesure le settings.py. 
_La plupart des modifications seront à faire dans le répertoire theme._
```sh
pod@podvm:~/django_projects/pod/pod_project/core/static$ ll NEW_THEME/theme/
total 108
-rw-r--r-- 1 pod pod  1527 mars  21 15:44 admin.css
-rwxr-xr-x 1 pod pod 19846 mars  21 15:44 binding_dark.png
-rw-r--r-- 1 pod pod  1809 mars  21 15:44 lille1_top-01.png
-rwxr-xr-x 1 pod pod  2415 mars  21 15:44 logo_black_compact.png
-rwxr-xr-x 1 pod pod  4197 mars  21 15:44 logo_black.png
-rwxr-xr-x 1 pod pod  3075 mars  21 15:44 logo_compact2.png
-rwxr-xr-x 1 pod pod  2476 mars  21 15:44 logo_compact.png
-rwxr-xr-x 1 pod pod  4007 mars  21 15:44 logo.png
-rw-r--r-- 1 pod pod  2462 mars  21 15:44 logo_white_compact.png
-rwxr-xr-x 1 pod pod 10969 mars  21 15:44 pod.css
-rw-r--r-- 1 pod pod 14725 mars  21 15:44 semm.png
-rwxr-xr-x 1 pod pod 23637 mars  21 15:44 social-buttons.css
```
Le thème lille1 est basé sur bootstrap v3, vous pouvez le télécharger et le personnaliser à ces adresses : http://getbootstrap.com/ et http://getbootstrap.com/customize/

### HEADER ET FOOTER

D'autre part, il vous est possible de créer un header et un footer personnalisés. Pour se faire, il vous faut copier le dossier custom situé dans le dossier templates et de modifier les fichier header et footer s'y trouvant.
Une fois fait il ne reste plus qu'à indiquer dans votre settings.py où se trouvent vos templates personnalisés en mettant à jour la constante “TEMPLATE_CUSTOM” (seul le nom du dossier qui se trouve dans “templates” est nécessaire, pas besoin du chemin complet).

### VERIFICATION

N'hésitez pas à lancer le serveur de développement pour vérifier vos modifications au fur et à mesure

A ce niveau, vous devriez avoir le site en français et en anglais et voir l'ensemble de la page d'accueil.

```sh
(django_pod)pod@podvm:~/django_projects/pod/pod_project$ python manage.py runserver ADRESSE_IP/NOM_DNS:8080
```

Vérifier l'acces à la plateforme en saisissant les paramètres fournis http://ADRESSE_IP:8080 ou http://NOM_DNS:8080

--------------------

> Avant la mise en production, il faut vérifier le fonctionnement de la plateforme dont l'ajout d'une vidéo, son encodage et sa suppression. 

> Attention, pour ajouter une vidéo, Il faut se rendre dans la partie administration de la plateforme pour créer au moins un type de vidéo (champs obligatoire)

> il faut verifier l'authentification CAS, le moteur de recherche etc.

--------------------