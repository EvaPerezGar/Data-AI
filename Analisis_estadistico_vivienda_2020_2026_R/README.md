# Análisis Estadístico de la Evolución del Mercado de la Vivienda en España (2020–2026) | R

El estudio analiza la evolución del valor tasado de la vivienda y sus diferencias territoriales. También explora su asociación con la renta de los hogares, la actividad hipotecaria, los tipos de interés y la población. El enfoque es descriptivo y exploratorio: las asociaciones observadas no se interpretan como relaciones causales.

**Autoras:** Lucía Oliva Fernández y Eva Pérez García  
**Curso académico:** 2026–2027

---

## <code>01 /</code> ARCHIVOS DEL PROYECTO

| Archivo o carpeta | Descripción |
|---|---|
| `analisis-vivienda-espana-r-main.Rproj` | Proyecto de RStudio. Ábrelo desde la carpeta principal para que funcionen las rutas relativas. |
| `data/raw/` | Archivos originales de las fuentes estadísticas. El archivo `poblacion_2020_2024.zip` se descomprime automáticamente en una carpeta temporal. |
| `data/processed/dataset_vivienda.csv` | Base trimestral: 1.352 observaciones y 11 variables para 52 territorios, desde 2020-T1 hasta 2026-T2. |
| `data/processed/dataset_renta.csv` | Base anual: 260 observaciones y 3 variables para los mismos territorios, de 2020 a 2024. |
| `data/processed/base_modelizacion.csv` | Base territorial de 2024: 52 observaciones y 8 variables, generada por el script 03. |
| `scripts/01_preparacion_datos.R` | Limpia e integra las fuentes y genera las bases de vivienda y renta. |
| `scripts/02_analisis_estadistico.R` | Realiza el análisis descriptivo y bivariante de la primera fase. |
| `scripts/03_base_modelizacion.R` | Construye y valida la base territorial de 2024. |
| `scripts/04_modelos_regresion.R` | Estima y compara tres modelos de regresión lineal múltiple. |
| `scripts/05_clustering.R` | Realiza los análisis de conglomerados jerárquico y no jerárquico. |
| `README.md` | Documentación e instrucciones para ejecutar el proyecto. |

---

## <code>02 /</code> PREPARACIÓN Y CALIDAD DE LOS DATOS

Se integró información del Ministerio de Vivienda y Agenda Urbana, el Instituto Nacional de Estadística (INE), el Instituto de Estadística de Navarra (Nastat) y el Banco de España. Las fuentes y sus particularidades se describen en el informe académico.

El proceso incluye la adaptación de formatos y codificaciones, la conversión de variables numéricas, la homogeneización de los identificadores territoriales y temporales, la integración de fuentes y la revisión de valores ausentes, duplicados y observaciones potencialmente atípicas.

Para completar la serie de población se incorporaron datos de 2025 y 2026. Se interpolaron linealmente 104 valores ausentes de 2020 (segundo y cuarto trimestre para los 52 territorios), sin extrapolar. El dato de renta de Navarra en 2020 se completó con información de Nastat. Las observaciones potencialmente atípicas se conservaron, ya que identificarlas estadísticamente no implica que sean errores.

Las comprobaciones documentadas no detectaron duplicados ni valores ausentes en las bases finales.

---

## <code>03 /</code> ANÁLISIS REALIZADOS

- **Valor tasado de la vivienda:** evolución trimestral, comparación anual entre 2020 y 2025, variación por territorio, distribuciones, mapas y evolución de los territorios seleccionados. 2025 es el último año completo; la serie trimestral llega hasta 2026-T2.
- **Renta neta media por hogar:** comparación territorial entre 2020 y 2024, estadísticos descriptivos, diagramas de caja y mapa de renta de 2024.
- **Renta y vivienda:** comparación en 2020 y 2024 mediante diagramas de dispersión, rectas de regresión y correlaciones de Pearson.
- **Población y vivienda:** relación entre la variación de la población y la del valor tasado por territorio.
- **Modelización territorial de 2024:** regresión lineal múltiple y agrupamiento jerárquico y mediante *K-means*.

Las bases tienen principalmente escala provincial, aunque el IPV procede de información autonómica y el tipo de interés tiene el mismo valor para todos los territorios en cada trimestre. Estas diferencias de escala se tienen en cuenta al interpretar los resultados.

---

## <code>04 /</code> PRINCIPALES RESULTADOS

Entre 2020 y 2025, el valor tasado medio de la vivienda aumentó en los 52 territorios. La variación media territorial fue del **24,45 %**, con un mínimo del **5,09 %** y un máximo del **53,13 %**. Los mayores crecimientos se registraron en Málaga, Islas Baleares y Valencia; los menores, en Palencia, Zamora y Ciudad Real.

Entre 2020 y 2024, la renta media territorial por hogar pasó de **30.707,56 €** a **37.939,33 €** (**+23,55 %**). En 49 de los 52 territorios creció más que el valor tasado. La correlación entre renta y valor tasado pasó de **0,752** en 2020 a **0,819** en 2024.

En la regresión territorial de 2024, la renta presentó la asociación positiva más consistente con el valor tasado. La actividad hipotecaria también tuvo una asociación positiva y significativa en el modelo completo, que explicó el **72,9 %** de la variabilidad observada. La variación de la población dejó de ser estadísticamente significativa en dicho modelo.

El análisis jerárquico seleccionó dos grupos, de 44 y 8 territorios, con una silueta media de 0,4201. *K-means* distinguió tres grupos: uno destacó por el crecimiento demográfico y la actividad hipotecaria; otro, por los valores medios más altos de renta y vivienda.

Como contexto, el esfuerzo hipotecario teórico nacional aumentó del 29,7 % al 34,8 % de la renta entre el cuarto trimestre de 2020 y el cuarto trimestre de 2024 (Observatorio de Vivienda y Suelo, boletín 56, tabla 6.6).

---

## <code>05 /</code> HERRAMIENTAS Y TECNOLOGÍAS

- **R y RStudio** para el tratamiento y análisis estadístico.
- Paquetes utilizados por los scripts: `tidyverse`, `readxl`, `psych`, `car`, `cluster`, `mapSpain`, `sf` y `factoextra`.
- Funciones de R base para estadísticos descriptivos, gráficos, correlaciones y regresión lineal.

---

## <code>06 /</code> EJECUCIÓN DEL PROYECTO

### Descargar y abrir

Descarga el repositorio mediante **Code → Download ZIP** y descomprímelo conservando su estructura. En RStudio, selecciona **File → Open Project** y abre `analisis-vivienda-espana-r-main.Rproj` desde la carpeta principal.

### Instalar los paquetes

Ejecuta en la consola de RStudio (solo es necesario hacerlo la primera vez o si falta algún paquete):

```r
install.packages(c(
  "tidyverse", "readxl", "psych", "car",
  "cluster", "mapSpain", "sf", "factoextra"
))
```

### Ejecutar los scripts

1. Ejecuta `scripts/01_preparacion_datos.R` con **Source**. Genera `dataset_vivienda.csv` y `dataset_renta.csv` en `data/processed/`.
2. Ejecuta `scripts/02_analisis_estadistico.R` para realizar el análisis de la primera fase.
3. Ejecuta `scripts/03_base_modelizacion.R`. Genera `base_modelizacion.csv` en `data/processed/`.
4. Ejecuta `scripts/04_modelos_regresion.R` y `scripts/05_clustering.R`, en cualquier orden, después de generar la base de modelización.

Las tablas y resultados se muestran en la consola y los gráficos en la pestaña **Plots** de RStudio. Los scripts no exportan automáticamente los gráficos como archivos. El archivo `poblacion_2020_2024.zip` se descomprime automáticamente; no hace falta extraerlo manualmente.

Para revisar las bases procesadas, se pueden importar y comprobar sus dimensiones y valores ausentes:

```r
vivienda <- readr::read_csv("data/processed/dataset_vivienda.csv")
renta <- readr::read_csv("data/processed/dataset_renta.csv")

dim(vivienda)  # 1352 x 11
dim(renta)     # 260 x 3
colSums(is.na(vivienda))
colSums(is.na(renta))
```

La configuración de Times New Roman usa `windowsFonts` y está preparada para Windows. En otros sistemas operativos puede ser necesario adaptar la fuente. La obtención de cartografía mediante `mapSpain` puede requerir conexión a internet.

---

## <code>07 /</code> LIMITACIONES E INTERPRETACIÓN

- Los importes son nominales y no están ajustados por inflación.
- El valor tasado no equivale necesariamente al precio de compraventa.
- Los datos de 2026 solo cubren los dos primeros trimestres.
- Las medias territoriales asignan el mismo peso a cada provincia o ciudad autónoma y no describen las diferencias entre hogares dentro de cada territorio.
- Los valores de población interpolados son estimaciones; el dato de renta de Navarra en 2020 procede de una fuente complementaria.
- Las correlaciones y regresiones son exploratorias y no demuestran causalidad.

---

## <code>08 /</code> ATRIBUCIÓN Y CONDICIONES DE USO

Los datos proceden de los organismos indicados y su reutilización está sujeta a las condiciones de cada fuente. Este repositorio no modifica esas condiciones ni atribuye a las autoras derechos sobre datos o cartografía de terceros.

© 2026 Lucía Oliva Fernández y Eva Pérez García. Todos los derechos reservados sobre las aportaciones originales del proyecto, incluidos el código, el informe y las visualizaciones.

Salvo autorización expresa de las autoras o los usos permitidos por la legislación aplicable, no se permite reproducir, modificar ni redistribuir dichas aportaciones originales. La publicación del repositorio no implica la concesión de una licencia de código abierto.

La declaración de uso de inteligencia artificial generativa se incluye en el anexo correspondiente del informe académico.
