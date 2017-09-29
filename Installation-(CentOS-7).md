## Installation de l'application
> **Informations** : Cette documentation est tirée de la documentation technique de Pod sur CentOS 7 de l'Université de Montpellier. La version PDF de cette documentation, qui va plus en profondeur que cette page de wiki pour ceux le désirant, sera bientôt disponible.
### Création d'un nouvel utilisateur
```
[root@tspod ~]# adduser pod
[root@tspod ~]# passwd pod
```

### Utilisation du repository epel
```
[root@tspod ~]# yum install epel-release
```

### Mise en place de l'environnement système
_En tant que root_
```
[root@tspod ~]# yum install --enablerepo=epel python-pip
[root@tspod ~]# # Correspondance entre le package Debian python-dev et
celui de CentoS python-devel
[root@tspod ~]# yum install python-devel
[root@tspod ~]# # Pas de correspondance pour le package Debian
build-essential. Installation du group 'Development tools'.
[root@tspod ~]# # Pour savoir ce qui est dans ce groupe, il suffit de
faire la commande : yum group info "Development Tools"
[root@tspod ~]# # Si nécessaire, essayer la commande suivante (non
testée) : yum install gcc gcc-c++ make openssl-devel
[root@tspod ~]# yum groupinstall 'Development Tools'
[root@tspod ~]# yum install git
[root@tspod ~]# # Correspondance entre le package Debian
libmysqlclient-dev et celui de CentoS mysql-devel
[root@tspod ~]# yum install mysql-devel
[root@tspod ~]# # Correspondance entre le package Debian libgraphviz-deet celui de CentoS graphviz-devel
[root@tspod ~]# yum install graphviz-devel
[root@tspod ~]# # Pas de correspondance trouvé pour le package Debian
pkg-config. Rien n'a été fait pour ce package.
[root@tspod ~]# # Correspondance entre le package Debian libldap2-dev ecelui de CentoS openldap-devel (déjà installé normalement)
[root@tspod ~]# yum install python-devel
[root@tspod ~]# yum install openldap-devel
[root@tspod ~]# # A voir si utilité : pip-2.7 install python-ldap
[root@tspod ~]# # Correspondance entre le package Debian libsasl2-dev ecelui de CentoS cyrus-sasl-devel (déjà installé normalement)
[root@tspod ~]# yum install cyrus-sasl-devel
[root@tspod ~]# pip install --upgrade pip
[root@tspod ~]# pip install python-ldap
[root@tspod ~]# # Correspondance entre le package Debian libssl2-dev et
celui de CentoS openssl-devel (déjà installé normalement)
[root@tspod ~]# yum install openssl-devel
[root@tspod ~]# # Correspondance entre le package Debian libjpeg-dev et
celui de CentoS libjpeg-devel
[root@tspod ~]# yum install libjpeg-devel
[root@tspod ~]# # Package identique
[root@tspod ~]# yum install python-imaging
[root@tspod ~]# # Correspondance entre le package Debian
libfreetype6-dev et celui de CentoS freetype-devel
[root@tspod ~]# yum install freetype-devel
[root@tspod ~]# # Package identique
[root@tspod ~]# yum install python-chardet
[root@tspod ~]# # Package identique
[root@tspod ~]# yum install python-fpconst
[root@tspod ~]# # Pas de correspondance trouvée pour les packages
suivants : python-apt, python-debian, python-debianbts,
python-reportbug, python-soappy. Rien n'a été fait pour ces packages.
```

### Mise en place de l'environnement virtuel
_En tant qu'utilisateur pod_
```
[pod@tspod ~]$ sudo pip install virtualenvwrapper
```
_Modifiez ensuite le .bashrc de l'utilisateur pod_
```
[pod@tspod ~]$ emacs .bashrc
```
_Ajoutez ces quelques lignes en fin de fichier (attention /home/pod en dur):_
```bash
export WORKON_HOME=$HOME/.virtualenvs
# Il est nécessaire d'utiliser le python du virtualenv
export PYTHONPATH=/home/pod/.virtualenvs/django_pod/bin/
PATH=/home/pod/.virtualenvs/django_pod/bin/:$PATH
source /usr/bin/virtualenvwrapper.sh
```
> **Remarque** : le fichier est positionné dans /usr/bin/virtualenvwrapper.sh et non pas /usr/local/binvirtualenvwrapper.sh.

_Prendre en compte les modifications_
```
[pod@tspod ~]$ source .bashrc
```
_Et créer un nouvel environnement virtuel :_
```
[pod@tspod ~]$ mkvirtualenv --system-site-packages django_pod
```

### Récupération des sources
_Pour l'université de Montpellier, on positionne le projet dans /**opt** et non /usr/local._
```
[pod@tspod ~]$ sudo mkdir /opt/django_projects
```
_On fait un lien symbolique dans notre home pour arriver plus vite dans le repertoire django_projects:_
```
[pod@tspod ~]$ ln -s /opt/django_projects django_projects
```
_On récupère les sources depuis https://github.com/esupportail/pod:_
```
[pod@tspod ~]$ cd django_projects
[pod@tspod ~/django_projects]$ sudo chown pod:pod /opt/django_projects
[pod@tspod ~/django_projects]$ ls -ld /opt/django_projects
[pod@tspod ~/django_projects]$ git clone https://github.com/esupportail/pod.git
```

### Installation de toutes les librairies Python
_Autant en profiter aussi pour mettre à jour pip._
```
[pod@tspod ~/django_projects]$ cd pod
[pod@tspod ~/django_projects/pod]$ pip install --upgrade pip
```
_Puis installation des prérequis :_
```
[pod@tspod ~/django_projects/pod]$ pip install -r requirements.txt
```
> **Remarque** : De même, si vous devez utiliser un proxy : 
```
[pod@tspod ~/django_projects/pod]$ pip install --proxy="PROXY:PORT" -r requirements.txt
```

### Paramétrage
_Il faut faire une copie des fichiers de configuration._
```
[pod@tspod ~/django_projects/pod]$ cd pod_project/pod_project/
[pod@tspod ~/django_projects/pod/pod_project/pod_project]$ cp
wsgi-sample.py wsgi.py
[pod@tspod ~/django_projects/pod/pod_project/pod_project]$ cp
settings-sample.py settings.py
[pod@tspod ~/django_projects/pod/pod_project/pod_project]$ cp
urls-sample.py urls.py
[pod@tspod ~/django_projects/pod/pod_project/pod_project]$ cp
settings_local-sample.py settings_local.py
```
> **Remarque** : Vous référez à la documentation classique d'installation pour des détails sur ces fichiers de configuration : https://github.com/EsupPortail/pod/wiki/Installation/_edit#param%C3%A9trage

### Base de données
_Sur cet environnement de test, j'ai gardé la base de test SQLite. En pré-production / production, j'utiliserai du MariaDB._
```
[pod@tspod ~/django_projects/pod/pod_project/pod_project]$ cd ..
[pod@tspod ~/django_projects/pod/pod_project]$ python manage.py
makemigrations
```
_Migration des tables :_
```
[pod@tspod ~/django_projects/pod/pod_project]$ ./manage.py migrate
```
_On charge ensuite des données de base en base de données :_
```
[pod@tspod ~/django_projects/pod/pod_project]$ python manage.py loaddata
core/fixtures/initial_data.json
```
_Et on crée le superutilisateur :_
```
[pod@tspod ~/django_projects/pod/pod_project]$ python manage.py
createsuperuser --username root
```
> **Attention** : Pour l'environnement de pré-production / production, il sera nécessaire de régler le paramétrage du timeout de la base MariaDB.
En effet, l'encodage de certaines vidéos imposantes peuvent durer un certain temps, et il est nécessaire que la connexion à la base soit encore ouverte pour que les mises à jour soient réalisées.

## Installation tierce
_De nouveau en root à partir de cette étape._
### FFMPEG
_Utilisé pour l'encodage des vidéos._
```
[root@tspod ~]# cd /opt/
[root@tspod /opt]# mkdir ffmpeg
[root@tspod /opt]# cd ffmpeg
[root@tspod /opt]# wget
http://johnvansickle.com/ffmpeg/releases/ffmpeg-release-64bit-static.tar
.xz
[root@tspod /opt]# tar -Jxvf ffmpeg-release-64bit-static.tar.xz
[root@tspod /opt]# ln -s ffmpeg-2.6.3-64bit-static ffmpeg
```
_Il faut modifier le fichier **settings_local.py** pour indiquer les chemins ffmpeg et ffprobe:_
```python
FFMPEG = '/opt/ffmpeg/ffmpeg-3.1.1-64bit-static/ffmpeg'
FFPROBE = '/opt/ffmpeg/ffmpeg-3.1.1-64bit-static/ffprobe'
```

Depuis la version 1.6.0 la génération de la prévisualisation (overview) utilise imagemagick (Vous pouvez aussi récupérer manuellement le paquet : [imagemagick](https://www.imagemagick.org/script/download.php))
```
[root@tspod ~]# yum install ImageMagick*
```

### FFMPEGTHUMBNAILER
_Utilisé pour l'encodage des vignettes (plus rapide que ffmpeg dans ce cas là)._
Installation décrite à cette adresse :  http://linoxide.com/linux-how-to/install-ffmpeg-centos-7/
```
[root@tspod ~]# yum -y install epel-release
[root@tspod ~]# rpm --import
http://li.nux.ro/download/nux/RPM-GPG-KEY-nux.ro
[root@tspod ~]# # Attention : modification du 0-1 en 0-5 par rapport à
la documentation ci-dessus
[root@tspod ~]# rpm -Uvh
http://li.nux.ro/download/nux/dextop/el7/x86_64/nux-dextop-release-0-5.e
l7.nux.noarch.rpm
[root@tspod ~]# yum repolist
[root@tspod ~]# yum install --enablerepo=epel ffmpeg ffmpeg-devel
[root@tspod ~]# yum install --enablerepo=epel ffmpegthumbnailer
```
> **Remarque** : Au final, le serveur contient 2 versions différentes de ffmpeg :
> * une version installée à la main (cf. paragraphe précédent), qui sera la plus récente possible. C'est cette version qui sera utilisée par Pod.
> * une version installée via yum. Cette version sera seulement utilisée via ffmpegthumbnailer.

### Elasticsearch
_Moteur de recherche_
#### Installation de java
Nécessite java pour etre lancé. Si votre machine n'a pas de version 7 ou supérieur, vous pouvez l'installer.
```
[root@tspod ~]# yum install java-1.7.0-openjdk
```

#### Installation d'ElasticSearch
Aujourd'hui Elasticsearch en est à sa version 5, cependant Pod utilise la version 2.4.x. Pour installer cette version suivre les instructions :
```
[root@tspod ~]# rpm --import
https://packages.elastic.co/GPG-KEY-elasticsearch
[root@tspod ~]# cd /etc/yum.repos.d/
```
_On édite le fichier repo :_
```
[root@tspod ~]# emacs elasticsearch.repo
```
```bash
[elasticsearch-2.x]
name=Elasticsearch repository for 2.x packages
baseurl=https://packages.elastic.co/elasticsearch/2.x/centos
gpgcheck=1
gpgkey=https://packages.elastic.co/GPG-KEY-elasticsearch
enabled=1
```
_Installation et mise en service :_
```
[root@tspod ~]# yum install elasticsearch
[root@tspod ~]# chkconfig --add elasticsearch
```

#### Paramétrage d'ElasticSearch
_On édite le fichier elasticsearch.yml_
```
[root@tspod ~]# emacs /etc/elasticsearch/elasticsearch.yml
```
_Puis on modifie le fichier pour arriver à la configuration ci-dessous:_
```java
cluster.name: pod
node.name: Pod1
path.data: /data/elasticsearch/data
path.logs: /data/elasticsearch/logs
network.host: 127.0.0.1
discovery.zen.ping.multicast.enabled: false
discovery.zen.ping.unicast.hosts: ["127.0.0.1"]
```
> **Attention** : 
Il est nécessaire de créer les répertoires de données et de logs à la main, pour le compte elasticsearch.
Dans mon cas, /**data**/**elasticsearch**/**data** et /**data**/**elasticsearch**/**logs**.

#### Ajout du template Pod
_Pour optimiser la recherche, il faut créer l'index Pod dans elasticsearch et pousser le template fourni :_
```
[pod@tspod /opt/django_projects/pod/pod_project]$ python manage.py
create_pod_index
```
> **Remarque** : Cette commande peut retourner un avertissement : Pod index already exists: index_already_exists_exception. Cela n'a aucun impact. Cela indique qu'un index Pod existe déjà dans la base d'Elasticsearch.

_Une commande est fournie dans le cadre où l'on souhaiterais indexer ou ré-indexer une, plusieurs ou toutes les vidéos._
```
[pod@tspod /opt/django_projects/pod/pod_project]$ python manage.py
index_videos < __ALL__ || pod_id, pod_id...>
```
_Pour ma part, j'ai exécuté :_
```
[pod@tspod /opt/django_projects/pod/pod_project]$ python manage.py index_videos __ALL__
```

#### Problèmes rencontrés 
* Problème de droit

_Si vous avez rencontré des problèmes de droit avec Elasticsearch, vous pouvez exécuter les commandes suivantes pour régler ces problèmes :_
```
[root@tspod ~]# chown -R elasticsearch:elasticsearch /etc/elasticsearch/
[root@tspod ~]# chown -R elasticsearch:elasticsearch /data/elasticsearch/
[root@tspod ~]# service elasticsearch restart
```
* Problème lors de la recherche

_Sur cet environnement de test, il est possible que la recherche ne fonctionne plus au bout d'une douzaine d'heures. La recherche provoque alors l'erreur suivante :_
```java
IOError at /search/
[Errno 5] Input/output error
```
_Un redémarrage de Pod règle ce problème._
> **Remarque** : Dans l'environnement de pré-production / production, j'espère que ce problème ne surviendra pas.
Sinon, il sera nécessaire d'approfondir le problème ou - à minima - redémarrer Pod toutes les nuits (avec tout ce que cela implique côté vidéos et encodage en cours).

#### Procédure de réindexation via Elasticsearch
_Si nécessaire, voici la procédure de réindexation de l'ensemble des vidéos via Elasticsearch :_
```
[pod@tspod /opt/django_projects/pod/pod_project]$ curl -XDELETE
'http://localhost:9200/pod/'
[pod@tspod /opt/django_projects/pod/pod_project]$ python manage.py
create_pod_index
[pod@tspod /opt/django_projects/pod/pod_project]$ python manage.py
index_videos __ALL__
[root@tspod ~]# # Restart optionnel d'Elasticsearch
[root@tspod ~]# service elasticsearch restart
```

### Optionnel : Memcached
```
[root@tspod ~]# yum install memcached
```

### Traduction
_la plateforme est par défaut seulement en anglais mais il est possible de la traduire en français_
```
[root@tspod ~]# yum install gettext
```
_A partir de maintenant revenir en tant qu'utilisateur pod_
```
[pod@tspod /opt/django_projects/pod/pod_project]$ mkdir locale
[pod@tspod /opt/django_projects/pod/pod_project]$ django-admin.py makemessages -l fr
[pod@tspod /opt/django_projects/pod/pod_project]$ cd locale/fr/LC_MESSAGES/
[pod@tspod /opt/django_projects/pod/pod_project/locale/fr/LC_MESSAGES/]$ ls -l
[pod@tspod /opt/django_projects/pod/pod_project/locale/fr/LC_MESSAGES/]$ cd ../../..
[pod@tspod /opt/django_projects/pod/pod_project]$ django-admin.py compilemessages
```
_Pour une traduction en Français : copier /opt/django_projects/pod/traduction/django.po sur /opt/django_projects/pod/pod_project/locale/fr/LC_MESSAGES/django.po, via la commande :_
```
[pod@tspod /opt/django_projects/pod/pod_project]$ cp
/opt/django_projects/pod/traduction/django.po
/opt/django_projects/pod/pod_project/locale/fr/LC_MESSAGES/django.po
```
_Puis pensez à modifier le msgid Users d'**Utilisateurs** en **Auteurs** dans le fichier .po. Finalement, il ne reste plus qu'à compiler, via la commande :_
```
[pod@tspod /opt/django_projects/pod/pod_project]$ django-admin.py
compilemessages
```

## Thème
_Cette partie ne diffère pas du tutoriel d'installation classique : https://github.com/EsupPortail/pod/wiki/Installation#th%C3%A8me_

## Lancement des tests
_Tout un ensemble de tests dit unitaires ont été ajoutés depuis la version 1.1. Ils permettent de vérifier la création, la lecture, la mise à jour et la suppression d'éléments sur la plateforme. De plus, selon la configuration, ils vérifient également la connexion Elasticsearch, CAS, LDAP et testent un encodage._
```
[pod@tspod /opt/django_projects/pod/pod_project]$ python manage.py test
core pods.tests.tests_models pods.tests.tests_views pods.tests.tests_delete_video
```

## Lancement du serveur de développement
_Il est possible de lancer le serveur Web de développement via les commandes suivantes :_
* Soit en tant qu'utilisateur **pod**, sur le port **8080**
```
[pod@tspod /opt/django_projects/pod/pod_project]$ python manage.py runserver 162.38.XX.XX:8080 &
```
* Soit en tant qu'utilisateur **root**, sur le port **80**
```
[root@tspod /opt/django_projects/pod/pod_project]$ python manage.py runserver 162.38.XX.XX:80 &
```
> **Attention**: L'utilisation de ce serveur Web de développement n'est fait que pour le "développement" et les tests. Il n'est nullement optimisé ni fait pour la production.
>
> De plus, il semble provoquer une erreur avec la timeline : lors d'un déplacement dans la timeline, la vidéo est redémarrée au début de celle-ci !
>
> A priori, cette erreur est liée à ce serveur de développement WSGIServer. Il ne gère pas l'attribut de l'entête HTTP _Accept-Range s: bytes_.
>
> Commande exécutée - dans mon cas - pour tester cela :
_curl -I http://162.38.XX.XX/media/videos/p00000013909/8/video_8_720.mp4_
>
> Ce problème devrait alors être réglé avec un "vrai" serveur de production tel Apache ou Nginx.
>
> Pour plus d'informations :http://stackoverflow.com/questions/10328401/html5-how-to-stream-large-mp4-files
