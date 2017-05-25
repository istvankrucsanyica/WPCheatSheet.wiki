# Bloginfo tagek

## bloginfo()
[bloginfo()](https://developer.wordpress.org/reference/functions/bloginfo/) dokumentáció

Információkat írat ki az oldallal kapcsolatosan. Paraméterként egy **$show** *string*et vár, mely opcionális és sokféle értéke lehet.

**$show** lehetséges értékei:
- **'name'**: a beállításokban (*Beállítások -> Általános*) megadott 'Site Title' / 'Honlap neve' értékét írja ki
- **'description'**: a beállításokban (*Beállítások -> Általános*) megadott 'Tagline' / 'Honlap egysoros leírása' értékét írja ki
- **'wpurl'**: a beállításokban (*Beállítások -> Általános*) megadott **'WordPress address (URL)'** / **'WordPress cím (URL)'**, ezt kapjuk, ha a `site_url()`-t kiíratjuk
- **'url'**: a beállításokban (*Beállítások -> Általános*) megadott **'Site address (URL)'** / **'Honlap cím (URL)'** ezt kapjuk, ha a `home_url()`-t kiíratjuk
- **'admin_email'**: a beállításokban (*Beállítások -> Általános*) megadott **'E-mail address'** / **'E-mail cím'**
- **'charset'**: kiíratja az oldalon használt karakterkódolást
- **'version'**: kiíratja az oldalon használt wordpress verzióját
- **'html_type'**: kiírjatja a wordpress content-type-ját, alapértelmezetten: 'text/html'
- **'text_direction'**: kiíratja a wordpress szövegirányát
- **'language'**: kiírjat a wordpress nyelvét
- **'stylesheet_url'**: kiíratja az aktuális téma elsődleges css-filejának útvonalát
- **'stylesheet_directory'**: kiíratja az aktuális téma elsődleges css-file könyvtárának útvonalát
- **'template_url'** / **'template_directory'** : kiíratja az aktuális téma könyvtárának útvonalát
- **'pingback_url'**: kiíratja a `xmlrpc.php` útvonalát
- **'atom_url'** / **'rdf_url'** / **'rss_url'** / **'rss2_url'**: kiíratja az oldal feedjeit
- **'comments_atom_url'** / **'comments_rss2_url'**: kiíratja az oldal kommentjeinek feedjeit

```
// Egy hivatkozást készít, mely dinamikusan kiírja az oldal nevét, és az oldal főoldal címére hivatkozik
<a href="<?php bloginfo('url'); ?>" title="<?php bloginfo('name'); ?>"><?php bloginfo('name'); ?></a>
```
