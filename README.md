# 🏙️ GeoAI para la Planeación Urbana Municipal

**Detecta, cuantifica y cartografía las edificaciones de cualquier municipio de México con Inteligencia Artificial y datos abiertos, desde tu navegador.**

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/vicshezv/GeoAI-para-la-Planeaci-n-Urbana-Municipal/blob/main/GEOAI%20PARA%20LA%20PLANEACI%C3%93N%20URBANA%20MUNICIPAL.ipynb)
![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![Google Earth Engine](https://img.shields.io/badge/Google%20Earth%20Engine-API-green)
![Datos](https://img.shields.io/badge/Datos-Open%20Buildings%20%7C%20INEGI-5A283D)


Material del **Seminario Virtual INAFED: *Inteligencia artificial aplicada a la planeación urbana*** (diciembre de 2026).

---

## 📋 Contenido

1. [¿Qué hace este notebook?](#-qué-hace-este-notebook)
2. [Datos que utiliza](#-datos-que-utiliza)
3. [Requisitos previos](#-requisitos-previos)
4. [Estructura del repositorio](#-estructura-del-repositorio)
5. [Guía paso a paso](#-guía-paso-a-paso)
6. [Productos que obtendrás](#-productos-que-obtendrás)
7. [Solución de problemas](#-solución-de-problemas)
8. [Alcances y limitaciones](#-alcances-y-limitaciones)
9. [Referencias y licencias de los datos](#-referencias-y-licencias-de-los-datos)

---

## 🎯 ¿Qué hace este notebook?

A partir de la **clave de un municipio**, el notebook:

```
INEGI (polígono AGEM) ──► Recorte ──► Atributos ──► Cuantificación ──► Mapa A3 en PDF
Google Open Buildings ──┘      ▲                                     ├─► SHP / GPKG / CSV
Open Buildings 2.5D (alturas) ─┘                                     ├─► KML / KMZ 3D (Google Earth)
                                                                     └─► Mapa web interactivo
```

- Descarga el **límite municipal (AGEM)** del Marco Geoestadístico del INEGI.
- Obtiene las **huellas de edificación detectadas con IA** por Google (Open Buildings v3).
- Estima **altura, niveles y año de aparición** de cada edificación (Open Buildings 2.5D Temporal).
- **Recorta** las huellas al polígono municipal.
- Calcula **indicadores urbanos**: total de edificaciones, densidad, COS aproximado, superficie construida y relación con el Censo 2020.
- Genera un **mapa cartográfico A3** con grid UTM, escala, norte y simbología.
- Exporta a **Shapefile, GeoPackage, CSV, KML y KMZ** (edificios extruidos en 3D).
- Crea un **mapa interactivo**: al hacer clic en cada edificio aparece su ficha con atributos.

No hay que instalar nada en tu computadora: todo corre en **Google Colab** y en los servidores de **Google Earth Engine**.

---

## 🗂️ Datos que utiliza

| Fuente | Producto | Uso en el notebook |
|---|---|---|
| Google Research | [Open Buildings v3](https://developers.google.com/earth-engine/datasets/catalog/GOOGLE_Research_open-buildings_v3_polygons) (`GOOGLE/Research/open-buildings/v3/polygons`) | Huellas de edificación: área, confianza y Plus Code |
| Google Research | [Open Buildings 2.5D Temporal](https://developers.google.com/earth-engine/datasets/catalog/GOOGLE_Research_open-buildings-temporal_v1) (`GOOGLE/Research/open-buildings-temporal/v1`) | Altura (m), niveles estimados y año de aparición (2016–2023) |
| INEGI | [Marco Geoestadístico, servicio web del Catálogo Único](https://www.inegi.org.mx/servicios/catalogoUnico.html) | Polígono municipal (AGEM), población y viviendas del Censo 2020 |
| Esri / CARTO / OpenStreetMap | Mapas base | Fondo del mapa cartográfico y de los mapas web |

---

## ✅ Requisitos previos

### 1. Una cuenta de Google
Con ella se abren Colab, Google Drive y Earth Engine.

### 2. Un proyecto de Google Cloud registrado en Earth Engine (gratuito, uso no comercial)
Es **el paso que más se complica**, así que conviene resolverlo antes de la clase.

1. Entra a 👉 <https://code.earthengine.google.com/register>
2. Elige **Uso no comercial** (educación, investigación, gobierno, ONG).
3. Crea un proyecto nuevo, por ejemplo `ee-tu-nombre`, o usa uno existente.
4. Responde el cuestionario de elegibilidad y acepta.
5. **Anota el ID del proyecto**: lo vas a escribir en la celda 2.

> 💡 Si ya entraste al [Code Editor de Earth Engine](https://code.earthengine.google.com/), el ID de tu proyecto aparece arriba a la derecha.
>
> ⚠️ Si junto al nombre del proyecto ves un **triángulo naranja**, el registro venció o está incompleto. Renuévalo en
> `https://console.cloud.google.com/earth-engine/configuration/register?project=TU-PROYECTO`

### 3. Usar una sola cuenta de Google
Usa **la misma cuenta** para abrir Colab y para el proyecto de Earth Engine. Con varias cuentas abiertas en el navegador es fácil autorizar la equivocada (ver [Solución de problemas](#-solución-de-problemas)).

---

## 📁 Estructura del repositorio

```
├── GEOAI PARA LA PLANEACIÓN URBANA MUNICIPAL.ipynb   ← notebook principal
├── README.md                                         ← esta guía
└── img/                                              ← (opcional) capturas para la guía
```

> 💡 **Recomendación:** los nombres con espacios y acentos funcionan, pero complican los enlaces.
> Si quieres un enlace más limpio, renombra el archivo a `GEOAI_planeacion_urbana_municipal.ipynb` y actualiza el enlace del botón de Colab.

---

## 🚀 Guía paso a paso

### Paso 0. Abrir el notebook en Colab
Tienes tres opciones:

- **Opción A:** haz clic en el botón **Abrir en Colab** al inicio de esta página.
- **Opción B:** en Colab ve a **Archivo → Abrir notebook → GitHub**, pega la URL del repositorio y elige el archivo.
- **Opción C:** descarga el `.ipynb` y súbelo en Colab con **Archivo → Subir notebook**.

Después, **guarda una copia propia**: **Archivo → Guardar una copia en Drive**. Así tus cambios no se pierden.

> ▶️ Las celdas se ejecutan **en orden**, de arriba hacia abajo, con el botón ▶ o con `Shift + Enter`.
> Si Colab se desconecta, usa **Entorno de ejecución → Ejecutar anteriores** (`Ctrl + F8`) para volver a correr todo lo anterior.

---

### Paso 1. Sección 0: Instalación de librerías
Instala lo que Colab no trae: `simplekml`, `contextily`, `matplotlib-scalebar`, `mapclassify` e `INEGIpy`. `INEGIpy` se instala sin dependencias para no alterar las versiones de Colab.

✔️ Al terminar verás: `✔ Instalación terminada`

### Paso 2. Sección 1: Importar librerías
Carga **todas** las librerías del notebook y crea la carpeta `salidas/`, donde se guardarán los productos.

✔️ `✔ Librerías cargadas | ¿Estamos en Colab?: True`

### Paso 3. Sección 2: Conexión con Google Earth Engine
1. Escribe el ID de tu proyecto:
   ```python
   PROYECTO_GEE = "ee-tu-proyecto"
   ```
   ⚠️ Revisa que el nombre lleve **una comilla al inicio y una al final**.
2. Ejecuta la celda y **autoriza con la misma cuenta** del proyecto de Earth Engine.

✔️ `✔ Earth Engine inicializado con el proyecto: ee-tu-proyecto`

### Paso 4. Sección 3: Parámetros del ejercicio
Toda la práctica se controla desde aquí:

| Parámetro | Valor por defecto | Qué hace |
|---|---|---|
| `CVEGEO` | `"17020"` (Tepoztlán, Mor.) | Clave del municipio: entidad (2 dígitos) + municipio (3 dígitos). Si ya elegiste uno en el buscador, lo respeta |
| `CONF_MIN` | `0.70` | Confianza mínima de la IA (0.65 – 1.0). Más alta = menos falsos positivos, pero más omisiones |
| `ANIO_ALTURA` | `2023` | Año de las alturas (2016 – 2023) |
| `ALTURA_NIVEL` | `3.0` | Metros por nivel, para estimar el número de pisos |
| `CRS_METRICO` | `"EPSG:6372"` | Proyección para calcular áreas en m² |
| `MAX_INTERACTIVO` | `20000` | Máximo de edificios que se muestran dentro de Colab |

> ⚠️ Para una clase en vivo conviene un municipio **pequeño o mediano** (menos de ~60,000 edificaciones).

### Paso 5. Sección 3.1: Buscador de municipios (opcional)
Si no conoces la clave `CVEGEO`:
1. Ejecuta la celda: descarga el catálogo nacional del INEGI (~2,478 municipios).
2. Escribe parte del nombre en **🔎 Municipio**. Los resultados se filtran con cada letra y no importan acentos ni mayúsculas (`leon` encuentra *León*).
3. Si quieres, filtra por **Entidad**.
4. **Haz clic** en el municipio: `CVEGEO` se asigna automáticamente.

✔️ `✔ CVEGEO = '17020' → Tepoztlán, Morelos`

### Paso 6. Sección 4: Polígono municipal (AGEM) del INEGI
Descarga el límite del municipio con la librería **INEGIpy**. Si INEGIpy falla, consulta directamente el servicio web del INEGI. También obtiene el **nombre del municipio, la entidad, la población y las viviendas** del Censo 2020.

✔️ `Municipio: Tepoztlán, Morelos (17020)` y su superficie en km².

### Paso 7. Sección 5: Visualizar el polígono
Mapa web con fondo claro y satélite para revisar que el límite sea el correcto.

### Paso 8. Sección 6: Open Buildings en Earth Engine
- **Recorte (parte 1):** Earth Engine selecciona en sus servidores solo los edificios que tocan el municipio (`filterBounds`).
- Muestra cuántas huellas hay en total y cuántas cumplen la confianza mínima.
- **6.1:** mapa con las huellas coloreadas por confianza (🔴 0.65–0.70 · 🟡 0.70–0.75 · 🟢 ≥ 0.75).

### Paso 9. Sección 7: Altura, niveles y año de aparición
Prepara la estadística zonal con **Open Buildings 2.5D Temporal**: altura media y máxima, y el año en que cada edificación aparece por primera vez. Incluye una vista del ráster de alturas.

> El cálculo pesado se ejecuta al descargar, en el paso siguiente.

### Paso 10. Sección 8: Descarga y recorte exacto
- Descarga las huellas con sus atributos como `GeoDataFrame`.
- **Recorte (parte 2):** aplica `gpd.clip()` con el polígono exacto del INEGI.

⏱️ Puede tardar de 30 segundos a varios minutos. **8.1** ofrece una alternativa para municipios muy grandes: exportar a Google Drive.

### Paso 11. Sección 9: Atributos de cada edificación

| Campo | Descripción |
|---|---|
| `id_edif` | Identificador |
| `area_m2` / `perim_m` | Área de desplante y perímetro |
| `alt_media` / `alt_max` | Altura media y máxima estimadas (m) |
| `niveles` | Niveles estimados (altura ÷ `ALTURA_NIVEL`) |
| `sup_const` | Superficie construida estimada (área × niveles) |
| `anio_apar` | Año de aparición (2016 = existía en 2016 o antes) |
| `conf` | Confianza de la IA |
| `clase_niv` / `clase_tam` | Clase por niveles y por tamaño |
| `plus_code`, `lat`, `lon` | Ubicación |

### Paso 12. Sección 10: Cuantificación
Tabla de indicadores: total de edificaciones, densidad, COS aproximado, superficie construida, habitantes por edificación, distribución por niveles y por tamaño. **10.1** genera gráficas de tamaño, niveles y **crecimiento urbano 2016–2023**.

### Paso 13. Sección 11: Mapa cartográfico (A3)
Mapa listo para imprimir:
- Hoja A3 horizontal con márgenes de 1 pulgada.
- Mapa base **Esri World Light Gray**.
- **Grid de coordenadas UTM** con cruces; la zona UTM se calcula sola.
- Norte, barra y escala numérica, sistema de referencia, simbología, indicadores y fuentes.

✔️ Se guarda en `salidas/mapa_edificaciones_<CVEGEO>.pdf` y `.png`.

### Paso 14. Sección 12: Exportación
- **12.1:** Shapefile (`.zip`), GeoPackage y CSV de atributos.
- **12.2:** **KML y KMZ** para Google Earth, con los edificios **extruidos a su altura** (3D) y una ficha al hacer clic.

### Paso 15. Sección 13: Mapa interactivo
Mapa web con las huellas coloreadas por niveles. **Al hacer clic en un edificio** aparece su ficha. Se guarda como HTML independiente que puedes abrir en cualquier navegador o compartir.

### Paso 16. Sección 14: Descargar todo
Empaqueta la carpeta `salidas/` en un solo `.zip` y lo descarga.

---

## 📦 Productos que obtendrás

| Archivo | Para qué sirve |
|---|---|
| `mapa_edificaciones_<CVEGEO>.pdf / .png` | Mapa cartográfico A3 para imprimir o presentar |
| `shapefile_<CVEGEO>.zip` | Capas para QGIS o ArcGIS (edificaciones + límite municipal) |
| `edificaciones_<CVEGEO>.gpkg` | GeoPackage, un solo archivo con ambas capas |
| `edificaciones_<CVEGEO>.kml / .kmz` | Google Earth en 3D |
| `mapa_interactivo_<CVEGEO>.html` | Mapa web con fichas por edificio |
| `atributos_<CVEGEO>.csv` | Tabla para Excel |
| `graficas_cuantificacion.png` | Gráficas de la sección 10 |

---

## 🛠️ Solución de problemas

| Mensaje de error | Causa | Solución |
|---|---|---|
| `SyntaxError: unterminated string literal` en la celda 2 | Comillas de más o de menos en `PROYECTO_GEE` | Debe quedar `PROYECTO_GEE = "ee-tu-proyecto"` |
| `Caller does not have required permission to use project …` (`USER_PROJECT_DENIED`) | Autorizaste con una cuenta distinta a la dueña del proyecto | Cambia `ee.Authenticate()` por `ee.Authenticate(auth_mode="notebook", force=True)` y elige la cuenta correcta. También puedes dar a esa cuenta el rol *Service Usage Consumer* en el proyecto |
| `noncommercial Earth Engine access has expired` | Venció el registro de uso no comercial | Renuévalo en `console.cloud.google.com/earth-engine/configuration/register?project=TU-PROYECTO` y espera 2–5 min |
| `NameError: name 'pd' is not defined` | El entorno se reinició y no corriste la sección 1 | Ejecuta las secciones 0 → 1 → 2 → 3 (o `Ctrl + F8`) |
| `NameError: name 'CRS_METRICO' is not defined` | No se ejecutó la sección 3 | Ejecuta la sección 3: respeta el municipio elegido en el buscador |
| `NameError: name 'NOMBRE_ENT' is not defined` | Falta correr la sección 4 | Ejecuta la sección 4 y luego la 11 |
| El buscador muestra `VBox(...)` en lugar de los controles | Widgets desactivados en Colab | Ejecuta `from google.colab import output; output.enable_custom_widget_manager()` y vuelve a correr la 3.1 |
| El mapa base muestra **"API KEY REQUIRED"** | CARTO ahora pide clave de API | La sección 11 ya usa Esri World Light Gray. Si aparece en otro mapa, cambia ese fondo por uno de Esri |
| *Timeout* o memoria insuficiente en la sección 8 | Municipio con demasiadas edificaciones | Sube `CONF_MIN` o usa la exportación a Drive (8.1) |
| El mapa interactivo tarda mucho en Colab | Demasiados polígonos | Baja `MAX_INTERACTIVO`. El HTML exportado siempre incluye todas las huellas |

---

## ⚖️ Alcances y limitaciones

**Alcances**
- Cobertura completa y gratuita para los ~2,478 municipios de México.
- Resultados reproducibles: mismo código, mismo resultado.
- Indicadores en minutos, sin instalar software.

**Limitaciones**
- Las huellas son **detecciones automáticas**: puede haber omisiones (edificios bajo árboles, techos muy pequeños) y falsos positivos (vegetación, sombras).
- Altura, niveles y año de aparición son **estimaciones** de modelos de IA (error medio de altura ≈ 1.5 m). **No sustituyen al catastro**.
- Las fechas de las imágenes varían por zona. Valida con trabajo de campo o imágenes de alta resolución.

---

## 📚 Referencias y licencias de los datos

**Datos**
- Google Open Buildings v3: licencias **CC BY 4.0** y **ODbL v1.0**.
- Google Open Buildings 2.5D Temporal: licencia **CC BY 4.0**.
- INEGI, Marco Geoestadístico y Censo de Población y Vivienda 2020: [Términos de libre uso de la información del INEGI](https://www.inegi.org.mx/inegi/terminos.html).

**Bibliografía**
- Sirko, W. et al. (2021). *Continental-scale building detection from high resolution satellite imagery*. arXiv:2107.12283.
- Sirko, W. et al. (2023). *High-resolution building and road detection from Sentinel-2*. arXiv:2310.11622.
- Gorelick, N. et al. (2017). Google Earth Engine: Planetary-scale geospatial analysis for everyone. *Remote Sensing of Environment*, 202, 18–27. https://doi.org/10.1016/j.rse.2017.06.031
- Janowicz, K., Gao, S., McKenzie, G., Hu, Y. y Bhaduri, B. (2020). GeoAI: spatially explicit artificial intelligence techniques for geographic knowledge discovery and beyond. *International Journal of Geographical Information Science*, 34(4), 625–636. https://doi.org/10.1080/13658816.2019.1684500

**Librerías:** [earthengine-api](https://github.com/google/earthengine-api) · [GeoPandas](https://geopandas.org) · [INEGIpy](https://github.com/andreslomeliv/DatosMex/tree/master/INEGIpy) · [Folium](https://python-visualization.github.io/folium/) · [contextily](https://contextily.readthedocs.io) · [simplekml](https://simplekml.readthedocs.io) · [matplotlib-scalebar](https://github.com/ppinard/matplotlib-scalebar)

---

## 👤 Autoría y cómo citar

> ✏️ Completa con tus datos:

```
[Nombre del autor] (2026). GeoAI para la Planeación Urbana Municipal [Notebook de Google Colab].
Seminario Virtual INAFED – Inteligencia artificial aplicada a la planeación urbana.
https://github.com/vicshezv/GeoAI-para-la-Planeaci-n-Urbana-Municipal
```

## 📄 Licencia del código

> ✏️ Elige una licencia para tu repositorio, por ejemplo [MIT](https://choosealicense.com/licenses/mit/) o [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.es), y agrega el archivo `LICENSE`.
