# Modelos de Regresión Supervisados - Laboratorio Guiado

Este proyecto contiene un laboratorio práctico enfocado en resolver un problema de **Regresión Supervisada** utilizando diversos algoritmos de Machine Learning. El objetivo principal es predecir una variable continua basada en características explicativas.

## 📌 Objetivo del Proyecto

A partir de un dataset sintético basado en **Social Network Ads** (adaptado para regresión), el objetivo es predecir el **Salario Estimado** (`EstimatedSalary`) de un usuario a partir de dos variables independientes:
* **Edad** (`Age`)
* **Compró** (`Purchased`) (Variable categórica binaria: `0` si no compró, `1` si compró)

Al tratarse de la predicción de una variable continua (el salario), este es abordado como un problema de **regresión**.

---

## 🛠️ Requisitos e Instalación

Para ejecutar correctamente el notebook, necesitarás contar con **Python 3.10+** (probado en Python 3.14) y las siguientes bibliotecas de desarrollo científico y análisis de datos:

### 📋 Bibliotecas y Versiones Recomendadas

| Biblioteca | Propósito | Versión Sugerida |
| :--- | :--- | :--- |
| **pandas** | Manipulación y análisis de estructuras de datos (DataFrames). | `>= 2.2.0` |
| **numpy** | Operaciones matemáticas y manejo de matrices/vectores. | `>= 1.26.0` |
| **matplotlib** | Generación de gráficos y visualizaciones estáticas. | `>= 3.8.0` |
| **seaborn** | Visualizaciones estadísticas avanzadas sobre matplotlib. | `>= 0.13.0` |
| **scikit-learn** | Modelado, división de datos, escalado y métricas de evaluación. | `>= 1.4.0` |
| **notebook** | Servidor jupyter para abrir y ejecutar el archivo `.ipynb`. | `>= 7.1.0` |

---

## 🚀 Guía de Instalación y Ejecución Paso a Paso

Sigue estos pasos en tu terminal (PowerShell, Git Bash o CMD) para preparar el entorno virtual e instalar las dependencias:

### 1. Clonar o acceder a la carpeta del proyecto
Asegúrate de estar ubicado en la raíz del proyecto (`supervised learning`):
```bash
cd "c:/Users/cjval/Downloads/MGASync/Maestria/apredizaje automatico/supervised learning"
```

### 2. Crear un entorno virtual de Python
Es altamente recomendado aislar las dependencias utilizando un entorno virtual (`venv`):
```bash
python -m venv venv
```

### 3. Activar el entorno virtual
* **En Windows (PowerShell):**
  ```powershell
  .\venv\Scripts\Activate.ps1
  ```
* **En Windows (CMD):**
  ```cmd
  .\venv\Scripts\activate.bat
  ```
* **En macOS/Linux (Bash/zsh):**
  ```bash
  source venv/bin/activate
  ```

### 4. Instalar las dependencias
Instala todas las bibliotecas con las versiones recomendadas a través del archivo [requirements.txt](file:///c:/Users/cjval/Downloads/MGASync/Maestria/apredizaje%20automatico/supervised%20learning/requirements.txt):
```bash
pip install -r requirements.txt
```

### 5. Iniciar Jupyter Notebook
Lanza el servidor de Jupyter para ejecutar el laboratorio interactivo:
```bash
jupyter notebook
```
Esto abrirá una interfaz en tu navegador. Navega hasta la carpeta `src/` y abre el archivo [Modelos_regresion_Supervisados_lab.ipynb](file:///c:/Users/cjval/Downloads/MGASync/Maestria/apredizaje%20automatico/supervised%20learning/src/Modelos_regresion_Supervisados_lab.ipynb).

---

## 🔬 Estructura del Laboratorio

El notebook está estructurado de manera secuencial y lógica en 12 fases clave:

1. **Creación de Datos Sintéticos:** Generación aleatoria y controlada de 400 muestras que simulan la distribución y comportamiento de clientes de anuncios.
2. **Análisis Exploratorio de Datos (EDA):** Visualizaciones de la distribución del salario, diagramas de caja y matriz de correlación para entender la relación entre `Age`, `Purchased` y `EstimatedSalary`.
3. **Preparación de Datos:** División de las características independientes ($X$) y la etiqueta objetivo ($y$), partición en conjunto de entrenamiento ($80\%$) y prueba ($20\%$), y estandarización mediante `StandardScaler`.
4. **Modelo 1: Regresión Lineal:** Ajuste de línea base con mínimos cuadrados ordinarios.
5. **Modelo 2: Regresión Ridge (L2):** Regularización para evitar sobreajuste limitando la magnitud de los coeficientes.
6. **Modelo 3: Regresión Lasso (L1):** Regularización que puede reducir coeficientes exactamente a cero (selección de características).
7. **Modelo 4: Árbol de Decisión para Regresión:** Ajuste no lineal y análisis de la importancia de características.
8. **Modelo 5: Random Forest Regressor:** Ensamble basado en ensacado (bagging) para mejorar la robustez y reducir la varianza.
9. **Modelo 6: Support Vector Regression (SVR):** Modelado mediante vectores de soporte con kernel no lineal (RBF).
10. **Comparación de Todos los Modelos:** Tabla comparativa y gráficos utilizando métricas de evaluación clave:
    * **RMSE** (Root Mean Squared Error)
    * **MAE** (Mean Absolute Error)
    * **R²** (Coeficiente de determinación)
11. **Validación Cruzada (Cross-Validation):** Evaluación robusta de los modelos con múltiples particiones para certificar la estabilidad de los resultados.
12. **Predicciones de Ejemplo:** Predicciones directas del salario para perfiles específicos de prueba.
