# Riesgo de incendio forestal · Serra de Tramuntana

🗺️ **Mapa:** https://TU-USUARIO.github.io/riesgo-incendio-tramuntana/
⬇️ **Descarga directa:** https://TU-USUARIO.github.io/riesgo-incendio-tramuntana/riesgo_incendio_tramuntana.geojson

---

## Ficha del recurso

| | |
|---|---|
| **Título** | Zonas de riesgo de incendio forestal de la Serra de Tramuntana (IV Plan 2015–2024) |
| **Descripción** | Polígonos que clasifican el territorio de la Serra de Tramuntana según su nivel de riesgo de incendio forestal (de moderado a extremadamente alto), definidos en el IV Plan General de Defensa contra Incendios Forestales de las Illes Balears. Sirve para localizar dónde se concentra el riesgo, calcular qué superficie ocupa cada nivel y priorizar medidas de prevención (franjas de protección, vigilancia, planes de autoprotección). |
| **Productor** | Direcció General de Medi Natural i Gestió Forestal (Govern de les Illes Balears), distribuido por la IDEIB |
| **Ficha original** | [CDE Zones de risc d'incendi forestal de les Illes Balears](https://ideib.caib.es/cataleg/srv/cat/catalog.search#/metadata/25651811-c2b0-4755-99f6-eb9ccd21aaa1) (consultada el 01/12/2026) |
| **Territorio** | Serra de Tramuntana (Mallorca): recorte rectangular de Andratx a Formentor (EPSG:25831: 440000, 4375000 – 525000, 4425000) |
| **Fecha / periodo** | IV Plan 2015–2024 · Fecha de creación del conjunto original: 19/05/2017 |
| **Formato publicado** | GeoJSON (EPSG:4326 – WGS 84), derivado del Shapefile original |
| **Archivo** | [riesgo_incendio_tramuntana.geojson](riesgo_incendio_tramuntana.geojson) |
| **Licencia** | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.es). Esta versión derivada se publica con la misma licencia. |
| **Atribución** | *Datos: Direcció General de Medi Natural i Gestió Forestal, Govern de les Illes Balears (IDEIB). Recortados y convertidos a GeoJSON.* |

## Transformación realizada

1. Descarga del Shapefile `Risc_incendis_forestals_IV_Pla_2015_2024` desde la ficha de la IDEIB (todas las Illes Balears, EPSG:25831).
2. Recorte a la Serra de Tramuntana con QGIS (*Extract/clip by extent*).
3. Exportación a GeoJSON, reproyectado a EPSG:4326 y con 6 decimales en las coordenadas, para que Leaflet pueda leerlo y el archivo pese menos.

## Limitaciones conocidas

- **Plan caducado:** el IV Plan cubre 2015–2024. La ficha no indica si la zonificación sigue vigente ni da una fecha de actualización exacta.
- **Recorte aproximado:** el recorte es un rectángulo, no el límite oficial de la Serra. Incluye zonas del llano (alrededores de Palma y del Raiguer) y corta los polígonos en los bordes.
- **Campos que requieren interpretación:** `CUANT_RIES` es el nivel de riesgo en número (cuanto más alto, más riesgo) y `ZAR` el mismo nivel en texto. A pesar del nombre, el campo `ZAR` no corresponde a las Zonas de Alto Riesgo declaradas, que son otra capa distinta (ZAR 2014).
- **Escala 1:25.000:** sirve para análisis comarcales, no para decidir parcela a parcela.
- **No incluye exposición ni vulnerabilidad:** indica dónde está el riesgo, pero no dónde están las viviendas o las urbanizaciones.

## Datos personales

El conjunto solo contiene polígonos y su nivel de riesgo. No incluye datos personales ni información restringida.