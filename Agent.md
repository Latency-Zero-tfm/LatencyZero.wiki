![](https://github.com/Latency-Zero-tfm/LatencyZero/blob/main/img/LatencyZero.png?raw=true)

# 🤖 Agente de IA

El componente central de inteligencia de **LatencyZero** está impulsado por un agente de IA que combina múltiples tecnologías para ofrecer una asistencia altamente contextualizada y precisa. El siguiente esquema ilustra su proceso en segundo plano:


![Agente de IA](https://github.com/Latency-Zero-tfm/LatencyZero/blob/main/img/agent2.png?raw=true)
![Agente de IA](https://github.com/Latency-Zero-tfm/LatencyZero/blob/main/img/agent.png?raw=true)


### Explicación Paso a Paso del Flujo del Agente:

![Agente de IA](https://github.com/Latency-Zero-tfm/LatencyZero/raw/main/img/agente.png)

1. **HardVision AI:** Cuando un usuario proporciona una imagen (o si se invoca desde la interfaz), este módulo actúa como el analizador visual inicial, identificando el componente y extrayendo metadatos esenciales y de texto, sirviendo como punto de entrada de información rica y estructurada.

2. **Base de Conocimientos (Embeddings BAAI/bge-m3):** El input textual o el resultante de HardVision AI se cruza con nuestra inmensa base de conocimientos. Para esto, utilizamos el modelo de embeddings `BAAI/bge-m3` que permite transformar el texto en vectores y realizar búsquedas de similitud precisas en Zilliz Cloud (Milvus) a través de una arquitectura RAG (*Retrieval-Augmented Generation*).

3. **Historial y Contexto (Python + PostgreSQL):** El proceso no solo evalúa el momento presente, sino que también recupera el historial de la conversación y las preferencias almacenadas, gestionado y estructurado a través de lógica en Python y una base de datos relacional robusta en PostgreSQL, asegurando una interacción continua y coherente.

4. **System Prompt (Módulo de Comportamiento):** Se inyecta un set de reglas precisas y de contexto adicional (*System Prompt*) configurado en `system_prompt.md`, que establece el tono, las fronteras éticas, y el formato que el agente debe respetar al responder.

5. **Generación (llama-3.3-70b-versatile de Meta):** Finalmente, toda esta amalgama de información estructurada, contexto histórico, reglas del sistema y contexto recuperado vectorialmente es enviada al potente LLM `Llama-3.3-70b-versatile` de Meta (usando la API de Groq), responsable de generar la respuesta inteligente final, humana y altamente precisa que recibe el usuario.

## 🎬 Demo

https://github.com/user-attachments/assets/e92a8d7d-96f6-4a36-8f85-92c50158ee90