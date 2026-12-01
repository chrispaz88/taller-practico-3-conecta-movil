# Taller Práctico 3 — Conecta Móvil

Machine Learning No Supervisado y Análisis Multivariante (UIDE).
Recomendación priorizada entre tres iniciativas (SIM-box, churn temprano con autoencoder, influencers con node2vec), con un prototipo funcional como evidencia.

## Contenido

| Archivo | Descripción |
|---|---|
| `taller_en_clase.ipynb` | Notebook principal: exploración, particiones sin fuga, autoencoder (`MLPRegressor` 6→3→6, tanh) vs PCA, umbral en el percentil 95 de calibración, evaluación de alertas, complemento de grafos (NetworkX) y diseño de validación. |
| `Presentacion_TP3_ConectaMovil.pptx` | Diapositivas del video grupal (guion en las notas del orador). |
| `Guion_video.md` | Guion del video por integrante. |
| `comportamiento_lineas.csv` | 600 líneas sintéticas, seis variables de consumo (300 entrenamiento / 100 calibración / 200 prueba). |
| `conexiones_lineas.csv` | Grafo sintético independiente: 10 líneas, 15 conexiones. |
| `figuras/`, `grafo_lineas.png`, `resultado_centralidades.csv` | Figuras y tablas exportadas del notebook. |
| `taller_en_clase_respaldo_original.ipynb` | Versión inicial del notebook trabajada en clase. |

## Resultados principales (conjunto de prueba)

| | Autoencoder | PCA |
|---|---|---|
| Umbral (p95 calibración) | 0,324 | 0,222 |
| Alertas | 30 | 35 |
| Aciertos / falsas alertas / omitidos | 20 / 10 / 0 | 20 / 15 / 0 |
| Precisión | 66,7 % | 57,1 % |

PCA reconstruye mejor (ECM 0,079 vs 0,143), pero genera más falsas alertas: menor error de reconstrucción no implica mejor detección.

## Cómo ejecutar

```bash
pip install pandas numpy matplotlib scikit-learn networkx jupyter
jupyter notebook taller_en_clase.ipynb
```

Los datos son sintéticos y de elaboración didáctica; los resultados no describen clientes reales.

**Integrantes:** Lesly Amagua · Mayra Sánchez · Christian Pazmiño
