# 📊 Análisis Exploratorio de Datos (EDA) - Bank Marketing Campaign

Este proyecto desarrolla un pipeline completo de Ciencia de Datos en Python para unificar, limpiar y analizar el comportamiento de las campañas de marketing directo (telefónicas) de una institución bancaria portuguesa. El objetivo es predecir si un cliente suscribirá un depósito a plazo bancario (`y`) y proveer un informe explicativo estratégico para optimizar los recursos del banco.

## 📖 Descripción del Proyecto

### ¿En qué consiste y cuál es su objetivo?
Este proyecto consiste en el desarrollo de un Análisis Exploratorio de Datos (EDA) completo en Python para una institución bancaria. El objetivo principal es identificar patrones de comportamiento, características socioeconómicas y variables macroeconómicas que determinan la disposición de un cliente a suscribir un depósito a plazo fijo (`y`).

### Contexto del análisis y problema a resolver
Las campañas de marketing directo basadas en llamadas telefónicas generan un alto costo operativo y de contactabilidad. El banco necesita resolver la ineficiencia comercial derivada de contactar a clientes con baja probabilidad de conversión. Para solucionar esto, analizamos el historial de interacciones, la situación crediticia, el contexto económico y la antigüedad del cliente, permitiendo segmentar y priorizar prospectos para futuras campañas.

### Técnicas y enfoques utilizados
* **Integración y Limpieza de Datos:** Unificación de datasets multifuente (`.csv` y `.xlsx` multihoja), tratamiento de valores ausentes (`unknown`/`NaN`), homologación de tipos de datos e imputación basada en la lógica de negocio.
* **Análisis Estadístico Descriptivo:** Univariado, bivariado y multivariado mediante medidas de tendencia central, dispersión, frecuencias relativas y tasas de conversión.
* **Visualización de Datos:** Generación de histogramas, diagramas de caja (Boxplots), gráficos de barras agrupados y mapas de calor (Heatmaps) con Seaborn y Matplotlib.
* **Evaluación de Colinealidad:** Análisis de correlación de Pearson con matriz triangular para detectar redundancias entre variables numéricas.
* **Feature Engineering Inicial:** Creación de variables sintéticas y derivadas (`Customer_tenure_year`, `age_group`, `euribor_nivel`).

## 📖 Diccionario de Datos del Dataset Procesado (bank_marketing_cleaned.csv)

* **Variables derivadas de date** (Fecha de la llamada comercial):

`contact_month (int64)`: Representa el mes del año (valores numéricos del 1 al 12) en el que se realizó la llamada o contacto comercial, extraído mediante el componente mensual de la variable **date**.

`contact_year (int64)`: Corresponde al año exacto de la ejecución de la campaña de contacto, desglosado desde la variable original **date**.

* **Variables derivadas de Dt_Customer** (Fecha de registro/alta del cliente):

`Customer_year (int64)`: Indica el año de vinculación original del cliente con la institución bancaria, obtenido a partir del campo **Dt_Customer**.

`Customer_month (int64)`: Identifica el mes (1 al 12) en el que el cliente formalizó su alta en la entidad, derivado de **Dt_Customer**.

`Customer_tenure_year (int64)`: Mide la antigüedad del cliente expresada en años. Se calcula como la diferencia temporal transcurrida entre la fecha de alta original del cliente **(Dt_Customer)** y la fecha en que fue contactado en la campaña actual **(date)**.

| Variable | Tipo | Descripción / Origen |
| :--- | :--- | :--- |
| `age` | `int64` | Edad del cliente expresada en años. |
| `job` | `str` | Ocupación o profesión del cliente. |
| `marital` | `str` | Estado civil del cliente. (`married`, `single`, `divorced`, `unknown`) |
| `education` | `str` | Nivel educativo del cliente. |
| `default` | `str` | Indica si el cliente tiene algún historial de incumplimiento de pagos. (`yes`, `no`, `unknown`) |
| `housing` | `str` | Indica si el cliente tiene un préstamo hipotecario. (`yes`, `no`, `unknown`) |
| `loan` | `str` | Indica si el cliente tiene algún otro tipo de préstamo. (`yes`, `no`, `unknown`). |
| `contact` | `str` | El método de contacto utilizado para comunicarse con el cliente.(`cellular`, `telephone`) |
| `duration` | `int64` | Duración en segundos de la última interacción con el cliente. |
| `campaign` | `int64` | Número de contactos realizados con el cliente durante la campaña actual. |
| `pdays` | `int64` | Número de días que han pasado desde la última vez que se contactó con el cliente durante la campaña actual. |
| `previous` | `int64` | Número de contactos efectuados previos a la campaña actual. |
| `poutcome` | `str` | Resultado de la campaña de marketing anterior. |
| `emp.var.rate` | `float64` | Tasa de variación del empleo (indicador macroeconómico). |
| `cons.price.idx` | `float64` | Índice de precios al consumidor. |
| `cons.conf.idx` | `float64` | Índice de confianza del consumidor. |
| `euribor3m` | `float64` | Tasa de interés de referencia Euribor a 3 meses. |
| `nr.employed` | `float64` | Número de empleados. |
| `y` | `str` | **Target:** Indica si el cliente a suscrito un producto o servicio. (`yes`, `no`) |
| `date` | `str` | La fecha en la que se realizó la interacción con el cliente (`YYYY-MM-DD`). |
| `latitude` | `float64` | Coordenada geográfica de latitud asociada al cliente. |
| `longitude` | `float64` | Coordenada geográfica de longitud asociada al cliente. |
| `id_` | `str` | Clave primaria / identificador único del cliente. |
| `Income` | `int64` | Ingreso anual del cliente en términos monetarios. |
| `Kidhome` | `int64` | Número de niños presentes en el hogar del cliente. |
| `Teenhome` | `int64` | Número de adolescentes presentes en el hogar del cliente. |
| `Dt_Customer` | `str` | Fecha de alta/registro del cliente en el banco (`YYYY-MM-DD`). |
| `NumWebVisitsMonth` | `int64` | Promedio de visitas mensuales del cliente al sitio web de la empresa. |
| `contact_month` | `int64` | **Calculada:** Mes de contacto comercial derivado de `date`. |
| `contact_year` | `int64` | **Calculada:** Año de contacto comercial derivado de `date`. |
| `Customer_year` | `int64` | **Calculada:** Año de alta del cliente derivado de `Dt_Customer`. |
| `Customer_month` | `int64` | **Calculada:** Mes de alta del cliente derivado de `Dt_Customer`. |
| `Customer_tenure_year` | `int64` | **Calculada:** Antigüedad del cliente calculada entre `date` y `Dt_Customer`. |


## 📐 Estructura de Archivos del Repositorio
Cumpliendo con los requisitos mínimos de entrega, el repositorio se organiza de la siguiente manera:

```text
PROYECTO_EDA_PYTHON/
├── data/
│   ├── processed/
│   └── raw/
├── images/                   
│   ├── 01_matriz_correlacion.png
│   ├── 02_job_poutcome.png
│   ├── 03_tenure_poutcome.png
│   └── 04_loan_housing.png
├── notebooks/
│   ├── 01_limpieza_y_transformacion.ipynb
│   └── 02_analisis_exploratorio.ipynb
├── src/
│   └── utils.py
├── .gitignore
├── README.md
└── requirements.txt
```

## 🛠️ Requisitos y Pasos para Ejecutar el Proyecto

### Requisitos Previos
* Python 3.10 o superior.
* Entorno de ejecución de Jupyter
* Notebooks (VS Code con extensión de Jupyter o JupyterLab).

### Librerías Utilizadas
* **pandas:** Manipulación, integración de fuentes y limpieza de datos.
* **numpy:** Operaciones vectorizadas y cálculo numérico.
* **matplotlib:** Creación y personalización de la estructura de gráficos.
* **seaborn:** Visualizaciones estadísticas avanzadas (distribuciones, boxplots y heatmaps).
* **openpyxl:** Lectura e integración del archivo Excel multihoja (`customer-details.xlsx`).
* **jupyter / ipykernel:** Entorno para la ejecución de los notebooks interactivos.

### Pasos de Ejecución

#### **1. Clonar el repositorio público de GitHub**
Asegúrate de que tu repositorio sea público para la evaluación:
```bash
git clone <https://github.com/martikavg/Proyecto_Eda_Python.git>
cd <PROYECTO_EDA_PYTHON>
```
#### **2. Instalar dependencias**

```bash
pip install -r requirements.txt
```

### 3. Ejecución en Visual Studio Code
* Abre y ejecuta `notebooks/01_limpieza_y_transformacion.ipynb` para procesar las fuentes primarias y generar `bank_marketing_cleaned.csv`.
* Abre y ejecuta `notebooks/02_analisis_exploratorio.ipynb` para reproducir el análisis descriptivo y gráfico.
* Para limpiar la memoria de ejecuciones desordenadas anteriores y asegurar la linealidad, haz clic en el botón superior **Restart Kernel and Clear All Outputs**.
* Haz clic en **Run All** o ejecuta de manera secuencial (celda por celda de arriba hacia abajo) para reproducir el pipeline completo.


## 📝 Informe Explicativo del Proyecto y Principales Hallazgos

### 01: Limpieza, Transformación e Integración de Datos

#### A. Unificación de fuentes

El proyecto requirió la unificación de dos fuentes de datos complejas (`.csv` y un `.xlsx` de 3 hojas independientes) mediante un proceso de **Merge** optimizado,  utilizando la clave primaria `ID / id_`. Dataset resultante: `bank_marketing_cleaned.csv`

#### B. Tratamiento de Nulos e Inconsistencias
   
   * **Variables del Perfil del Cliente (`loan`, `default`, `housing`, `job`, `marital`, `education`):** Los valores vacíos no se eliminaron; se imputaron de forma estandarizada con la etiqueta `"unknown"` para reflejar la incertidumbre del sistema sin inventar información financiera sensible.

   * **Variables Temporales (`date` / `Dt_Customer`):** Presentaban formatos de texto mixtos (guiones, barras y meses en español). Se parsearon vectorialmente usando `format='mixed'` y `dayfirst=True`. Al constatar que los nulos en la fecha representaban solo el **0.58%** del dataset, se eliminaron esas filas por tener un impacto estadístico despreciable.

   * **Variables Macroeconómicas (`euribor3m` / `cons.price.idx`):** Presentaban un **21.53%** de nulos. Eliminar un quinto de la base habría destruido el modelo. Se aplicó una **imputación avanzada por proximidad mensual**, rellenando los nulos con la **mediana agrupada por el mes y año de la llamada**, preservando la estacionalidad económica de la época.

#### C. Corrección de Localización Decimal (Comas por Puntos)

Los indicadores macroeconómicos venían mapeados como texto (`str`) debido al uso de comas decimales europeas. Se sanitizaron masivamente reemplazando las comas por puntos y forzando su tipo de datos a flotantes continuos (`float64`).

#### D. Decodificación del Marcador Especial 999

En la variable `pdays`, el valor `999` denotaba conceptualmente que el cliente "Nunca había sido contactado antes". Para evitar distorsionar la escala matemática de los algoritmos, se reemplazó estratégicamente por `-1` y se creó un indicador binario para el análisis visual.

#### E. Estandarización de Variables Binarias

Las columnas `loan`, `default` y `housing` venían como flotantes con valores `0.0` y `1.0` debido a la presencia previa de nulos. Para lograr una homogeneidad absoluta con la variable objetivo `y`, se convirtieron a cadenas de texto (`str`) con valores `"yes"` y `"no"`.

#### F. Optimización en Python

Se crearon funciones modularizadas en `src/utils.py` para automatizar agrupamientos, reduciendo redundancia de código y aplicando compresión de listas y funciones `lambda`.

### 02: Análisis Exploratorio 

### A. Estadística de los Atributos
Ejecutando agregaciones eficientes con Pandas se caracterizó estadísticamente el comportamiento de las variables numéricas frente al éxito de la campaña (`y`):

| Variable / Atributo | Promedio en rechazos (`y = no`) | Promedio en éxito (`y = yes`) | Tipo de Distribución e Impacto |
| :--- | :---: | :---: | :--- |
| **`age`** (Edad) | 39.64 años | 40.56 años | Distribución normal homogénea. La edad madura muestra un leve aumento de confianza en plazos fijos. |
| **`duration`** (Duración llamada) | 220.39 segundos | 552.56 segundos | **Sesgo extremo a la derecha.** El promedio miente; llamadas largas de negociación correlacionan drásticamente con el éxito. |
| **`campaign`** (Contactos actuales) | 2.63 llamadas | 2.05 llamadas | **Relación inversa.** A mayor número de insistencias en el mes, menor es la tasa de aceptación. |
| **`previous`** (Contactos previos) | 0.13 contactos | 0.50 contactos | **Concentración en cero (96.5%).** El re-contacto comercial multiplica las chances de éxito. |
| **`euribor3m`** (Tasa de interés) | 4.04% | 2.68% | Indicador continuo uniforme. Los éxitos se concentran en épocas de tasas bajas (búsqueda de refugio seguro). |
| **`nr.employed`** (Nivel de empleo) | 5176 empleados | 5094 empleados | Indicador económico. El optimismo laboral desplaza el capital hacia inversiones de mayor riesgo externas. |
| **`Kidhome` / `Teenhome`** (Hijos) | 1 niños | 1 niños | **Comportamiento plano.** Tasas estáticas de conversión en el ~11% en todos los tramos; no aportan valor discriminatorio. |
| **`NumWebVisitsMonth`** (Visitas) | 17 visitas | 17 visitas | **Variable no informativa.** La interacción web mensual no altera el comportamiento ante llamadas tradicionales. |

#### B. Análisis Univariado
* **Variable Objetivo (`y`):** Evidencia un alto **desbalance de clases**. Del total de clientes contactados, únicamente el **11.3% suscribió el depósito a plazo fijo (`yes`)**, mientras que el **88.7% rechazó la propuesta (`no`)**. Este desbalance condiciona la interpretación de métricas simples de precisión en futuros modelos predictivos.

* **Estructura Demográfica y Financiera:**

  * **Edad (`age`):** Presenta una distribución asimétrica positiva con una mediana de ~40 años (rango intercuartílico entre 32 y 47 años). Los grupos mayoritarios corresponden a empleados en sectores administrativos (`admin.`), técnicos (`technician`) y mano de obra cualificada (`blue-collar`).

  * **Ingresos y Carga Familiar (`Income`, `Kidhome`, `Teenhome`):** Los ingresos anuales presentan una dispersión considerable. La presencia de niños o adolescentes en el hogar condiciona fuertemente la capacidad de ahorro disponible para depósitos a plazo fijo.

* **Entorno Macroeconómico:**

  * La tasa Euribor a 3 meses (`euribor3m`) muestra una distribución bimodal marcada, reflejando ciclos económicos contrastantes: periodos de alta liquidez y bajas tasas de interés frente a fases de ajuste monetario con tasas elevadas.

#### C. Análisis Bivariado (Relación con la Conversión `y`)

* **Impacto del Historial Previo (`poutcome`):** Es la variable individual con mayor poder explicativo sobre la conversión.
  * Los clientes cuyo contacto previo finalizó en éxito (`success`) alcanzaron una **tasa de conversión superior al 50-65%**.
  * En contraste, los clientes sin historial previo (`nonexistent`) presentaron una tasa de conversión de apenas el **8.8%**.

* **Efecto de la Antigüedad (`Customer_tenure_year`):** La propensión a contratar el depósito muestra un crecimiento sostenido en clientes de mayor antigüedad (fidelizados), donde el historial de confianza con el banco reduce la barrera de decisión.

* **Sensibilidad Macroeconómica (`euribor3m`):** Se detectó una clara relación inversa entre la tasa Euribor y la conversión. Cuando el Euribor baja, la tasa de aceptación del depósito a plazo fijo aumenta sustancialmente, debido a la escasez de alternativas de inversión conservadoras con alto rendimiento en el mercado.

* **Variables No Informativas:** Variables como el canal de contacto (`contact`) o el estado de endeudamiento personal aislado (`loan`) mostraron diferencias marginales en la tasa de conversión (~10.8% vs ~11.4%), comportándose como variables de bajo poder predictivo directo a nivel univariado.

#### D. Análisis Multivariado y Evaluación de Correlaciones

* **Evaluación de Multicolinealidad (Matriz de Pearson):**
  * Se descubrió una severa redundancia lineal entre el bloque de variables macroeconómicas: `emp.var.rate`, `nr.employed`, `cons.price.idx` y `euribor3m`, con coeficientes de correlación entre $r = 0.77$ y $r = 0.91$.
  * Mantener estas variables en simultáneo introduciría inestabilidad en modelos explicativos. Por esta razón, se determinó conservar únicamente **`euribor3m`** como la variable representativa del estado macroeconómico.

* **Correlación Temporal:** La variable `contact_year` presentó una fuerte dependencia matemática con `Customer_tenure_year` ($r = 0.81$). Se optó por seleccionar `Customer_tenure_year` al aportar valor de negocio real sobre la lealtad del cliente.

* **Interacción Ocupación x Resultado Previo (`job` x `poutcome`):** La combinación multivariada confirma que, sin importar el sector profesional del cliente (incluso en grupos con baja conversión base como `blue-collar`), haber tenido un resultado previo `success` multiplica por más de 5 veces la probabilidad de conversión final.

## Visualización de los Datos (Reporte Gráfico)

### A. Variables de Alto Poder Predictivo (Análisis de Conversión)
* Resultado de Campaña Previa (poutcome): Es la variable categórica más discriminante. Los clientes cuya campaña previa culminó en éxito (success) registran tasas de conversión superiores al 50%, frente a menos del 10% en clientes sin contacto previo (nonexistent).
* Indicador Macroeconómico (euribor3m): Muestra una marcada relación inversa con la conversión; cuando las tasas bajan (nivel Bajo), la propensión a contratar el depósito a plazo se incrementa significativamente.
📸 [PEGAR AQUÍ IMAGEN 1: HEATMAP DE INTERACCIÓN JOB VS POUTCOME]![Job vs Poutcome](ruta/a/tu/heatmap_job_poutcome.png)
📸 [PEGAR AQUÍ IMAGEN 2: HEATMAP TENURE VS POUTCOME]![Tenure vs Poutcome](ruta/a/tu/heatmap_tenure_poutcome.png)

### B. Variables No Informativas (Comportamiento Plano)
* Días transcurridos (pdays): La gran mayoría de las observaciones registran el valor por defecto 999 (cliente no contactado previamente), por lo que no aporta variabilidad explicativa directa en forma continua sin una transformación previa a categoría binaria.
* Préstamo Personal Aislado (loan): La tasa de conversión entre clientes con o sin préstamo personal es sumamente homogénea (~10.8% vs ~11.4%), comportándose casi de manera plana a nivel univariado.

### C. Ruido Espacial (Distribución Uniforme Sintética)

* **Detección de Coordenadas Artificiales (Ruido Puro):** Al corregir los decimales de `latitude` y `longitude`, el análisis bivariado demostró que formaban una dispersión uniforme similar al confeti, donde los casos de éxito y rechazo se mezclan de forma homogénea en todo el plano. Al concluir que eran datos sintéticos no informativos, **fueron excluidos del modelo** para optimizar la eficiencia algorítmica.
![Grafico de dispersion de Lalitud y Longitud](images/distribucion_geografica.png)

* **Indicadores con alta correlación ($|r| > 0.7$):** Al analizar la matriz de correlación de Pearson, se detectó multicolinealidad severa entre emp.var.rate, nr.employed, cons.price.idx y euribor3m. Mantener todas estas variables macroeconómicas en simultáneo introduce redundancia y distorsión (ruido) en los coeficientes explicativos.
📸 [PEGAR AQUÍ IMAGEN 3: MATRIZ DE CORRELACIÓN DE PEARSON]![Matriz de Correlación](ruta/a/tu/heatmap_correlacion.png)
📸 [PEGAR AQUÍ IMAGEN 4: HEATMAP LOAN VS HOUSING]![Loan vs Housing](ruta/a/tu/heatmap_loan_housing.png)

## Principales Hallazgos y Conclusiones de Negocio

1. **Priorización por Inercia Positiva:** El historial de campañas pasadas (`poutcome = success`) es el predictor más rentable. Contactar primero a clientes con antecedentes positivos optimiza el uso del Call Center y eleva la tasa global de conversión con menor volumen de llamadas.

2. **Aprovechamiento de la Ventana Macroeconómica:** La receptividad hacia depósitos a plazo aumenta sustancialmente en entornos de tasas de interés bajas (`euribor3m` en nivel Bajo). La fuerza de ventas debe intensificar su esfuerzo comercial cuando el contexto financiero favorezca el refugio en tasa fija.

3. **Estrategia por Segmento Socioeconómico:** Jubilados y estudiantes registran la mayor tasa de conversión relativa. Se recomienda diseñar campañas con ofertas customizadas para estos segmentos en lugar de abordar de forma masiva e indiferenciada a perfiles corporativos o administrativos.

4. **Fijar el Límite de Fatiga Comercial:** El análisis univariado y bivariado demostró que la tasa de conversión se desploma por completo a partir del 3.º o 4.º contacto telefónico durante la misma campaña. El banco gasta miles de recursos operativos persiguiendo registros de 7 a 56 llamadas de forma inútil. Se recomienda establecer políticas rígidas de "fatiga de contacto" a un máximo de 3 llamadas por mes.

5. **Invertir en la Lealtad Comercial:** El grupo de clientes con historial en campañas previas (`previous > 0`) representa una pequeña minoría en el dataset, pero su probabilidad de conversión duplica y triplica a la de los clientes nuevos. Vale más la pena mantener activa una relación financiera que iniciar contactos en frío.

6. **El Factor Tiempo Domina la Venta:** La duración de la llamada (`duration`) es el predictor individual más fuerte. Si el operador telefónico logra romper la barrera de los primeros 2 minutos (`0-2 min`), la tasa de éxito escala de forma exponencial en los tramos de `5-10 min` y `10-20 min`.

## Preparación de Datos Final (Feature Engineering)

De cara a la posterior etapa de modelado predictivo, se tomaron las siguientes decisiones de preparación e ingeniería de variables:

### Variables Seleccionadas para el Modelo:
- `poutcome`: Principal predictor de comportamiento histórico.
- `euribor3m`: Mantenida como la variable sintética representativa de todo el bloque macroeconómico.
- `job y age_group`: Variables clave para la segmentación demográfica.
- `Customer_tenure_year`: Refleja la antigüedad y lealtad del cliente.
- `loan` y `housing`: Utilizadas en combinación para medir la carga de endeudamiento y compromiso financiero.

### Variables Excluidas por Multicolinealidad ($|r| > 0.7$):
- `emp.var.rate, nr.employed` y `cons.price.idx`: Excluidas debido a su alta correlación lineal con `euribor3m` ($0.77 \le r \le 0.91$), evitando problemas de multicolinealidad.
- `contact_year`: Eliminada por presentar dependencia matemática directa ($r = 0.81$) con la antigüedad del cliente (`Customer_tenure_year`).

### Estrategias Recomendadas para Modelado:
- Aplicar One-Hot Encoding a variables categóricas (`job`, `marital`, `poutcome`).
- Tratar el desbalance de la variable respuesta (`y`) utilizando técnicas de remuestreo (SMOTE) o ajuste de pesos en los algoritmos (`class_weight='balanced'`).

