Il est possible d'afficher une liste de contenus publiés sur Pod depuis une page d'un site externe (perso, de labo, etc.) en utilisant le marquage ci-dessous.

`
<html>

    <head>

        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">

        <title>Pod - list videos through an iframe</title>

    </head>

    <body>

        <!--

            This sample page shows how to integrate an iframe displaying
            a list of videos corresponding to a channel, theme, discipline,
            owner, type or tag into an external website.

            Change iframe « src » attribute to the actual Pod url and add
            « is_iframe=something » to url vars as follows:
                http://pod.univ.fr/videos/?discipline=discipline_slug&is_iframe=1
                http://pod.univ.fr/videos/channel_slug/theme_slug/?is_iframe=yes
                http://pod.univ.fr/videos/?owner=username&is_iframe=yahaa
                etc.

            Iframe height will be dynamically defined according to content with
            iFrameResizer (https://github.com/davidjbradshaw/iframe-resizer),
            which gives the possibility to redefine iframe content background
            by uncommenting and editing the « bodyBackground » value.

            IMPORTANT: you *need* to change the « checkOrigin » value to your
            Pod domain name, or set it to false.

        -->

        <script type="text/javascript"
                src="http://pod.univ.fr/static/js/iframe-resizer/iframeResizer.min.js"></script>

        <iframe id="pod_frame"
                src="http://pod.univ.fr/videos/?owner=username&is_iframe=true"
                style="width: 100%; border: 0 none;"></iframe>

        <script type="text/javascript">

            window.onload = function( ) {

                iFrameResize( {
                        checkOrigin: 'pod.univ.fr',
                        //bodyBackground: "#fff none no-repeat fixed center",
                    },
                    '#pod_frame'
                );
            };

        </script>


    </body>

</html>
`

Le principe consiste à appeler (attribut « src ») une URL existante de Pod, parmi celles listant les vidéos par chaînes / thèmes / utilisateurs / types / disciplines / mots-clés (accessibles depuis le menu et la colonne de droite de la page d'accueil de Pod), puis à lui ajouter le paramètre « is_sample » en donnant une valeur à ce dernier.

L'appel de fichier JS avant l'iframe charge de quoi permettre d'agir sur ce dernier, pour le redimensionner (en hauteur) selon son contenu et changer sa couleur de fond (entre autres, voir [iFrame Resizer](http://davidjbradshaw.github.io/iframe-resizer/)), à l'aide du javascript qui le suit.

Vous pouvez télécharger [le fichier HTML complet de l'exemple ci-dessus](http://unspod.unice.fr/static/iframed_lists_samples/iframed_list-sample.html.zip).

Voici quelques possibilités de mise en œuvre :
* [pour un type](http://unspod.unice.fr/static/iframed_lists_samples/type.html),
* [pour une discipline](http://unspod.unice.fr/static/iframed_lists_samples/channel.html),
* [pour une chaîne](http://unspod.unice.fr/static/iframed_lists_samples/channel.html).