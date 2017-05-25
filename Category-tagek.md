# Category tagek

## the_category()
[the_category()](https://developer.wordpress.org/reference/functions/the_category/) dokumentáció

Az aktuális poszthoz rendelt kategóriákat írja ki.

Paraméterek:
- **$separator**: *string*, opcionális, alapértelmezetten: '', a kategóriák közötti elválasztó
- **$parents**: *string*, opcionális, alapértelmezetten: '', a szülőkategóriák megjelenítésért felel
- **$post_id**: *integer*, opcionális, alapértelmezetten: `false`, a poszt azonosítója

```
// vesszőkkel választja el a kategóriákat
<?php the_category( ', ' ); ?>

// ún. bullet (•) karakterekkel választja el a kategóriákat
<?php the_category( '&bull;' ); ?>
```
&nbsp;

## single_cat_title()
[single_cat_title()](https://developer.wordpress.org/reference/functions/single_cat_title/) dokumentáció

A kategória archívum címének megjelenítésére szolgál.

Paraméterek:
- **$prefix**: *string*, opcionális, alapértelmezetten: '',előtag, ami a kategória címe elé kerül
- **$display**: *boolean*, opcionális, alapértelmezetten: `true`, a cím megjelenítése

&nbsp;

## category_description()
[category_description()](https://developer.wordpress.org/reference/functions/category_description/) dokumentáció

A megadott kategória leírását írja ki. Paraméterként egyetlen **$category** *integer*t vár, mely opcionális és a kategória ID-jának megfelelő szám. 

```
// a 3-as ID-val rendelkező kategória szöveges leírását adja vissza stringként
<?php echo category_description(3); ?>
```
&nbsp;


## get_the_category_list()
[get_the_category_list()](https://developer.wordpress.org/reference/functions/get_the_category_list/) dokumentáció

A kategóriákat listázza ki.

Paraméterek:
- **$separator**: *string*, opcionális, alapértelmezetten: '', a kategóriák közötti elválasztó
- **$parents**: *string*, opcionális, alapértelmezetten: '', a szülőkategóriák megjelenítésért felel
- **$post_id**: *integer*, opcionális, alapértelmezetten: `false`, a poszt azonosítója

```
<?php echo get_the_category_list(); ?>
```

&nbsp;
