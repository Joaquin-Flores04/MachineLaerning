# MachineLaerning
Repositorio con modelos de machine lerning aplicado al mundo económico,el cual contara con recursos de aprendizaje 
Este cuaderno contara con cuadernos de jupyter con distintas herramientas de distribución 
# Predicción del PIB per cápita mediante Modelos de Regresión y Machine Learning

Este proyecto implementa y evalúa diversos modelos de regresión econométricos y algoritmos de Machine Learning con el objetivo de predecir el **PIB per cápita** a nivel global. Para ello, se utilizan indicadores macroeconómicos clave extraídos directamente de la base de datos de los *Indicadores de Desarrollo Mundial* (WDI) del Banco Mundial durante el período 2010-2019.

---

## 🚀 Estructura del Proyecto

El análisis se divide de manera sistemática en las siguientes etapas fundamentales:

1. **Extracción y Limpieza de Datos:** Conexión automatizada a la API del Banco Mundial empleando `wbgapi`. Filtrado riguroso a través de códigos geopolíticos oficiales (IBAN) para aislar únicamente países soberanos y eliminar agregados regionales. Tratamiento de valores nulos mediante remoción estricta para asegurar la pureza del dataset.
2. **Análisis Exploratorio de Datos (EDA):** Generación de matrices térmicas para evaluar las relaciones lineales y prevenir problemas de **multicolinealidad**. 
3. **Ingeniería de Características:** Exclusión de variables redundantes con coeficientes de correlación superiores al 60% (ej. exclusión estratégica de la variable `Credito_Privado`).
4. **Validación Cruzada y División de Muestras:** Segmentación aleatoria de los datos en conjuntos de Entrenamiento (*Train* - 80%) y Prueba (*Test* - 20%) para mitigar riesgos de sobreajuste.
5. **Modelamiento Predictivo:** Entrenamiento comparativo utilizando algoritmos lineales y no lineales:
   * Regresión Lineal por Mínimos Cuadrados Ordinarios (MCO) - *Baseline*
   * Regresión Regularizada **Ridge** (L2)
   * Regresión Regularizada **Lasso** (L1 - Selección de Atributos)
   * Árboles de Decisión para Regresión (Estructuras No Lineales)

---

## 📊 Métricas de Evaluación Utilizadas

Para auditar y validar el poder de generalización de cada algoritmo frente a nuevos entornos macroeconómicos, se miden los siguientes indicadores en las particiones de entrenamiento y prueba:

* **Coeficiente de Determinación ($R^2$):** Proporción de la varianza del PIB per cápita explicada por el entorno macroeconómico.
* **Error Absoluto Medio (MAE):** Desviación promedio, cuantificada en dólares, de las predicciones del modelo frente al valor real.
* **Raíz del Error Cuadrático Medio (RMSE):** Medidor de error que penaliza con mayor severidad las desviaciones extremas provocadas por países con comportamientos económicos atípicos (*outliers*).

---

## 🛠️ Tecnologías y Librerías Utilizadas

El entorno de desarrollo está construido sobre **Python** en entornos Jupyter Notebook / Google Colab haciendo uso de los siguientes paquetes esenciales:

* **`wbgapi`**: Interfaz de acceso para la recolección masiva de datos económicos del Banco Mundial.
* **`pandas` & `numpy`**: Manipulación de estructuras de datos bidimensionales y cálculo numérico.
* **`scikit-learn`**: Pipeline completo de Machine Learning (módulos de preprocesamiento, partición de muestras, regularización y modelos de árboles).
* **`matplotlib` & `seaborn`**: Visualización de mapas de calor, matrices de correlación y gráficos de dispersión.

---

## 📈 Conclusiones Principales

* **Mitigación del Sesgo:** El filtrado mediante la base de datos IBAN y el tratamiento manual de la multicolinealidad permitieron generar modelos robustos y evitar falsas interpretaciones en los coeficientes.
* **Desempeño del Algoritmo:** *(Aquí puedes añadir una breve frase indicando cuál fue tu mejor modelo, por ejemplo: El algoritmo de Árboles de Decisión demostró una mayor flexibilidad para capturar el comportamiento no lineal de las economías emergentes).*

---
*Desarrollado como parte del programa de Ciencia de Datos para la Economía - [Tu Nombre / Universidad / Institución]*
