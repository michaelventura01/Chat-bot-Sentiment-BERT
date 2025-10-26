### **Título: Sentiment analysis classification system using hybrid BERT models**
#### **Autor: Amira Samy Talaat et al.**
#### **Revista: Journal of Big Data (Vol. 10, Artículo n.º 110, 2023)**

#### **Enlace:** https://journalofbigdata.springeropen.com/articles/10.1186/s40537-023-00781-w

https://huggingface.co/verneylmavt/bert-base-uncased_sentiment-analysis

### **Resumen:** El estudio propone diversos modelos híbridos basados en BERT combinados con capas de BiLSTM y BiGRU para realizar clasificación de sentimiento en comentarios de redes sociales, comparando rendimiento frente a modelos clásicos.



### **Objetivo del estudio**

El estudio busca mejorar la precisión del análisis de sentimiento (positivo, negativo, neutral) en textos de redes sociales mediante modelos híbridos que combinan versiones pre‑entrenadas de BERT con capas adicionales de redes recurrentes (específicamente BiLSTM y BiGRU).


#### **Metodología**

Se utilizan tres conjuntos de datos públicos de tweets con etiquetas de sentimiento (positivo/negativo/neutral).

Se comparan las siguientes técnicas:

* Modelos clásicos de aprendizaje automático (árboles de decisión, SVM, Naive Bayes, regresión logística, etc.).


* Modelos basados en BERT pre‑entrenado (dos variantes: uno tipo “BERT base” / RoBERTa, otro “DistilBERT” más liviano).


* Modelos híbridos donde al BERT/DistilBERT se le añaden capas de BiGRU/BiLSTM (por ejemplo: BERT → BiGRU → BiLSTM → BiGRU).

* Se prueba el impacto de incluir o eliminar emojis en el pre‑procesamiento del texto para ver si estos símbolos afectan la clasificación.

* Preprocesamiento: normalización de texto, eliminación de hashtags, URLs, números, puntuación, opcionalmente emojis. Tokenización para BERT.

* **Configuración de entrenamiento:** optimizador AdamW, tasa de aprendizaje de 5e‑5, batch size 16, epochs 10, división de datos 80% entrenamiento / 10% validación / 10% prueba.
SpringerOpen

#### **Resultados**

Los modelos híbridos (BERT + BiGRU/BiLSTM) superan en precisión a los modelos clásicos.

En particular, las mejores combinaciones fueron:

* **Para conjuntos grandes:** RoBERTa con capas BiGRU (3 capas “3G”) obtuvo ~91.72% en el dataset más pequeño.

* DistilBERT con configuración GLG (BiGRU → BiLSTM → BiGRU) obtuvo mejoras de precisión respecto a DistilBERT sin capas extra: hasta +1.84% en el dataset “Apple”.

* La presencia o ausencia de emojis sí afectó la precisión: eliminar emojis hizo caer el rendimiento en algunos casos.

* GRU (gated recurrent units) demostraron mejor eficiencia computacional que LSTM en este contexto, sin pérdida de precisión clara.

#### **Conclusiones**

* El enfoque híbrido de BERT + BiGRU/BiLSTM es una vía prometedora para mejorar la clasificación de sentimientos en texto corto de redes sociales.

* Los modelos más ligeros (como DistilBERT) con capas adicionales pueden acercarse al rendimiento de modelos más grandes (RoBERTa) con menor coste computacional.

* La eliminación de emojis no siempre es benéfica: en ciertos datasets, los emojis constituyen señales que ayudan a la clasificación.

* Para futuras líneas de trabajo, la autora sugiere combinar estos modelos con algoritmos clásicos de clasificación de texto y explorar nuevas técnicas de extracción y selección de características.
