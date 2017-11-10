### Introduction
Depuis la version 1.6.0 de Pod celery est intégré et prêt à l'emploi si besoin. Dans cette page sera décrite les étapes pour configurer celery, installer rabbitmq et quelques exemples de configurations pour réussir à déporter l'encodage sur un autre serveur pour ainsi alléger le serveur qui supporte le client Pod.

Pour plus d'informations sur celery : [Site officiel de celery](http://www.celeryproject.org/)

Pour plus d'informations sur rabbitmq : [Site officiel de rabbitmq](https://www.rabbitmq.com/)

### Installation
_Celery a besoin d'une solution pour l'envoi et la réception de messages. Normalement cette solution prend la forme d'un service séparé que l'on nomme 'message broker'. Ici ce sera rabbitmq._
#### RabbitMQ
_Tout d'abord il faut l'installer :_
```sh
$ sudo apt-get install rabbitmq-server
```
(Si besoin il existe un moyen de l'installer autrement si vous disposez d'un autre système d'exploitation, par exemple CentOS : [Documentation d'installation](http://www.rabbitmq.com/download.html))

_Après l'installation le serveur rabbitmq est automatiquement lancé. Vous pouvez le vérifier facilement :_
```sh
$ sudo service rabbitmq-server status
```
_Si ce n'est pas le cas vous pouvez le démarrer :_
```sh
$ sudo service rabbitmq-server start
```
_Par défaut le serveur rabbitmq dispose d'un utilisateur "guest" disposant des droits administrateurs et avec mot de passe "guest". Dans une situation de développement cela ne pose pas de problème mais dans une situation de production il faut changer cela. Les commandes suivantes sont à faire en root :_
```sh
$ rabbitmqctl add_user votre_utilisateur votre_mdp          # On créer un nouvel utilisateur qui dispose d'un mot de passe
$ rabbitmqctl set_admin votre_utilisateur                   # On donne les droits administrateurs
$ rabbitmqctl clear_admin guest                             # On retire les droits de guest
```
_Par la suite il faut donner les droits sur hôte virtuel (par défaut '/') en écriture/lecture :_
```sh
$ rabbitmqctl set_permissions votre_utilisateur ".*" ".*" ".*"                    # Pleine accès
```
_Vous pouvez aussi choisir de créer un hôte virtuel, ce qui donnerez :_
```sh
$ rabbitmqctl add_vhost votre_vhost
$ rabbitmqtcl set_permissions -p votre_vhost votre_utilisateur ".*" ".*" ".*"
``` 
#### Celery
_Celery est intégré à Pod dans le fichier requirements.txt à la racine du projet. Pensez à vérifier que vous avez bien installé les prérequis python au passage (n'oubliez pas d'être en environnement virtuel) :_
```sh
(django_pod) pod@podvm:~/django_projects/pod$ pip install -r requirements.txt
```
_Les fichiers relatifs à celery sont déjà créés dans Pod. L'installation est donc terminée._
### Configuration
#### Fichier settings
_La première chose à faire est de renseigner et décommenter correctement le fichier **settings_local.py**._
```                                                                    
# Encode with Celery
#--------------------
#from pod_project.tasks import task_start_encode       # Fonction d'encodage.
#def encode_video(video):
#   task_start_encode.delay(video)

#ENCODE_VIDEO = encode_video                           # Active ou non celery si la variable est decommenté.
CELERY_NAME = "pod_project"                            # Projet où s'exerce celery 
CELERY_BACKEND = "amqp"                                # Message broker utilisé, ici rabbitmq
CELERY_BROKER = "amqp://guest@localhost//"             # Definit le message broker.

# Encode with an external command
#--------------------------------
# ENCODE_VIDEO = encode_video                          # Active ou non l'encodage par commande extérieure si décommenté.
# def external_command(command):                       # Fonction qui décrit la commande extérieure
#     (status,out) = commands.getstatusoutput(command)
#     logging.getLogger(__name__).info(
#         'command %s exited with %s outputed %s' %
#         ( command, status, out )
#     )
#
# def encode_video(video):                             # Fonction d'encodage.
#     external_command( 'ssh hpc process %s' % video.id )
#
``` 
_**ENCODE_VIDEO** est une variable contenant le nom de la fonction qui surchargera/remplacera la fonction actuelle qui se lance à l'encodage d'une vidéo, par defaut cette variable pointe vers une fonction 'encode_video(video)' définit avant._

_**CELERY_BROKER** est une variable contenant l'adresse de connexion vers le serveur rabbitmq. De base en local c'est ce qui est déjà écrit ci-dessus avec l'utilisateur guest rabbitmq non modifié avec l'hôte virtuel standard ('/'). Sinon ce serait :_
```
amqp://votre_utilisateur:votre_mdp@addresse_ip/votre_vhost
```

Vous pouvez choisir d'utiliser Celery (bloc _'Encode with Celery'_) ou des commandes extérieures (bloc _'Encode with an external command'_) pour encoder. 

Dans notre cas c'est Celery qui nous intéresse. Quoique vous fassiez les variables de bases déjà décommenté dans le sample doivent rester telle quelle, même si Celery n'est pas utilisé.

### Utilisation
#### Manuel
_Vous pouvez désormais lancer un worker celery dans Pod. Pour cela il suffit de se rendre dans /pod/pod_project et d'executer la ligne ci-dessous :_
```sh
$ celery -A pod_project worker -l info
```
_Celery est lancé et dans la pratique désormais les instructions d'encodages passeront par rabbitmq et celery à partir de maintenant. Cependant cette solution est la plus basique qui soit et plutôt contraignante car vous devez lancer vous même l'éxecution du worker celery. L'intérêt serait à terme que ce worker se lance en même temps que la machine et devienne un service._
#### Service init.d
_La solution suivante convient à la plupart des distributions Linux et permet de lancer celery en tant que service. Les étapes sont à faire en tant que root._

Créer un fichier "celeryd" dans /etc/init.d et y collez le contenu suivant : [Modèle de base](https://github.com/celery/celery/blob/3.1/extra/generic-init.d/celeryd)

_Le modèle de base contient tout ce qu'il faut pour une utilisation générale de celery en tant que service. Avec les commandes status, start, restart, stop, etc... ._

Créer ensuite un fichier celeryd dans /etc/default et y renseignez les champs ci-dessous : 
```
CELERYD_NODES="worker1"                                                        # Nom du/des worker(s)
DJANGO_SETTINGS_MODULE="pod_project.settings"                                  # settings de votre Pod
CELERY_BIN="/home/pod/.virtualenvs/django_pod/bin/celery"                      # répertoire source de celery
CELERY_APP="pod_project"                                                       # application où se situe celery
CELERYD_CHDIR="/home/pod/django_projects/pod/pod_project"                      # répertoire du projet Pod (où se trouve manage.py)
CELERYD_OPTS="--time-limit=86400 --concurrency=1 --maxtasksperchild=1"         # options à appliquer en plus sur le comportement du/des worker(s)
CELERYD_LOG_FILE="/var/log/celery/%N.log"                                      # fichier log
CELERYD_PID_FILE="/var/run/celery/%N.pid"                                      # fichier pid
CELERYD_USER="pod"                                                             # utilisateur système utilisant celery
CELERYD_GROUP="pod"                                                            # groupe système utilisant celery
CELERY_CREATE_DIRS=1                                                           # si celery dispose du droit de création de dossiers
CELERYD_LOG_LEVEL="INFO"                                                       # niveau d'information qui seront inscrit dans les logs
```
_La configuration ci-dessus est un exemple et s'inspire de la configuration du Pod Lillois. Les champs renseignés sont susceptibles de différer selon vos configurations. De plus il ne s'agit là que d'un fichier de configuration simple, il existe beaucoup d'options disponibles : [Documentation complémentaire](http://docs.celeryproject.org/en/3.1/tutorials/daemonizing.html)_

Celery est désormais prêt à l'emploi en tant que service : 
```sh
$ sudo /etc/init.d/celeryd start
```
#### Déporter l'encodage
_Désormais nous savons comment configurer un celery en local. Cependant l'un des gros intérêts de celery pour Pod est de pouvoir déporter les tâches d'encodages sur un autre serveur. En pratique le serveur qui sert de frontal web doit disposer d'un celery en mode client qui créer les ordres d'encodages et les envois dans rabbitmq. Ensuite rabbitmq envois les ordres vers le serveur d'encodage et un celery en mode écoute éxecute les instructions._

_Sur le serveur d'encodage vous aurez donc :_ 
* Celery installé. Un fichier /etc/default/celeryd renseigné et éventuellement /etc/init.d/celeryd renseigné. Et le fichier settings_local.py renseigné en pointant correctement les différentes adresses : Pour rabbitmq (vers votre serveur rabbitmq du frontal web), pour la Base de Donnée, pour Elasticsearch et ffmpeg/ffmprobe. 
* Worker celery éxecuté (ligne de commande ou service)
* Pas de wsgi
* ffmpeg et ffmpeg-thumbnailers installé

_Sur le serveur frontal web vous aurez donc :_
* Celery installé. Le fichier settings_local.py renseigné pour rabbitmq. Et c'est tout. Ici sur ce serveur celery ne fait que créer des ordres de travail par le biais du code déployé dans pod_project.
* Serveur rabbitmq configuré et lancé
* Les autres applications tierces éventuels (elasticsearch, bdd, etc...)

Si tout s'est bien déroulé (vérifier bien que le celery du serveur d'encodage trouve bien rabbitmq du serveur frontalweb etc...) l'encodage est déporté. Vous pouvez désormais testé la mise en ligne de vidéos, il n'y plus rien à faire. Concernant la configuration du serveur d'encodage elle est répétable à loisir si vous désirez plusieurs serveurs d'encodages, rabbitmq se chargera de répartir les instructions entre les différents serveurs.

### Matériels déployés
_A titre d'exemple voici ce que nous possédons à Lille comme architecture après déportage :_
* Serveur d'encodage : 8 coeur / 32giga RAM / 40 giga espace disque / Celery / ffmpeg / Pod

* Serveur front web : 2VCPU / 8giga RAM / 2t espace disque / Apache / Pod / Elasticsearch / Rabbitmq / Celery

* Serveur BDD : 1 coeur / 4giga RAM / 20 giga espace disque / Mysql
 