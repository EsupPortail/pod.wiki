### Reprise de l'existant
Cette documentation vise à proposer une solution pour procéder à une migration de données d'une plateforme Wordpress vers Pod, notamment quand Wordpress était utilisé pour servir des médias.

#### Pré-requis
* PHP 5.3
* Une base de donnée MySQL / MariaDB (de préférence la même que Pod)
> Pour exécuter des scripts PHP, il peut y avoir des problèmes de droits, en particulier vis-à-vis des sessions.
> Pour éviter ce genre de problème, il suffit de modifier les attributs suivants dans le /etc/php.ini :
> ```
> safe_mode = off
> session.save_path = /tmp
> ```
> Si nécessaire, réaliser un chmod 777 /tmp

#### La base de données du Wordpress
Par mesure de simplicité et de sécurité, il est préférable de ne pas travailler sur la base de production du Wordpress.

Il serait plus sûr de faire un export de la base de production (mysqldump pour un mysql par exemple) et importer le tout dans la base de Pod. Cela permet ainsi de ne travailler qu'avec une seule connexion à une seule base de données, sans problème de droits.

#### La table de migration
Une table spécifique a été créée pour permettre de suivre le bon déroulement de la migration. Cela permettra notamment de relancer les scripts en cas d'erreur.
```sql
CREATE TABLE `migration` (
`id` int(11) NOT NULL,
`statut` varchar(40) NOT NULL,
`chapitrage` char(1) NOT NULL,
`message` varchar(255) NOT NULL,
`dateDebut` datetime NOT NULL,
`dateFin` datetime NOT NULL,
`tailleFichier` bigint(20) NOT NULL,
`idPod` int(11) NOT NULL default '0',
PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```
> Cette table sera créée dans la base de données de Pod pour les mêmes raisons que précédemment.

Quelques indications sur la structure de cette table : 

* **id** : identifiant d'une vidéo dans la base de Wordpress
* **statut** : statut de la migration de la vidéo concernée. Pour info elle peut prendre ces valeurs : 
<table>
    <tr>
       <th>Valeur</th>
       <th>Commentaires</th>
    </tr>
    <tr>
       <td>vide</td>
       <td>Valeur initiale</td>
    </tr>
    <tr>
       <td>TelechargementOK</td>
       <td>Le téléchargement du fichier vidéo depuis le Wordpress s'est bien passé</td>
    </tr>
    <tr>
       <td>TelechargementErreur</td>
       <td>Le téléchargement du fichier vidéo depuis le Wordpress ne s'est pas bien passé</td>
    <tr>
       <td>UploadOK</td>
       <td>Le transfert sur le serveur Pod s'est bien passé</td>
    </tr>
    <tr>
       <td>UploadErreur</td>
       <td>Le transfert sur le serveur Pod ne s'est pas bien passé</td>
    </tr>
    <tr>
       <td>SuppressionOK</td>
       <td>Le fichier vidéo temporaire a été supprimé du répertoire local</td>
    </tr>
    <tr>
       <td>SuppressionErreur</td>
       <td>Le fichier vidéo temporaire n'a pas pu être supprimé du répertoire local</td>
    </tr>
    <tr>
       <td>EncodageOK</td>
       <td>La commande d'encodage a été envoyée au serveur Pod avec succès.<br>Ce statut est positionné avant que 
           l'encodage, qui peut être long, ne soit terminé.</td>
    </tr>
    <tr>
       <td>EncodageErreur</td>
       <td>La commande d'encodage, qui a été envoyée au serveur Pod, a rencontrée une erreur.<br>
           Ce statut est positionné avant que l'encodage, qui peut être long, ne soit terminé.</td>
    </tr>
    <tr>
       <td>VerificationSurPodOK</td>
       <td>La vidéo se trouve bien sur Pod.<br>
           Le fait de vérifier la vidéo APRÈS l'envoi de la commande d'encodage permet que le statut "Encodage en 
           cours" soit remis à non dans Pod !!!<br>
          Cette valeur n'est plus utilisée de base.</td>
    </tr>
    <tr>
       <td>VerificationSurPodErreur</td>
       <td>La vidéo ne se trouve pas sur Pod ou une erreur a été rencontrée avec cette vidéo.<br>
           Le fait de vérifier la vidéo APRÈS l'envoi de la commande d'encodage permet que le statut "Encodage
           en cours" soit remis à non dans Pod!!!<br>
          Cette valeur n'est plus utilisée de base.</td>
    </tr>
</table>

> A chaque étape de la migration, une valeur est positionnée dans ce statut; cela permet de savoir où nous en sommes et s'il y a eu des erreurs.

* **chapitrage** : booléen permettant de savoir si les chapitres de la vidéo ont été traités. Valeurs possibles : O / N.
* **message** : message complémentaire d'information ou d'erreur de l'étape courante.
* **dateDebut** : date et heure de début de la 1° étape de migration de la vidéo.
* **dateFin** : date et heure de fin de l'étape courante.
* **tailleFichier** : taille du fichier vidéo, en octets.
* **idPod** : identifiant d'une vidéo dans Pod.

#### Les étapes de migration d'une vidéo
Voici les étapes de migration d'une vidéo :

1. Récupération de l'ensemble des données de la vidéo

_Récupération depuis Wordpress de l'ensemble des données concernant la vidéo et définition des attributs pour Pod._

2. Peuplement de la table de travail migration

_Insertion seulement de l'id de la vidéo dans Wordpress et de la date actuelle dans la table migration._

3. Téléchargement du fichier vidéo vers un répertoire local

_Téléchargement, via une requête cURL, du fichier de la vidéo concernée dans le répertoire local media (cf. Fichier de
configuration)._

4. Transfert de la vidéo, ainsi que l'ensemble de ses données, sur le serveur Pod, via un appel à l'API Rest de Pod

_Appel à l'API Rest, via une requête cURL, pour uploader la vidéo, avec l'ensemble des données définies.
En cas de modification, seul le fichier vidéo et les disciplines sont mises à jour (pour l'instant)._
5. Suppression du fichier vidéo du répertoire local

_Suppression du fichier vidéo local_

#### Les données
##### Les données dans Wordpress
Les données des vidéos à migrer sont les suivantes :
* l'id,
* le titre,
* la date de publication,
* le nom du fichier vidéo,
* le lien de la vidéo,
* le lien court de la vidéo,
* la description,
* le mot de passe,
* le statut (draft = brouillon, publish = publié, private = privé)
* les étiquettes,
* les catégories,
* les disciplines,
* les chapitres : un module spécifique UM2 avait été développée permettant le chapitrage des vidéos dans Wordpress,
* le propriétaire.

##### Les données dans Pod
Ce module de reprise de l'existant consiste à migrer ces données tout en ayant un minimum "d'intelligence" pour ajouter/calculer les informations nécessaires à Pod.

Ainsi, une fois migrées, nous obtenons les données suivantes pour Pod :

* **l'id Pod** : cet id est un simple auto-increment, donné par les API Rest, et ne correspond pas à l'id Wordpress,
* **le titre** : identique à celui initial (aux quotes près),
* **la date de mise en ligne** : identique à la date de publication,
* **la date de l'évènement** : identique à la date de publication (même si cela n'est pas le cas, cela reste toujours plus proche que de ne rien mettre),
* **le nom du fichier vidéo** : identique à celui initial (avec une suppression des caractères accentués et autres espaces),
* **le lien de la vidéo** : lien dans Pod calculé vis-à-vis du nom du fichier vidéo,
* **la description** : identique à celle initiale (aux quotes près),
* **le type** : calculé selon la catégorie de la vidéo dans Wordpress ou des mots-clés dans le titre ou la description,
* **le mot de passe** : identique à celui initial, s'il en existait un,
* **le statut** : le statut dans Pod est calculé vis-à-vis du statut dans Wordpress et les règles de gestion suivantes : 
  
  draft = dans Pod, on positionne le mode Brouillon. Seul le propriétaire peut accéder à la vidéo.

  publish = dans Pod, on positionne le mode Par défaut, publication normale. Tout le monde peut accéder à la vidéo.

  private = dans Pod, on positionne le mode Privé, accès restreint. Tous les utilisateurs connectés au CAS peuvent accéder à la vidéo.
* **les tags** : les tags de la vidéo dans Pod correspondent aux étiquettes et aux catégories de la vidéo dans Wordpress,
* **les disciplines** : à l'heure actuelle, j'ai créé dans Pod les mêmes disciplines qui existent dans Wordpress. Une simple table de transcodage est utilisée entre les codes de disciplines Wordpress et les codes de disciplines Pod.
* **les chapitres** : calculés vis-à-vis des chapitres existants dans le Wordpress,
* **le propriétaire** : utilisation d'une table de transcodage entre les propriétaires dans Wordpress et ceux dans Pod.

#### Modification du code source
##### Eléments de paramétrages
Ce module de reprise de l'existant étant prévu pour n'être lancé qu'une seule fois, certains éléments de paramétrage - autres que ceux figurant dans le fichier de configuration - se retrouvent directement dans le code source, en dur.

Voici la liste de ces éléments :
<table>
      <tr>
         <th>Paramètres en dur</th>
         <th>Page concernée</th>
         <th>Commentaires</th>
      </tr>
      <tr>
         <td>Gestion des disciplines</td>
         <td>/lib/Classes/video.class.php</td>
         <td>Liste en dur des disciplines, du style Biologie=1, Chimie=2..., dans la fonction __construct().</td>
      </tr>
      <tr>
         <td>Gestion des propriétaires</td>
         <td>/lib/Classes/video.class.php</td>
         <td>Liste en dur des propriétaires dans la fonction gererProprietaire().</td>
      </tr>
      <tr>
         <td>Gestion des types</td>
         <td>/lib/Classes/video.class.php</td>
         <td>Liste en dur des mots-clés pour gérer les types, dans la fonction gererType().</td>
      </tr>
</table>

> Si la base de Pod n'est pas accessible - _typiquement si la table migration et les tables wp\_* du Wordpress a été créée ailleurs que dans la BDD de Pod_ - il est possible de générer un fichier SQL des requêtes qui seront à exécuter sur la base de Pod, une fois la migration réalisée.
> Pour cela, modifier la valeur de DB_CONNECTION_POD à false, qui se trouve dans le fichier de configuration config.inc.php.

##### Requêtes SQL en lien avec les tables Wordpress
De nombreuses requêtes SQL attaquent directement les tables Wordpress (wp_*). Là encore, ce module de reprise de l'existant étant prévu pour n'être lancé qu'une seule fois, ces requêtes se trouvent directement dans le code source.

Voici la liste de ces éléments :
<table>
      <tr>
         <th>Requêtes en dur</th>
         <th>Page concernée</th>
         <th>Commentaires</th>
      </tr>
      <tr>
         <td>Gestion des chapitres</td>
         <td>/actions/migrerChapitres.php</td>
         <td>Récupération des vidéos possédant des chapitres</td>
      </tr>
      <tr>
         <td>Gestion des chapitres</td>
         <td>/actions/migrerTousLesChapitres.php</td>
         <td>Récupération des vidéos possédant des chapitres.</td>
      </tr>
      <tr>
         <td>Gestion des vidéos à migrer</td>
         <td>/actions/recupererVideosDepuisWordpress.php</td>
         <td>Récupération des vidéos de la base de données du Wordpress<br>UM, et insertion des identifiants dans la 
         table migration.</td>
      </tr>
      <tr>
         <td>Gestion d'une vidéo/td>
         <td>/lib/Classes/video.class.php</td>
         <td>Récupération des données d'une vidéo, dans la fonction __construct().</td>
      </tr>
      <tr>
         <td>Gestion des catégories</td>
         <td>/lib/Classes/video.class.php</td>
         <td>Recherche des catégories d'une vidéo, dans la fonction __construct().</td>
      </tr>
      <tr>
         <td>Gestion des étiquettes</td>
         <td>/lib/Classes/video.class.php</td>
         <td>Recherche des étiquettes d'une vidéo, dans la fonction __construct().</td>
      </tr>
      <tr>
         <td>Gestion des disciplines</td>
         <td>/lib/Classes/video.class.php</td>
         <td>Recherche des disciplines d'une vidéo, dans la fonction __construct().</td>
      </tr>
      <tr>
         <td>Gestion des chapitres</td>
         <td>/lib/Classes/video.class.php</td>
         <td>Recherche des chapitres d'une vidéo, dans la fonction migrerChapitresVersPod().</td>
      </tr>
</table>

#### Utilisation de la solution
##### Fonctionnalités
Voici l'ensemble des possibilités offertes par ce système :

<table>
      <tr>
         <th>Action</th>
         <th>Script à exécuter</th>
         <th>Commentaires</th>
      </tr>
      <tr>
          <td>recupererVideosDepuisWordpress</td>
          <td>php -f index.php recupererVideosDepuisWordpress</td>
          <td>Fonctionnalité permettant de récupérer les vidéos de la base de données du Wordpress, et de positionner 
          les identifiants dans la table migration.<br>A la fin de ce script, la table migration contient l'ensemble 
          des identifiants des vidéos à récupérer dans le Wordpress.</td>
      </tr>
      <tr>
          <td>migrerVideo</td>
          <td>php -f index.php migrerVideo 23</td>
          <td>Fonctionnalité permettant la migration d'une vidéo, identifiée par son id, depuis le Wordpress vers la 
          plateforme Pod.</td>
      </tr>
      <tr>
          <td>migrerToutesLesVideos</td>
          <td>php -f index.php migrerToutesLesVideos</td>
          <td>Fonctionnalité permettant la migration de l'ensemble des vidéos, depuis le Wordpress vers la plateforme 
          Pod.</td>
      </tr>
      <tr>
          <td>encoderVideo</td>
          <td>php -f index.php encoderVideo 23</td>
          <td>Fonctionnalité permettant l'encodage d'une vidéo, identifiée par son id, sur la plateforme Pod.</td>
      </tr>
      <tr>
          <td>encoderToutesLesVideos</td>
          <td>php -f index.php encoderToutesLesVideos</td>
          <td>Fonctionnalité permettant l'encodage de l'ensemble des vidéos sur la plateforme Pod.</td>
      </tr>
      <tr>
          <td>migrerChapitres</td>
          <td>php -f index.php migrerChapitres 23</td>
          <td>Fonctionnalité permettant d'ajouter les chapitres existants à une vidéo sur Pod.<br>_Si nécessaire, 
          force la migration de la vidéo sur Pod._</td>
      </tr>
      <tr>
          <td>migrerTousLesChapitres</td>
          <td>php -f index.php migrerTousLesChapitres</td>
          <td>Fonctionnalité permettant d'ajouter l'ensemble des chapitres existants aux vidéos sur Pod.<br>Si 
          nécessaire, force la migration de toutes les vidéos chapitrées sur Pod.</td>
      </tr>
</table>

> Dans les exemples ci-dessus, l'identifiant 23 correspond à l'identifiant d'une vidéo dans le Wordpress. A ne pas confondre avec l'identifiant dans Pod, idPod.

Ainsi pour migrer et encoder l'ensemble des vidéos, il ne reste plus qu'à exécuter les commandes suivantes, dans le bon ordre : 
1.  **php -f index.php recupererVideosDepuisWordpress**

_Alimente la table migration avec les id des vidéos du Wordpress._

2. **php -f index.php migrerToutesLesVideos &**

_Migre l'ensemble des vidéos vers Pod._
> Selon le nombre et la taille des vidéos, ce traitement peut durer longtemps ! Ne pas oublier le & en fin de commande.
>
> Il est possible de suivre ce traitement via la base de données (table migration, champs statut et message) mais aussi via le fichier de logs pod.log.

3. **php -f index.php migrerTousLesChapitres &**

_Migre les chapitres des vidéos vers Pod._
> Si nécessaire, cette étape 3 peut être réalisée en parallèle de l'étape 2.

4. **php -f index.php encoderToutesLesVideos &**

_Encode l'ensemble des vidéos dans Pod._
> Selon le nombre et la taille des vidéos, ce traitement peut durer vraiment très
longtemps ! Ne pas oublier le & en fin de commande.
>
> Pour éviter de surcharger le serveur de requêtes d'encodage, j'ai mis en place une sécurité pour que le serveur n'encode que 3 vidéos à la fois.
A mon avis, ce système est à retravailler, mais le principe est là (cf. _video.class.php, fonction encoderSurPodSiPossible_).
>
> Si nécessaire, cette étape 4 peut être réalisée en parallèle des étapes 2 et 3.

##### Remarque importante concernant l'utilisation des API Rest de Pod
(En cours de rédaction...)


















