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
(En cours de rédaction...)

