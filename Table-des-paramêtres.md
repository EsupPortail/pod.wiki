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

         