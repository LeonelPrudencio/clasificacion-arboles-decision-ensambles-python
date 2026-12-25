# Clasificación mediante árboles de decisión y métodos de ensamble

## Descripción

Este proyecto desarrolla un problema de clasificación binaria mediante técnicas de aprendizaje automático basadas en árboles de decisión y métodos de ensamble (*ensemble learning*).

Se utiliza un conjunto de datos sintético generado mediante la función `make_classification` de Scikit-learn. A partir de este conjunto se implementan diferentes modelos de clasificación, se evalúa su desempeño predictivo y se analiza la importancia de las variables utilizadas en el proceso de aprendizaje.

El trabajo permite estudiar el efecto de la regularización de árboles individuales y comparar su comportamiento frente a técnicas de ensamble como Bagging, Pasting, Random Forest y Gradient Boosting.

## Objetivos

- Generar un conjunto de datos sintético para un problema de clasificación binaria.
- Realizar un análisis exploratorio de las variables predictoras y la variable objetivo.
- Implementar y evaluar diferentes configuraciones de árboles de decisión.
- Aplicar métodos de ensamble para mejorar el desempeño predictivo.
- Analizar la importancia de las variables en los modelos.
- Comparar los resultados mediante métricas de clasificación.

## Metodología

### 1. Generación del conjunto de datos

Se utiliza `make_classification` de Scikit-learn para generar un conjunto de datos sintético compuesto por:

- 230 observaciones.
- 16 variables predictoras.
- Una variable objetivo binaria.

### 2. Análisis exploratorio

Se examinan las características del conjunto de datos mediante:

- Estadísticos descriptivos.
- Distribución de la variable objetivo.
- Histogramas de las variables predictoras.
- Diagramas de caja.
- Matriz de correlación.

### 3. División del conjunto de datos

Se separan las variables predictoras de la variable objetivo y se construyen dos subconjuntos:

- Entrenamiento: 200 observaciones.
- Validación: 30 observaciones.

### 4. Modelos de árboles de decisión

Se implementan tres configuraciones:

- Árbol de decisión con parámetros por defecto.
- Árbol con profundidad máxima igual a 3.
- Árbol con un mínimo de 5 observaciones por nodo hoja.

Se analiza el efecto de las restricciones sobre la complejidad del árbol y su capacidad de clasificación.

### 5. Métodos de ensamble

Se implementan cuatro técnicas:

- **Bagging:** combinación de árboles entrenados sobre muestras generadas mediante bootstrap.
- **Pasting:** combinación de árboles entrenados con muestras seleccionadas sin reemplazamiento.
- **Random Forest:** conjunto de árboles con selección aleatoria de variables y observaciones.
- **Gradient Boosting:** construcción secuencial de modelos que buscan corregir los errores de los modelos anteriores.

### 6. Importancia de variables

Se estudia la importancia asignada a las variables predictoras por cada modelo. Se incluyen representaciones gráficas individuales y una matriz de calor para facilitar la comparación entre técnicas.

## Resultados principales

Los modelos se comparan mediante la exactitud (*accuracy*) obtenida en el conjunto de validación.

| Modelo | Exactitud |
|---|---:|
| Árbol por defecto | 63.33 % |
| Árbol con profundidad máxima de 3 | 46.67 % |
| Árbol con mínimo de 5 observaciones por hoja | 70.00 % |
| Bagging | 56.67 % |
| Pasting | 63.33 % |
| Random Forest | 43.33 % |
| Gradient Boosting | 63.33 % |

El árbol de decisión con `min_samples_leaf = 5` obtuvo la mayor exactitud entre los modelos evaluados.

Los resultados muestran que la regulación de la complejidad de un árbol puede mejorar su capacidad predictiva. Asimismo, permiten observar que los métodos de ensamble no necesariamente superan a un modelo individual en todas las configuraciones y conjuntos de datos.

## Tecnologías utilizadas

- Python 3.
- NumPy.
- Pandas.
- Matplotlib.
- Seaborn.
- Scikit-learn.
- Jupyter Notebook.

## Estructura del proyecto

```text
clasificacion-arboles-decision-ensambles-python/
├── README.md
├── LICENSE
├── notebooks/
│   └── laboratorio_clasificacion_ensambles.ipynb
└── docs/
    └── resultados_clasificacion_arboles_ensambles.pdf
```

## Instalación y ejecución

Instalar las dependencias:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

Iniciar Jupyter Notebook:

```bash
jupyter notebook
```

Abrir `notebooks/laboratorio_clasificacion_ensambles.ipynb` y ejecutar las celdas en orden.

## Autor

Leonel Antonio Prudencio Castro

## Licencia

Este proyecto se distribuye bajo la licencia MIT.
