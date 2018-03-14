## OEMBED (prochainement)
Pod permet de servir du contenu compatible Oembed.

Il suffit pour cela de configurer son API pour y configurer : 
```
URL scheme: http://<NOM_DE_DOMAINE_POD>/video/*
URL scheme: https://<NOM_DE_DOMAINE_POD>/video/*
URL scheme: http://<NOM_DE_DOMAINE_POD>/video_priv/*
URL scheme: https://<NOM_DE_DOMAINE_POD>/video_priv/*
API endpoint: https://<NOM_DE_DOMAINE_POD>/oembed/
```
Les vidéos en accès normale ou en accès privées sont désservies par Pod.
