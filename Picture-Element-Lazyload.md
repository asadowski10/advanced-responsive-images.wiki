# Description

//TODO Description du picture element lazyload

```html
<noscript>
    <!-- data-location="entry-article" -->
    <img src="https://ndd.com/wp-content/uploads/sites/2/cache/uploads/2018/03/image.jpg" class="lazyload article__img" alt="" />
</noscript>
<picture>
    <!--[if IE 9]><video style="display: none"><![endif]-->

    <source data-srcset="https://ndd.com/wp-content/uploads/sites/2/cache/uploads/2018/03/image.jpg, https://ndd.com/wp-content/uploads/sites/2/cache/uploads/2018/03/imagex2.jpg 2x" srcset="data:image/gif;base64,R0lGODlhAQABAAAAACH5BAEKAAEALAAAAAABAAEAAAICTAEAOw==" />

    <!--[if IE 9]></video><![endif]-->
    <img src="data:image/gif;base64,R0lGODlhAQABAAAAACH5BAEKAAEALAAAAAABAAEAAAICTAEAOw==" class="lazyload article__img" alt=""/>
</picture>
```
# Fichiers de base

* Fichier image-sizes.json

```js
[{
    "small": [],
    "img-965-545": {
        "width": "965",
        "height": "545",
        "crop": true
    },
    "img-1930-1090": {
        "width": "1930",
        "height": "1090",
        "crop": true
    },
}]
```

* Fichier locations.json
```js
[
  {
    "entry-article": [
      {
        "srcsets": [
          {
            "srcset" : "",
            "size": "img-965-545"
          },
          {
            "srcset" : "2x",
            "size": "img-1930-1090"
          }
        ],
        "default_img": "thumb-965-545.jpg",
        "img_base": "img-965-545"
      }
    ]
  }
]
```
* Fichier default-picture.tpl

Au même niveau que le dossier conf-img, il faudra créer un dossier /tpl/ dans lequel vous allez y insérer vos différents templates ci-dessous.
Le premier est le template générique default-picture.tpl qui va définir la structure générale de vos images. Il est important au bon fonctionnement de ce mode.

```html
<noscript>
    %%data-location%%
    <img src="%%default_img%%" %%attributes%% />
</noscript>
<picture>
    <!--[if IE 9]><video style="display: none"><![endif]-->

    %%sources%%

    <!--[if IE 9]></video><![endif]-->
    <img %%srcgif%% %%attributes%%/>
</picture>
```
Variables : 

- %%data-location%% : applique un commentaire html pour donner l'information sur la location donnée pour l'image
- %%default_img%% : WordPress génère une image dont la taille est définie par l'attribut "img_base" pour la location donnée en mode NO JS
- %%attributes%% : génère les balises alt et class de l'image
- %%srcgif%% : applique le markup src suivant 'src="' . ARI_PIXEL . '"' // ARI_PIXEL est une constante correspondant à un pixel transparent 'data:image/gif;base64,R0lGODlhAQABAAAAACH5BAEKAAEALAAAAAABAAEAAAICTAEAOw=='
- %%sources%% : remplace le contenu de la location définie ci-dessous

# Fichier pour une location

Dans l'exemple tout en haut, nous avons nommé notre location "entry-article", de ce fait, il faudra créer un fichier entry-article.tpl au même niveau que le fichier default-picture.tpl afin d'y renseigner vos sources en fonction de vos breakpoints.

```html
<source data-srcset="%%img-965-545%%, %%img-1930-1090%% 2x" %%srcset%% />
```
La variable %%img-965-545%% correspond à celle replie dans votre fichier locations.json mais également va vérifier que la taille a été déclarée dans image-sizes.json. Si tout est bon alors WordPress viendra générer l'image à la taille demandée et nous pourrons remplacer la variable par l'URL voulue. Il en va de même avec la variable %%img-1930-1090%%

La variable %%srcset%% sera remplacée par le markup HTML suivant : 
```html
'srcset="' . ARI_PIXEL . '"' // ARI_PIXEL est une constante correspondant à un pixel transparent 'data:image/gif;base64,R0lGODlhAQABAAAAACH5BAEKAAEALAAAAAABAAEAAAICTAEAOw=='
```
