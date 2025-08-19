# Clasificación de ataques en redes con Machine Learning (KDD-CUP-99 reducido)

## Descripción
Este proyecto aplica técnicas de aprendizaje automático para la detección de intrusiones en redes informáticas utilizando el dataset **KDD-CUP-99 reducido**.  
El objetivo es entrenar y comparar distintos modelos de clasificación para identificar conexiones de red como **normales** o pertenecientes a diferentes tipos de ataques.

El trabajo incluye: análisis exploratorio de datos, selección de características, entrenamiento con varios algoritmos, búsqueda de hiperparámetros y evaluación final del modelo seleccionado.

---

## Dataset
- Fuente: [KDD-CUP-99 Data](http://kdd.ics.uci.edu/databases/kddcup99/kddcup99.html)  
- Conjunto reducido (10% del original).  
- 41 características numéricas y categóricas que describen conexiones de red.  
- Etiquetas consideradas en este proyecto:  
  - `normal`  
  - `neptune` (ataque de denegación de servicio, DoS)  
  - `smurf` (ataque de denegación de servicio, DoS)  
  - `rare_attacks` (agrupación de ataques poco frecuentes como `back`, `teardrop`, `satan`, `ipsweep`, `portsweep`, `nmap`, `warezclient`, `buffer_overflow`, `rootkit`, entre otros)  

Este dataset se caracteriza por un **fuerte desbalance de clases**, ya que la gran mayoría de las observaciones corresponden a ataques `neptune` y `smurf`, mientras que los ataques más raros aparecen en muy pocas ocasiones.

---

## Flujo de trabajo
1. **Exploración y preprocesamiento**  
   - Limpieza de datos.  
   - Codificación de variables categóricas.  
   - Normalización de variables numéricas.  

2. **Selección de características**  
   - Eliminación de variables con baja varianza.  
   - Evaluación de importancia de variables con Random Forest.  

3. **Entrenamiento de modelos**  
   Se entrenaron los siguientes algoritmos:  
   - Logistic Regression  
   - KNN  
   - SVM  
   - Random Forest  
   - XGBoost  
   - HistGradientBoosting  
   - LightGBM  

   La búsqueda de hiperparámetros se realizó mediante **GridSearchCV**.

4. **Evaluación**  
   - Accuracy.  
   - F1 Macro (métrica principal por el desbalance).  
   - Reporte de clasificación por clase.  
   - Matriz de confusión.  

5. **Exportación**  
   - El mejor modelo se guardó en `mejor_modelo.pkl`.

---

## Resultados

### Distribución de clases
![Distribución de clases](results/distribucion_clases.png)

### Comparativa de modelos

| Modelo               | Mejor F1 Macro | Mejores Parámetros |
|----------------------|----------------|--------------------|
| LightGBM             | 0.9952         | {'learning_rate': 0.1, 'max_depth': 10, 'n_estimators': 100} |
| Random Forest        | 0.9945         | {'max_depth': None, 'min_samples_split': 2, 'n_estimators': 100} |
| HistGradientBoosting | 0.9945         | {'learning_rate': 0.1, 'max_depth': None, 'max_iter': 100} |
| XGBoost              | 0.9935         | {'learning_rate': 0.1, 'max_depth': 5, 'n_estimators': 200} |
| KNN                  | 0.9776         | {'knn__n_neighbors': 3, 'knn__weights': 'distance'} |
| SVM                  | 0.9740         | {'svm__C': 10, 'svm__gamma': 'scale', 'svm__kernel': 'rbf'} |
| Logistic Regression  | 0.9154         | {'logreg__C': 1, 'logreg__penalty': 'l2', 'logreg__solver': 'lbfgs'} |

La tabla completa también está disponible en:  
- [resumen_modelos.csv](results/resumen_modelos.csv)  
- [resumen_modelos.html](results/resumen_modelos.html)  

### Matriz de confusión
![Matriz de confusión](results/matriz_confusion.png)


