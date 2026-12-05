# Análisis Estadístico de la Evolución del Mercado de la Vivienda en España (2020–2026) | R

El estudio analiza la evolución del valor tasado de la vivienda y sus diferencias territoriales. También explora su asociación con la renta de los hogares, la actividad hipotecaria, los tipos de interés y la población. El enfoque es descriptivo y exploratorio: las asociaciones observadas no se interpretan como relaciones causales.

**Autoras:** Lucía Oliva Fernández y Eva Pérez García  
**Curso académico:** 2026–2027

---

## <code>01 /</code> ARCHIVOS DEL PROYECTO

| Archivo o carpeta | Descripción |
|---|---|
| `analisis-vivienda-espana-r-main.Rproj` | Proyecto de RStudio; abre la carpeta del proyecto y establece sus rutas de trabajo. |
| `data/raw/` | Archivos originales procedentes de organismos oficiales. El archivo `poblacion_2020_2024.zip` se conserva comprimido; el script lo descomprime automáticamente en una carpeta temporal. |
| `data/processed/dataset_vivienda.csv` | Base trimestral integrada: 1.352 observaciones y 11 variables para 52 provincias y ciudades autónomas, desde 2020-T1 hasta 2026-T2. |
| `data/processed/dataset_renta.csv` | Base anual de renta: 260 observaciones y 3 variables para los mismos 52 territorios, de 2020 a 2024. |
| `scripts/01_preparacion_datos.R` | Importa, limpia e integra los datos y guarda las bases procesadas. |
| `scripts/02_analisis_estadistico.R` | Realiza el análisis estadístico y genera tablas y gráficos. |
| `README.md` | Documentación del proyecto e instrucciones de ejecución. |

---

## <code>02 /</code> PREPARACIÓN Y CALIDAD DE LOS DATOS

Se integró información del Ministerio de Vivienda y Agenda Urbana, el Instituto Nacional de Estadística, el Instituto de Estadística de Navarra (Nastat) y el Banco de España. Las fuentes y sus particularidades se documentan en el informe académico.

El proceso incluye adaptación de formatos y codificaciones, conversión de variables numéricas, homogeneización de identificadores territoriales y temporales, integración de fuentes y revisión de valores ausentes, duplicados y observaciones potencialmente atípicas.

Para completar la cobertura de población se incorporaron datos complementarios de 2025 y 2026. Se interpolaron linealmente 104 valores ausentes correspondientes a 2020-T2 y 2020-T4 para los 52 territorios, sin extrapolar. El dato de renta de Navarra en 2020 se completó con información de Nastat.

Se revisaron las claves territoriales y temporales de ambas bases; las comprobaciones documentadas no detectaron duplicados. Los valores atípicos se identificaron mediante el rango intercuartílico y no se eliminaron solo por ser estadísticamente inusuales.

---

## <code>03 /</code> ANÁLISIS REALIZADOS

- **Valor tasado de la vivienda:** evolución trimestral, comparación anual de 2020 y 2025, variación porcentual por territorio, distribuciones y mapas. Se usa 2025 como último año completo; la serie trimestral llega hasta 2026-T2.
- **Renta neta media por hogar:** comparación territorial entre 2020 y 2024, medidas descriptivas, diagramas de caja y mapa de renta de 2024.
- **Renta y vivienda:** comparación en 2020 y 2024 mediante diagramas de dispersión, rectas de regresión y correlaciones de Pearson.
- **Población y vivienda:** comparación del crecimiento demográfico con la variación del valor tasado por territorio.
- **Diferencias territoriales en 2024:** comparación de modelos de regresión lineal con renta, variación de población y actividad hipotecaria; agrupación de territorios mediante enlace promedio y K-means.

Las bases tienen principalmente escala provincial, aunque algunos indicadores tienen otra escala geográfica. El IPV procede de información autonómica y el tipo de interés tiene el mismo valor para todos los territorios de cada trimestre; estas características se tienen en cuenta al interpretar los resultados.

---

## <code>04 /</code> PRINCIPALES RESULTADOS

Entre 2020 y 2025, el valor tasado medio de la vivienda aumentó en los 52 territorios. La variación media territorial fue del **24,45 %**, con un mínimo del **5,09 %** y un máximo del **53,13 %**. Málaga, Islas Baleares y Valencia registraron los mayores crecimientos; Palencia, Zamora y Ciudad Real, los menores.

Entre 2020 y 2024, la renta media territorial por hogar pasó de **30.707,56 €** a **37.939,33 €** (**+23,55 %**). En 49 de los 52 territorios creció más que el valor tasado. La correlación entre renta y valor tasado fue positiva en ambos años y pasó de **0,752** en 2020 a **0,819** en 2024.

En la comparación territorial de 2024, la renta mostró la asociación positiva más consistente con el valor tasado. La actividad hipotecaria también presentó una asociación positiva y estadísticamente significativa en el modelo completo, que explicó el **72,9 %** de la variabilidad territorial observada. En K-means, los territorios con mayor crecimiento demográfico y más hipotecas por habitante formaron un grupo distinto de aquellos con rentas y valores tasados medios más altos.

Como contexto, el esfuerzo hipotecario teórico nacional aumentó del 29,7 % al 34,8 % de la renta del hogar entre el cuarto trimestre de 2020 y el cuarto trimestre de 2024, según el Observatorio de Vivienda y Suelo, boletín 56, tabla 6.6.

---

## <code>05 /</code> HERRAMIENTAS Y TECNOLOGÍAS

- **R y RStudio** para el tratamiento y análisis estadístico.
- Paquetes: `readr`, `dplyr`, `tidyr`, `stringr`, `ggplot2`, `mapSpain` y `sf`.
- Funciones de R base para estadísticos descriptivos, gráficos, correlaciones y regresión lineal.

---

## <code>06 /</code> EJECUCIÓN DEL PROYECTO

### Descargar y abrir

Descarga el repositorio con **Code → Download ZIP** y descomprímelo conservando su estructura. En RStudio, selecciona **File → Open Project** y abre `analisis-vivienda-espana-r-main.Rproj` desde la carpeta principal.

### Instalar los paquetes

Ejecuta en la consola de RStudio (solo es necesario hacerlo la primera vez o si falta algún paquete):

```r
install.packages(c(
  "readr", "dplyr", "tidyr", "stringr",
  "ggplot2", "mapSpain", "sf"
))
```

### Ejecutar los scripts

1. Abre `scripts/01_preparacion_datos.R` y pulsa **Source**. Se crearán `data/processed/dataset_vivienda.csv` y `data/processed/dataset_renta.csv`.
2. Abre `scripts/02_analisis_estadistico.R` y pulsa **Source** para ejecutar el análisis y generar los gráficos, que pueden consultarse en la pestaña **Plots**.

El archivo `data/raw/poblacion_2020_2024.zip` se descomprime automáticamente en una carpeta temporal. No hace falta extraerlo manualmente. La obtención de cartografía mediante `mapSpain` puede requerir conexión a internet en la primera ejecución.

Para comprobar las bases procesadas, ejecuta:

```r
dim(dataset_vivienda)
dim(dataset_renta)
colSums(is.na(dataset_vivienda))
colSums(is.na(dataset_renta))
```

Los tamaños esperados son 1.352 × 11 para vivienda y 260 × 3 para renta, sin valores ausentes. El script de análisis debe poder ejecutarse en una sesión limpia a partir de los CSV procesados.

Los gráficos usan Times New Roman y contienen una configuración específica para Windows (`windowsFonts`). En otros sistemas operativos puede ser necesario adaptar el registro de la fuente y las referencias a `TNR`.

---

## <code>07 /</code> LIMITACIONES E INTERPRETACIÓN

- Los importes monetarios son nominales y no están ajustados por inflación.
- El valor tasado no equivale necesariamente al precio de compraventa.
- Los estadísticos territoriales asignan el mismo peso a cada provincia o ciudad autónoma y no describen las diferencias entre hogares dentro de cada territorio.
- Los datos de 2026 solo cubren los dos primeros trimestres y los valores interpolados de población son estimaciones.
- El dato de Navarra de 2020 procede de una fuente complementaria y requiere considerar su comparabilidad.
- Las correlaciones y regresiones son exploratorias y no demuestran causalidad.

---

## <code>08 /</code> ATRIBUCIÓN Y CONDICIONES DE USO

Los datos proceden de los organismos indicados y su reutilización está sujeta a las condiciones de cada fuente. Este repositorio no modifica esas condiciones ni atribuye a las autoras derechos sobre los datos o la cartografía de terceros.

© 2026 Lucía Oliva Fernández y Eva Pérez García. Todos los derechos reservados sobre las aportaciones originales del proyecto, incluidos el código, el informe y las visualizaciones.

Salvo autorización expresa de las autoras o los usos permitidos por la legislación aplicable, no se permite reproducir, modificar ni redistribuir dichas aportaciones originales. La publicación del repositorio no implica la concesión de una licencia de código abierto.

La declaración de uso de inteligencia artificial generativa se incluye en el anexo correspondiente del informe académico.
