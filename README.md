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
* **Visualización de Datos:** Generación de histogramas, diagramas de caja (Boxplots), gráficos de barras agrupados, gráficos de barras apilados y mapas de calor (Heatmaps) con Seaborn y Matplotlib.
* **Evaluación de Colinealidad:** Análisis de correlación de Pearson con matriz triangular para detectar redundancias entre variables numéricas.
* **Feature Engineering Inicial:** Creación de variables sintéticas y derivadas (`Customer_tenure_year`, `age_group`, `euribor_nivel`).

## 📖 Diccionario de Datos del Dataset Procesado (bank_marketing_cleaned.csv)

* **Variables derivadas de date** (Fecha de la llamada comercial):
  - `contact_month`: Representa el mes del año (valores numéricos del 1 al 12) en el que se realizó la llamada o contacto comercial, extraído mediante el componente mensual de la variable **date**.
  - `contact_year`: Corresponde al año exacto de la ejecución de la campaña de contacto, desglosado desde la variable original **date**.

* **Variables derivadas de Dt_Customer** (Fecha de registro/alta del cliente):
  - `Customer_year`: Indica el año de vinculación original del cliente con la institución bancaria, obtenido a partir del campo **Dt_Customer**.
  - `Customer_month`: Identifica el mes (1 al 12) en el que el cliente formalizó su alta en la entidad, derivado de **Dt_Customer**.
  - `Customer_tenure_year`: Mide la antigüedad del cliente expresada en años. Se calcula como la diferencia temporal transcurrida entre la fecha de alta original del cliente **(Dt_Customer)** y la fecha en que fue contactado en la campaña actual **(date)**.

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
| `id_` | `str` | Identificador único del cliente. |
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
│   ├── distribucion_geografica.png
│   ├── distribucion_job.png
│   ├── distribucion_target.png
│   └── estadistico_age.png
│   ├── estadistico_euribor3m.png
│   ├── estadistico_Income.png
│   ├── interaccion_job_poutcome.png
│   └── matriz_pearson.png
│   ├── target_contact.png
│   ├── target_Customer_tenure_year.png
│   ├── target_euribor3m.png
│   └── target_loan.png
│   ├── target_pdays.png
│   └── target_poutcome.png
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

### B. Análisis Univariado

* **Variable Objetivo (`y`):** Evidencia un alto **desbalance de clases**. Del total de clientes contactados, únicamente el **11.3% suscribió el depósito a plazo fijo (`yes`)**, mientras que el **88.7% rechazó la propuesta (`no`)**. Este desbalance condiciona la interpretación de métricas simples de precisión en futuros modelos predictivos.

📸 ![Grafico Distribucion de Variable Objetivo](images/distribucion_target.png)

* **Estructura Demográfica y Financiera:**

  * **Edad (`age`):** Presenta una distribución asimétrica positiva con una mediana de ~40 años (rango intercuartílico entre 32 y 47 años).

  📸 ![Grafico Estadistico de la edad](images/estadistico_age.png)
  
  * **Ocupación (`job`):** Los grupos mayoritarios corresponden a empleados en sectores administrativos (`admin.`), técnicos (`technician`) y mano de obra cualificada (`blue-collar`).

  📸 ![Grafico de Distribucion de la ocupacion](images/distribucion_job.png)

  * **Ingresos y Carga Familiar (`Income`, `Kidhome`, `Teenhome`):** Los ingresos anuales presentan una dispersión considerable. La presencia de niños o adolescentes en el hogar condiciona fuertemente la capacidad de ahorro disponible para depósitos a plazo fijo.

  📸 ![Grafico Estadistico de los ingresos](images/estadistico_Income.png)

* **Entorno Macroeconómico:**

  * La tasa Euribor a 3 meses (`euribor3m`) muestra una distribución bimodal marcada, reflejando ciclos económicos contrastantes: periodos de alta liquidez y bajas tasas de interés frente a fases de ajuste monetario con tasas elevadas.

  📸 ![Grafico Estadistico de la tasa Euribor](images/estadistico_euribor3m.png)

#### C. Análisis Bivariado (Relación con la Conversión `y`)

* **Impacto del Historial Previo (`poutcome`):** Es la variable individual con mayor poder explicativo sobre la conversión.
  * Los clientes cuyo contacto previo finalizó en éxito (`success`) alcanzaron una **tasa de conversión superior al 60%**.
  * En contraste, los clientes sin historial previo (`nonexistent`) presentaron una tasa de conversión de apenas el **8.8%**.

📸 ![Grafico Impacto del Historial Previo](images/target_poutcome.png)

* **Efecto de la Antigüedad (`Customer_tenure_year`):** Se detectó una fuerte relación inversa entre la antigüedad del cliente y la tasa de conversión. Los clientes nuevos (antigüedad de 0 a 1 año) presentan las tasas de suscripción más altas del estudio (~20%), mientras que los clientes históricos y fidelizados (antigüedad mayor a 5 años) muestran una marcada resistencia a la campaña, cayendo a valores mínimos de 4.4%. Esto sugiere que las campañas telefónicas del banco tienen un impacto mucho más efectivo como estrategia de conversión inmediata de nuevos registros que como herramienta de retención sobre carteras antiguas pasivas.

📸 ![Grafico Efecto de la Antigüedad](images/target_Customer_tenure_year.png)

* **Sensibilidad Macroeconómica (`euribor3m`):** El análisis estadístico bivariado mediante gráficos de caja confirmó la existencia de una fuerte relación inversa entre la tasa Euribor a 3 meses y el éxito de la campaña. Cuando el mercado opera en un entorno de tasas elevadas (mediana de ~4.8% en la categoría no), la propensión al rechazo es casi absoluta. Por el contrario, la mediana del grupo que suscribió el depósito (yes) se posiciona drásticamente más abajo, en torno al 1.4%. Este comportamiento valida la hipótesis de negocio: ante un escenario macroeconómico de tasas deprimidas, los clientes experimentan una escasez de alternativas de inversión conservadoras de alto rendimiento, encontrando en el plazo fijo del banco un refugio financiero seguro y atractivo.

📸 ![Grafico Sensibilidad euribor](images/target_euribor3m.png)

* **Eficiencia del Canal de Comunicación (`contact`):** El análisis bivariado desmitificó la idea de que el medio de contacto fuera irrelevante, demostrando un impacto drástico en la tasa de conversión. Las campañas dirigidas a teléfonos celulares (cellular) reportan una tasa de aceptación del 14.7%, superando por casi el triple a los contactos realizados mediante telefonía fija tradicional (telephone), los cuales caen a un mínimo del 5.2%. Este hallazgo provee un valor predictivo directo fundamental y sugiere una optimización operativa inmediata: reorientar el presupuesto y los esfuerzos de marcado telefónico prioritariamente hacia terminales móviles para maximizar el retorno de la inversión.

📸 ![Grafico Canal de Contacto](images/target_contact.png)

* **Variables No Informativas:** 

  * **Estado de Endeudamiento Aislado (`loan`):** El análisis bivariado demostró que la variable de préstamo personal se comporta de forma homogénea y plana, operando como un atributo de nulo poder predictivo directo. Los clientes que no poseen préstamos presentan una tasa de conversión del 11.3%, un valor casi idéntico al de los clientes que sí registran deudas (10.8%) o cuyos datos son desconocidos (11.1%). Esta diferencia marginal del 0.5% confirma que el endeudamiento personal, evaluado de forma univariada, no altera la receptividad hacia el producto, sirviendo como un claro indicador de ruido estadístico que el modelo predictivo tenderá a ignorar en sus particiones principales.

    📸 ![Grafico Prestamo personal](images/target_loan.png)

  * **Días transcurridos desde el último contacto (`pdays`):** El análisis bivariado mediante barras apiladas al 100% demostró que la variable cruda carecía de variabilidad explicativa continua debido a la concentración masiva del marcador por defecto (clientes nunca contactados), cuya tasa de éxito base es de apenas un 9.2%. Sin embargo, la segmentación categórica independiente reveló un patrón crítico de conversión: los clientes re-contactados en una ventana menor a una semana (0 a 7 días) disparan su tasa de suscripción por encima del 66%, sufriendo una posterior degradación al 57.5% cuando el contacto supera los 7 días. Este comportamiento no lineal valida técnicamente la transformación a categorías lógicas y la codificación de un flag de historial, aportando una de las fronteras de decisión más potentes para el modelo predictivo.

  📸 ![Grafico Dias transcurridos](images/target_pdays.png)


* **Detección de Coordenadas Artificiales (Ruido Puro):** Al corregir los decimales de `latitude` y `longitude`, el análisis bivariado demostró que formaban una dispersión uniforme similar al confeti, donde los casos de éxito y rechazo se mezclan de forma homogénea en todo el plano. Al concluir que eran datos sintéticos no informativos, **fueron excluidos del modelo** para optimizar la eficiencia algorítmica.

📸 ![Grafico de dispersion de Latitud y Longitud](images/distribucion_geografica.png)

#### D. Análisis Multivariado y Evaluación de Correlaciones

* **Evaluación de Multicolinealidad (Matriz de Pearson):**
  * Se descubrió una severa redundancia lineal entre el bloque de variables macroeconómicas: `emp.var.rate`, `nr.employed`, `cons.price.idx` y `euribor3m`, con coeficientes de correlación entre $r = 0.77$ y $r = 0.91$.
  * Mantener estas variables en simultáneo introduciría inestabilidad en modelos explicativos. Por esta razón, se determinó conservar únicamente **`euribor3m`** como la variable representativa del estado macroeconómico.

📸 ![Grafico Matriz de Pearson](images/matriz_pearson.png)

* **Correlación Temporal:** La variable `contact_year` presentó una fuerte dependencia matemática con `Customer_tenure_year` ($r = 0.81$). Se optó por seleccionar `Customer_tenure_year` al aportar valor de negocio real sobre la lealtad del cliente.

* **Interacción Multivariada de Perfil Laboral e Historial Comercial (`job` x `poutcome`):** El mapa de calor multivariado reveló que el historial de éxito comercial previo (success en poutcome) actúa como el vector de conversión más potente del negocio, neutralizando las barreras de fricción nativas de cada profesión. Sectores históricamente apáticos en frío (nonexistent), como los trabajadores de cuello azul (blue-collar), sufren un incremento drástico en su tasa de suscripción, escalando del 6.2% al 48.8% (un aumento de casi 8 veces) si registran un hito positivo anterior. Asimismo, perfiles de alta liquidez o disponibilidad temporal, como jubilados (retired) y estudiantes (student), exhiben una resiliencia única al mantener tasas de conversión superiores al 26% incluso tras un contacto fallido (failure), consolidando esta matriz de interacción como una regla de segmentación prioritaria para el modelo predictivo.

📸 ![Grafico Interaccion Perfil Laboral e Historial Comercial](images/interaccion_job_poutcome.png)

## 💡Principales Hallazgos y Conclusiones de Negocio

1. **Priorización por Inercia Positiva:** El historial de campañas pasadas (`poutcome = success`) es el predictor más rentable. Contactar primero a clientes con antecedentes positivos optimiza el uso del Call Center y eleva la tasa global de conversión con menor volumen de llamadas.

2. **Aprovechamiento de la Ventana Macroeconómica:** La receptividad hacia depósitos a plazo aumenta sustancialmente en entornos de tasas de interés bajas (`euribor3m` en nivel Bajo). La fuerza de ventas debe intensificar su esfuerzo comercial cuando el contexto financiero favorezca el refugio en tasa fija.

3. **Estrategia por Segmento Socioeconómico:** Jubilados y estudiantes registran la mayor tasa de conversión relativa. Se recomienda diseñar campañas con ofertas customizadas para estos segmentos en lugar de abordar de forma masiva e indiferenciada a perfiles corporativos o administrativos.

4. **Fijar el Límite de Fatiga Comercial:** El análisis univariado y bivariado demostró que la tasa de conversión se desploma por completo a partir del 3.º o 4.º contacto telefónico durante la misma campaña. El banco gasta miles de recursos operativos persiguiendo registros de 7 a 56 llamadas de forma inútil. Se recomienda establecer políticas rígidas de "fatiga de contacto" a un máximo de 3 llamadas por mes.

5. **Invertir en la Lealtad Comercial:** El grupo de clientes con historial en campañas previas (`previous > 0`) representa una pequeña minoría en el dataset, pero su probabilidad de conversión duplica y triplica a la de los clientes nuevos. Vale más la pena mantener activa una relación financiera que iniciar contactos en frío.

6. **El Factor Tiempo Domina la Venta:** La duración de la llamada (`duration`) es el predictor individual más fuerte. Si el operador telefónico logra romper la barrera de los primeros 2 minutos (`0-2 min`), la tasa de éxito escala de forma exponencial en los tramos de `5-10 min` y `10-20 min`.

## ⚙️Preparación de Datos Final (Feature Engineering)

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

## 🖋️Autores

•	Martha Vergara

•	https://github.com/martikavg/Proyecto_Eda_Python.git
