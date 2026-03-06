![](https://github.com/Latency-Zero-tfm/LatencyZero/blob/main/img/LatencyZero.png?raw=true)

# 👁️‍🗨️ HardVisionAI

**HardVisionAI** es un modelo avanzado de visión artificial que ha sido entrenado y optimizado en nuestro ecosistema para identificar, clasificar y extraer información automáticamente de diversos componentes de ordenador mediante el análisis de imágenes. Es capaz de deducir datos técnicos cruciales como la marca, el modelo y sus especificaciones clave.

Dentro de LatencyZero, HardVisionAI cumple una función dual: por un lado, asiste y alimenta de información técnica al Agente Inteligente, y por otro, ofrece funcionalidades integradas directamente en la interfaz de la aplicación para el análisis de componentes por parte del usuario.

![HardVisionAI](https://github.com/Latency-Zero-tfm/LatencyZero/blob/main/img/hardvisionai-demo.png?raw=true)

Originalmente, el modelo y su correspondiente demostración fueron conceptualizados y desarrollados en un repositorio paralelo de fase temprana. Con el objetivo de facilitar su prueba por parte de cualquier persona, hemos desplegado una versión interactiva mediante **Streamlit**, la cual permite visualizar y entender el potencial de HardVisionAI de forma clara e intuitiva. Es una versión no definitiva, pero que muestra el potencial del modelo y su utilidad para el proyecto.

[![HardVisionAI](https://img.shields.io/badge/HardVisionAI-GitHub-181717?style=flat\&logo=github\&logoColor=white)](https://github.com/Latency-Zero-tfm/HardVisionAI)
[![Streamlit App](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://hardvisionai.streamlit.app/)
![Python Version](https://img.shields.io/badge/python-3.12-blue?logo=python\&logoColor=white)


## 📄 Explicación Paso a Paso del Flujo de HardVisionAI:

![HardVisionAI](https://github.com/Latency-Zero-tfm/LatencyZero/raw/main/img/hardvisionai.png)

Para clasificar componentes desde una imagen, hemos desarrollado una tubería (pipeline) de procesamiento con las siguientes etapas:

1. **Filtro de Relevancia (openai/clip-vit-base-patch32):** El primer paso es determinar: *¿Es esta imagen realmente un componente de hardware?* Para evitar que el sistema procese imágenes irrelevantes (ej. mascotas, comida), el modelo preentrenado CLIP de OpenAI evalúa la imagen y descarta las que no encajen con las categorías predefinidas de componentes o que contengan ruido.

2. **Clasificación (components_pc_model.keras):** Una vez validada, la imagen pasa por nuestro modelo convolucional propio (`components_pc_model.keras`), entrenado para distinguir con precisión entre diferentes categorías de componentes de PC (como Placa Base, GPU, CPU, etc.).

3. **Reconocimiento de Texto (JaidedAI EasyOCR):** En paralelo, la imagen se escanea en busca de texto visible (marcas, modelos, números de serie, capacidades) usando la biblioteca `EasyOCR`.

4. **Resultado (Clasificación + OCR):** El resultado final combina la etiqueta de clasificación principal generada por el modelo Keras, junto con todos los metadatos de texto extraídos por el OCR, devolviendo una estructura rica en datos (*ComponentDTO*) que se puede utilizar tanto en la interfaz del usuario como para dar contexto directo al Agente de IA.

**Para mas información sobre los modelos puede consultar [aquí](Models#Modelos).**

## 🎬 Demo

https://github.com/user-attachments/assets/1684477b-1d1b-43b9-ad1d-9055787b035b