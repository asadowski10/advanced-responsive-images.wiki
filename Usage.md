# Image à la UNE

```php
<?php the_post_thumbnail(  'thumbnail', [
      'data-location' => 'landing-cover',
      'class'         => 'landing__cover__img',
] ); ?>
```

# Autres images 
Si vous récupéré un ID d'une image qui n'est pas forcément celle à la UNE ou autre vous devez utiliser cette fonction

Avant WP 5.6 && ARI 3.1.0
```php
<?php echo bea_get_attachment_image( $background_img, 'thumbnail', false, [
	'data-location' => 'landing-cover',
	'class'         => 'landing__cover__img',
] ); ?>
```
Après 
```php
<?php echo wp_get_attachment_image( $background_img, 'thumbnail', false, [
	'data-location' => 'landing-cover',
	'class'         => 'landing__cover__img',
] ); ?>
```

# Paramètres possibles

```html
'data-location' => 'landing-cover' : nom de votre location,
'data-mode' => 'lazysize' : surcharge du mode général spécifiquement pour cette image,
'data-tpl => 'picture-test' : surcharge du template par défaut pour cette image ( default-picture.tpl )
'data-caption' => true : permet d'afficher la légende contribuée de l'image,
'caption' => 'xxxx' : permet de surcharger la légende pour une image précise,
'placeholder' => false : permet de désactiver l'image placeholder par défaut et retourner une chaine html vide si aucune image n'est contribuée,
'alt' => 'none' : permet de ne pas générer de balise alt pour l'accessibilité
```

