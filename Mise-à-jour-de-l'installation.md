## Mise à jour
Procédure de mise en production

Ceci détermine la suite d'étapes à suivre pour mettre à jour Pod sur le serveur de production.

    Copie du dossier de la version de production

cp -r pod pod.next

    Mise à jour de la copie

git pull renater

    Lancement du serveur de test sur la copie (ne pas oublier de mettre DEBUG=True dans le settings.py)

python manage.py runserver XXXX.XXXX.XXXX.XXXX:8000

    Réalisations de tests fonctionnels
    Si tout s'est bien passé, on supprime la copie avant de passer à la suite

rm -rf pod.next

    Création d'un “point de restauration” sur la version actuellement utilisée de Pod et de sa BDD

cp -r pod pod.back.YYYY-MM-DD

    Vérification qu'aucun encodage ne se déroule actuellement

ps auxf | grep ffmpeg

    Mise à jour de la version de production

git pull

    Modifications spécifiques à la version de Pod si besoin (settings.py, urls-perso.py, etc…)
    Lancement du collecstatic

python manage.py collectstatic