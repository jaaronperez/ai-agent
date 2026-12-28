# 🤖 Chatbot con OpenRouter

> Un chatbot de línea de comandos impulsado por la API de **OpenRouter**, con soporte para prompts, llamadas a funciones externas y seguimiento de tokens.

## 📖 Descripción

Este proyecto es un **chatbot** que utiliza la API de **OpenRouter** para procesar solicitudes del usuario. Permite interactuar mediante **prompts**, soporta **llamadas a funciones externas** y muestra detalles de **tokens** utilizados. Requiere la variable de entorno `OPENROUTER_API_KEY`.

## ✨ Características

- 🔌 Integración con la API de OpenRouter
- 💬 Interacción mediante prompts en lenguaje natural
- 🛠️ Soporte para llamadas a funciones externas (ej. calculadora)
- 📊 Visualización de tokens utilizados (modo verbose)
- 🔐 Manejo seguro de variables de entorno con `python-dotenv`

## 🚀 Uso

```bash
# 1. Configura tu clave de API en el archivo .env
echo "OPENROUTER_API_KEY=tu_clave_aqui" > .env

# 2. Ejecuta el chatbot con tu prompt
uv run main.py "¿Cuánto es 2 + 2?"

# 3. Modo verbose para ver tokens y detalles
uv run main.py "¿Cuánto es 2 + 2?" --verbose
```

## 🛠️ Tecnologías

- **Python** `>=3.14`
- **OpenAI SDK** — Cliente compatible con OpenRouter
- **python-dotenv** — Manejo de variables de entorno
- **uv** — Gestor de dependencias

## 📁 Estructura del proyecto

```
.
├── main.py            # Punto de entrada del chatbot
├── call_function.py   # Lógica de llamadas a funciones
├── prompts.py         # System prompt
├── functions/         # Funciones externas disponibles
├── calculator/        # Módulo de calculadora
└── pyproject.toml     # Dependencias del proyecto
```