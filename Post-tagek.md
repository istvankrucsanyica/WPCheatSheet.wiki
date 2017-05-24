#Post tagek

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

&nbsp;
