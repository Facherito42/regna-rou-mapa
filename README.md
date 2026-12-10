# Mapa de estaciones REGNA-ROU

Mapa interactivo de las 31 estaciones GNSS de la Red Geodésica Nacional Activa de Uruguay (REGNA-ROU).

## Por qué este mapa

La REGNA-ROU (Red Geodésica Nacional Activa de Uruguay) está formada por estaciones GNSS permanentes en todo el país y en la Base Científica Antártica Artigas. Hasta ahora, la información de cada estación estaba en una planilla con muchas columnas de datos técnicos, útil para trabajar pero difícil de consultar de un vistazo. Este mapa interactivo surge de la necesidad de tener una ayuda visual rápida de toda la red: muestra dónde está cada estación y, con un clic, qué receptor y qué antena tiene instalados (con su foto), en qué localidad e institución se encuentra y qué constelaciones rastrea. Así cualquier persona, tenga o no formación técnica, puede entender la red y consultarla en segundos, sin tener que interpretar la planilla.

## Qué muestra

Al tocar una estación se ve:

- localidad, departamento y ubicación;
- modelo de receptor y de antena, con foto de cada uno;
- constelaciones que rastrea (GPS, GLONASS, GALILEO, BEIDOU).

La estación antártica UYBA (Base Científica Antártica Artigas) aparece en un recuadro aparte. Las estaciones se pueden filtrar por fabricante del receptor. Cada estación tiene su propio link, agregando el código al final de la dirección, por ejemplo `#UYSA`.

## Ver el mapa

Publicado con GitHub Pages: https://facherito42.github.io/regna-rou-mapa/

También se puede abrir `index.html` directamente en el navegador. Es un único archivo, sin dependencias: las fotos están incluidas dentro del HTML.

## Datos

- **Estaciones:** planilla REGNA-ROU actualizada al 16/11/2026 (coordenadas geodésicas, receptor, antena, ubicación y constelaciones).
- **Límites departamentales y costa:** [Natural Earth](https://www.naturalearthdata.com/), escala 1:10m, de dominio público. Están simplificados para el mapa.

## Imágenes de los equipos

Fotos de producto tomadas de fabricantes y distribuidores:

| Equipo | Fuente |
|---|---|
| Leica GR10 | Leica Geosystems (distribuidor CPEC) |
| Leica GR30 | Leica Geosystems: imagen de la línea GR30/GR50, que comparten carcasa (en el frente se lee GR50) |
| Leica AR20, AR10 | Leica Geosystems |
| CHC P5 / P5E | CHC Navigation (CHC usa la misma imagen para ambos modelos) |
| CHC C220GR2 | CHC Navigation |
| ComNav M300 Pro, AT600 | ComNav Technology |
| Topcon NET-G5, CR-G5 | Aptella (distribuidor Topcon) |
| Topcon CR-G3 | Hoja de datos de Topcon |
| Trimble NetR9 | Laser Liquidators |
| Trimble GNSS-Ti Choke Ring | CSDS (distribuidor Trimble) |
| Kolida NET S10 Mini | Global GPS Systems: imagen del South NET S10 Mini (Kolida es marca de South) |
| South CR3-G3 | Global GPS Systems (distribuidor South) |

Las imágenes pertenecen a sus respectivos titulares y se usan solo como referencia visual de cada modelo.
