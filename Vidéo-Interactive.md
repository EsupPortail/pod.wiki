### Récupération du plugin
Les vidéos interactives sont issues de la technologie H5P (HTML5 Packages). A la base il s'agit d'un plugin adapté pour Wordpress, Moodle et Drupal (https://h5p.org/). Ainsi, pour fonctionner avec Pod qui est sous Django, une réadaptation du plugin à été nécessaire et à pris le nom d'H5PP (HTML5 Packages Python).

Cette version du plugin a été rendu disponible sur github sur le dépot suivant : https://github.com/DrClockwork/H5PP.

Vous trouverez sur ce dépot l'archive tar.gz dans le dossier _dist_ qui est nécessaire pour l'installation du plugin. Le code source du programme est aussi disponible mais n'est pas obligatoire si vous souhaitez uniquement installez l'application dans votre Pod.

### Installation du plugin
#### Installation du paquet python
Placez vous dans le répertoire racine de votre projet Pod (là où se situe le _manage.py_) tout en étant dans un environnement virtuel python (_Voir dans le wiki le chapitre "Installation" si nécessaire_) et tapez les commandes suivantes :
```
(django_pod) pod@podvm:~/django_projects/pod$ pip install H5PP-0.1.tar.gz
```
La commande ci-dessus est dans le cas où votre archive H5PP est dans le même dossier d'où vous lancez la commande. Sinon il faudra tapez le chemin jusqu'à l'archive. 

#### Fichier de configuration
H5PP est installé dans votre environnement virtuel python et est prêt à l'utilisation. Désormais il est nécessaire de l'installer proprement dit dans Pod. Pour cela, rendez vous dans le dossier '_pod_project_' où se situe les fichiers _settings.py_ et _settings_local.py_.

Dans settings.py trouvez la ligne INSTALLED_APS et rajoutez y la ligne :
```
INSTALLED_APPS = [
...
'h5pp',
]
```
Dans settings_local.py placez en fin de fichier les variables suivantes :
```
H5P_VERSION = '7.x'
H5P_DEV_MODE = 0
H5P_PATH = os.path.join(BASE_DIR, 'h5pp/static/h5p')
H5P_URL = '/h5p/'
H5P_SAVE = 30
H5P_EXPORT = '/exports/'
H5P_LANGUAGE = 'en'
```
Pour l'instant il faut laissez les paramètres actuels. Dans le futur il sera possible de définir le language du plugin quand les différentes traductions seront complètes. 

Dans urls.py rajoutez la ligne suivante :
```
url(r'^h5p/', include('h5pp.urls'))
```

#### Finalisation
Pour terminer l'installation il est nécessaire de mettre en place la base de donnée du plugin. Pour cela il suffit de tapez la ligne de commande suivante :
```
(django_pod) pod@podvm:~/django_projects/pod$ python manage.py migrate
```

### Installation des librairies
Le plugin H5PP est installé mais il ne contient aucun types de contenus. Comme avec le module original H5P il est nécessaire d'installer les librairies de bases qui définissent les types de contenus que vous pourrez créer pour accompagner les vidéos interactives (Les quizz, les jeux, les textes, liens, etc...). 
Pour cela lancez le serveur de développement avec la commande suivante :
```
(django_pod) pod@podvm:~/django_projects/pod$ python manage.py runserver
```
Si les étapes précédentes se sont déroulées sans problèmes alors en vous rendant sur le lien _http://localhost:8000/h5p/home/_ vous devriez avoir le menu de configuration du plugin.

Rendez vous ensuites dans "librairies". Et installez la release officiel d'H5P (Que vous pouvez trouver sur le site officiel d'H5P : [Release officielle](https://h5p.org/sites/default/files/official-h5p-release-20170301.h5p)). Cela va prendre quelques minutes et quand cela sera terminé la page se mettra à jour avec la liste des librairies installées.

Désormais tout est installé !
### Utilisation
Désormais la barre d'outils de vos vidéos contient une nouvelle icone en forme de tableau. Cliquez dessus pour accédez aux nouvelles fonctionnalités.

* Si votre vidéo n'a pas de version interactive alors vous serez conduit à l'éditeur de vidéo pour y ajoutez des interactions.
* Si votre vidéo dispose d'une version interactive alors vous serez conduit à la version interactive de cette vidéo. Il sera alors aussi possible de l'éditer si besoin.
* Quand une vidéo est supprimée, sa version interactive l'est aussi automatiquement.

Pour plus de documentations sur H5P n'hésitez pas à vous rendre sur la documentation officielle d'H5P : [Tutoriels](https://h5p.org/documentation/for-authors/tutorials).

### Désinstallation
Pour désinstaller H5PP de votre Pod il faut procéder à plusieurs étapes :
* Rendez vous à _http://localhost:8000/h5p/librairies/_ comme pour l'installation mais désormais cochez la case _Uninstall H5P_ et validez. La page se mettra à jour pour vous signalez si la désinstallation s'est bien passée.
* Depuis votre projet Pod et dans un environnement virtuel python tapez les commandes suivantes :
```
(django_pod) pod@podvm:~/django_projects/pod$ python manage.py migrate h5pp zero
(django_pod) pod@podvm:~/django_projects/pod$ pip uninstall H5PP
```
* Supprimez les informations que vous avez ajouté durant l'installation dans les fichiers _settings.py_, _settings_local.py_ et _urls.py_.

L'application est désormais désinstallée.