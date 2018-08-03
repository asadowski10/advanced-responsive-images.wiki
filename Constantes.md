# 1 - Constantes

## ARI_JSON_DIR
Cette constante vous permettra de modifier le chemin vers le dossier des fichiers de configuration du plugin.

```php
define( 'ARI_JSON_DIR', get_template_directory() . '/src/conf-img/' );
```

## ARI_MODE
Cette constante vous permettra de modifier le mode d'implémentation que vous souhaitez mettre en place sur votre site.

```php
define( 'ARI_MODE', 'picture_lazyload' );
```

## ARI_PIXEL
Cette constante vous permettra de modifier le pixel transparent utilisé pour le lazyload.

```php
define( 'ARI_PIXEL', 'data:image/gif;base64,R0lGODlhAQABAAAAACH5BAEKAAEALAAAAAABAAEAAAICTAEAOw==' );
```

## ARI_CONTEXT
Cette constante vous permettra de modifier le mode d'implémentation pour un chargement côté WordPress ou dans vos intégrations HTML/PHP si vous utilisez le : https://github.com/BeAPI/beapi-frontend-framework

```php
define( 'ARI_CONTEXT', 'back' );
```
