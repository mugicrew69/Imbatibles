# Imbatibles

Web de entrenamiento para porteros y entrenadores de porteros.

## Archivos
- `index.html`: la web completa
- `logo.webp`: el logo
- `videos/`: aquí van los vídeos (formato mp4)

## Publicarla con GitHub Pages
1. Crea una cuenta en github.com y pulsa **New repository**. Ponle de nombre `imbatibles` y márcalo como **Public**.
2. En el repositorio nuevo pulsa **uploading an existing file** y arrastra todo el contenido de esta carpeta (`index.html`, `logo.webp`, `.nojekyll`, `README.md` y la carpeta `videos`). Pulsa **Commit changes**.
3. Ve a **Settings > Pages**. En *Source* elige **Deploy from a branch**, rama **main**, carpeta **/ (root)** y pulsa **Save**.
4. En uno o dos minutos la web estará en `https://TU-USUARIO.github.io/imbatibles/`.
5. Para usar un dominio propio (por ejemplo imbatibles.es), en esa misma pantalla escribe el dominio en **Custom domain** y configura el DNS en tu registrador.

## Subir vídeos
1. En el repositorio entra en la carpeta `videos`, pulsa **Add file > Upload files**, arrastra tu vídeo mp4 y haz **Commit changes**.
2. Abre `index.html`, pulsa el lápiz (editar) y busca `const VIDEOS=[`. Añade una línea por vídeo:

   `{cat:'calentamiento',title:'Título del vídeo',desc:'Descripción',file:'videos/nombre.mp4'},`

   Categorías: `calentamiento`, `juego-aereo`, `blocajes`, `juego-de-pies`, `uno-contra-uno`, `reflejos`.
3. Pulsa **Commit changes**. En un par de minutos el vídeo aparece en la web.

## Límites a tener en cuenta
- Desde la web de GitHub cada archivo puede pesar como máximo 25 MB. Para vídeos más pesados usa GitHub Desktop (hasta 100 MB por archivo) o comprímelos antes.
- Cualquiera con el enlace de un vídeo podría verlo, también los de la zona premium. Para vídeos de pago habría que usar un servicio con acceso restringido.
- El repositorio debe ser público para usar GitHub Pages gratis.
