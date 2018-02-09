### Sommaire
1. [Avant de commencer le développement](#avant-de-commencer-le-developpement)
2. [Le modèle de développement](#le-modele-de-developpement)
    1. Convention des noms de branches
    2. Basculement vers la branche de développement
    3. Branche de travail
    4. Pousser votre travail
    5. Conclure votre travail
3. [Pull Request](#pull-request)
4. [Normes de développement pour les nouvelles fonctionnalités](#normes-de-developpement-pour-les-nouvelles-fonctionnalites)
    1. Les variables de configuration
    2. Le format de code Python
    3. La traduction

### Avant de commencer le développement
_La préparation à faire avant de commencer son développement._
<details>
<summary>Préparatifs</summary>

Il est nécessaire d'avoir terminé l'installation de Pod ([Installation](https://github.com/EsupPortail/pod/wiki/Installation)) pour mieux comprendre par la suite.

Ensuite procéder comme suit :
* A partir du depot Pod procéder à un fork sur github (Cliquez sur le bouton 'Fork' sur le coté en haut à droite de la page du dépot Pod).
* Créer un répertoire qui contiendra votre travail. Par exemple /usr/local/django_projects pour reprendre ce qui a été dit dans l'installation et faites un clone de votre projet qui vient d'être fork.
* Faites un remote pour synchroniser votre fork avec le dépot original.
```sh
$ git remote add upstream https://github.com/EsupPortail/pod/
```
* Vérifier avec un git remote -v. Vous devriez normalement voir les liens de votre fork (origin) et du dépot d'origine (upstream).
* Pour maintenir synchroniser votre dépot avec le dépot d'origine :
```sh
$ git fetch upstream
remote: Counting objects: 75, done.
remote: Compressing objects: 100% (53/53), done.
remote: Total 62 (delta 27), reused 44 (delta 9)
Unpacking objects: 100% (62/62), done.
From https://github.com/ORIGINAL_OWNER/ORIGINAL_REPOSITORY
 * [new branch]      master     -> upstream/master
$ git checkout dev
$ git merge upstream/dev
```
Par exemple pour tenir à jour votre branche dev avec celle du dépot d'origine.

Désormais le reste de la documentation part du principe que vous travaillez sur le dépot forké.
</details>

### Le modèle de développement
_Comment procéder à son développement._
<details>
<summary>Convention des noms de branches</summary>

Le développement ne se fait pas directement sur la branche master du projet.
<br>Quand vous désirez ajouter une fonctionnalité, il faudra créer votre propre branche à partir de la branche de développement (ici "dev"). Elle prendra la forme de : 

_loginGIT_/feature-_intitulé_de_la_fonctionnalité_
<br>**Par exemple \:**
<br>toto/feature-add_unit_test_enrich_view

Quand il s'agit d'un bugfix/hotfix il faudra créer votre propre branche à partir de la branche master. Elle prendra la forme de \:

_loginGIT_/bugfix-_intitulé_du_bugfix_
<br>_loginGIT_/hotfix-_intitulé_du_hotfix_
<br>**Par exemple \:**
<br>toto/bugfix-video_template

Un hotfix correspond à la correction d'une fonctionnalité qui ne fonctionne pas du tout.
<br> Un bugfix correspond à la correction d'une fonctionnalité qui marche mais pas comme désiré.

<img src="http://nvie.com/img/git-model@2x.png" alt="Successful Git branching model" width="575">
</details>

<details>
<summary>Basculement vers la branche de développement</summary>

(_Dans le cas d'un ajout de fonctionnalité, sinon sauter cette étape_)

Auparavant vous avez normalement créé un répertoire /usr/local/django_projects et cloné votre fork du dépot pod.
De plus vous êtes dans votre environnement virtuel. Et je continue avec "upstream" comme nom de mon remote. 

Il est nécessaire de basculer vers la branche dev de pod \:
```sh
(django_pod) pod@podvm:~$ cd django_projects/pod/
(django_pod) pod@podvm:-/django_projects/pod$ git checkout --track upstream/dev
```
</details>

<details>
<summary>Branche de travail</summary>

Vous allez créer maintenant votre branche de travail \:
```sh
(django_pod) pod@podvm:~/django_projects/pod$ git branch pseudogit/feature-nouveau_truc_bien
(django_pod) pod@podvm:~/django_projects/pod$ git checkout pseudogit/feature-nouveau_truc_bien
```
Cette commande peut aussi se faire grâce à \:
```sh
(django_pod) pod@podvm:~/django_projects/pod$ git checkout -b pseudogit/feature-nouveau_truc_bien
```
</details>

<details>
<summary>Pousser votre travail</summary>

Quand vous le jugez nécessaire vous devez pousser votre travail vers votre dépot \:
```sh
(django_pod) pod@podvm:~/django_projects/pod$ git push origin pseudogit/feature-nouveau_truc_bien
```
(**Jamais de "git push origin master" !**)
<br>Dans le cas où vous auriez terminé la nouvelle fonctionnalité il faudra procéder à un pull request sur la branche "dev" du dépot d'origine à partir de github pour intégrer votre travail dans le processus de développement. Voir plus bas pour cette procédure.
<br>Si il s'agit d'un hotfix/bugfix il faudra procéder à un pull request sur la branche "master" du dépot d'origine. 
</details>

<details>
<summary>Conclure votre travail</summary>

Quand votre pull request a été accepté et votre travail intégré à la branche de développement il faut retourner à la branche de développement et la tenir à jour.
```sh
(django_pod) pod@podvm:~/django_projects/pod$ git checkout dev
(django_pod) pod@podvm:~/django_projects/pod$ git pull
```

Après c'est à vous de voir si vous voulez garder votre ancienne branche de travail ou non. Par soucis d'historique les branches de travail terminé sont conservés dans le dépot pod mais vous pouvez supprimer votre branche localement \:
```sh
(django_pod) pod@podvm:~/django_projects/pod$ git branch -d pseudogit/feature-nouveau_truc_bien
```
</details>


### Pull Request
_Comment faire une Pull Request sur le dépôt de Pod_

<details>
<summary>Les modalités d'une Pull Request</summary>

Quand vous estimez que votre nouvelle fonctionnalité ou votre correctif est terminé vous pouvez procéder à un Pull Request, c'est à dire une demande de fusion entre votre branche et celle de pod (soit dev ou master selon ce que vous apportez). Les étapes pour y arriver sont les suivantes :
1. Se rendre à "_Pull requests_"
2. Cliquez sur "_New pull request_", cela permet de proposer des merges entre les branches du dépot. Mais, dans notre cas on veut proposez des merges venant de notre dépot. Pour cela cliquez sur le lien "_compare accross forks_".
3. Quatre champs sont à renseigner :
   * **base fork** : le dépot d'origine (EsupPortail/pod)
   * **base** : où vous voulez fusionner (dev si c'est une feature, master si c'est un hotfix/bugfix)
   * **head fork** : votre dépot de pod (celui forké)
   * **compare** : la branche que vous voulez fusionner (pseudogit/feature-nouveau_truc_bien par exemple)
4. Terminer en cliquant sur "Create pull request"

Cela va faire une demande de fusion qui sera traité par les responsables du dépot. N'hésitez pas à commenter vos Pull Requests pour décrire les ajouts et/ou modifications effectués et leurs objectifs !
</details>

### Normes de développement pour les nouvelles fonctionnalités
_Quand vous développez une nouvelle fonctionnalité il est nécessaire de respecter quelques normes par soucis d'organisation du code_
<details>
<summary>Le principe</summary>

Le projet Pod est amené à acceuillir de nouvelles fonctionnalités durant son développement. Cependant elles ne sont pas forcémment utilisés par tout les établissements, car cela varie selon les besoins de chacuns. Ainsi une règle importante à suivre durant le développement d'une nouvelle fonctionnalité est la suivante : 

Ajouter une fonctionnalité n'est pas l'imposer.

Cela veut dire que Pod doit pouvoir être fonctionnel, même si la nouvelle fonctionnalité développée n'est pas activé ou configuré. De ce fait il va falloir mettre en place un moyen de controler la portée de la nouvelle fonctionnalité sur le code général de l'application.
</details>

<details>
<summary>Les variables de configuration</summary>

Une chose simple à faire est de définir pour l'application une/des variables constantes dans les fichiers de configuration (settings.py et settings_local.py) pour contrôler l'activation et la desactivation de la fonctionnalité. Cela peut prendre cette forme : 

_Fichier settings_local.py_
```python
NEW_APPLICATION = True #False
```
Pour activer ou non la nouvelle fonctionnalitée.

_Fichier python existant modifié par votre application_
```python
NEW_APPLICATION = getattr(settings, 'NEW_APPLICATION', False)
```
Pour chercher la variable dans le fichier de settings. Obtient sa valeur et si la variable n'existe pas lui donne "False" par défaut. Ainsi cela prévient tout type d'erreurs concernant des variables manquantes (Si l'on a pas envie de la fonctionnalité, on peut décider de ne pas ajouter du tout les variables dans le fichier settings pour plus de visibilité).

Cette variable NEW_APPLICATION peut maintenant être utilisé dans le code de Pod pour controler le comportement de la nouvelle fonctionnalité selon si elle est activée ou non). Cela prend souvent la forme d'une condition : 

```python
if NEW_APPLICATION :
    <...>
```

Si notre nouvelle fonctionnalité touche aux templates, une étape supplémentaire est requise pour utiliser notre variable : 

_Fichier settings.py_
```python
TEMPLATE_VISIBLE_SETTINGS = (
        ...,
        NEW_APPLICATION
)
```
Ainsi notre variable NEW_APPLICATION est chargée au lancement du serveur et peut-être utilisée dans les templates pour générer du code html/js/css selon sa valeur. Par exemple : 
```html
{% if NEW_APPLICATION %}
    <div id=...>
{% endif %}
```
Ainsi on intégre aux pages du contenu uniquement quand la fonctionnalité est activée.

Enfin, si la nouvelle fonctionnalité contient des nouvelles pages, donc des nouveaux urls on doit ajouter ces urls uniquement si elle est activée. Cela permet d'éviter de tomber sur des urls qui ménent à des erreurs si l'application est désactivée.

_Fichier urls.py_
```python
if settings.NEW_APPLICATION :
    urlpatterns += [
        <url>
    ]
```
On ajoute l'url de l'application dans l'ensemble des urls de Pod uniquement si elle est activée.
> Par soucis de fonctionnement, les urls relatives aux channels (chaînes) doivent être chargées en dernier. Si vous ajoutez des urls mettez les avant.

Voici tout ce qu'il faut retenir pour controler la portée de la nouvelle application selon si elle est activée ou non.
</details>

<details>
<summary>Le format du code Python</summary>

Le projet Pod suit la convention "PEP8" ([PEP8](https://www.python.org/dev/peps/pep-0008/)). Il est nécessaire de formater le code python selon ce modèle. 
<br> _Des logiciels d'édition de code comme par exemple Sublime Text disposent de plugins d'auto-format pour le PEP8 ([Plugin pour SublimeText](https://packagecontrol.io/packages/Python%20PEP8%20Autoformat))_

> Evitez si possible quand vous écrivez du code de mélangez les tabulations et les espaces pour l'indentation. Cela risque de poser des problèmes entre les éditeurs de code 
</details>

<details>
<summary>La traduction</summary>

De préférence il est conseillé de créer votre nouvelle fonctionnalité en anglais puis de proposer une traduction, si nécessaire, en Français minimum. Cette procédure est à suivre, par exemple, si il y a des ajouts au niveau des templates. 

Pour rappel la procédure à suivre pour traduire votre travail se trouve dans la documentation d'installation : [Traduction](https://github.com/EsupPortail/pod/wiki/Installation#traduction)
</details>
