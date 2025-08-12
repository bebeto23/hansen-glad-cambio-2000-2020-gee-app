# Hansen-GLAD — App GEE Cambio 2000–2020

Aplicación para cuantificar cambio de bosque (pérdida anual 2001–2020 y ganancia 2000–2012) usando **Hansen Global Forest Change 2024 (v1.12)** en Google Earth Engine.

## Funcionalidades
- UI con controles de periodo y umbral de **treecover2000**.
- Mapa con capas de **pérdida** y **ganancia** en el AOI.
- Tabla y gráfico de pérdida anual (ha).
- Exportes a Google Drive: GeoTIFF (lossyear enmascarado) y CSV (tabla).

## Requisitos
- Cuenta con acceso a **Google Earth Engine** y permiso al **Asset del AOI**.

## Uso rápido
1. Abra https://code.earthengine.google.com/
2. Cree un script y pegue `src/gee/app_cambio_2000_2020.js`.
3. Cambie `aoiAssetId` si su AOI es distinto.
4. Ejecute y use los controles.

## Licencia
MIT (ver `LICENSE`).
