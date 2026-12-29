
## Repositorio GitHub
**URL:** (https://github.com/davidbg5098/LLM_Entrega_Asistente-turistico.git)

# Asistente turístico de Tenerife<br>
## 1. Descripción del proyecto

El objetivo del proyecto es desarrollar un asistente turístico especializado en Tenerife que integre las principales técnicas estudiadas durante la asignatura:
- **RAG:** recuperación de información mediante búsqueda semántica sobre una guía turística.
- **Diálogo multiturno:** gestión y control del historial de conversación.
- **Function Calling:** ejecución de una herramienta de consulta meteorológica simulada, con validación de argumentos, gestión de errores y registro de invocaciones.

La solución se ha desarrollado utilizando Python 3.11, LangChain, OpenAI y Chroma, priorizando la simplicidad, la mantenibilidad y la reproducibilidad.

## 2. Organización del proyecto
```text
.
├── data/
│   ├── TENERIFE.pdf
│   └── chroma_db/
├── notebooks/
│   └── 01_rag_clasico.ipynb 
├── resources/
│   └── prompt_local_guide.txt
├── logs/
│   └── function_calls.log
├── .env.example
├── .gitignore
├── pyproject.toml
├── uv.lock
└── README.md
```

| Elemento | Descripción |
|---|---|
| `data/` | Documento PDF utilizado como fuente de conocimiento y base de datos vectorial persistente. |
| `notebooks/` | Notebook principal con la implementación, documentación y evaluación del proyecto. |
| `resources/` | Archivo que contiene las instrucciones de sistema del asistente. |
| `logs/` | Registro de las invocaciones de herramientas y errores de ejecución. |
| `.env.example` | Plantilla de las variables de entorno necesarias. |
| `.gitignore` | Exclusión de archivos sensibles o innecesarios del repositorio. |
| `pyproject.toml` | Configuración del proyecto y declaración de dependencias. |
| `uv.lock` | Versiones exactas de las dependencias para garantizar la reproducibilidad del entorno. |
| `README.md` | Información general e instrucciones de ejecución del proyecto. |

La base de datos vectorial y el archivo de logs se generan durante la ejecución del notebook.

## 3. Instalación y ejecución

### 3.1. Requisitos previos
- Python 3.11.
- uv.
- VS Code con las extensiones Python y Jupyter.
- API Key de OpenAI 

### 3.2. Configurar las variables de entorno
Crear un archivo `.env` en la raíz del proyecto a partir de la plantilla proporcionada:

Configurar las siguientes variables:

```env
OPENAI_API_KEY=tu_api_key
OPENAI_MODEL=gpt-4.1-mini
EMBEDDING_MODEL=text-embedding-3-small
```

### 3.3. Ejecutar el notebook
1. Abrir el proyecto en Visual Studio Code.
2. Abrir el notebook `notebooks/01_rag_clasico.ipynb`.
3. Seleccionar como kernel el intérprete Python del entorno virtual creado.
4. Ejecutar todas las celdas mediante **Run All**.

Durante la primera ejecución se generará la base de datos vectorial. En las siguientes ejecuciones se reutilizará la información previamente indexada.<br>
Si se modifica el documento, la estrategia de fragmentación o la configuración del modelo de embeddings, será necesario reconstruir la colección vectorial.

### 3.4. Interactuar con el asistente
Una vez inicializado el asistente, se pueden realizar consultas mediante la función `ask_assistant()`:

- Ejemplo: print(ask_assistant("¿Dónde puedo comer en el norte de Tenerife?"))
- Para reiniciar el historial de conversación: history.clear()

La información meteorológica proporcionada es simulada.