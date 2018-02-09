### Sommaire
1. [Serveur web en frontal](#serveur-web-en-frontal)
2. [Fichiers static](#fichiers-static)
3. [Lancement](#lancement)

### Serveur web en frontal
_Mise en place du frontal. En exemple ici Apache avec WSGI._

<details>
<summary>Apache</summary>

#### Mise en place du module WSGI
_Il est nécessaire que le module WSGI, utilisé par Apache, soit le même que celui utilisé par l'application Pod._
```sh
[root@tspod /data/www/podprep/django_projects/pod/pod_project]$ pip install mod_wsgi
[root@tspod /data/www/podprep/django_projects/pod/pod_project]$ mod_wsgi-express module-config
```

Il faut mettre ensuite dans le fichier de configuration du module _mod_wsgi/etc/httpd/conf.modules.d/10-wsgi.conf:_
```
LoadModule wsgi_module /data/www/podprep/.virtualenvs/django_pod/lib/python2.7/site-packages/mod_wsgi/server/mod_wsgi-py27.so
```
La 2° ligne, donnée par la commande mod_wsgi-express module-config, correspondant au WSGIPythonHome, n'est pas utile à ce niveau car directement positionné dans le fichier pod.conf.

> Sur l'environnement de pré-production, après les précédentes manipulations, le répertoire _/data/www/podprep/.virtualenvs/django_pod/lib/python2.7/site-packages/mod_wsgi_ n'était pas créé.
Ce répertoire mod_wsgi se trouvait ailleurs (voir le retour de la commande mod_wsgi-express module-config pour savoir la position exacte), à priori : _/usr/lib64/python2.7/site-packages/mod_wsgi_
>
> Pour corriger ce problème il faut alors copier ce répertoire dans l'environnement virtuel, en tant que _root_, et positionner les droits pour l'utilisateur apache dessus :
```sh
[root@tspod /data/www/podprep/]$ cd /data/www/podprep/.virtualenvs/django_pod/lib/python2.7/site-packages/
[root@tspod /data/www/podprep/.virtualenvs/django_pod/lib/python2.7/site-packages/]$ cp -R /usr/lib64/python2.7/site-packages/mod_wsgi .
[root@tspod /data/www/podprep/.virtualenvs/django_pod/lib/python2.7/site-packages/]$ chown apache:apache mod_wsgi -R
```

#### Création du Virtual Host
_Voici le fichier de configuration du Virtual host Pod - **/etc/httpd/conf.d/pod.conf** - pour Apache 2.4 :_
```sh
# UM - LB - Parametrage requis pour Pod
# WSGIPythonHome et WSGIPythonPath ne peuvent se trouver dans un bloc <VirtualHost>
WSGIPythonHome /data/www/podprep/.virtualenvs/django_pod
WSGIPythonPath /data/www/podprep/django_projects/pod/pod_project:/data/www/podprep/.virtualenvs/django_pod/lib/python2.7/site-packages

<VirtualHost *:80>
        # Pour activer le PHP
	<FilesMatch \.php$>
    	SetHandler application/x-httpd-php
	</FilesMatch>

        ServerName pod-prep.umontpellier.fr

        ServerAdmin loic.bonavent@umontpellier.fr

        AddDefaultCharset UTF-8

	LogFormat "%a %h %l %u %t \"%r\" %>s %b \"%{Referer}i\" \"%{User-Agent}i\"" combined
	ErrorLog  "/var/log/httpd/podprep_error_log"
	CustomLog "/var/log/httpd/podprep_access_log" combined
	LogFormat "%h %l %u %t \"%r\" %>s %b" common

        Alias /robots.txt /data/www/podprep/django_projects/pod/pod_project/core/theme/UM/robots.txt
        Alias /favicon.ico /data/www/podprep/django_projects/pod/pod_project/core/theme/UM/assets/images/favicon.ico

        Alias /media/ /data/www/podprep/media/
        Alias /static/ /data/www/podprep/django_projects/pod/pod_project/static/

        <Directory /data/www/podprep/django_projects/pod/pod_project/static>
        Require all granted
        </Directory>

        <Directory /data/www/podprep/media>
        Require all granted
        </Directory>

        WSGIScriptAlias / /data/www/podprep/django_projects/pod/pod_project/pod_project/wsgi.py
	WSGIPassAuthorization On

	WSGIDaemonProcess pod python-path=/data/www/podprep/django_projects/pod/pod_project:/data/www/podprep/.virtualenvs/django_pod/lib/python2.7/site-packages user=podprep group=apache
        WSGIProcessGroup pod

        <Directory /data/www/podprep/django_projects/pod/pod_project/pod_project>
		AllowOverride all
 		<Files wsgi.py>
        	Require all granted
        	</Files>
        </Directory>

	# Configuration utile pour la migration et continuité des anciens liens
	# Gestion des fichiers PHP
	<FilesMatch \.php$>
	    SetHandler application/x-httpd-php
	</FilesMatch>
        Alias /migration/ "/data/www/podprep/public_html/"

        <Directory "/data/www/podprep/public_html">
           Require all granted
           AllowOverride all
        </Directory>
 </VirtualHost>
```

#### Gestion des droits des fichiers
_Il est nécessaire de donner les droits à l'utilisateur d'Apache aux fichiers Web de l'application._
_En tant que root :_
```sh
[root@ts-sun-video ~]# chmod 755 /data/www/podprep/
[root@ts-sun-video ~]# chmod -R podprep:apache /data/www/podprep/media/
[root@ts-sun-video ~]# chmod -R apache:apache /data/www/podprep/.virtualenvs/
[root@ts-sun-video ~]# chmod -R podprep:apache /data/www/podprep/django_projects/
[root@ts-sun-video ~]# chmod 755 /data/www/podprep/media -R
[root@ts-sun-video ~]# chmod -R o-rx /data/www/podprep/django_projects/pod/
```

#### Activer le Virtual Host
_Pour éviter de redémarrer Apache, il est possible d'activer simplement le Virtual Host_
```sh
[pod@tspod /data/www/podprep/django_projects/pod/pod_project]$ sudo a2ensite pod.conf
  Enabling site pod.
  To activate the new configuration, you need to run:
    service apache2 reload
[pod@tspod /data/www/podprep/django_projects/pod/pod_project]$ service apache2 reload
  [ ok ] Reloading web server config: apache2.
```
</details>

### Fichiers static
_Gestion des fichiers statiques (images, css, js, etc...)_
<details>
<summary>Fichiers static</summary>

_Par défaut, chaque application possède ses propres fichiers statiques (images, css, javascript etc.) La commande ci-après permet de les centraliser pour que ces fichiers soient distribués plus facilement par le fontal web._
```sh
[pod@tspod /data/www/podprep/django_projects/pod/pod_project]$  mkdir static
[pod@tspod /data/www/podprep/django_projects/pod/pod_project]$  python manage.py collectstatic
```

**Attention, il faudra donc répéter cette commande lors de chaque mise en production** _(pensez à charger l'environnement si nécessaire)_.
```sh
# Lignes de la documentation officielle
#[pod@tspod /]$ cd /data/www/podprep/
#[pod@tspod /data/www/podprep]$ workon django_pod
# Pour ma part, je fais :
[pod@tspod /]$ cd
[pod@tspod /]$ source .bashrc
[pod@tspod /data/www/podprep]$ cd /data/www/podprep/django_projects/pod/pod_project/
[pod@tspod /data/www/podprep/django_projects/pod/pod_project]$ ./manage.py collectstatic
```
</details>

### Lancement
_Etapes avant le lancement du serveur, notamment les tests._
<details>
<summary>Redémarrage et tests</summary>

_Se référer à la documentation de base : https://github.com/EsupPortail/pod/wiki/Mise-en-Production#lancement_
</details>