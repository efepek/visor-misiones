# Visor de puntos institucionales — Departamento de Misiones

Mapa interactivo de las dependencias institucionales del Departamento de Misiones, Paraguay: juzgados de paz, comisarías y subcomisarías, CODENI, registros civiles, fiscalías y defensorías. Al pasar el cursor sobre un punto aparece la fotografía de la dependencia; al hacer clic se abre en tamaño mayor.

Contiene 59 ubicaciones georreferenciadas, 52 de ellas con fotografía.

## Contenido

`index.html` es el visor completo: lleva la biblioteca de mapas y las coordenadas de los puntos incorporadas, de modo que no depende de servicios externos salvo para las capas base del mapa. La carpeta `fotos` guarda las fotografías, nombradas según el código de cada dependencia (por ejemplo `9_9_10.jpg` corresponde al código 9.9.10). El archivo `.nojekyll` le indica a GitHub Pages que publique los archivos tal cual, sin procesarlos.

## Origen de los datos

Los puntos provienen del shapefile `ubicaciones_misiones.shp`, en proyección UTM Zona 21S (WGS 84, EPSG:32721), reproyectado a coordenadas geográficas para su visualización web. El campo `codif_fin` es el que vincula cada punto con su fotografía.

## Actualizar el visor

Si cambian los puntos o las fotografías, se regenera todo con el script `fotos_a_shapefile.py` desde ArcGIS Pro y se vuelven a subir `index.html` y la carpeta `fotos`.

## Créditos

Capas base de OpenStreetMap y Esri World Imagery. Biblioteca de mapas [Leaflet](https://leafletjs.com/), licencia BSD-2.
