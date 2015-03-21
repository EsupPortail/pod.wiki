## Mise en production
### Base de données

Lors de la mise en production, il est conseillé d'utiliser une base de donénes MySql ou PostgreSql.

Si vous n'avez pas de serveur existant, voici un exemple de mise en place MySql :
```sh
root@podvm:~# aptitude install mysql-server mysql-client phpmyadmin
```
La base de données pour l'application a été créé via phpmyadmin avec comme utilisateur pod et la base de données pod.

2° methode sans phpmyadmin :
Installer mysql (installation en root):
```sh
root@podvm:~# aptitude install mysql-server mysql-client
```
 Pour faciliter l'accès à mysql créer dans /root un fichier ”.my.cnf” et mettez dedans :
```sh
[client]
user = root
password = 'celui choisi à l'installation de mysql'
```
Créer la base de données que nous appelerons 'pod' :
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
----
 Après avoir créé une base mysql, dans le settings.py, remplacer la partie database par :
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
On repasse en pod et on crée les tables dans la bases de données :
```sh
(django_pod)pod@podvm:~/django_projects/pod/pod_project$ python manage.py syncdb
(django_pod)pod@podvm:~/django_projects/pod/pod_project$ python manage.py migrate
```

### Serveur Web en Frontal
#### Apache




