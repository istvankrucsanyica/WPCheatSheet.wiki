# Általános tagek / Include tags

Ezek olyan tagek, melyek általánosan fellelhetők a Wordpress témákban és meghívásukkal a sablon másik file-jait húzzák be, nem csak function-öket, mint például a `get_header()` a `header.php` tartalmát.

## get_header()
[get_header()](https://developer.wordpress.org/reference/functions/get_header/) dokumentáció

A `header.php` tartalmát hívja meg, az aktuális sablonkönyvtár fejlécét tartalmazza. Paraméterként egy **$name** *string*et vár, megadása opcionális.

Mivel egy sablonban több header file-t is elhelyezhetünk, így annak nevével hívhatjuk meg a kívánt template file-t. Például, ha van egy `header-pelda.php` nevű fejlécünk, akkor azt a következőképpen hívhatjuk meg: 

```
<?php get_header( 'pelda' ); ?>
```
&nbsp;

## get_sidebar()
[get_sidebar()](https://developer.wordpress.org/reference/functions/get_sidebar/) dokumentáció

A `sidebar.php` tartalmát hívja meg, az aktuális sablonkönyvtár oldalsávját tartalmazza. Paraméterként egy **$name** *string*et vár, megadása opcionális.

Oldalsávból is készíthetünk többet, így itt is a nevére hivatkozva hívhatjuk meg.

```
<?php get_sidebar( 'pelda' ); ?>
```
&nbsp;

## get_template_part()
[get_template_part()](https://developer.wordpress.org/reference/functions/get_template_part/) dokumentáció

A sablon olyan részeit hívhatjuk meg vele, amit több helyen is felhasználhatunk.

Paraméterek:
- **$slug**: *string*, kötelező, itt adhatjuk meg neki a meghívni kívánt file slugját
- **$name**: *string*, opcionális

```
// a content.php tartalmát hívja meg
get_template_part( 'content' );

// a content-page.php tartalmát hívja meg
get_template_part( 'content', 'page' );

// a partials mappán belüli content-page.php tartalmát hívja meg
get_template_part( 'partials/content', 'page' );
```

&nbsp;

## get_footer()
[get_footer()](https://developer.wordpress.org/reference/functions/get_footer/) dokumentáció

A `footer.php` tartalmát hívja meg, az aktuális sablonkönyvtár láblécét tartalmazza. Paraméterként egy *$name* **string**et vár, megadása opcionális.

Láblécből is készíthetünk többet, így itt is a nevére hivatkozva hívhatjuk meg.

```
<?php get_footer( 'pelda' ); ?>
```

&nbsp;

## További, kiegészítő tagek

### get_search_form()
[get_search_form()](https://developer.wordpress.org/reference/functions/get_search_form/) dokumentáció

Ha létezik a file, akkor a `searchform.php` tartalmát hívja meg, egyébként pedig a Wordpress alapértelmezett template-jét, ami a keresőformért felel. Egy paramétere van az $echo, egy *boolean* és alapértelmezetten `true`.

&nbsp;

### comments_template()
[comments_template()](https://developer.wordpress.org/reference/functions/comments_template/) dokumentáció

A hozzászólások template file-jának meghívásáért felel. Az első paraméterénél adhatjuk meg a template filet.

Paraméterek:
- **$file**: *string*, opcionális, alapértelmezetten: '`/comments.php`'
- **$separate_comments**: *boolean*, opcionális, alapértelmezetten `false`, `true`-ra változtatva elkülöníthetjük a kommenteket típusonként

&nbsp;
