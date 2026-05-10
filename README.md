# Agente Experto en Erasmus+

Sistema conversacional basado en **RAG (Retrieval-Augmented Generation)** que responde preguntas sobre el programa Erasmus+ utilizando exclusivamente documentación oficial como base de conocimiento. El agente mantiene memoria conversacional entre turnos y es capaz de responder preguntas encadenadas con contexto.

---

## Descripción del proyecto

Este proyecto implementa un agente de inteligencia artificial especializado en el programa **Erasmus+ y movilidad internacional en educación superior y formación profesional**. Está diseñado para asistir a estudiantes, coordinadores académicos y personal educativo en la comprensión del programa, incluyendo:

- Tipos de movilidades (estudios, prácticas, staff)
- Requisitos de participación
- Financiación y becas disponibles
- Procesos administrativos y formularios
- Rol de instituciones como el SEPIE y la Comisión Europea
- Diferencias entre modalidades KA131, KA171, y otras acciones

El sistema garantiza que todas las respuestas estén fundamentadas en los documentos oficiales cargados, rechazando explícitamente completar información con conocimiento externo no verificado.

---

## Arquitectura del sistema

```
PDFs oficiales
     │
     ▼
Extracción + limpieza (pdfplumber)
     │
     ▼
Fragmentación en chunks (RecursiveCharacterTextSplitter)
     │
     ▼
Filtrado de chunks (heurísticas de calidad)
     │
     ▼
Embeddings (HuggingFace MiniLM-L12-v2)
     │
     ▼
Base vectorial Chroma (persistida en disco)
     │
     ▼
Agente LangGraph ──▶ Retriever ──▶ Prompt ──▶ LLM Groq (LLaMA 3.3 70B) ──▶ Respuesta
```

---

## Documentos cargados

| Archivo | Descripción | Páginas aprox. |
|---|---|---|
| `a_informacion_financiacion_sepie_2025.pdf` | Información oficial sobre financiación de proyectos Erasmus+ gestionados por el SEPIE. Convocatoria 2025. | ~50 |
| `erasmus-programme-guide-2025_es.pdf` | Guía oficial del programa Erasmus+ 2025 en español, publicada por la Comisión Europea. Documento principal de referencia normativa. | ~400 |
| `formulario_comentado_ka131_hed_2025.pdf` | Formulario comentado KA131 para educación superior (Higher Education). Incluye instrucciones detalladas para cumplimentar la solicitud. | ~80 |

**Estadísticas del corpus:**
- Total páginas procesadas: ~528
- Total chunks generados: ~3.395
- Total chunks tras filtrado: variable según ejecución

---

## Tecnologías utilizadas

### Lenguaje y entorno

| Herramienta | Versión |
|---|---|
| Python | 3.11.15 |
| Jupyter Notebook | compatible con IPython 3 |
| Entorno virtual | `venv` |

### Librerías principales

| Librería | Uso en el proyecto |
|---|---|
| `pdfplumber` | Extracción de texto y tablas desde PDFs |
| `langchain-text-splitters` | Fragmentación recursiva de documentos en chunks |
| `langchain-huggingface` | Integración con modelos de embeddings de HuggingFace |
| `langchain-community` | Integración con Chroma como base vectorial |
| `langchain-core` | Prompts, runnables, parsers y mensajes |
| `langchain-groq` | Cliente para el LLM de Groq |
| `langgraph` | Construcción del grafo de estados del agente con memoria |
| `python-dotenv` | Carga de variables de entorno desde `.env` |
| `sentence-transformers` | Backend del modelo de embeddings multilingüe |

### Modelos de IA

| Modelo | Proveedor | Uso |
|---|---|---|
| `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2` | HuggingFace (local) | Generación de embeddings vectoriales |
| `llama-3.3-70b-versatile` | Groq | Generación de respuestas en lenguaje natural |

### Almacenamiento

| Herramienta | Uso |
|---|---|
| `ChromaDB` | Base de datos vectorial persistida localmente en `./chroma_db` |

---

## ⚙️ Instalación y configuración

### 1. Clonar el repositorio

```bash
git clone <url-del-repositorio>
cd <nombre-del-repositorio>
```

### 2. Crear y activar entorno virtual

```bash
python3.11 -m venv venv_ia
source venv_ia/bin/activate        # Mac / Linux
venv_ia\Scripts\activate           # Windows
```

### 3. Instalar dependencias

```bash
pip install pdfplumber
pip install langchain-text-splitters
pip install langchain-huggingface
pip install langchain-community
pip install langchain-core
pip install langchain-groq
pip install langgraph
pip install python-dotenv
pip install sentence-transformers
pip install chromadb
```

O alternativamente si hay un `requirements.txt`:

```bash
pip install -r requirements.txt
```

### 4. Configurar variables de entorno

Crear un fichero `.env` en la raíz del proyecto con el siguiente contenido:

```
GROQ_API_KEY=tu_clave_api_de_groq
```

> Puedes obtener tu clave de API gratuita en [https://console.groq.com](https://console.groq.com)

### 5. Colocar los PDFs

Colocar los tres documentos PDF en la ruta indicada en el notebook, o actualizar las rutas en la variable `pdf_paths` con las rutas locales correctas:

```python
pdf_paths = [
    "/ruta/a/a_informacion_financiacion_sepie_2025.pdf",
    "/ruta/a/erasmus-programme-guide-2025_es.pdf",
    "/ruta/a/formulario_comentado_ka131_hed_2025.pdf"
]
```

### 6. Ejecutar el notebook

```bash
jupyter notebook Experto_Erasmus.ipynb
```

Ejecutar las celdas en orden. La primera ejecución descargará el modelo de embeddings de HuggingFace (~120 MB) y generará la base vectorial en `./chroma_db`.

---

## Uso del agente

Una vez ejecutado el notebook completo, el agente puede usarse de dos formas:

**Mediante la función `chatear()`:**

```python
respuesta = chatear("¿Qué es el programa Erasmus+?")
print(respuesta)
```

**Mediante el chat interactivo en el notebook:**

```
============================================================
AGENTE EXPERTO EN ERASMUS+
Escribe 'salir' para terminar la conversación
============================================================

Tú: ¿Cuáles son los requisitos para solicitar una beca KA131?
Agente: ...
```

### Ejemplos de preguntas

- ¿Qué es el programa Erasmus+?
- ¿Cuáles son los requisitos para solicitar una beca KA131?
- ¿Cuánto dinero puede recibir un estudiante Erasmus?
- ¿Qué es el SEPIE y cuál es su función?
- ¿Qué diferencia hay entre movilidad de estudios y prácticas?
- ¿Qué son las acciones Jean Monnet?
- ¿Quién puede solicitar una subvención Erasmus+?

---

## Estructura del proyecto

```
proyecto/
│
├── Experto_Erasmus.ipynb     # Notebook principal
├── .env                      # Claves de API (no subir a git)
├── .gitignore                # Debe incluir .env y chroma_db/
├── README.md                 # Este fichero
│
├── chroma_db/                # Base vectorial generada (autogenerada)
│
└── pdfs/                     # Documentos fuente
    ├── a_informacion_financiacion_sepie_2025.pdf
    ├── erasmus-programme-guide-2025_es.pdf
    └── formulario_comentado_ka131_hed_2025.pdf
```

---

## Notas importantes

- La carpeta `chroma_db/` se regenera automáticamente al ejecutar el notebook. No es necesario incluirla en el repositorio.
- El fichero `.env` **nunca debe subirse a un repositorio público**. Añadirlo siempre al `.gitignore`.
- La primera ejecución puede tardar varios minutos debido a la descarga del modelo de embeddings y la generación de vectores para todos los chunks.
- El agente responde **únicamente** con información contenida en los PDFs cargados. Si la pregunta no tiene respuesta en los documentos, el agente lo indica explícitamente.

---
