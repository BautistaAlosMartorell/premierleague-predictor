# Predictor de Partidos – Premier League

Modelo de *machine learning* para predecir resultados de partidos de la Premier League a partir de datos históricos.

El proyecto sigue un flujo completo de *data science*, incluyendo análisis exploratorio, selección de variables, entrenamiento y evaluación del modelo.

---

## 📌 Descripción general

Este proyecto aplica técnicas de aprendizaje supervisado sobre datos históricos de fútbol para predecir el resultado de partidos de la Premier League.

El modelo principal utilizado es un **Random Forest Classifier**, elegido por su capacidad para manejar relaciones no lineales y su buen desempeño sin necesidad de un ajuste excesivo.

---

## 🧠 Modelo

- Algoritmo: Random Forest Classifier  
- Librería: scikit-learn  
- Tipo de problema: Clasificación multiclase (resultado del partido)

---

## 📊 Datos

El modelo se entrena utilizando datos históricos de partidos, que incluyen información como:
- resultados previos,
- estadísticas de equipos,
- condición de local o visitante,
- métricas agregadas antes del partido.

---

## 🔍 Análisis Exploratorio (EDA)

Durante el análisis exploratorio se realizaron:
- estudio de distribuciones de variables,
- detección y tratamiento de valores faltantes,
- análisis de correlaciones,
- generación y selección de variables relevantes.

---

## ⚙️ Pipeline de trabajo

1. Carga y limpieza de datos  
2. Análisis exploratorio (EDA)  
3. Selección y transformación de variables  
4. Entrenamiento del modelo Random Forest  
5. Evaluación del modelo  
6. Análisis de resultados  

---

## 📈 Evaluación

El desempeño del modelo se evalúa utilizando métricas como:
- accuracy,
- precision,
- recall,
- matriz de confusión.

Estas métricas permiten analizar tanto el rendimiento general como el comportamiento del modelo en cada clase.

---

## 🛠️ Tecnologías utilizadas

- Python  
- pandas  
- NumPy  
- scikit-learn  
- matplotlib  
- seaborn  

---

## 🎯 Objetivo del proyecto

Explorar la aplicación de *machine learning* en el análisis deportivo, construyendo un modelo reproducible y un pipeline claro orientado a la toma de decisiones basada en datos.

