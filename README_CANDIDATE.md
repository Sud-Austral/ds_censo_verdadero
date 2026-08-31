# rds_censo

## Descripción
Proyecto relacionado con el censo de Chile 2017, que incluye datos de personas, viviendas y hogares en múltiples formatos.

## Stack técnico
- R (archivos .R, .Rmd, .rds)
- Markdown (archivos .Rmd generan HTML)
- Procesamiento de datos (archivos CSV, Excel, texto)

## Estructura del proyecto
El proyecto contiene las siguientes carpetas y archivos principales:
- tablas_2017_personas: Contiene tablas de datos del censo de personas.
- tablas_2017_viviendas: Contiene tablas de datos del censo de viviendas.
- tablas_2017_hogares: Contiene tablas de datos del censo de hogares.
- csv manzana: Archivos CSV de datos a nivel de manzana.
- csv identificacion geografica: Archivos CSV de identificación geográfica.
- csv viviendas: Archivos CSV de datos de viviendas.
- csv hogares: Archivos CSV de datos de hogares.
- imagenescenso2017: Contiene imágenes relacionadas con el censo.
- microdatos: Contiene microdatos del censo.
- SintaxisCargaSPSS_Microdatos: Contiene sintaxis para cargar microdatos en SPSS.
- rsconnect: Posiblemente relacionado con despliegue en RStudio Connect.
- Archivos de análisis: censo_2017_personas.Rmd, censo.Rmd, primer-analisis.Rmd, lectura_etiquetas.Rmd.
- Archivos de resultados: censo_2017_hogares.html, censo_2017_viviendas.html.
- Archivos de Excel: tabla_TIPO_HOGAR.xlsx, tabla_P17.xlsx, tabla_TIPO_OPERATIVO.xlsx.
- Archivos de texto: tabla.txt, tabla_TIPO_OPERATIVO_df.txt.
- Archivos comprimidos: sintaxiscargaspss_identificacióngeográfica.rar.
- Archivos RDS: x_sub_1000.rds.

## Desarrollo
El proyecto utiliza archivos R Markdown (.Rmd) para generar análisis y documentos HTML. También incluye archivos R para procesamiento de datos.

## Despliegue
El proyecto incluye un archivo de workflow en `.github/workflows/readme.yml` para automatización.
