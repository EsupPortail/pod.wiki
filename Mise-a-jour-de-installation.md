## Pour connaitre votre version installée
pour connaitre la version installée, il faut lancer cette commande en premier qui permet de récupérer tous les tags existant sur le dépôt:
```sh
$> git remote update 
```
Puis pour afficher la version actuellement téléchargée
```sh
$> git describe --abbrev=0 --tags 
```

## Mise à jour
_Vous trouverez ci-après différentes étapes pour mettre à jour votre installation de Pod._
**Attention, effectuez bien toutes les sauvegardes notamment de base de données.**

1 Copie du dossier de la version de production (pour sauvegarde)
```sh
pod@podvm:~/django_projects$ cp -r pod pod_next
```
> 1.Bis
> Vous pouvez sauvegarder vos éventuelles modifications des fichiers
```sh
pod@podvm:~/django_projects$ cd pod_next
pod@podvm:~/django_projects$ git diff > modifs.txt
pod@podvm:~/django_projects$ git stash
```

2 Mise à jour de la copie

```sh
pod@podvm:~/django_projects$ cd pod_next
pod@podvm:~/django_projects/pod_next$ git pull origin master
```

3 Mise à jour des paquets et de la bdd

3.1 Migration 1.0.X vers 1.1 :

**Pour la mise à jour depuis une version antérieur à 1.1 (par exemple de 1.0.4 à 1.1.0), il faut créer un nouvel environnement virtuel (voir documentation installation) ou supprimer l'ancien (rmvirtualenv ENVNAME) puis le recréer**

**De plus toujours dans ce cas là, il faut reprendre entièrement le settings.py et wsgi.py**

```sh
(django_pod_new)pod@podvm:~/django_projects/pod_next$ pip install -r requirements.txt
(django_pod_new)pod@podvm:~/django_projects/pod_next$ cd pod_projects
(django_pod_new)pod@podvm:~/django_projects/pod_next/pod_projects$ mv settings.py settings.py.bak
(django_pod_new)pod@podvm:~/django_projects/pod_next/pod_projects$ cp settings-sample.py settings.py
(django_pod_new)pod@podvm:~/django_projects/pod_next/pod_projects$ vim settings.py
(django_pod_new)pod@podvm:~/django_projects/pod_next/pod_projects$ mv wsgi.py wsgi.py.bak
(django_pod_new)pod@podvm:~/django_projects/pod_next/pod_projects$ cp wsgi-sample.py wsgi.py
(django_pod_new)pod@podvm:~/django_projects/pod_next/pod_projects$ python manage.py makemigrations
(django_pod_new)pod@podvm:~/django_projects/pod_next/pod_projects$ python manage.py migrate --fake easy_thumbnails
(django_pod_new)pod@podvm:~/django_projects/pod_next/pod_projects$ python manage.py migrate --fake flatpages
(django_pod_new)pod@podvm:~/django_projects/pod_next/pod_projects$ python manage.py migrate
(django_pod_new)pod@podvm:~/django_projects/pod_next/pod_projects$ python manage.py collectstatic
```

3.1 Migration 1.1.X :

_la première commande permet de se placer dans l'environnement virtuel python. Ensuite, nous vérifions que nous avons bien tous les paquest nécessaire à jours. 

```sh
pod@podvm:~/django_projects/pod_next$ workon django_pod
(django_pod)pod@podvm:~/django_projects/pod_next$ pip install -r requirements.txt
(django_pod)pod@podvm:~/django_projects/pod_next$ cd pod_projects/pod_project
```

-> faire une sauvegarde du fichier de configuration principal : 
```sh
(django_pod)pod@podvm:~/django_projects/pod_next/pod_projects/pod_project$ mv settings.py settings.py.bak
```

-> copier le nouveau fichier de configuration : 
```sh
(django_pod)pod@podvm:~/django_projects/pod_next/pod_projects/pod_project$ cp settings-sample.py settings.py
```

-> éditer ce fichier avec vos configurations : (vous utilisez l'editeur que vous voulez !)
```sh
(django_pod)pod@podvm:~/django_projects/pod_next/pod_projects/pod_project$ vim settings.py 
```

Les commandes suivantes mettent à jour les fichiers de gestion des versions de la base de données et effectue la migration du schéma et des données de la base de données

```sh
(django_pod)pod@podvm:~/django_projects/pod_next/pod_projects/pod_project$ cd ..
(django_pod)pod@podvm:~/django_projects/pod_next/pod_projects$ python manage.py makemigrations
(django_pod)pod@podvm:~/django_projects/pod_next/pod_projects$ python manage.py migrate
```


le fichier de traduction fr est maintenant fourni avec le projet, pour faire la mise à jour, vous pouvez maintenant le copier depuis le projet : 
```sh
 (django_pod)pod@podvm:~/django_projects/pod_next/pod_projects$ cp ../traduction/django.po locale/fr/LC_MESSAGES/.
```

et il faut le compiler pour prendre en charge les nouvelles traductions : 
```sh
 (django_pod)pod@podvm:~/django_projects/pod_next/pod_projects$ django-admin.py compilemessages
```

Il convient également de faire de temps en temps la mise à jour des autres paquets (python mais pas que) présents sur le serveur voir même une mise à jour serveur (mais ca devient de l'administration système ;-) )
par exemple pour pip : 
 ```sh
pip install --upgrade pip
```

Pour mettre en place le template Pod dans elasticsearch, il faut utiliser cette commande: 

 ```sh
(django_pod)pod@podvm:~/django_projects/pod/pod_projects$ python manage.py create_pod_index
```

Pour mettre indexer toutes ses vidéos, il faut utiliser cette commande: 

```sh
(django_pod)pod@podvm:~/django_projects/pod/pod_projects$ python manage.py index_videos __ALL__
```

4 Vérification du fonctionnement
_Lancement du serveur de test sur la copie (ne pas oublier de mettre DEBUG=True dans le settings.py)_
```sh
(django_pod)pod@podvm:~/django_projects/pod_next/pod_project$ python manage.py runserver ADRESSE_IP/NOM_DNS:8080
```

Vérifier l'accès à la plateforme en saisissant les paramètres fournis http://ADRESSE_IP:8080 ou http://NOM_DNS:8080

-------------------------------------------------

> Si tout est ok, on supprime la copie (rm -rf pod_next), on recrée une copie "point de restauration" (cp -r pod pod.back.YYYY-MM-DD)


> **Attention**, vérification qu'aucun encodage ne se déroule avant de relancer le frontal web avant de le redémarrer au risque d'arrêter l'encodage (ps auxf | grep ffmpeg)


> mettre le frontal web en maintenance (changement de vhost, tout rediriger vers un html etc.)


> Mise à jour de la version de production : reprendre les étapes 2, 3 et 4

> Vérifier les modifications spécifiques à la version de Pod si besoin (settings.py, custom, urls-perso.py, etc…)

> supprimer le répertoire static se situant à la racine du projet (normalement dans ce même répertoire) :
```sh
 (django_pod)pod@podvm:~/django_projects/pod_next/pod_projects$ mv static static.bak 
```
(j'ai plus le droit de faire des rm suite à de mauvaises manip :-) )

> Lancement du collecstatic pour recréer ce répertoire et reimporter tous les fichiers static nécessaire
```sh
(django_pod)pod@podvm:~/django_projects/pod/pod_project$ python manage.py collectstatic
```

