# Image à la UNE

```php
<?php the_post_thumbnail(  'thumbnail' [
      'data-location' => 'landing-cover',
      'class'         => 'landing__cover__img',
] ); ?>
```

# Autres images 
Si vous récupéré un ID d'une image qui n'est pas forcément celle à la UNE ou autre vous devez utiliser cette fonction

```php
<?php echo bea_get_attachment_image( $background_img, 'thumbnail', false, [
	'data-location' => 'landing-cover',
	'class'         => 'landing__cover__img',
] ); ?>
```

# Paramètres possibles

```php
[ 'data-location' => 'landing-cover' => nom de votre location,
'data-mode' => 'lazysize' => surcharge du mode général spécifiquement pour cette image,
'data-tpl => 'picture-test' => surcharge du template par défaut pour cette image ( default-picture.tpl ), ]
```

