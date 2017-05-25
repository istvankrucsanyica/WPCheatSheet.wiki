# Post tagek

Posztoknál általában használt tagek. 

## the_ID()
[the_ID()](https://developer.wordpress.org/reference/functions/the_id/) dokumentáció

Kiírja az aktuális poszt adatbázisban szereplő numerikus azonosítóját.

&nbsp;

## the_title()
[the_title()](https://developer.wordpress.org/reference/functions/the_title/) dokumentáció

A loop-on belül kiírja az aktuális poszt címét. Egyéb esetben használatos a [get_the_title()](https://developer.wordpress.org/reference/functions/get_the_title/)

Paraméterek:
- **$before**: *string*, opcionális, alapértelmezetten: '', beszúrható *string* a cím elé
- **$after**: *string*, opcionális, alapértelmezetten: '', beszúrható *string* a cím mögé
- **$echo**: *boolean*, opcionális, alapértelmezetten: `true`

Példa a használatra:
```
<?php the_title( '<h3>', '</h3>' ); ?>
```

&nbsp;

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

## the_category()
[the_category()](https://developer.wordpress.org/reference/functions/the_category/) dokumentáció

Az aktuális poszthoz rendelt kategóriákat írja ki.

Paraméterek:
- **$separator**: *string*, opcionális, alapértelmezetten: '', a kategóriák közötti elválasztó
- **$parents**: *string*, opcionális, alapértelmezetten: '', a szülőkategóriák megjelenítésért felel
- **$post_id**: *integer*, opcionális, alapértelmezetten: `false`, 

```
// vesszőkkel választja el a kategóriákat
<?php the_category( ', ' ); ?>

// ún. bullet (•) karakterekkel választja el a kategóriákat
<?php the_category( '&bull;' ); ?>
```
&nbsp;


## the_tags()
[the_tags()](https://developer.wordpress.org/reference/functions/the_tags/) dokumentáció

Az aktuális poszt címkéit jeleníti meg.

Paraméterek:
- **$before**: *string*, opcionális, alapértelmezetten: `null`, a lista elé kerülő *string*
- **$sep**: *string*, opcionális, alapértelmezetten: ',', a címkék közötti elválasztó
- **$after**: *string*, opcionális, alapértelmezetten: '', a lista mögé kerülő *string*

```
// felsorolást készít a címkékből
<?php the_tags( '<ul><li>', '</li><li>', '</li></ul>' ); ?>
```

&nbsp;

