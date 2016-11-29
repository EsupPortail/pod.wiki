Il est possible d'afficher une liste de contenus publiés sur une instance de Pod (par chaîne / theme / utilisateur / type / discipline ou mot-clé) depuis une page servie depuis un autre site en utilisant :
* la balise HTML `<iframe>`,
* une librairie JS ([iFrame Resizer](http://davidjbradshaw.github.io/iframe-resizer/)) facilitant les manipulations sur cette balise,
* un peu de Javascript pour instancier et paramétrer le contenu de ladite librairie.

##Marquage type
Voici un exemple de marquage listant les contenus de l'utilisateur « username » depuis l'instance de Pod « pod.univ.fr » :
```HTML
<script type="text/javascript"
        src="http://pod.univ.fr/static/js/iframe-resizer/iframeResizer.min.js"></script>


<iframe id="pod_frame"
        src="http://pod.univ.fr/videos/?owner=username&is_iframe=1"
        style="width: 100%; border: 0 none;"></iframe>


<script type="text/javascript">

    window.onload = function( ) {

        iFrameResize( {
                //checkOrigin: 'pod.univ.fr',
                //bodyBackground: "#fff none no-repeat fixed center",
            },
            '#pod_frame'
        );
    };

</script>
```

##Principe
Le principe consiste à appeler dans un iframe (attribut « src »)
```HTML
<iframe id="pod_frame"
        src="http://pod.univ.fr/videos/?owner=username&is_iframe=1"
        style="width: 100%; border: 0 none;"></iframe>
```

une URL existante de Pod, parmi celles listant les vidéos par chaînes / thèmes / utilisateurs / types / disciplines ou mots-clés (accessibles depuis le menu et la colonne de droite de la page d'accueil de Pod), puis à lui ajouter le paramètre « is_iframe » en donnant une valeur (n'importe laquelle) à ce dernier.

L'appel de fichier Javascript
```HTML
<script type="text/javascript"
        src="http://pod.univ.fr/static/js/iframe-resizer/iframeResizer.min.js"></script>
```

charge un outil permettant de le redimensionner (en hauteur) selon son contenu (entre autres possibilités, voir [iFrame Resizer](http://davidjbradshaw.github.io/iframe-resizer/)), à l'aide des quelques lignes de javascript
```javascript
iFrameResize( {
        //checkOrigin: 'pod.univ.fr',
        //bodyBackground: "#fff none no-repeat fixed center",
    },
    '#pod_frame'
);
```

qui le suivent, que vous pouvez encapsuler dans un
```javascript
window.onload = function( ) {
    …
};
```

(ou pas) selon votre contexte (chargement du code Javascript dans `<head></head>`, avant `</body>`, utilisation d'un CMS, etc.).

**Important**
Le paramètre `checkOrigin:` peut contenir :
* le nom de domaine de votre instance de Pod (si votre page est sur un domaine différent),
* `true` (par défaut, soit le domaine figurant dans l'attribut `src`de l'`<iframe>`),
* `false` (pas de contrôle de provenance du contenu de l'`<iframe>`).

##Modifier l'aspect
Il est possible d'agir sur le fond de l'`<iframe>` en décommentant et éditant le paramètre `bodyBackground:`.

De même, les informations de style contenues dans l'attribut `style` de l'`<iframe>` peuvent être fournies séparément :
```CSS
#pod_frame {

    width: 100%;
    border: 0 none;
    …
}
```
et éditées si nécessaire.

##Exemples
Voici quelques exemples de mise en œuvre, d'après les contenus d'UNS.Pod, listant des contenus correspondant à :
* [une chaîne](http://unspod.unice.fr/static/iframed_lists_samples/channel.html),
* [une discipline](http://unspod.unice.fr/static/iframed_lists_samples/discipline.html),
* [un type](http://unspod.unice.fr/static/iframed_lists_samples/type.html).

##Source
Vous pouvez télécharger [une archive zip contenant un fichier HTML](http://unspod.unice.fr/static/iframed_lists_samples/iframed_list-sample.html.zip) reprenant l'exemple ci-dessus.
