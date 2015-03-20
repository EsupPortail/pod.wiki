### Pré-requis:
* Système exploitation: Installation effectuée sur Debian 7.8 64bits
* Matériel: 
 * Lille1: serveur dédié 8coeur/8go de ram
 * Valenciennes: VM 4vcpu et 8g RAM

### Creation d'un nouvel utilisateur
```sh
$ useradd pod
$ apt-get install sudo
$ adduser pod sudo
```

### Mise en place de l'environnement système
_En tant que root_
```sh
$ su
$ aptitude update￼￼
$ aptitude install python-pip python-dev build-essential git libmysqlclient-dev graphviz libgraphviz-dev pkg-config libldap2-dev libsasl2-dev libssl-dev libjpeg-dev
```

### Mise en place de l'environnement virtuel
_En tant qu'utilisateur pod_
```sh
$ sudo pip install virtualenvwrapper
$ vim .bashrc
```
_Ajouter ces deux lignes à la fin :_
    
    <file .bashrc>
    ...
    export WORKON_HOME=$HOME/.virtualenvs
    source /usr/local/bin/virtualenvwrapper.sh
    </file>
    

_prendre en compte les modifications :_
```sh
$ source .bashrc
```
_Et créer un nouvel environnement virtuel :_
```sh
$ mkvirtualenv --system-site-packages django_pod
  New python executable in django_pod/bin/python
  Installing setuptools, pip...done.
(django_pod)$
```
Verification de la présence du répertoire .virtualenvs
```sh
(django_pod)$ ls -al
...
  drwxr-xr-x 3 pod pod 4096 mai   19 14:54 .virtualenvs
...
```
_Concernant l'emplacement du projet, je conseille de le mettre dans **/usr/local/django_projects**_
```sh
(django_pod)~$ sudo mkdir /usr/local/django_projects
```
_Vous pouvez faire un lien symbolique dans votre home pour arriver plus vite dans le répertoire django_projects:_
```sh
(django_pod)~$ ln -s /usr/local/django_projects django_projects
```

