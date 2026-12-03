library(here)

readme <- r"(# Factores asociados con la progresión de la enfermedad renal crónica

## Descripción

Análisis de una cohorte de 300 participantes con enfermedad renal crónica (ERC) en estadios G2 a G4 y seguimiento previsto de 24 meses.

El objetivo es identificar factores basales asociados con progresión a estadio G5 o inicio de terapia de reemplazo renal (TRR), así como evaluar el cambio anualizado de la tasa de filtración glomerular (TFG).

El análisis estadístico se realiza mediante R.

## Fuentes de datos

Se utiliza el archivo `base_erc_cohorte.csv`, conservado en `data/raw/`. La base preparada para el análisis se almacena como `base_analitica_v1.0.rds` en `data/processed/`.

- **Diseño:** Cohorte prospectiva con seguimiento previsto de 24 meses.
- **Población:** Participantes con ERC en estadios G2, G3a, G3b y G4 al reclutamiento.
- **Muestra:** 300 participantes.
- **Mediciones:** Basal, mes 12 y mes 24.
- **Variables:** Características sociodemográficas, comorbilidades, tratamientos, mediciones clínicas y de laboratorio, pérdidas de seguimiento y desenlaces renales.

## Estructura del repositorio

```text
./
├── code/
│   ├── 01_importacion_revision.R
│   ├── 02_descripcion_base.Rmd
│   ├── 03_Limpieza y preparación de datos.R
│   ├── 03_analisis_exploratorio.Rmd
│   └── 08_reporte_final.Rmd
├── data/
│   ├── raw/
│   │   └── base_erc_cohorte.csv
│   └── processed/
│       └── base_analitica_v1.0.rds
├── docs/
│   ├── diccionario_variables.R
│   ├── diccionario_variables.csv
│   ├── fuentes_datos.md
│   └── memo_decisiones_analiticas.txt
├── outputs/
│   ├── figuras/
│   └── tablas/
├── .gitignore
└── README.md
```

### Descripción de las carpetas

- `data/raw/`: Datos originales, conservados sin modificaciones.
- `data/processed/`: Datos preparados para el análisis.
- `code/`: Scripts y documentos R Markdown.
- `outputs/figuras/`: Figuras en PNG y PDF.
- `outputs/tablas/`: Tablas en HTML y CSV.
- `docs/`: Documentación metodológica, diccionario y decisiones analíticas.

Los archivos `.gitkeep`, cuando se utilizan, permiten conservar las carpetas vacías en GitHub.

## Variables principales

- **Desenlace primario:** Progresión a estadio G5 o inicio de TRR durante el seguimiento.
- **Exposición principal:** Estadio basal de ERC.
- **Desenlace continuo:** Cambio anualizado de TFG.
- **Covariables:** Edad, sexo, diabetes, hipertensión, log-proteinuria y hemoglobina basal.
- **Covariables adicionales del modelo lineal:** Presión arterial sistólica y uso de IECA o ARA2.


## Análisis estadístico

Las variables continuas se describen mediante medianas y percentiles 25–75; las categóricas, mediante frecuencias y porcentajes.

Se ajustan:

1. Regresión logística para progresión a G5 o inicio de TRR.
2. Regresión lineal para el cambio anualizado de TFG.
3. Modelo de Cox para el tiempo hasta progresión.

Se presentan OR, coeficientes beta y HR con intervalos de confianza del 95 %. Se estiman curvas de Kaplan–Meier y se comparan mediante log-rank.

## Confidencialidad

El repositorio está destinado al control de versiones, documentación y reproducibilidad del análisis.

No deben publicarse datos identificables ni archivos sensibles. Las bases originales y procesadas deben mantenerse fuera del seguimiento de Git mediante `.gitignore` y almacenarse con acceso restringido.

## Requisitos

El proyecto fue desarrollado con R versión 4.5.2, según la documentación inicial. La versión efectivamente utilizada y las versiones de paquetes se registran mediante `sessionInfo()`.

Paquetes utilizados:

- tidyverse
- rmarkdown
- knitr
- here
- skimr
- survival
- survminer
- gtsummary
- broom
- car
- lmtest
- ResourceSelection
- gt
- naniar
- corrplot
- sessioninfo, para los scripts que lo utilizan

## Cómo reproducir el análisis

1. Clone el repositorio y abra el archivo `.Rproj` en RStudio.
2. Instale los paquetes requeridos.
3. Coloque `base_erc_cohorte.csv` en `data/raw/`, con la autorización de acceso correspondiente.
4. Ejecute la importación y revisión inicial.
5. Elabore la descripción inicial de la base.
6. Ejecute `03_Limpieza y preparación de datos.R`.
7. Ejecute el análisis exploratorio y los modelos.
8. Teja `08_reporte_final.Rmd`.
9. Ejecute el bloque de exportación de figuras y tablas.

Hay dos archivos con prefijo `03`: la limpieza debe ejecutarse antes del exploratorio.

El reporte debe cargar la base y crear sus modelos y curvas antes de utilizarlos, sin depender de objetos disponibles únicamente en la consola.

## Contacto

Julián David León Torres — leonjuliand@javeriana.edu.co

## Estado del proyecto

**Versión actual:** v1.0.

Se cuenta con modelos, verificaciones de supuestos, análisis de sensibilidad y reporte integrado. Permanecen verificaciones de calidad de datos, seguimiento e influencia antes de considerar definitivas las interpretaciones.

### Productos del análisis

Las siguientes rutas corresponden al reporte y al bloque de exportación. Su presencia debe comprobarse después de ejecutarlos correctamente.

| Archivo | Descripción |
|---------|-------------|
| `code/08_reporte_final.html` | Reporte HTML si el Rmd se ubica en `code/` y conserva la salida predeterminada |
| `outputs/tablas/tabla_1_caracteristicas.html` | Características basales |
| `outputs/tablas/tabla_2_logistica.html` | OR crudos y ajustados |
| `outputs/tablas/tabla_3_cox.html` | HR crudos y ajustados |
| `outputs/tablas/tabla_4_lineal.html` | Coeficientes del modelo lineal |
| `outputs/tablas/comp_s1.csv` | Sensibilidad por exclusión de ERC-0122 |
| `outputs/tablas/comp_s2.csv` | Sensibilidad sin hipertensión |
| `outputs/figuras/figura_1_kaplan_meier.png` | Kaplan–Meier con participantes en riesgo |
| `outputs/figuras/figura_2_diagnosticos_lineal.png` | Diagnósticos del modelo lineal |
| `outputs/figuras/figura_3_schoenfeld.png` | Residuos de Schoenfeld |

El bloque de exportación también guarda las tablas principales en CSV y las figuras en PDF. Las tablas de sensibilidad se exportan si fueron creadas previamente.
)"

writeLines(
  enc2utf8(readme),
  con = here("README.md"),
  useBytes = TRUE
)

cat("README actualizado en:", here("README.md"), "\n")