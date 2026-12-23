# Análisis de Sentimientos en Reseñas Bancarias con Weka (PLN)

Proyecto académico de Procesamiento de Lenguaje Natural (PLN) enfocado en la clasificación automática de la polaridad (`positiva` / `negativa`) de reseñas del sector bancario en español utilizando **Weka Explorer**.

## 🎯 Objetivo

Entrenar y evaluar un modelo de clasificación de texto (`NaiveBayes`) aplicando vectorización TF-IDF sobre reseñas bancarias cortas, exportando el modelo entrenado y los artefactos de evaluación para su reproducibilidad.

## 📂 Estructura del repositorio

```text
pln-resenas-weka/
├── README.md
├── data/
│   ├── resenas_banco_36.arff          # Dataset original (texto crudo + polaridad)
│   └── resenas_banco_36_tfidf.arff    # Matriz vectorizada (desde Preprocess -> Save...)
├── models/
│   └── naivebayes_resenas.model       # Modelo entrenado exportado (Result list -> Save model)
├── results/
│   └── salida_naivebayes.txt          # Reporte completo de Classifier output
└── images/
    ├── preprocess_tfidf.png           # Captura de Preprocess tras StringToWordVector
    └── classify_resultados.png        # Captura de Classify con métricas y matriz
```

## 📊 Dataset

- **Archivo original:** `data/resenas_banco_36.arff`
- **Instancias totales:** 37 reseñas (`18` positivas y `19` negativas)
- **Atributos iniciales:**
  - `texto` (`string`): reseña en español.
  - `polaridad` (`{positiva, negativa}`): clase nominal objetivo.

## ⚙️ Preprocesamiento (Weka Preprocess)

Se aplicó el filtro `weka.filters.unsupervised.attribute.StringToWordVector` sobre el atributo `texto` con los siguientes parámetros:

- `attributeIndices`: `first`
- `lowerCaseTokens`: `True`
- `TFTransform`: `True`
- `IDFTransform`: `True`
- `outputWordCounts`: `True`
- `wordsToKeep`: `1000`
- `minTermFreq`: `1`
- `periodicPruning`: `-1.0`

El resultado se exportó en `data/resenas_banco_36_tfidf.arff`, obteniendo **154 atributos** (153 términos numéricos + clase nominal `polaridad`).

## 📈 Evaluación y resultados

- **Algoritmo:** `weka.classifiers.bayes.NaiveBayes`
- **Clase:** `(Nom) polaridad`
- **Método de evaluación:** `Percentage split` (**70 %** entrenamiento / **30 %** prueba -> 11 instancias evaluadas)

| Métrica | Valor |
| :--- | :--- |
| **Correctly Classified Instances** | 7 / 11 (63.64 %) |
| **Incorrectly Classified Instances** | 4 / 11 (36.36 %) |
| **Kappa statistic** | 0.2903 |
| **Weighted Avg. Precision** | 0.691 |
| **Weighted Avg. Recall** | 0.636 |
| **Weighted Avg. F-Measure** | 0.642 |

### Matriz de confusión

| Clase real \ Predicción | `a = positiva` | `b = negativa` |
| :--- | :---: | :---: |
| **`a = positiva`** | 3 | 1 |
| **`b = negativa`** | 3 | 4 |

## 🚀 Cómo reproducir el proyecto

1. Descarga e instala [Weka](https://waikato.github.io/weka-wiki/downloading_weka/) (rama estable 3.8).
2. Abre **Weka Explorer** → pestaña **Preprocess** → **Open file...** y carga `data/resenas_banco_36.arff`.
3. Aplica `StringToWordVector` con los parámetros indicados arriba y verifica que la clase seleccionada sea `polaridad (Nom)`.
4. Ve a la pestaña **Classify**, selecciona `bayes` → `NaiveBayes`, elige **Percentage split (`70`)** y pulsa **Start**.

### Cargar el modelo ya entrenado

1. En **Weka Explorer** → pestaña **Classify**, haz clic derecho dentro de **Result list** y elige **Load model**.
2. Selecciona `models/naivebayes_resenas.model`.
3. En **Test options**, marca **Supplied test set** → **Set...** y carga un `.arff` compatible para evaluar nuevas reseñas con **Re-evaluate model on current test set**.

## 📝 Notas

- El archivo `.model` de Weka es un objeto Java serializado equivalente en propósito a un `.pkl` o `.joblib` de `scikit-learn`.
- Si se desea guardar el preprocesamiento y el clasificador juntos en un solo archivo, se recomienda usar `FilteredClassifier` en Weka.