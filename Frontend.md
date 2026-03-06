![](https://github.com/Latency-Zero-tfm/LatencyZero/blob/main/img/LatencyZero.png?raw=true)

# 🖥️ LatencyZero Client

Frontend desarrollado en **Angular** para consumir y presentar servicios de Machine Learning, agentes basados en LLM y otras funcionalidades del ecosistema LatencyZero.

El proyecto esta desplegado en **Vercel**, lo que garantiza una alta disponibilidad y rendimiento. Puedes acceder a la plataforma a través del siguiente enlace: [LatencyZero en Vercel](https://latencyzero.vercel.app/). 

Sin embargo, ten en cuenta que el despliegue del back es temporal, por lo que algunas funcionalidades podrían no estar disponibles en el futuro.

![Node Version](https://img.shields.io/badge/node-v22.22.0-339933?logo=node.js&logoColor=white)
![Angular CLI Version](https://img.shields.io/badge/angular_cli-v20.3.15-DD0031?logo=angular&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/tailwind%20css-3.3-blue?logo=tailwindcss&logoColor=white)
![Vercel](https://img.shields.io/badge/deployed%20on-Vercel-black?logo=vercel&logoColor=white)
![Vercel Deploy](https://deploy-badge.vercel.app/?url=https://latencyzero.vercel.app/&name=LatencyZero)

## 📦 Herramientas y Versiones Necesarias

Para que el frontend funcione correctamente en tu ordenador, necesitas tener instalados dos programas principales con versiones específicas. Piensa en ellos como los motores que hacen funcionar la plataforma en tu entorno local:

| Tecnología | Versión requerida | Función principal |
| :--- | :--- | :--- |
| **Node.js** | **v22.22.0** | Es el entorno que permite ejecutar código fuera del navegador. Puedes descargarlo desde su [página oficial](https://nodejs.org/en/download). |
| **Angular CLI** | **20.3.15** | Es la herramienta de consola que nos ayuda a crear y mantener el proyecto Angular. |

### Cómo instalar Angular CLI

Una vez hayas instalado **Node.js**, puedes instalar Angular abriendo tu terminal o línea de comandos y escribiendo:

```bash
npm install -g @angular/cli@20.3.15
```

#### ¿Cómo compruebo qué versiones tengo instaladas?

Si ya tienes estos programas y quieres comprobar si tus versiones son correctas, abre tu terminal y ejecuta los siguientes comandos:

```bash
node -v
ng version
```