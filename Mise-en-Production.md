### Sommaire
1. [Base de données](#base-de-données)
2. [Serveur web en frontal](#serveur-web-en-frontal)
    1. Apache
    2. NGINX
    3. WSGI et uWSGI
3. [Fichiers static](#fichiers-static)
4. [Lancement](#lancement)

### Base de données
_Lors de la mise en production, il est conseillé d'utiliser une base de données MySql ou PostgreSql._
_Si vous n'avez pas de serveur existant, voici un exemple de mise en place MySql :_
<details>
<summary>Base de données</summary>

#### Méthode avec phpmyadmin
```sh
root@podvm:~# aptitude install mysql-server mysql-client phpmyadmin
```

La base de données pour l'application a été créée via phpmyadmin avec comme utilisateur _pod_ et la base de données _pod_.

#### Méthode sans phpmyadmin
_Installation en root_:
```sh
root@podvm:~# aptitude install mysql-server mysql-client
```

***

 Pour faciliter l'accès à mysql créer dans /root un fichier _”.my.cnf”_ et mettez dedans :
```sh
[client]
user = root
password = 'celui choisi à l'installation de mysql'
```
Créer la base de données que nous appellerons 'pod' :
```sh
root@podvm:~# mysqladmin create pod
```
Puis donnez les droits d'accès à pod à notre utilisateur pod
```sh
root@podvm:~# mysql
mysql> GRANT ALL PRIVILEGES ON pod.* TO 'pod'@localhost IDENTIFIED BY 'mot de passe';
Query OK, 0 rows affected (0.00 sec)
```
```sh
mysql> exit
```

***

_Après avoir créé une base mysql, dans le settings.py, remplacer la partie database par :_
#### Mysql
```Python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',           # Add 'postgresql_psycopg2', 'mysql', 'sqlite3' or 'oracle'.
        'NAME': 'pod',                          # Or path to database file if using sqlite3.
        # The following settings are not used with sqlite3:
        'USER': 'pod',
        'PASSWORD': 'mot de passe de pod',
        'HOST': '',                        # Empty for localhost through domain sockets or '127.0.0.1' for localhost through TCP.
        'PORT': '',                                 # Set to empty string for default.
        'OPTIONS': { 'init_command': 'SET storage_engine=INNODB;' },        # On veut que la base utilise des tables au format InnoDB
    }
}
```

#### PostGreSql
```Python
DATABASES = {
#Configuration MySql
    'default': {
        'ENGINE': 'django.db.backends.postgresql_psycopg2',
        'NAME': 'pod',
        'USER': 'pod',
        'PASSWORD': '********',
        'HOST': 'bdd.univ.fr',
        'PORT': '',
        #'OPTIONS': {'init_command': 'SET storage_engine=INNODB;'}
    }
}
```

Attention, pour PostGreSql, il faudra installer ces paquets supplémentaires :
```sh
(django_pod)pod@podvm:~# sudo aptitude install libpq-dev
(django_pod)pod@podvm:~# pip install psycopg2
```

#### Migration vers la base de données :
_On repasse en pod et on crée les tables dans la bases de données :_
```sh
(django_pod)pod@podvm:~/django_projects/pod/pod_project$ python manage.py migrate
(django_pod)pod@podvm:~/django_projects/pod/pod_project$ python manage.py loaddata core/fixtures/initial_data.json 
(django_pod)pod@podvm:~/django_projects/pod/pod_project$ python manage.py createsuperuser --username root
```
</details>

### Serveur Web en Frontal
_Mise en place du frontal. Deux alternatives : Apache ou NGINX. Tout deux utiliseront wsgi._

<details>
<summary>Apache</summary>

#### Installation des paquets
```sh
(django_pod)pod@podvm:~/django_projects/pod/pod_project$ sudo aptitude install apache2 apache2.2-common apache2-mpm-prefork apache2-utils libexpat1 libapache2-mod-wsgi
```

#### Création du virtual host
```sh
(django_pod)pod@podvm:~/django_projects/pod/pod_project$ sudo vim /etc/apache2/sites-available/pod.conf
```

_Voici un exemple de vhost :_
_Attention, les données sont à modifier selon votre installation !_

> Apache 2.2
```sh
<VirtualHost *:80>
        ServerName pod.univ.fr
        ServerAdmin admin@univ.fr

        ErrorLog ${APACHE_LOG_DIR}/pod-error.log
        CustomLog ${APACHE_LOG_DIR}/pod-access.log combined

        #Alias /robots.txt /usr/local/django_projects/pod/pod_project/static/robots.txt
        Alias /favicon.ico /usr/local/django_projects/pod/pod_project/static/LILLE1/images/favicon.ico

        Alias /media/ /var/pod/media/
        Alias /static/ /usr/local/django_projects/pod/pod_project/static/

        <Directory /usr/local/django_projects/pod/pod_project/static>
                Order deny,allow
                Allow from all
                Options FollowSymLinks
                AllowOverride None
        </Directory>

        <Directory /var/pod/media>
                Order deny,allow
                Allow from all
                Options FollowSymLinks
                AllowOverride None
        </Directory>

        WSGIScriptAlias / /usr/local/django_projects/pod/pod_project/pod_project/wsgi.py
        #WSGIPythonPath /usr/local/django_projects/pod/pod_project:/home/pod/.virtualenvs/django_pod/lib/python2.7/site-packages
        WSGIDaemonProcess pod python-path=/usr/local/django_projects/pod/pod_project:/home/pod/.virtualenvs/django_pod/lib/python2.7/site-packages
        WSGIProcessGroup pod

        <Directory /usr/local/django_projects/pod/pod_project/pod_project>
                <Files wsgi.py>
                  Order deny,allow
                  Allow from all
                </Files>
        </Directory>

        <LocationMatch "\.(jpg|css|gif|pdf|ico)$">
                SetHandler None
        </LocationMatch>

        AddType video/mp4       .mp4
        AddType video/webm      .webm

</VirtualHost>
```

> Apache 2.4
```sh
<VirtualHost *:80>
        ServerName pod.univ.fr
        ServerAdmin admin@univ.fr

        ErrorLog ${APACHE_LOG_DIR}/pod-error.log
        CustomLog ${APACHE_LOG_DIR}/pod-access.log combined

        Alias /robots.txt /home/pod/django_projects/pod/pod_project/static/robots.txt
        Alias /favicon.ico /home/pod/django_projects/pod/pod_project/static/favicon.ico

        Alias /media/ /var/pod/media/
        Alias /static/ /home/pod/django_projects/pod/pod_project/static/

        <Directory /home/pod/django_projects/pod/pod_project/static>
        Require all granted
        </Directory>

        <Directory /var/pod/media>
        Require all granted
        </Directory>

        WSGIScriptAlias / /home/pod/django_projects/pod/pod_project/pod_project/wsgi.py
        #WSGIPythonPath /home/pod/django_projects/pod/pod_project:/var/www/.virtualenvs/django_pod/lib/python2.7/site-packages

        WSGIDaemonProcess pod python-path=/home/pod/django_projects/pod/pod_project:/home/pod/.virtualenvs/django_pod/lib/python2.7/site-packages
        WSGIProcessGroup pod

        <Directory /home/pod/django_projects/pod/pod_project/pod_project>
        <Files wsgi.py>
        Require all granted
        </Files>
        </Directory>

</VirtualHost>
```

***

> Attention, les vidéos vont être uploadées dans le répertoire « média ». Il faut donc prévoir de l'espace disque pour ce répertoire et **donner le droit en lecture et en écriture** à l'utilisateur web (www-data).
```sh
(django_pod)pod@podvm:~/django_projects/pod/pod_project$ sudo chown -R www-data:www-data media/
```

#### Activer le vhost
```sh
(django_pod)pod@podvm:~/django_projects/pod/pod_project$ sudo a2ensite pod.conf
  Enabling site pod.
  To activate the new configuration, you need to run:
    service apache2 reload
(django_pod)pod@podvm:~/django_projects/pod/pod_project$ service apache2 reload
  [ ok ] Reloading web server config: apache2.
(django_pod)pod@podvm:~/django_projects/pod/pod_project$
```
</details>

<details>
<summary>NGINX</summary>

#### Installation de NGINX
https://code.djangoproject.com/wiki/DjangoAndNginx
```sh
(django_pod)pod@podvm:~/django_projects/pod/pod_project$ sudo aptitude install nginx python-flup
```

Dans le répertoire du projet django lancer le _fastcgi_ :
```sh
(django_pod)pod@podvm:~/django_projects/pod/pod_project$ python ./manage.py runfcgi host=127.0.0.1 port=8080
```

Créer les fichiers de configurations de NGINX pour votre projet, ici on va appeler le projet pod :
```sh
(django_pod)pod@podvm:~/django_projects/pod/pod_project$ sudo touch /etc/nginx/sites-available/pod.conf
(django_pod)pod@podvm:~/django_projects/pod/pod_project$ sudo ln -s /etc/nginx/sites-available/sample_project.conf /etc/nginx/sites-enabled/pod.conf
```

Configuration minimale du fichier _pod.conf_
```sh
server {
  listen 80;
  server_name myhostname.com;
  access_log /var/log/nginx/pod.access.log;
  error_log /var/log/nginx/pod.error.log;

  # https://docs.djangoproject.com/en/dev/howto/static-files/#serving-static-files-in-production
  location /static/ { # STATIC_URL
      alias /home/www/myhostname.com/static/; # STATIC_ROOT
      expires 30d;
  }

  location /media/ { # MEDIA_URL
      alias /home/www/myhostname/static/; # MEDIA_ROOT
      expires 30d;
  }

  location / {
      include fastcgi_params;
      fastcgi_pass 127.0.0.1:8080;
  }
}
```

Relancer nginx :
```sh
(django_pod)pod@podvm:~/django_projects/pod/pod_project$ sudo /etc/init.d/nginx reload
```

Si les urls ne fonctionnent pas, rajouter dans le fichier _pod.conf_ dans location /
```sh
fastcgi_split_path_info ^()(.*)$;
```
</details>

### Fichier static
_Gestion des fichiers statiques (images, css, js, etc...)_
<details>
<summary>Fichiers static</summary>

Par défaut, chaque application possède ses propres fichiers statiques (images, css, javascript etc.)
La commande ci-après permet de les centraliser pour que ces fichiers soient distribués plus facilement par le fontal web.
```sh
(django_pod)pod@podvm:~/django_projects/pod/pod_project$ mkdir static
(django_pod)pod@podvm:~/django_projects/pod/pod_project$ ll
  total 968
  drwxr-xr-x 7 pod pod   4096 mai   19 17:12 core
  -rw-r--r-- 1 pod pod 221184 mai   19 17:12 db.sqlite3
  drwxr-xr-x 2 pod pod   4096 mai   19 17:05 django_cas_gateway
  drwxr-xr-x 3 pod pod   4096 mai   19 16:43 locale
  -rwxr-xr-x 1 pod pod    254 avril 25 17:24 manage.py
  drwxr-xr-x 5 pod pod   4096 mai   19 17:11 media
  drwxr-xr-x 2 pod pod   4096 mai   19 17:05 pod_project
  drwxr-xr-x 5 pod pod   4096 mai   19 16:00 pods
  -rwxr-xr-x 1 pod pod 730429 avril 25 17:24 schema_bdd.jpg
  drwxr-xr-x 2 pod pod   4096 mai   19 17:26 static
(django_pod)pod@podvm:~/django_projects/pod/pod_project$ python manage.py collectstatic
```

**Attention, il faudra donc répéter cette commande lors de chaque mise en production.**
```sh
workon django_pod
cd django_projects/pod/pod_project/
python manage.py collectstatic
```
</details>

### Lancement
_Etapes avant le lancement du serveur, notamment les tests._
<details>
<summary>Redémarrage et tests</summary>

Il est nécessaire de redémarrer votre frontal web. Dans cet exemple un Apache :
```sh
(django_pod)pod@podvm:~/django_projects/pod/pod_project$ sudo service apache2 restart
  [ ok ] Restarting web server: apache2 ... waiting
```

Refaire les tests de fonctionnement.
> Se référer aux tests dans la documentation d'installation : https://github.com/EsupPortail/pod/wiki/Installation#tests

Bien vérifier l'ajout d'une vidéo et son encodage !

