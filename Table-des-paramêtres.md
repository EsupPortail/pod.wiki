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
         <td>SESSION_COOKIE_AGE</td>
         <td>int</td>
         <td>L'âge des cookies de session, en secondes.</td>
         <td>14400 (4h)</td>
     </tr><tr>
         <td>SESSION_EXPIRE_AT_BROWSER_CLOSE</td>
         <td>boolean</td>
         <td>Indique si la session de l'utilisateur expire si le navigateur est fermé.</td>
         <td>True</td>
     </tr><tr>
         <td>ADMINS</td>
         <td>tuple</td>
         <td>Liste des personnes qui recevront des notifications/messages d'avertissement serveur quand le mode DEBUG est désactivé. Les rapports d'erreurs serveurs seront envoyés par mail</td>
         <td>('Name', 'adminmail@univ.fr')</td>
     </tr><tr>
         <td>DATABASES</td>
         <td>dictionary</td>
         <td>Paramêtres des bases de données utilisés par Django.</td>
</table>