# Río Piura en vivo

Tablero del río Piura entre la presa Los Ejidos y el puente Bolognesi. Lee el nivel y el caudal del SENAMHI (Puente Eguiguren) y muestra el escenario simulado que corresponde.

## Publicarlo en GitHub Pages
1. En GitHub Desktop: **File > Add local repository** y elige esta carpeta. Si avisa que no es un repositorio, pulsa **create a repository** y luego **Create repository**.
2. Pulsa **Publish repository**. Desmarca **Keep this code private** para poder usar Pages gratis.
3. En github.com, dentro del repositorio: **Settings > Pages**. En **Branch** elige `main` y `/ (root)`, y pulsa **Save**.
4. En uno o dos minutos queda en `https://TU-USUARIO.github.io/Piura/`.

## Archivos
- `index.html`, `estilo.css`, `app.js`: la página.
- `datos.js`: resultados del modelo (30 caudales, cauce de antes y de después) y la crecida de diciembre de 2026.
- `codigo/app.js`: código fuente. Para recompilar: `npm i three esbuild` y `npx esbuild codigo/app.js --bundle --minify --format=iife --outfile=app.js`.

## Datos y licencias
- Nivel y caudal: Observatorio del SENAMHI, en tiempo casi real y sin validar.
- Modelo: SFINCS (Deltares). Vista 3D: three.js (licencia MIT).
- No es un aviso oficial.
