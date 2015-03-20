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
root@podvm:$ su
root@podvm:$ aptitude update￼￼
root@podvm:$ aptitude install python-pip python-dev build-essential git libmysqlclient-dev graphviz libgraphviz-dev pkg-config libldap2-dev libsasl2-dev libssl-dev libjpeg-dev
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
(django_pod)pod@podvm:~/django_projects$ git clone
https://github.com/ptitloup/pod.git
Cloning into 'pod'...
remote: Counting objects: 350, done.
remote: Compressing objects: 100% (277/277), done.
remote: Total 350 (delta 66), reused 336 (delta 58), pack-reused 0
Receiving objects: 100% (350/350), 2.07 MiB | 972 KiB/s, done.
Resolving deltas: 100% (66/66), done.
```

### Paramétrage

