# Guion del video — Taller Práctico 3

**Dirigido a:** gerente de Datos de Conecta Móvil · **Duración estimada:** 530 palabras ≈ 3.2–3.5 min (límite flexible 3:45)

| Integrante | Diapositivas | Palabras | Tiempo aprox. |
|---|---|---|---|
| Lesly Amagua | 1–3 | 166 | ≈ 64 s |
| Mayra Sánchez | 4–6 | 196 | ≈ 76 s |
| Christian Pazmiño | 7–9 | 168 | ≈ 65 s |

Preguntas del enunciado: **P1** diapositiva 3 · **P2** diapositivas 4–5 · **P3** diapositiva 7 · **P4** diapositiva 8.

## Lesly Amagua

**Diapositiva 1 · Portada**

> Buenos días. Este trimestre hay un solo cupo en el roadmap de datos y tres iniciativas que compiten por él. Explicaremos cuál recomendamos, con qué técnicas, cómo validarla y qué hacer con las otras dos.

**Diapositiva 2 · Tres iniciativas**

> La primera, del departamento de Prevención de Fraude, busca detectar SIM-box: equipos que desvían llamadas internacionales para evadir tarifas. Es la más urgente, pero no tiene casos confirmados, y un error desactivaría líneas legítimas. La segunda, del área de Experiencia del Cliente, busca anticipar cancelaciones. La tercera, del área Comercial, busca clientes influyentes con node2vec, sobre una red de 2,8 millones de líneas y sin forma de confirmar quién influye realmente.

**Diapositiva 3 · P1 · Recomendación**

> Recomendamos desarrollar primero la detección temprana de cancelaciones con un autoencoder. No es la más urgente, pero es la única que podemos validar este trimestre: existen cancelaciones reales y un modelo supervisado para comparar. Además, el prototipo ya funciona, y una falsa alerta solo cuesta una llamada de retención. No reemplaza al modelo actual de Experiencia del Cliente: lo complementa.

## Mayra Sánchez

**Diapositiva 4 · P2 · Técnicas y variables**

> Combinamos cuatro técnicas. Primero, estandarizamos las variables usando solo los datos de entrenamiento, para no filtrar información de prueba. Segundo, un autoencoder: una red que comprime seis variables en tres neuronas y luego las reconstruye; si una línea se reconstruye mal, su comportamiento es inusual. Tercero, PCA como línea base. Y cuarto, un umbral en el percentil 95 del error de calibración, fijado antes de ver las etiquetas. Las variables son minutos, gigas y mensajes, de día y de noche.

**Diapositiva 5 · Evidencia**

> Este gráfico sale de nuestro notebook. En el conjunto de prueba, de 200 líneas, los puntos rojos son los 20 cambios simulados, y todos quedan por encima del umbral; PCA también los detectó. La diferencia está en las falsas alertas: PCA marcó 15 líneas normales y el autoencoder solo 10. Es decir, PCA reconstruye mejor, pero detecta peor. Y aunque calibramos para alertar al 5 por ciento, en prueba se alertó al 15: esa tasa debe vigilarse.

**Diapositiva 6 · Grafo**

> En un grafo aparte de diez líneas, L04 tiene más conexiones, pero L05 es el puente entre dos grupos. Estar bien ubicado en la red no es lo mismo que consumir de forma anómala, ni demuestra influencia o fraude.

## Christian Pazmiño

**Diapositiva 7 · P3 · Validación**

> Antes de producción, lo validaríamos con datos reales. La alerta se emitiría al cierre de cada mes, solo con información hasta esa fecha, con al menos 15 días de anticipación, y observaríamos 90 días si la línea cancela. Frente al modelo supervisado actual, sus alertas deben terminar en más cancelaciones, llegar antes y encontrar clientes nuevos; si no, es ruido. Las otras dos iniciativas no pueden pasar esta prueba hoy porque no tienen casos etiquetados.

**Diapositiva 8 · P4 · Áreas pospuestas**

> A las áreas pospuestas les diríamos que su proyecto no se descarta, se prepara. Al departamento de Prevención de Fraude, revisar manualmente líneas con muchas llamadas entrantes cortas y casi ninguna saliente, para confirmar casos; lo adelantaríamos si la pérdida sigue creciendo o si reúne unos 30 casos confirmados. Al área Comercial, registrar referidos en su próxima campaña; si los clientes más conectados refieren más que un grupo de control, adelantaríamos node2vec.

**Diapositiva 9 · Cierre**

> En resumen, el flujo técnico funciona; falta probar que anticipe cancelaciones reales, y esa evidencia es la que construiríamos este trimestre.

## Consejos de grabación

- Cada integrante debe aparecer en cámara o con voz durante sus diapositivas (la calificación es individual).
- Ensayen con cronómetro. Si pasan de 3:40, acorten primero la diapositiva 6 (grafo) a una sola frase.
- Las cifras salen del notebook: 20/20 aciertos, 10 frente a 15 falsas alertas, 67 % de precisión y 15 % de alertas frente al 5 % de calibración.
- Pronunciación: «SIM-box» (sim-box), «node2vec» (nod-tu-vec), «StandardScaler» (estándar escáler).
