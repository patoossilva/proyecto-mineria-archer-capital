# Archer Capital: selección de préstamos de Lending Club

Proyecto final de Minería de Datos (ITAM). Metodología CRISP-DM.

Archer Capital es un fondo de inversión ficticio con USD 1,000,000 que invierte en préstamos ya aprobados por Lending Club. El objetivo es estimar la probabilidad de incumplimiento de cada préstamo y elegir en cuáles invertir para maximizar el rendimiento.

## Datos

No hay que descargar nada a mano. El notebook 01 descarga la base (375 MB) automáticamente a una carpeta `Proyecto Mineria` en el Google Drive de quien lo corra.

Fuente original: Kaggle, Lending Club Loan Data
https://www.kaggle.com/datasets/wordsforthewise/lending-club

Se usan los préstamos a 36 meses emitidos entre 2013 y 2015 que ya terminaron (Fully Paid o Charged Off): 546,018 préstamos.

## Cómo reproducir

Requisitos: una cuenta de Google y Google Colab.

Abrir los notebooks en Google Colab y correrlos en orden:

1. `01_Obtencion_datos.ipynb`: descarga la base y filtra préstamos a 36 meses de 2013 a 2015
2. `02_Calidad_y_Limpieza.ipynb`: variable objetivo, eliminación de fugas de información y de columnas con muchos faltantes
3. `03_EDA.ipynb`: análisis exploratorio
4. `04_Preparacion.ipynb`: transformaciones, outliers, faltantes, codificación y división train (2013-2014) / test (2015)
5. `05_Modelado.ipynb`: regresión logística, random forest y gradient boosting; selección y evaluación del modelo final
6. `06_Evaluacion.ipynb`: evaluación del modelo, simulación de portafolio y comparación con benchmarks

Cada notebook guarda en Drive los archivos que usa el siguiente (.parquet y .joblib).

## Resultados principales

- Modelo elegido: regresión logística (C = 0.01, 78 variables).
- AUC en prueba (2015): 0.6999, frente a 0.6784 usando solo la tasa de interés de Lending Club.
- Rendimiento acumulado del portafolio en 2015: 11.07% con la estrategia de Archer, frente a 6.77% eligiendo al azar y 3.08% en bonos del Tesoro.

## Archivos

- `Reporte_Final.pdf`: reporte final
- `Presentacion_Archer_Capital.pdf`: presentación ejecutiva
- `Presentacion_Archer_Capital.pdf`: presentación ejecutiva
