![](https://github.com/Latency-Zero-tfm/LatencyZero/blob/main/img/LatencyZero.png?raw=true)

# 🧠 Modelos

Resumen de los modelos entrenados por nosotros y utilizados en el proyecto.

## 📷 Components PC Model

`components_pc_model.keras`

La arquitectura del modelo se basa en una **Red Neuronal Convolucional (CNN)** construida con **Keras**, que incluye múltiples capas de convolución, normalización, pooling y capas densas, finalizando con una capa **softmax** para clasificación multiclase. 

| 🧩 Layer (type)                           | Output Shape         | Param # |
| ----------------------------------------- | -------------------- | ------- |
| 🟦 **conv2d_20 (Conv2D)**                 | (None, 230, 230, 16) | 160     |
| 🟪 **batch_normalization_10 (BatchNorm)** | (None, 230, 230, 16) | 64      |
| 🟩 **max_pooling2d_25 (MaxPooling2D)**    | (None, 115, 115, 16) | 0       |
| 🟦 **conv2d_21 (Conv2D)**                 | (None, 115, 115, 32) | 4,640   |
| 🟪 **batch_normalization_11 (BatchNorm)** | (None, 115, 115, 32) | 128     |
| 🟩 **max_pooling2d_26 (MaxPooling2D)**    | (None, 57, 57, 32)   | 0       |
| 🟦 **conv2d_22 (Conv2D)**                 | (None, 57, 57, 64)   | 18,496  |
| 🟪 **batch_normalization_12 (BatchNorm)** | (None, 57, 57, 64)   | 256     |
| 🟩 **max_pooling2d_27 (MaxPooling2D)**    | (None, 28, 28, 64)   | 0       |
| 🟨 **global_average_pooling2d (GAP)**     | (None, 64)           | 0       |
| 🔴 **dropout_16 (Dropout)**               | (None, 64)           | 0       |
| 🟧 **dense_24 (Dense)**                   | (None, 64)           | 4,160   |
| 🔴 **dropout_17 (Dropout)**               | (None, 64)           | 0       |
| 🟧 **dense_25 (Dense)**                   | (None, 11)           | 715     |

- **📝 Total params:** 28,619 (≈111.79 KB)
- **⚡ Trainable params:** 28,395 (≈110.92 KB)
- **❌ Non-trainable params:** 224 (≈896 B)


### 🏷️ Clasificacion

```python
label_map = {
    0: 'motherboard',
    1: 'gpu',
    2: 'cpu',
    3: 'hard_drive',
    4: 'ram',
    5: 'pc_case',
    6: 'power_supply',
    7: 'liquid_cooling',
    8: 'case_fan',
    9: 'cpu_fan',
    10: 'sound_card'
}
```

### Resultados de rendimiento

![performance_test](https://github.com/Latency-Zero-tfm/LatencyZero/blob/main/img/models/performance_test.png?raw=true)

#### Evolución del Entrenamiento

El modelo se entrenó durante **18 épocas** antes de que el *Early Stopping* detuviera el proceso para evitar el sobreajuste.

* **Punto de inflexión:** Al inicio (Época 1), el modelo apenas tenía una precisión del **35%**. Sin embargo, se observa una mejora drástica en la **Época 9**, coincidiendo con la primera reducción automática de la tasa de aprendizaje (*Learning Rate*).

**Métricas Finales:**
* **Precisión de entrenamiento:** ~82.5%
* **Precisión de validación:** **86.6%**
* **Pérdida (Loss) de validación:** 0.5061


#### Evaluación con Datos de Prueba (Test)

Al evaluar el modelo con el conjunto de datos de prueba (`x_test`), los resultados confirman su solidez:

* **Precisión en Test (Accuracy):** **85.24%**
* **Pérdida en Test:** 0.5073
* **Interpretación:** Una precisión del 85% en un problema de 11 categorías.

#### Análisis de General

* **Eficacia del Optimizador:** El uso de `ReduceLROnPlateau` permitió que, cuando el modelo dejó de mejorar con la tasa de aprendizaje inicial, se realizaran ajustes más finos (bajando de  a  y finalmente a ), lo que permitió "pulir" la precisión en las últimas etapas.

* **Robustez:** El modelo es capaz de manejar la descompensación en el dataset (donde algunas categorías tenían muy pocas imágenes, como las tarjetas de sonido) sin perder eficacia global.
* **Eficiencia:** Al procesar las imágenes en **escala de grises**, el modelo logra estos resultados con una arquitectura eficiente de 3 capas convolucionales, lo que permite predicciones rápidas incluso en hardware no especializado.

## 📄 Modelo OCR

Para este proyecto se utilizó un modelo de **Reconocimiento Óptico de Caracteres (OCR)** aplicado a imágenes de componentes de hardware de PC, con el objetivo de extraer texto visible como etiquetas, marcas y modelos impresos en los dispositivos.

Se empleó **JaidedAI EasyOCR**, una librería basada en deep learning que permite detectar y reconocer texto en múltiples idiomas de forma sencilla.

🔗 Documentación oficial:
[https://github.com/JaidedAI/EasyOCR](https://github.com/JaidedAI/EasyOCR)

```python
import easyocr
```

## 🤖 CLIP de OpenAI

Modelo utilizado:
**OpenAI CLIP** – `openai/clip-vit-base-patch32`

CLIP es un modelo multimodal que comprende imágenes a través de descripciones en lenguaje natural. Permite realizar **zero-shot learning**, es decir, clasificar imágenes sin necesidad de entrenamiento específico previo para cada categoría.

En este proyecto se utilizó para determinar si la imagen enviada por el usuario corresponde realmente a un componente de hardware o no.

🔗 Documentación oficial:

* Paper original: [https://arxiv.org/abs/2103.00020](https://arxiv.org/abs/2103.00020)
* Repositorio oficial: [https://github.com/openai/CLIP](https://github.com/openai/CLIP)
* Modelo en Hugging Face: [https://huggingface.co/openai/clip-vit-base-patch32](https://huggingface.co/openai/clip-vit-base-patch32)

## 💬 Modelo de Análisis de Sentimiento

Modelo utilizado:
**DistilBERT Multilingual Sentiment Student** – `lxyuan/distilbert-base-multilingual-cased-sentiments-student`

Este modelo está basado en **DistilBERT**, una versión optimizada y más ligera de **BERT**, diseñada para realizar tareas de **procesamiento de lenguaje natural (NLP)** de forma eficiente.

El modelo ha sido entrenado para **clasificación de sentimiento multilingüe**, permitiendo analizar textos en múltiples idiomas y determinar si su contenido expresa una opinión **positiva, neutral o negativa**.

En el contexto del proyecto, este modelo puede utilizarse para interpretar **opiniones de usuarios, comentarios o descripciones**, proporcionando al sistema una comprensión básica del tono o la intención del texto.

### Características principales

* Basado en **DistilBERT**, una arquitectura Transformer eficiente.
* Soporte para **múltiples idiomas**.
* Clasificación de sentimiento en **3 categorías**:

  * Positive
  * Neutral
  * Negative
* Optimizado para **inferencias rápidas** en aplicaciones reales.

🔗 Documentación y modelo:

* Modelo en Hugging Face:
  [https://huggingface.co/lxyuan/distilbert-base-multilingual-cased-sentiments-student](https://huggingface.co/lxyuan/distilbert-base-multilingual-cased-sentiments-student)

## 🧠 Modelo de Embeddings

Modelo utilizado:
**BAAI BGE-M3** – `BAAI/bge-m3`

BGE-M3 es un modelo avanzado de **embeddings multilingües** desarrollado por el **Beijing Academy of Artificial Intelligence (BAAI)**. Está diseñado para transformar texto en **vectores numéricos de alta dimensión**, permitiendo realizar búsquedas semánticas eficientes mediante similitud vectorial.

En este proyecto, el modelo se utiliza para convertir el texto generado por el usuario o extraído por **HardVisionAI** en representaciones vectoriales que se almacenan y consultan en una **base de datos vectorial (Zilliz Cloud / Milvus)**.

Esto permite implementar una arquitectura **RAG (*Retrieval-Augmented Generation*)**, donde el sistema recupera información relevante de la base de conocimientos antes de generar la respuesta final.

### Características principales

* **Embeddings multilingües** con alto rendimiento.
* Diseñado para **búsqueda semántica, recuperación de información y RAG**.
* Compatible con **bases de datos vectoriales** como Milvus.
* Capacidad para manejar **consultas largas y documentos extensos**.

🔗 Documentación y modelo:

* Modelo en Hugging Face:
  [https://huggingface.co/BAAI/bge-m3](https://huggingface.co/BAAI/bge-m3)

* Repositorio oficial:
  [https://github.com/FlagOpen/FlagEmbedding](https://github.com/FlagOpen/FlagEmbedding)

