### Avant de commencer le développement
Il est nécessaire d'avoir terminé l'installation de Pod ([Installation](https://github.com/EsupPortail/pod/wiki/Installation)) pour mieux comprendre par la suite.

Ensuite procéder comme suit :
* A partir du depot Pod procéder à un fork sur github.
* Créer un répertoire qui contiendra votre travail. Par exemple /usr/local/django_projects pour reprendre ce qui a été dit dans l'installation et faites un clone de votre projet qui vient d'être fork.
* Faites un remote pour synchroniser votre fork avec le dépot original.
```sh
$ git remote add upstream https://github.com/EsupPortail/pod/
```
* Vérifier avec un git remote -v. Vous devriez normalement voir les liens de votre fork et du dépot d'origine (upstream).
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

### Le modèle de développement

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

### Basculement vers la branche dev
(_Dans le cas d'un ajout de fonctionnalité, sinon sauter cette étape_)

Auparavant vous avez normalement créé un répertoire /usr/local/django_projects et cloné votre fork du dépot pod.
De plus vous êtes dans votre environnement virtuel. Et je continue avec "upstream" comme nom de mon remote. 

Il est nécessaire de basculer vers la branche dev de pod \:
```sh
(django_pod) pod@podvm:~$ cd django_projects/pod/
(django_pod) pod@podvm:-/django_projects/pod$ git checkout --track upstream/dev
```

### Branche de travail

Vous allez créer maintenant votre branche de travail \:
```sh
(django_pod) pod@podvm:~/django_projects/pod$ git branch pseudogit/feature-nouveau_truc_bien
(django_pod) pod@podvm:~/django_projects/pod$ git checkout pseudogit/feature-nouveau_truc_bien
```
Cette commande peut aussi se faire grâce à \:
```sh
(django_pod) pod@podvm:~/django_projects/pod$ git checkout -b pseudogit/feature-nouveau_truc_bien
```

### Pousser votre travail

Quand vous le jugez nécessaire vous devez pousser votre travail vers origin \:
```sh
(django_pod) pod@podvm:~/django_projects/pod$ git push upstream pseudogit/feature-nouveau_truc_bien
```
(**Jamais de "git push upstream master" !**)
<br>Dans le cas où vous auriez terminé la nouvelle fonctionnalité il faudra procéder à un pull request sur la branche "dev" du dépot d'origine à partir de github pour intégrer votre travail dans le processus de développement.
<br>Si il s'agit d'un hotfix/bugfix il faudra procéder à un pull request sur la branche "master" du dépot d'origine. 

### Conclure votre travail

Quand votre pull request a été accepté et votre travail intégré à la branche de développement il faut retourner à la branche de développement et la tenir à jour.
```sh
(django_pod) pod@podvm:~/django_projects/pod$ git checkout dev
(django_pod) pod@podvm:~/django_projects/pod$ git pull
```

Après c'est à vous de voir si vous voulez garder votre ancienne branche de travail ou non. Par soucis d'historique les branches de travail terminé sont conservés dans le dépot pod mais vous pouvez supprimer votre branche localement \:
```sh
(django_pod) pod@podvm:~/django_projects/pod$ git branch -d pseudogit/feature-nouveau_truc_bien
```


### Le format du code Python

Le projet Pod suit la convention "PEP8" ([PEP8](https://www.python.org/dev/peps/pep-0008/)). Il est nécessaire de formater le code python selon ce modèle. 
<br> _Des logiciels d'édition de code comme par exemple Sublime Text disposent de plugins d'auto-format pour le PEP8 ([Plugin pour SublimeText](https://packagecontrol.io/packages/Python%20PEP8%20Autoformat))_
