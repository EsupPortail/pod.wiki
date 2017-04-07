### Récupération du plugin
Les vidéos interactives sont issues de la technologie H5P (HTML5 Packages). A la base il s'agit d'un plugin adapté pour Wordpress, Moodle et Drupal (https://h5p.org/). Ainsi, pour fonctionner avec Pod qui est sous Django, une réadaptation du plugin à été nécessaire et à pris le nom d'H5PP (HTML5 Packages Python).

Cette version du plugin a été rendu disponible sur github sur le dépot suivant : https://github.com/DrClockwork/H5PP.

Vous trouverez sur ce dépot l'archive tar.gz dans le dossier _dist_ qui est nécessaire pour l'installation du plugin. Le code source du programme est aussi disponible mais n'est pas obligatoire si vous souhaitez uniquement installez l'application dans votre Pod.

### Installation du plugin
#### Installation du paquet python
Placez vous dans le répertoire racine de votre projet Pod (là où se situe le _manage.py_) tout en étant dans un environnement virtuel python (_Voir dans le wiki le chapitre "Installation" si nécessaire_) et tapez la commande suivante :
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
Dans settings_local.py placez en fin de fichier les variables suivantes (_si vous réutilisez settings_local-sample.py elles devraient déjà s'y trouver_) :
```
H5P_ENABLED = False
H5P_VERSION = '7.x'
H5P_DEV_MODE = 0
H5P_PATH = os.path.join(BASE_DIR, 'h5pp/static/h5p')
H5P_URL = '/h5p/'
H5P_SAVE = 30
H5P_EXPORT = '/exports/'
H5P_LANGUAGE = 'en'
BASE_URL = 'http://localhost:8000'
```
* Pour activer le module dans Pod il suffit de passer la variable _H5P_ENABLED_ à True. De base il est désactivé.
* La variable _BASE_URL_ contient le hostname de votre pod. L'exemple ci-dessus est dans le cas d'un pod avec serveur de développement sous port standard, sinon vous devrez renseigner correctement ce champ.
* La variable _H5P_LANGUAGE_ définit le language utilisé par H5PP. Il se base sur les travaux de traductions effectués sur le module original. Il faut donc savoir que la traduction est complète pour l'Anglais et le Norvégien uniquement. Le Français par exemple dispose d'une traduction partielle bien que bientôt terminée. Pour passer au français remplacer 'en' par 'fr'.

Pour l'instant, dans le cadre d'une utilisation simple les autres variables sont à laisser comme telles. Ultérieurement une mise à jour du wiki "Vidéo Interactive" présentera les fonctionnalités avancées de H5PP.

Enfin dans urls.py rajoutez la ligne suivante :
```
url(r'^h5p/', include('h5pp.urls'))
```
Cela permet la distribution des urls du module.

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

Rendez vous ensuites dans "libraries". Et installez la release officiel d'H5P (Que vous pouvez trouver sur le site officiel d'H5P : [Release officielle](https://h5p.org/sites/default/files/official-h5p-release-20170301.h5p)). Cela va prendre quelques minutes et quand cela sera terminé la page se mettra à jour avec la liste des librairies installées. 

Désormais tout est installé !
### Utilisation
Désormais quand vous visionnez une vidéo, une nouvelle icone en forme de tableau est disponible à coté du titre de celle-ci. Cliquez dessus pour accédez aux fonctionnalités interactives : 

* Si votre vidéo n'a pas de version interactive alors vous serez conduit à l'éditeur de vidéo pour y ajoutez des interactions.
* Si votre vidéo dispose d'une version interactive alors vous serez conduit à la version interactive de cette vidéo. Il sera alors aussi possible de l'éditer si besoin.
* Quand une vidéo est supprimée, sa version interactive l'est aussi automatiquement. Cependant il est aussi possible, en passant par le menu de configuration du plugin (catégorie _Contents_), de supprimer seulement la version interactive d'une vidéo.

**<!> Toutes les contraintes habituelles sur les vidéos de Pod sont préservés. A savoir que l'ajout/édition d'interactivités sur une vidéo est réservé aux utilisateurs authentifiés et propriétaires de cette vidéo. La suppression d'une version "interactive" d'une vidéo est réservé aux administrateurs. La visualisation, si la vidéo n'est pas en brouillon ou protégé par mot de passe, est accessible à tous. <!>**

Pour plus de documentations sur H5P n'hésitez pas à vous rendre sur la documentation officielle d'H5P : [Tutoriels](https://h5p.org/documentation/for-authors/tutorials).
Une documentation spécifique à H5PP sera bientôt disponible.

### Désinstallation
Pour désinstaller H5PP de votre Pod il faut procéder à plusieurs étapes :
* Rendez vous au panneau de configuration du plugin (/h5p/home) catégorie _Libraries_ comme pour l'installation mais désormais cochez la case _Uninstall H5P_ et validez. La page se mettra à jour pour vous signalez si la désinstallation s'est bien passée. Cela supprime uniquement la base de donnée H5PP et les dossiers affiliés (content, editor, exports libraries et tmp)
* Depuis votre projet Pod et dans un environnement virtuel python tapez les commandes suivantes :
```
(django_pod) pod@podvm:~/django_projects/pod$ python manage.py migrate h5pp zero
(django_pod) pod@podvm:~/django_projects/pod$ pip uninstall H5PP
```
* Supprimez les informations que vous avez ajouté durant l'installation dans les fichiers _settings.py_ et _urls.py_. Puis passez à False la variable H5P_ENABLED de __settings_local.py_.

L'application est désormais désinstallée.