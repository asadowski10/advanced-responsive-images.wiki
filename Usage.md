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