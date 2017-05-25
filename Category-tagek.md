# Category tagek

## the_content()
[the_content()](https://developer.wordpress.org/reference/functions/the_content/) dokumentáció

Megjeleníti a poszt tartalmát.

Paraméterek:
- **$more_link_text**: *string*, opcionális, alapértelmezetten: null, a "tovább gomb" szövegéért felel
- **$strip_teaser**: *boolean*, opcionális, alapértelmezetten: `false`

```
// ebben az esetben a tovább olvasom felirat és a bejegyzés címe jelenik meg
<?php the_content( 'Tovább olvasom:' . get_the_title() ); ?>
```

&nbsp;

## single_cat_title()
[single_cat_title()](https://developer.wordpress.org/reference/functions/single_cat_title/) dokumentáció



## category_description()
[category_description()](https://developer.wordpress.org/reference/functions/category_description/) dokumentáció

A megadott kategória leírását írja ki. Paraméterként egyetlen **$category** *integer*t vár, mely opcionális és a kategória ID-jának megfelelő szám. 

```
// a 3-as ID-val rendelkező kategória szöveges leírását adja vissza stringként
<?php echo category_description(3); ?>
```
&nbsp;
