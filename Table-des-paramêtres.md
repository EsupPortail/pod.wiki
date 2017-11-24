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
     