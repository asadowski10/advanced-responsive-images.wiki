L'objectif du plugin est de venir modifier le markup HTML généré par WordPress afin d'y appliquer notre propre markup selon le mode d'implémentation choisi.

Une zone est appelée location dans notre plugin. Chaque location est composée de plusieurs tailles d'images, une image par défaut et selon le mode une image à taille minimale chargée si le JS est désactivé.

Nous avons séparé cela en deux fichiers JSON se situant dans le thème ( /assets/conf-img/ ).
Le premier fichier est celui contenant toutes les tailles d'images que le theme aura besoin : `image-sizes.json`

```js
[
	{
		"small":[],
		"img-300-200":
			{
				"width":"300",
				"height":"200",
				"crop":true
			},
		"img-600-100":
			{
				"width":"600",
				"height":"100",
				"crop":true
			},
	}
]
```