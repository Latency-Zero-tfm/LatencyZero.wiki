![](https://github.com/Latency-Zero-tfm/LatencyZero/blob/main/img/LatencyZero.png?raw=true)

# 🌐 LatencyZero Server

Backend desarrollado en **FastAPI** para exponer servicios de Machine Learning, agentes basados en LLM y otras funcionalidades del ecosistema LatencyZero.

https://latencyzero.duckdns.org/docs

El backend esta desplegado en una instancia **EC2 de AWS**, utilizando una **RDS** de **PostgreSQL** como base de datos.

Por lo que solo estara temporalmente disponible para pruebas, ya que el coste de mantener la instancia es elevado. Y debido  a la naturaleza del proyecto, no se puede garantizar su disponibilidad a largo plazo.

Para mas información sobre el despliegue, puedes consultar la sección de [Despliegue](deployment#despliegue).

![Python Version](https://img.shields.io/badge/python-3.12-blue?logo=python&logoColor=white)
![FastAPI Version](https://img.shields.io/badge/fastapi-0.133.0-green?logo=fastapi&logoColor=white)
![PostgreSQL Version](https://img.shields.io/badge/postgresql-17-blue?logo=postgresql&logoColor=white)
![SQLite Version](https://img.shields.io/badge/sqlite-3.44-blue?logo=sqlite&logoColor=white)

## 📊 Base de Datos

El backend utiliza **PostgreSQL** para almacenar datos estructurados relacionados con usuarios, sesiones, tareas, etc. 

Además, se emplea **SQLite** para el servidor en modo local, facilitando el desarrollo y pruebas sin necesidad de configurar una base de datos externa.

![Base de Datos](https://github.com/Latency-Zero-tfm/LatencyZero/blob/main/backend/db/latencyzero_dark.png?raw=true)
