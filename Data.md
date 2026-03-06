![](https://github.com/Latency-Zero-tfm/LatencyZero/blob/main/img/LatencyZero.png?raw=true)

# 🗃️ Data del Proyecto

Los datos utilizados para entrenar los modelos se obtuvieron mediante técnicas de **web scraping** y fueron posteriormente recopilados y procesados para su análisis y preparación en este proyecto.

Las fuentes primarias de información se basan en los portales líderes en componentes de PC a nivel global, lo que nos ha garantizado la creación de un dataset (conjunto de datos) veraz, representativo y de alta calidad para el entrenamiento óptimo de los modelos.

**Fuentes clave del dataset:**
- [PCComponentes](https://www.pccomponentes.com)  
- [TechPowerUp](https://www.techpowerup.com)  
- [PCPartPicker](https://pcpartpicker.com)
- [Pangoly](https://pangoly.com)
- [Steam](https://store.steampowered.com)

Estos portales proporcionan información detallada sobre marcas, modelos y especificaciones técnicas, lo que permitió construir un dataset representativo y de calidad para el entrenamiento del modelo.

![dataset](https://github.com/Latency-Zero-tfm/LatencyZero/blob/main/img/dataset_components_03.png?raw=true)

Como información complementaria vital, hemos extraído y procesado automáticamente los **requisitos de hardware mínimos y recomendados de videojuegos** a través de la API y páginas de Steam en español. Gracias a este trabajo, el agente IA posee un contexto actualizado para asesorar a los usuarios que preguntan: *"¿Es mi ordenador compatible con el juego X?"*.

Para mas información sobre estos procesos de extracción, limpieza y transformación de datos, así como para conocer la estructura detallada del dataset, consulta el archivo [Notebooks](Notebooks#Documentación-de-los-cuadernos-Jupyter)

## 📂 Estructura del Directorio de Datos

A continuación, se detalla el árbol de carpetas del proyecto, indicando cómo fluye la información desde su estado virgen hasta su formato final procesado:

```text
data/
├── README.md
├── images/               # Recursos gráficos (imágenes) escrapeados para entrenamiento visual.
├── raw/                  # Datos originales en crudo obtenidos directamente mediante scraping web.
│   ├── ai_db_vectorial/      # Archivos JSONL preparados para inyección vectorial de la IA (RAG).
│   ├── pangoly/              # Datos en bruto extraídos de Pangoly.
│   ├── pccomponentes/        # Datos extraídos (CSV y JSON) de PCComponentes.
│   ├── pcpartpicker/         # Bases de datos completas de PCPartPicker divididas por categoría.
│   ├── steam/                # Estadísticas y encuestas de hardware sacadas de Steam y requirimientos.
│   └── techpowerup/          # Información en crudo de CPUs (arquitecturas, frecuencias, TDP, etc).
│
└── processed/            # Datos limpios, normalizados y estructurados listos para ML.
    ├── components_01.csv
    ├── components_01.json
    ├── components_02.csv
    ├── components_03.csv
    └── components_04.csv
```

### Explicación del Flujo de Datos (Data Pipeline)

1. **`raw/` (Datos en bruto):** Aquí se almacenan los volcados directos de los scripts de web scraping. Contienen ruido, inconsistencias y formatos mixtos (CSV, JSON, JSONL). Sirven como la "verdad absoluta" desde la cual partimos.

2. **`processed/` (Datos limpios):** Los notebooks de Python procesan los archivos en `raw/`, limpiando valores nulos, estandarizando unidades métricas (por ejemplo, asegurando que toda la memoria RAM esté en GB o MHz) y uniendo bases de datos dispares para crear los ficheros consolidados (`components_xx.csv`). Estos archivos son los que se utilizan directamente en el entrenamiento del agente y de las redes neuronales.

3. **`images/` (Recursos gráficos):** En paralelo a los metadatos textuales, nuestros scripts descargan fotografías de alta resolución de las partes, las cuales son procesadas posteriormente para la red neuronal convolucional del proyecto (`HardVisionAI`).
