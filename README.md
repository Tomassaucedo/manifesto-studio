# tomassaucedo.com

Portfolio de Tomás Saucedo. Web estática (un solo `index.html`) pensada para GitHub Pages.

## Cómo añadir fotos a un proyecto

1. Mete las fotos en la carpeta del proyecto, por ejemplo `fotos/ysl-ibiza/1.jpg`, `2.jpg`...
   (JPG, mejor de unos 2000 px de ancho y menos de 1 MB cada una).
2. En `index.html`, busca el proyecto en la lista `P` y añade la línea de fotos:

   ```js
   {id:'ysl-ibiza', t:'YSL Beauté Ibiza', ..., fotos:['fotos/ysl-ibiza/1.jpg','fotos/ysl-ibiza/2.jpg']},
   ```

   La primera foto es la portada del proyecto en la galería.

## Cómo añadir un proyecto nuevo

Copia una línea de la lista `P` y cambia:

- `id`: nombre corto sin espacios ni acentos (también es el nombre de su carpeta en `fotos/`)
- `t`: título
- `s`: con quién (cliente o agencia), opcional
- `l`: lugar · `y`: año
- `f`: datos extra en parejas, por ejemplo `[['Material','MDF lacado']]`, opcional
- `x`: párrafos de texto, opcional

## Publicar

Settings → Pages → rama `main`. El archivo `CNAME` ya apunta a tomassaucedo.com;
en tu proveedor del dominio hay que crear los registros DNS de GitHub Pages.
