Cette table rassemble les paramêtres de l'application présents dans le fichier settings_local.py.

#### Paramêtres généraux
<table>
     <tr>
         <th>Name</th>
         <th>Value(s)</th>
         <th>Description</th>
         <th>Default</th>
     </tr><tr>
         <td>SECRET_KEY</td>
         <td>string</td>
         <td>Clé secrète de l'application. Obligatoire pour le lancement de l'application</td>
         <td>' '</td>
     </tr><tr>
         <td>DEBUG</td>
         <td>boolean</td>
         <td>Active ou non le mode debug de l'application. Les rapports de bug sont directement affichés sur la page d'erreur. A activer uniquement en développement !</td>
         <td>True</td>
     </tr><tr>
         <td>ALLOWED_HOSTS</td>
         <td>list of strings</td>
         <td>Listes des noms d'hôtes/domaines que le site Pod est autorisé à servir</td>
         <td>pod.univ.fr</td>
     </tr><tr>
         <td>ADMINS</td>
         <td>tuple</td>
         <td>Liste des personnes qui recevront des notifications/messages d'avertissement serveur quand le mode DEBUG est désactivé. Les rapports d'erreurs serveurs seront envoyés par mail</td>
         <td>('Name', 'adminmail@univ.fr')</td>
     </tr><tr>
         <td>TIME_ZONE</td>
         <td>string</td>
         <td>Fuseau horaire utilisé par l'application</td>
         <td>'Europe/Paris'</td>
     </tr><tr>
         <td>SITE_ID</td>
         <td>int</td>
         <td>Identifiant du site utilisé dans la table django_site de la base de données. Utilisé par flat page</td>
         <td>1</td>
     </tr><tr>
         <td>ES_URL</td>
         <td>array</td>
         <td>Adresse et port du service Elasticsearch pour le moteur de recherche</td>
         <td>['http://127.0.0.1:9200/']</td>
     </tr>
</table>

#### Paramêtres CAS
<table>
     <tr>
         <th>Name</th>
         <th>Value(s)</th>
         <th>Description</th>
         <th>Default</th>
     </tr><tr>
         <td>USE_CAS</td>
         <td>boolean</td>
         <td>Active ou non l'utilisation du CAS comme moyen d'authentification en plus de l'authentification locale.</td>
         <td>False</td>
    </tr><tr>
         <td>CAS_SERVER_URL</td>
         <td>string</td>
         <td>Adresse du serveur CAS pour l'authentification</td>
         <td>'https://cas.univ.fr'</td>
    </tr><tr>
         <td>CAS_LOGOUT_COMPLETELY</td>
         <td>boolean</td>
         <td>Détermine si oui ou non se déconnecter du site déconnecte l'utilisateur du CAS également.</td>
         <td>True</td>
    </tr><tr>
         <td>CAS_RETRY_LOGIN</td>
         <td>boolean</td>
         <td>Détermine si l'utilisateur doit être redirigé sur la page de connexion si son ticket d'authenfication est invalide ou inconnu</td>
         <td>True</td>
    </tr><tr>
         <td>CAS_VERSION</td>
         <td>string</td>
         <td>Indique la version du CAS à utiliser (Valeurs autorisés : 1, 2, 3 ou CAS_2_SAML_1_0)</td>
         <td>'3'</td>
    </tr><tr>
         <td>CAS_PROXY_CALLBACK</td>
         <td>string or boolean</td>
         <td>Utilise ou non un système de callback pour récupérer un Proxy Granting Ticket. Si oui, spécifiez l'URL de la vue callback.</td>
         <td>False</td>
    </tr><tr>
         <td>USE_LDAP_TO_POPULATE_USER</td>
         <td>boolean</td>
         <td>Indique si l'authentification CAS se base sur les utilisateurs LDAP</td>
         <td>True</td>
   </tr>
</table>

#### Paramêtres LDAP
_Les paramêtres suivants sont uniquement pris en compte par l'application si USE_CAS est à True._

<table>
     <tr>
         <th>Name</th>
         <th>Value(s)</th>
         <th>Description</th>
         <th>Default</th>
     </tr><tr>
         <td>AUTH_LDAP_SERVER_URI</td>
         <td>string</td>
         <td>Adresse du LDAP sous format ldap://adresse.exemple.fr</td>
         <td>'ldap://ldap.univ.fr'</td>
     </tr><tr>
         <td>AUTH_LDAP_BIND_DN</td>
         <td>string</td>
         <td>Si l'accès en anonyme au LDAP est interdit, spécifier les informations de l'utilisateur à utiliser</td>
         <td>' '</td>
     </tr><tr>
         <td>AUTH_LDAP_BIND_PASSWORD</td>
         <td>string</td>
         <td>Si l'accès en anonyme au LDAP est interdit, spécifier le mot de passe de l'utilisateur utilisé</td>
         <td>' '</td>
     </tr><tr>
         <td>AUTH_LDAP_SCOPE</td>
         <td>string</td>
         <td>Précision de la recherche dans l'annuaire à utiliser</td>
         <td>'ONELEVEL'</td>
     </tr><tr>
         <td>AUTH_LDAP_USER_SEARCH</td>
         <td>tuple</td>
         <td>Filtre de la recherche dans l'annuaire à utiliser</td>
         <td>('ou=people,dc=univ,dc=fr', "(uid=%(uid)s)")</td>
     </tr><tr>
         <td>AUTH_LDAP_UID_TEST</td>
         <td>string</td>
         <td>UID de l'utilisateur de test à utiliser</td>
         <td>" "</td>
     </tr><tr>
         <td>AUTH_USER_ATTR_MAP</td>
         <td>dictionary</td>
         <td>Ensemble des attributs utilisateurs Pod et leurs équivalences LDAP</td>
         <td>{ 'first_name': 'givenName','last_name': 'sn','email': 'mailLocalAddress','affiliation': 'eduPersonPrimaryAffiliation'}</td>
     </tr><tr>
         <td>AFFILIATION_STAFF</td>
         <td>tuple</td>
         <td>Type d'affiliation utilisateur LDAP à identifier comme STAFF dans la base de données de Pod</td>
         <td>('employee', 'faculty')</td>
     </tr>
</table>

#### Paramêtres pour l'internationalisation et les traductions
<table>
     <tr>
         <th>Name</th>
         <th>Value(s)</th>
         <th>Description</th>
         <th>Default</th>
     </tr><tr>
         <td>LANGUAGE_CODE</td>
         <td>string</td>
         <td>Code language par défaut de l'application. Permet notamment le choix de langue par défaut d'un utilisateur consultant le site</td>
         <td>'fr'</td>
     </tr><tr>
         <td>LANGUAGES</td>
         <td>tuple</td>
         <td>Liste des langues disponibles pour l'application. Sous la forme ('CODE_LANGUAGE', 'NOM_LANGUAGE')</td>
         <td>( ('fr', 'Français'),('en', 'English') )</td>
     </tr><tr>
         <td>MODELTRANSLATION_DEFAULT_LANGUAGE</td>
         <td>string</td>
         <td>Code language par défaut pour les traductions des modèles</td>
         <td>'fr'</td>
     </tr><tr>
         <td>MODELTRANSLATION_FALLBACK_LANGUAGES</td>
         <td>tuple</td>
         <td>Langues alternatives pour la traduction des modèles. Si une traduction n'est pas disponible dans une langue, il recherchera une traduction dans une autre selon un ordre définit.</td>
         <td>('fr', 'en')</td>
     </tr>
</table>

#### Paramêtres des chemins et accès
<table>
     <tr>
         <th>Name</th>
         <th>Value(s)</th>
         <th>Description</th>
         <th>Default</th>
     </tr><tr>
         <td>BASE_DIR</td>
         <td>string</td>
         <td>Répertoire de base contenant la racine du projet</td>
         <td>os.path.dirname(os.path.dirname(__file__))</td>
     </tr><tr>
         <td>FILE_UPLOAD_TEMP_DIR</td>
         <td>string</td>
         <td>Répertoire des données temporaires pendant la mise en ligne de fichiers. Répertoire par défaut du système si la variable n'est pas renseignée.</td>
         <td>os.path.join(os.path.sep, 'var', 'tmp')</td>
     </tr><tr>
         <td>STATIC_URL</td>
         <td>string</td>
         <td>URL relatif pour l'accès aux fichiers statiques.</td>
         <td>'/static/'</td>
     </tr><tr>
         <td>STATIC_ROOT</td>
         <td>string</td>
         <td>Répertoire où seront entreposés les fichiers statiques</td>
         <td>os.path.join(BASE_DIR, 'static')</td>
     </tr><tr>
         <td>MEDIA_URL</td>
         <td>string</td>
         <td>URL relatif pour l'accès aux fichiers médias.</td>
         <td>'/media/'</td>
     </tr><tr>
         <td>MEDIA_ROOT</td>
         <td>string</td>
         <td>Répertoire où seront entreposés les fichiers médias</td>
         <td>os.path.join(BASE_DIR, 'media')</td>
     </tr><tr>
         <td>CKEDITOR_UPLOAD_PATH</td>
         <td>string</td>
         <td>Répertoire pour les fichiers medias mises en ligne par CKEDITOR</td>
         <td>os.path.join(MEDIA_ROOT, 'uploads')</td>
     </tr>
</table>

#### Paramêtres du courriel
<table>
     <tr>
         <th>Name</th>
         <th>Value(s)</th>
         <th>Description</th>
         <th>Default</th>
     </tr><tr>
         <td>EMAIL_HOST</td>
         <td>string</td>
         <td>Hôte / serveur ftp à utiliser pour l'envoi de courriels</td>
         <td>'smtp.univ.fr'</td>
     </tr><tr>
         <td>EMAIL_PORT</td>
         <td>int</td>
         <td>Port du serveur ftp utilisé pour l'envoi de courriels</td>
         <td>25</td>
     </tr><tr>
         <td>DEFAULT_FROM_EMAIL</td>
         <td>string</td>
         <td>Adresse à utiliser pour l'envoi automatique de courriels à destination des utilisateurs</td>
         <td>'noreply@univ.fr'</td>
     </tr><tr>
         <td>HELP_MAIL</td>
         <td>string</td>
         <td>Adresse qui recevra les courriels envoyés par les utilisateurs par le biais du formulaire "Contactez nous"</td>
         <td>'support@univ.fr'</td>
     </tr><tr>
         <td>EMAIL_ON_ENCODING_COMPLETION</td>
         <td>boolean</td>
         <td>Active ou non l'envoi d'un mail à la fin de l'encodage d'une vidéo. Ne concerne pas les encodages lancés par le biais du panneau d'administration.</td>
         <td>False</td>
     </tr><tr>
         <td>REPORT_VIDEO_MAIL_TO</td>
         <td>tuple</td>
         <td>Adresse mail à utiliser qui recevra les signalements de vidéos</td>
         <td>['alert@univ.fr']</td>
    </tr>
</table>

#### Paramêtres du thême et des templates
_Les paramêtres nécessitant un chemin d'accès sont relatifs au dossier de votre thème. Dans core/theme/<VOTRE_THEME>._
<table>
     <tr>
         <th>Name</th>
         <th>Value(s)</th>
         <th>Description</th>
         <th>Default</th>
     </tr><tr>
         <td>TEMPLATE_THEME</td>
         <td>string</td>
         <td>Template à utiliser pour le thème (présent dans core/theme)</td>
         <td>'DEFAULT'</td>
     </tr><tr>
         <td>TITLE_SITE</td>
         <td>string</td>
         <td>Titre à utiliser pour le site</td>
         <td>'Pod'</td>
     </tr><tr>
         <td>TITLE_ETB</td>
         <td>string</td>
         <td>Nom de l'établissement rattaché à cette instance de Pod</td>
         <td>'University name'</td>
     </tr><tr>
         <td>LOGO_SITE</td>
         <td>string</td>
         <td>Chemin d'accès vers le fichier image utilisé pour le logo complet (avec titre) du site</td>
         <td>'images/logo_compact.png'</td>
     </tr><tr>
         <td>LOGO_COMPACT_SITE</td>
         <td>string</td>
         <td>Chemin d'accès vers le fichier image utilisé pour le logo compact (sans titre) du site</td>
         <td>'images/logo_compact.png'</td>
     </tr><tr>
         <td>LOGO_ETB</td>
         <td>string</td>
         <td>Chemin d'accès vers le fichier image utilisé pour le logo de l'établissement</td>
         <td>'images/lille1_top-01.png'</td>
     </tr><tr>
         <td>LOGO_PLAYER</td>
         <td>string</td>
         <td>Chemin d'accès vers le fichier image utilisé pour le logo du lecteur vidéo</td>
         <td>'images/logo_white_compact.png'</td>
     </tr><tr>
         <td>SERV_LOGO</td>
         <td>string</td>
         <td>Chemin d'accès vers le fichier image utilisé pour le logo du service mettant à disposition le site</td>
         <td>'images/semm.png'</td>
     </tr><tr>
         <td>DEFAULT_IMG</td>
         <td>string</td>
         <td>Chemin d'accès vers le fichier image utilisé pour l'image par défault des vidéos sans vignettes</td>
         <td>'images/default.png'</td>
    </tr><tr>
         <td>FILTER_USER_MENU</td>
         <td>tuple</td>
         <td>Subdivisions alphabétique à utiliser pour le menu qui répertorie les utilisateurs par noms</td>
         <td>('[a-d]', '[e-h]', '[i-l]', '[m-p]', '[q-t]', '[u-z]')</td>
    </tr><tr>
         <td>TEMPLATE_USE_PRE_HEADER</td>
         <td>boolean</td>
         <td>Autorise ou non la surcharge de l'entête des templates par un fichier template personnalisé</td>
         <td>True</td>
    </tr><tr>
         <td>TEMPLATE_USE_FOOTER</td>
         <td>boolean</td>
         <td>Autorise ou non la surcharge du pied de page des templates par un fichier template personnalisé</td>
         <td>True</td>
    </tr>
</table>

#### Paramêtres relatif à l'ergonomie
<table>
     <tr>
         <th>Name</th>
         <th>Value(s)</th>
         <th>Description</th>
         <th>Default</th>
     </tr><tr>
         <td>HOMEPAGE_NBR_CONTENTS_SHOWN</td>
         <td>int</td>
         <td>Nombre de vidéos mise en avant à afficher sur la page d'acceuil</td>
         <td>9</td>
     </tr><tr>
         <td>HOMEPAGE_SHOWS_PASSWORDED</td>
         <td>boolean</td>
         <td>Autorise ou non les vidéos protégées par mot de passe dans la liste des vidéos à afficher sur la page d'acceuil</td>
         <td>False</td>
     </tr><tr>
         <td>HOMEPAGE_SHOWS_RESTRICTED</td>
         <td>boolean</td>
         <td>Autorise ou non les vidéos protégées par authentification dans la liste des vidéos à afficher sur la page d'acceuil</td>
     </tr><tr>
         <td>MENUBAR_HIDE_INACTIVE_OWNERS</td>
         <td>boolean</td>
         <td>Autorise ou non l'affichage des utilisateurs inactifs dans le menu "Utilisateurs" de la barre de navigation</td>
         <td>False</td>
     </tr><tr>
         <td>MENUBAR_SHOW_STAFF_OWNERS_ONLY</td>
         <td>boolean</td>
         <td>Affiche uniquement, si activé, les utilisateurs 'staff' dans le menu "Utilisateurs" de la barre de navigation</td>
         <td>False</td>
     </tr>
</table>

#### Paramêtres pour l'encodage vidéo
<table>
     <tr>
         <th>Name</th>
         <th>Value(s)</th>
         <th>Description</th>
         <th>Default</th>
     </tr><tr>
         <td>ENCODE_WEBM</td>
         <td>boolean</td>
         <td>Ajoute ou non l'encodage au format webm des vidéos</td>
         <td>True</td>
     </tr><tr>
         <td>ENCODE_WAV</td>
         <td>boolean</td>
         <td>Ajoute ou non l'encodage au format wav des fichiers audios</td>
         <td>True</td>
     </tr><tr>
         <td>FFMPEG</td>
         <td>string</td>
         <td>Chemin d'accès vers l'application ffmpeg à utiliser pour l'encodage vidéo</td>
         <td>'/usr/local/ffmpeg/ffmpeg'</td>
     </tr><tr>
         <td>FFPROBE</td>
         <td>string</td>
         <td>Chemin d'accès vers l'application ffprobe à utiliser pour l'encodage vidéo</td>
         <td<'/user/local/ffmpeg/ffprobe'</td>
     </tr><tr>
         <td>ENCODE_VIDEO_CMD</td>
         <td>string</td>
         <td>Surcharge de la commande ffprobe d'encodage des vidéos</td>
         <td>Commenté</td>
     </tr><tr>
         <td>ADD_THUMBNAILS_CMD</td>
         <td>string</td>
         <td>Surcharge de la commande ffmpeg pour la génération des vignettes des vidéos</td>
         <td>Commande ffmpeg</td>
     </tr><tr>
         <td>ADD_OVERVIEW_CMD</td>
         <td>string</td>
         <td>Surcharge de la commande ffmpeg pour la prévisualisation des vidéos</td>
         <td>Commande ffmpeg</td>
     </tr><tr>
         <td>ENCODE_MP4_CMD</td>
         <td>string</td>
         <td>Surcharge de la commande ffmpeg pour l'encodages vidéos en format mp4</td>
         <td>Commenté</td>
     </tr><tr>
         <td>ENCODE_WEBM_CMD</td>
         <td>string</td>
         <td>Surcharge de la commande ffmpeg pour l'encodage des vidéos en format webm</td>
         <td>Commenté</td>
     </tr><tr>
         <td>ENCODE_MP3_CMD</td>
         <td>string</td>
         <td>Surcharge de la commande ffmpeg pour l'encodage des audios en format mp3</td>
         <td>Commenté</td>
     </tr><tr>
         <td>ENCODE_WAV_CMD</td>
         <td>string</td>
         <td>Surcharge de la commande ffmpeg pour l'encodage des audios en format wav</td>
         <td>Commenté</td>
     </tr>
</table>

#### Paramêtres pour le live et les enregistreurs
<table>
     <tr>
         <th>Name</th>
         <th>Value(s)</th>
         <th>Description</th>
         <th>Default</th>
     </tr><tr>
         <td>FMS_LIVE_URL</td>
         <td>string</td>
         <td>Adresse du flux RTMP à utiliser pour la diffusion live. Mettre la chaine de caractères à vide ('') pour désactiver la fonctionnalité</td>
         <td>'rtmp://fms.univ.fr'</td>
    </tr><tr>
         <td>FMS_ROOT_URL</td>
         <td>string</td>
         <td>Adresse root du service utilisé pour la diffusion live. Mettre la chaine de caractères à vide ('') pour désactiver la fonctionnalité</td>
         <td>'http://root.univ.fr'</td>
    </tr><tr>
         <td>SKIP_FIRST_IMAGE</td>
         <td>boolean</td>
         <td>Passe ou non la première image pour la captation vidéo type AudioVideoCast</td>
         <td>True</td>
    </tr><tr>
         <td>RECORDER_SALT</td>
         <td>string</td>
         <td>Salt à utiliser pour le mot de passe des enregistreurs Multicam</td>
         <td>'a.string.used.as.salt'</td>
    </tr>
</table>

#### Paramêtres des flux RSS
_L'activation de l'un des paramêtres permet de s'abonner à un flux RSS/ATOM pour les vidéos sur Pod par le biais d'un bouton sur la barre de tri vidéos._
<table>
     <tr>
         <th>Name</th>
         <th>Value(s)</th>
         <th>Description</th>
         <th>Default</th>
     </tr><tr>
         <td>RSS</td>
         <td>boolean</td>
         <td>Active ou non l'utilisation des flux RSS</td>
         <td>False</td>
     </tr><tr>
         <td>ATOM_HD</td>
         <td>boolean</td>
         <td>Active ou non l'utilisation des flux Atom pour les vidéos haute définition</td>
         <td>False</td>
     </tr><tr>
         <td>ATOM_SD</td>
         <td>boolean</td>
         <td>Active ou non l'utilisation des flux Atom pour les vidéos basse définition</td>
         <td>False</td>
     </tr>
</table>

#### Paramêtres pour Celery
<table>
     <tr>
         <th>Name</th>
         <th>Value(s)</th>
         <th>Description</th>
         <th>Default</th>
     </tr><tr>
         <td>ENCODE_VIDEO</td>
         <td>function</td>
         <td>Active ou non la surcharge de la fonction d'encodage, celle-ci peut donc être redirigé sur une tâche celery</td>
         <td>Commenté</td>
     </tr><tr>
         <td>CELERY_NAME</td>
         <td>string</td>
         <td>Nom du projet Django où doit opérer Celery</td>
         <td>"pod_project"</td>
     </tr><tr>
         <td>CELERY_BACKEND</td>
         <td>string</td>
         <td>Service à utiliser pour la répartition des tâches d'encodages. Par défaut RabbitMQ</td>
         <td>"amqp"</td>
     </tr><tr>
         <td>CELERY_BROKER</td>
         <td>string</td>
         <td>Adresse du service utilisé pour la répartition des tâches d'encodages. Par défaut RabbitMQ</td>
         <td>"amqp://guest@localhost//"</td>
    </tr>
</table>

#### Paramêtres relatifs aux droits et à la sécurité
<table>
     <tr>
         <th>Name</th>
         <th>Value(s)</th>
         <th>Description</th>
         <th>Default</th>
     </tr><tr>
         <td>ALLOW_VISIBILITY_SETTING_TO_CHANNEL_OWNERS</td>
         <td>int</td>
         <td>Permet ou non aux propriétaires des chaines de définir la visibilité de leurs chaînes (0=False, 1=True)</td>
         <td>1</td>
     </tr><tr>
         <td>SHOW_REPORT</td>
         <td>boolean</td>
         <td>Active ou non la possibilité de signaler une vidéo</td>
         <td>True</td>
     </tr><tr>
         <td>MEDIA_GUARD</td>
         <td>boolean</td>
         <td>Active ou non la protection des médias avec un dossier intermédiaire (media/videos/<username>/<salt>/<video_id>) utilisant un salt</td>
         <td>False</td>
     </tr><tr>
         <td>MEDIA_GUARD_SALT</td>
         <td>string</td>
         <td>Chaine de charactères à utiliser pour générer le salt</td>
         <td>'a.string.used.as.salt'</td>
     </tr><tr>
         <td>USE_PRIVATE_VIDEO</td>
         <td>boolean</td>
         <td>Active ou non la fonctionnalité "vidéos privées" permettant le partage de vidéos en mode brouillon grâce à des liens hashés</td>
         <td>False</td>
     </tr>
</table>

#### Paramêtres des sessions et formulaires
<table>
     <tr>
         <th>Name</th>
         <th>Value(s)</th>
         <th>Description</th>
         <th>Default</th>
     </tr><tr>
         <td>SESSION_COOKIE_AGE</td>
         <td>int</td>
         <td>Temps de validité des cookies d'une session en secondes (4h par défaut)</td>
         <td>14400</td>
     </tr><tr>
         <td>SESSION_EXPIRE_AT_BROWSER_CLOSE</td>
         <td>boolean</td>
         <td>Active ou non l'expiration de la session à la fermeture du navigateur</td>
         <td>True</td>
     </tr><tr>
         <td>USE_XHR_FORM_UPLOAD</td>
         <td>int</td>
         <td>Active ou non pour le formulaire vidéo la mise en ligne asynchrone permettant une barre de progression de la mise en ligne (0 = False, 1 = True)</td>
         <td>1</td>
     </tr><tr>
         <td>SHOW_IS_360_IN_FORM_UPLOAD</td>
         <td>int</td>
         <td>Active ou non pour le formulaire vidéo la mise en ligne de vidéo 360 (0 = False, 1 = True)</td>
         <td>1</td>
     </tr>
</table>

#### Paramêtres sur la gestion des fichiers
<table>
     <tr>
         <th>Name</th>
         <th>Value(s)</th>
         <th>Description</th>
         <th>Default</th>
     </tr><tr>
         <td>MAX_UPLOAD_FILE_SIZE</td>
         <td>string</td>
         <td>Taille maximale acceptée pour la mise en ligne des fichiers. Doit être égal ou inférieur à la taille définit dans Apache / Nginx. Le string contient la taille en entier et son unité séparé par un espace</td>
         <td>"1 Go"</td>
     </tr><tr>
         <td>MAX_DAILY_USER_UPLOADS</td>
         <td>int</td>
         <td>Nombre maximal de fichiers pouvant être mis en ligne par jour par un utilisateur. 0 signifie un nombre illimité</td>
         <td>0</td>
     </tr><tr>
         <td>REMOVE_VIDEO_FILE_SOURCE_ON_DELETE</td>
         <td>boolean</td>
         <td>Active ou non la suppression des fichiers sources d'une vidéo à sa suppression</td>
         <td>True</td>
     </tr>
</table>

#### Paramêtre des vidéos interactives
_Se référer à la documentation officielle du plugin : [Database and variables H5PP](https://github.com/DrClockwork/H5PP/wiki/About_EN)_
         