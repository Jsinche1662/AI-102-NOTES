# 📗 Apuntes Microsoft AI-102

> **Microsoft Certified: Azure AI Engineer Associate**
>
> Estos apuntes fueron tomados mientras estudiaba para la certificación, los he organizado con ayuda de Gemini para poder compartirlos y apoyar a los que quieran obtenerla. Esta certificación me parecio compleja, recomiendo que luego de estudiar puedan darle foco al uso de los servicios mediante API REST, ya que me sorprendio la cantidad de preguntas que venian de ese estilo.

Recursos oficiales:
- [Microsoft Certified: Azure AI Engineer Associate](https://learn.microsoft.com/en-us/credentials/certifications/azure-ai-engineer/)
- [Study guide for Exam AI-102](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ai-102)

---

## Tabla de contenidos

- [Resumen de temas del examen](#resumen-de-temas-del-examen)
- [Conceptos generales y plataforma](#conceptos-generales-y-plataforma)
  - [Azure AI Foundry (antes Azure AI Studio)](#azure-ai-foundry-antes-azure-ai-studio)
  - [APIs y llamadas](#apis-y-llamadas)
  - [Deploy Types](#deploy-types)
  - [IA Responsable](#ia-responsable)
  - [Métricas](#métricas)
- [Generative AI](#generative-ai)
  - [Foundation Models y LLMs](#foundation-models-y-llms)
  - [Azure OpenAI](#azure-openai)
  - [Parámetros de los LLMs](#parámetros-de-los-llms)
  - [Técnicas de Prompting](#técnicas-de-prompting)
  - [Grounding](#grounding)
  - [Prompt Flow](#prompt-flow)
- [Agentes en Azure](#agentes-en-azure)
- [Computer Vision](#computer-vision)
  - [Azure AI Vision (Image Analysis)](#azure-ai-vision-image-analysis)
  - [Custom Vision](#custom-vision)
  - [Azure AI Face](#azure-ai-face)
  - [Video Indexer y Content Understanding](#video-indexer-y-content-understanding)
- [Lenguaje natural (NLP)](#lenguaje-natural-nlp)
  - [Azure AI Language](#azure-ai-language)
  - [Azure AI Translator](#azure-ai-translator)
  - [Azure AI Speech (TTS y STT)](#azure-ai-speech-tts-y-stt)
- [Knowledge Mining y extracción de información](#knowledge-mining-y-extracción-de-información)
  - [Azure AI Search](#azure-ai-search)
  - [Document Intelligence](#document-intelligence)
- [Content Safety (Moderación de contenido)](#content-safety-moderación-de-contenido)
- [Supervisión y monitoreo](#supervisión-y-monitoreo)
- [Curiosidades y extras](#curiosidades-y-extras)
- [Preguntas tipo Microsoft Learn](#preguntas-tipo-microsoft-learn)

---

## Resumen de temas del examen

- Plantear y manejar una solución de IA en Azure.
- Moderación de contenido.
- Implementar soluciones de IA generativa.
- Implementar soluciones agénticas.
- Implementar soluciones de Computer Vision (Custom Vision, Face API, Video Indexer).
- Implementar soluciones de lenguaje natural (LLMs, soluciones conversacionales: bots, LUIS/CLU, QnA/CQA).
- Implementar Knowledge Mining y extracción de información.
- Entrenar, desplegar y consumir modelos de Azure ML.
- Monitorear y evaluar el rendimiento.

---

## Conceptos generales y plataforma

### Azure AI Foundry (antes Azure AI Studio)

- **Azure AI Studio ahora es Azure AI Foundry**. Integra AI Services, catálogo de modelos y ensamblaje (Prompt Flow).
- **Azure AI Foundry vs Azure OpenAI Studio:** uno expone todos los modelos del catálogo (incluyendo terceros), el otro solo expone modelos de OpenAI.
- Desde Azure AI Foundry se puede acceder a los **Azure AI Services**.
- Foundry usa la **misma key** pero con **varios endpoints distintos** para cada funcionalidad:
  - Azure AI Vision
  - Azure AI Language
  - Azure AI Speech
  - Azure AI Translator
  - Azure AI Document Intelligence
- Dentro de Foundry hay que crear un **Hub** (asociado a una región) para tener acceso a los modelos.

#### Playground en Foundry

Permite probar prompts con los modelos desplegados. Soporta:

- System message (prompt inicial / instrucciones).
- **Bring Your Own Data** (AI Search, PDFs, TXT).
- Ajustar hiperparámetros.
- Comparativa de modelos.
- Content filters.

#### Servicios incluidos dentro de Foundry

- Azure AI Translator
- Azure AI Search
- Azure OpenAI
- Azure AI Face
- Azure AI Document Intelligence
- Azure Custom Vision
- Azure AI Vision
- Azure AI Language
- Azure AI Content Understanding
- Azure AI Speech

### APIs y llamadas

- **Síncronas:** para consultas pequeñas, se espera la respuesta.
- **Asíncronas:** para consultas grandes, se puede hacer otra cosa mientras se espera la respuesta.
- Códigos HTTP típicos: **200** éxito, **400** error del cliente, **500** error del servidor.
- Métodos HTTP comunes: `POST` (el más usado en Azure AI, para enviar imágenes/textos), `GET`, `PUT` (actualizar), `PATCH`, `DELETE`.
- Cada servicio expone **Keys + Endpoint**: la Key es el acceso, el Endpoint es la URL a la que se llama.

### Deploy Types

- **Standard:** Pago por consumo (tokens entrada/salida). El modelo está amarrado a un centro de datos específico.
- **Global Standard:** Pago por consumo, pero la inferencia ocurre globalmente.
- **Provisioned Managed (PTU):** Tarifa por tiempo (horas/meses). Reservas cómputo dedicado. Mejor rendimiento y baja latencia.

### IA Responsable

- **6 principios** de responsabilidad (los mismos del AI-900: equidad, fiabilidad y seguridad, privacidad y seguridad, inclusión, transparencia, responsabilidad).
- **Transparency Report (Responsible AI):** Documento de Microsoft donde se expone cómo la IA cumple con estos principios.
- **EULA:** End User License Agreement (contrato de uso de licencia).

### Métricas

- **Recall:** verdaderos positivos sobre todos los reales positivos.
- **Precisión (Precision):** verdaderos positivos sobre todos los positivos predichos.

---

## Generative AI

### Foundation Models y LLMs

- Los **Foundation Models** se encuentran en el **catálogo de modelos** de Foundry. Ofrecen razonamiento, generación de imágenes, modelos de terceros, etc.
- Para especializarlos hay dos caminos: **fine-tuning** o **prompting**. **Transfer learning** es el concepto general; la acción concreta es el fine-tuning.
- **Los LLMs son Foundation Models con arquitectura Transformer.**
- Hay algoritmos de **tokenización** que parten el texto en pedazos y los codifican (**embeddings**) para tener una entrada numérica para el modelo.
- **Posicional encoding** es necesario para mantener el orden de las palabras.
- **Multimodal** significa varios modos de entrada (audio, video, imagen, texto).
- Las **redes recurrentes** pueden hacer lo mismo que las Transformers pero tienen problema de escalamiento: son secuenciales y deben recordar para no perder contexto. Las Transformers procesan en paralelo, lo que aprovecha los núcleos de GPU.
- **CUDA** es la API de NVIDIA para habilitar paralelismo en GPU.
- Se cobra por **tokens de input y output**.

### Azure OpenAI

- Si el **auto-update** en LLMs está desactivado, la versión no se actualiza hasta que se deprecate la actual.
- Para conectarse a un LLM: **Endpoint, Key y Deployment Name**.
- En los mensajes hay 3 roles: `system` (instrucción inicial), `user` (usuario) y `assistant` (respuesta del modelo).
- Para **fine-tuning** se utilizan archivos **JSONL** con las preguntas y respuestas con las que se quiere entrenar.
- **Frequency Penalty:** métrica que penaliza la repetición de palabras.

#### Completions vs Chat Completions

- **Completions:** autocompletado (modelos Davinci, Babbage). Está deprecado.
- **Chat Completions:** asistente conversacional (estilo ChatGPT).
- **Responses API:** nueva API que unifica chat completions con multimodal (texto + imagen) y herramientas.

#### Ejemplo: cliente de Azure OpenAI

```python
from openai import AzureOpenAI

client = AzureOpenAI(
    api_key="TU_OPENAI_KEY",
    api_version="2024-02-15-preview",
    azure_endpoint="TU_ENDPOINT"
)

messages = [
    {"role": "system", "content": f"Eres un asistente experto. Tienes este contexto interno: {contexto_interno}"},
    {"role": "user", "content": pregunta_usuario}
]

response = client.chat.completions.create(
    model="gpt-4",
    messages=messages
)
```

#### Cliente vía Azure AI Project

```python
project_connection_string = "eastus.api.azureml.ms;subscription_id;resource_group;project_name"

project_client = AIProjectClient(
    credential=DefaultAzureCredential(),
    endpoint=project_endpoint,
)

# Si está dentro de un proyecto y este ya está inicializado:
chat_client = project_client.get_openai_client(api_version="2024-10-21")

response = chat_client.chat.completions.create(
    model=your_model_deployment_name,
    messages=[
        {"role": "system", "content": "You are a helpful AI assistant."},
        {"role": "user", "content": user_prompt}
    ]
)
print(response.choices[0].message.content)
```

#### Imágenes en LLM (Responses API)

```python
response = client.responses.create(
    model="gpt-4.1",
    input=[
        {"role": "developer", "content": "You are an AI assistant for chefs planning recipes."},
        {"role": "user", "content": [
            { "type": "input_text", "text": "What desserts could I make with this?"},
            { "type": "input_image", "image_url": data_url}
        ]}
    ]
)
```

### Parámetros de los LLMs

- **Temperature:** controla qué tan creativo o aleatorio es el modelo.
- **Top P:** cuántas palabras posibles considera el modelo antes de elegir la siguiente (núcleo / nucleus sampling).
- **Max Response:** máximo de tokens de la respuesta.
- En grounding hay parámetros adicionales que se envían en el `extra_body`.

> 💡 **Tip examen:** Si piden **reducir la aleatoriedad**, se baja `temperature` o `top_p`.

### Técnicas de Prompting

- **Zero-shot:** se pide la tarea directamente, sin ejemplos. Es como usa la mayoría de la gente ChatGPT.
  - *Ej:* "Clasifica el sentimiento de esta frase: 'It's okay, not great'."
- **One-shot:** se da exactamente un ejemplo de entrada/salida.
- **Few-shot:** se dan entre 2 y 5 ejemplos para asentar un patrón fuerte.
- **Chain of thought:** se le pide al modelo que razone paso a paso.
  - *Ej:* "Si Juan tiene 10 manzanas y le da 2 a Pedro, ¿cuántas tiene? Razonamiento: 10 - 2 = 8. Respuesta: 8."
- **Priming:** describirle un perfil/personaje que tiene que seguir el chat.

> Estrategias clave que pueden preguntar en el examen: **Descriptivo, Específico, Orden**.

### Grounding

- **Grounding** = extender (vía `extra_body`) la información de la que se basa el modelo. Es la idea general; **RAG** es un caso particular en el que la fuente es una cuenta de almacenamiento/índice de búsqueda.
- Otro ejemplo de grounding (no RAG) es anclar el modelo a una web → **Web Grounding**.
- El contexto se inyecta en el **System Message**.
- En el examen, dar al System Message un texto de referencia ("Usa solo la información de este artículo: …") es **grounding** y sirve para reducir alucinaciones.

#### Ejemplo: RAG con `extra_body` y Azure AI Search

```python
response = client.chat.completions.create(
    model="gpt-4",
    messages=[{"role": "user", "content": "¿Cómo reparo el brazo robótico?"}],
    extra_body={
        "data_sources": [
            {
                "type": "azure_search",
                "parameters": {
                    "endpoint": "TU_SEARCH_ENDPOINT",
                    "index_name": "TU_INDICE",
                    "authentication": {"type": "api_key", "key": "TU_KEY"}
                }
            }
        ]
    }
)
```

### Prompt Flow

- Permite construir flujos con LLMs de forma visual (cajitas). Estructura: `Input → Modelo → Salida`.
- Se desarrolla desde Azure AI Foundry o desde VS Code con el SDK.
- El archivo `flow.dag.yaml` define el workflow (análogo a un JSON de orquestación).
- `chat.jinja2`: archivo donde se define el **system prompt** (prompt de contexto).
- **Batch run:** ejecutar varias preguntas a la vez almacenadas en un JSON, útil para pruebas locales.
- Se pueden añadir **variantes** del prompt (otro `chat.jinja2`) para hacer pruebas A/B.

---

## Agentes en Azure

Un **agente** es un LLM con "brazos": funcionalidades extra (funciones, APIs, herramientas) y la capacidad de **razonar y perseguir un objetivo**. Si un LLM tiene tools pero no razona, sigue siendo solo un LLM con tools; el agente persigue una meta.

### Partes del agente

- Modelo
- Fuente de conocimiento
- Herramientas (funciones o herramientas integradas)

### Tipos de herramientas (campo `type`)

- `function`: ejecuta código Python asociado al `name`.
- `azure_ai_search`: para hacer RAG.
- `code_interpreter`: interpretación de código.
- `bing_search`: acceso a internet.

#### Herramientas a nivel de SDK

- **JSON Manual:** definición en crudo.
- **`FunctionTool()`:** interactuar a nivel local.
- **`AzureFunctionTool()`:** interactuar con la nube.

### Function Calling

- El **function calling** permite que el modelo "rellene plantillas" (parámetros) que se usan como input de otras funciones.
- En `tools` cada función tiene una `description` que indica qué hace. Con eso el LLM decide si la usa.
- `tool_choice`: en `Auto` le da al LLM el poder de decidir cuándo usar la función.
- Para limitar el uso, se puede reforzar la regla en el `system message`:

```python
messages = [
    {
        "role": "system",
        "content": "Eres un asistente de datos. Tienes una herramienta para enviar correos. "
                   "REGLA ESTRICTA: NUNCA envíes un correo a menos que el usuario te lo pida "
                   "explícitamente y te proporcione una dirección de correo válida. Si te piden "
                   "enviar un correo sin darte la dirección, pregúntales a quién se lo envías "
                   "antes de usar la herramienta."
    },
    {"role": "user", "content": content}
]
```

#### Ejemplo de definición de tool

```python
tools = [
    {
        "type": "function",
        "function": {
            "name": "get_stock_from_azure_sql",
            "description": "Consulta el inventario real en la base de datos Azure SQL",
            "parameters": {
                "type": "object",
                "properties": {
                    "product_name": {"type": "string", "description": "Nombre del producto a buscar"}
                },
                "required": ["product_name"],
            },
        },
    }
]
```

### Sesiones e hilos

- **`create_thread()`:** administra el contexto de conversación persistente y guarda el historial entre sesiones.
- **`AgentThread()`:** para seguir el hilo de conversaciones.
- **Chat completions con tools vs agentes:** la diferencia principal es el contexto. Los agentes recuerdan el contexto por sí solos; los chat completions no. Los agentes se usan para tareas más complejas que requieren memoria.

### Soluciones multiagente

- Mejoran el rendimiento y facilitan el mantenimiento.
- Existe un **orquestador** que delega tareas a agentes especializados.
- **`ConnectedAgentTool`:** encapsula a un agente para poder utilizarlo como herramienta de otro.
- Cada agente puede correr en su propio hilo.

#### Tipos de orquestación multiagente

- **Simultánea (Parallel):** varios agentes opinan sobre el mismo input; un collector decide.
- **Secuencial:** los agentes trabajan en cadena.
- **Chat grupal (Collaborative / Group chat):** todos ven todos los mensajes y hablan por turnos. (Lento)
- **Handoff orchestration:** según el tema, se deriva la consulta al agente especializado.
- **Magnetic orchestration.**

### Ciclo de vida de un agente

- `queued`: en cola.
- `in_progress`: en ejecución.
- `requires_action`: esperando el callback de un tool.
- `completed`.

### Protocolos y plataformas

- **A2A (Agent to Agent):** comunicación entre agentes de distintos proveedores.
- **MCP (Model Context Protocol):** estándar abierto para que un agente acceda a servicios externos sin reescribir nada. Hay MCPs creados por terceros, funcionan como plugins.
  - *Ejemplo de endpoint MCP:* `https://{foundry-resource-name}.cognitiveservices.azure.com/language/mcp?api-version=2025-11-15-preview`
  - **Resources:** lectura.
  - **Tools:** funciones ejecutables.
- **AI Foundry IQ:** plataforma de conocimiento centralizada dentro de Foundry. Permite RAG sobre múltiples fuentes (hasta 3 en la free tier).
- **SharePoint remote:** usar SharePoint con un agente.

### Protección de agentes

- **Control de accesos:** RBAC, los agentes solo deben acceder a lo que necesitan.
- **Validación de entradas:** capa de filtrado y validación de mensajes.
- **Supervisión humana (Human in the Loop):** no permitir que el agente tome acciones críticas por sí solo. En flujos de trabajo, se requiere aprobación del usuario antes de continuar.
- **Trazabilidad:** tener un registro de todo.

### Implementación

- En el SDK, el parámetro **`instructions`** es donde se coloca el system message.
- En la extensión de VS Code para crear agentes, se editan tanto el **YAML** como el **diseñador visual**.
- SDKs típicos a usar:
  - `AzureOpenAI`
  - `azure-ai-projects`
  - `azure-search-documents`
  - `azure-ai-documentintelligence`
  - `azure-ai-textanalytics`
  - `azure-ai-vision-imageanalysis`
  - `azure-cognitiveservices-speech`

---

## Computer Vision

### Azure AI Vision (Image Analysis)

Devuelve descripción de la imagen, coordenadas, tags, colores, OCR y detección de contenido para adultos.

#### Spatial Analysis

Característica especializada de Azure AI Vision para **trackear personas** y encerrarlas en bounding boxes. Maneja posiciones.

#### Visual Features

```python
result = client.analyze_from_url(
    image_url=image_url,
    visual_features=[
        VisualFeatures.CAPTION,  # Oración redactada para humanos
        VisualFeatures.TAGS,     # Palabras clave sueltas
        VisualFeatures.OBJECTS   # Coordenadas matemáticas
    ]
)
```

- **TAGS:** `["hombre", "bicicleta", "calle", "traje", "rojo", "rueda"]`
- **OBJECTS:** "Bicicleta en X:100, Y:200", "Persona en X:150, Y:100".
- **DESCRIPTION/CAPTION:** "Un hombre con traje oscuro montando una bicicleta roja por una calle de la ciudad."

> Siempre devuelve coordenadas, **menos** con `description` y `tags`.

#### Endpoint REST

```
https://*.cognitiveservices.azure.com/computervision/imageanalysis:analyze?features=read,description
```

> Recordar: **READ es OCR**.

#### Smart Labeler

Sugiere etiquetas usando la última versión del modelo que estás entrenando.

#### Ejemplo SDK (Python)

```python
client = ImageAnalysisClient(endpoint=endpoint, credential=AzureKeyCredential(key))

result = client.analyze(
    image_data=image_data,
    visual_features=[
        VisualFeatures.CAPTION,
        VisualFeatures.TAGS,
        VisualFeatures.OBJECTS,
        VisualFeatures.READ,
        VisualFeatures.ADULT,
    ],
    language="es"  # Pedir la descripción en español
)

# Captions (descripción)
result.caption.text

# Etiquetas
result.tags.values[].name

# Objetos
result.objects.values[].tags[0].name

# OCR
result.read.blocks[].lines[].text

# Contenido dañino
result.adult.is_adult_content
result.adult.is_racy_content
```

#### Ejemplo REST API

```python
import requests, json

endpoint = "https://TU_RECURSO.cognitiveservices.azure.com/"
key = "TU_VISION_KEY"
url = f"{endpoint}/computervision/imageanalysis:analyze?api-version=2023-02-01-preview&features=tags,caption,objects,read&language=es"

headers = {
    "Ocp-Apim-Subscription-Key": key,
    "Content-Type": "application/octet-stream"  # Para enviar el binario
}

with open("inspeccion_tecnica.jpg", "rb") as image_file:
    response = requests.post(url, headers=headers, data=image_file)

if response.status_code == 200:
    print(json.dumps(response.json(), indent=2, ensure_ascii=False))
else:
    print(f"Error: {response.status_code} - {response.text}")
```

> 💡 **Nota:** El SDK antiguo era `azure-cognitiveservices-vision-computervision` (usaba `VisualFeatureTypes.description`). El SDK nuevo es `azure-ai-vision-imageanalysis` (usa `VisualFeatures.CAPTION`).

### Custom Vision

- **Custom Vision NO tiene OCR.**
- Tiene **modelos preentrenados (Domains)**.
- Al crear el recurso de Custom Vision hay que elegir si será para **entrenamiento** o para **predicción** (son recursos distintos).
- Flujo: subir imágenes → etiquetar → entrenar → publicar → consumir.
- Para usarlo se necesita: **Key, Endpoint, Project ID y nombre del modelo publicado** (iteration name).

#### Ejemplo (SDK legacy)

> Custom Vision es más antiguo y **no usa `AzureKeyCredential`**, sino la autenticación heredada.

```python
from azure.cognitiveservices.vision.customvision.prediction import CustomVisionPredictionClient
from msrest.authentication import ApiKeyCredentials

prediction_key = "TU_PREDICTION_KEY"
endpoint = "TU_PREDICTION_ENDPOINT"
project_id = "TU_PROJECT_ID"
publish_iteration_name = "MOD_2"

credentials = ApiKeyCredentials(in_headers={"Prediction-key": prediction_key})
predictor = CustomVisionPredictionClient(endpoint=endpoint, credentials=credentials)

def clasificar_imagen(ruta_imagen):
    with open(ruta_imagen, "rb") as image_contents:
        results = predictor.classify_image(project_id, publish_iteration_name, image_contents.read())
        for prediction in results.predictions:
            if prediction.probability > 0.6:
                print(f"Etiqueta: {prediction.tag_name} | Confianza: {prediction.probability * 100:.2f}%")
```

### Azure AI Face

- Se puede crear un **Person Group** para identificar caras.
- Modelos de reconocimiento:
  - `recognition_01` y `recognition_02`: modelos antiguos. El 02 acepta caras en múltiples ángulos.
  - `recognition_03`: caras borrosas o alejadas.
  - `recognition_04`: cambios drásticos (barba, etc.) y todo lo del 03.

### Video Indexer y Content Understanding

- **Azure AI Vision** es solo para imágenes; en un video no procesa el lenguaje hablado.
- **Video Indexer:** procesa imagen + audio del video y genera un **JSON** con todo lo que pasó en el video. No está unido con AI Search. Se puede personalizar con **personas, lenguaje y marcas** de la empresa.

  ```
  https://api.videoindexer.ai/{location}/Accounts/{account_id}/Videos
  ```

- **Azure AI Content Understanding:** servicio que recibe una **plantilla (schema)** y extrae los campos definidos de contenido multimodal (incluido video). Permite extraer campos específicos en un esquema definido.

---

## Lenguaje natural (NLP)

### Azure AI Language

Está diseñado para detección de idiomas, reconocimiento de entidades, extracción de PII, análisis de sentimientos y key phrases.

- **NER (Entity Recognition):** clasifica objetos, persona, producto, ubicación, fecha (ej. nombres de clientes).
- **PII (Personal Identifiable Information):** con `recognize_pii_entities` se obtienen y se pueden enmascarar los datos personales (`doc.redacted_text`).
- **Key Phrases:** frases clave, sirve como resumen (ej. agrupar quejas).
- **Sentiment vs Opinion Mining (`opinionMining=true`):** en lugar de decirte si el comentario es positivo o negativo, lo separa en secciones y te dice si cada sección es positiva o negativa (mayor granularidad).
  - Si una opinión es negativa y las demás neutrales → devuelve **negativa**.
  - Si una opinión es positiva y las demás neutrales → devuelve **positiva**.
- **Formatos aceptados:** texto formateado, URLs y listas (con viñetas o numeradas).

#### Métodos del SDK (no necesitan storage)

- `detect_language()`
- `recognize_entities()`
- `analyze_sentiment()`
- `recognize_pii_entities()` (censura texto)

#### Ejemplo SDK Python

```python
from azure.ai.textanalytics import TextAnalyticsClient
from azure.core.credentials import AzureKeyCredential

client = TextAnalyticsClient(endpoint=endpoint, credential=AzureKeyCredential(key))

# Todos terminan con [0] porque devuelven una lista

# Detectar lenguaje
lang_result = client.detect_language(documents=documents)[0]

# Entidades
ner_result = client.recognize_entities(documents=documents)[0]

# Entidades PII
pii_result = client.recognize_pii_entities(documents=documents)[0]
pii_result.redacted_text
pii_result.entities[0].category  # Tipo de PII

# Analizar sentimientos
sentiment_result = client.analyze_sentiment(documents=documents, show_opinion_mining=True)[0]
```

#### Ejemplo: NER

```python
documents = [
    "Microsoft was founded on April 4, 1975 by Bill Gates and Paul Allen in Albuquerque, New Mexico.",
    "Satya Nadella became CEO of Microsoft on February 4, 2014."
]

response = client.recognize_entities(documents=documents)
for doc in response:
    print(f"Entities in document {doc.id}:")
    for entity in doc.entities:
        print(f" - {entity.text} ({entity.category})")
```

Salida:

```
Entities in document 0:
 - Microsoft (Organization)
 - April 4, 1975 (DateTime)
 - Bill Gates (Person)
 - Paul Allen (Person)
 - Albuquerque (Location)
 - New Mexico (Location)
Entities in document 1:
 - Satya Nadella (Person)
 - CEO (PersonType)
 - Microsoft (Organization)
 - February 4, 2014 (DateTime)
```

#### Ejemplo REST API

```http
POST {endpoint}/language/:analyze-text?api-version=2023-04-01
```

```json
{
  "kind": "Conversation",
  "analysisInput": {
    "documents": [
      {
        "id": "1",
        "language": "es",
        "text": "Hola, soy Renzo Mendoza. Mi correo es rmendoza@pucp.edu.pe. El PLC no funciona."
      }
    ]
  },
  "tasks": [
    { "kind": "EntityRecognition" },
    { "kind": "PiiEntityRecognition" },
    { "kind": "SentimentAnalysis" }
  ]
}
```

#### CLU y CQA

- **CLU (Conversational Language Understanding):** sucesor de LUIS. Detecta **intenciones** y **entidades**.
  - *Ej:* "Apaga la luz de la cocina" → Intención: `apagar dispositivo` / Entidades: `dispositivo=luz`, `habitación=cocina`.
- **CQA (Custom Question Answering):** sucesor de QnA Maker. Para FAQs personalizadas. **Crear un bot de FAQ no es RAG**: solo busca y devuelve un extracto de texto.

> Recordatorio: `CLU = intenciones`, `CQA = respuestas a preguntas frecuentes`.

### Azure AI Translator

- Tiene función de **búsqueda en diccionario**.
- Si no se especifica el `from`, asume **auto-detección** del idioma de entrada.
- **Transliterate text:** pasar de caracteres "raros" a los conocidos (kanjis → romanji, etc.).

#### Ejemplo SDK Python

```python
from azure.ai.translation.text import TextTranslationClient
from azure.core.credentials import AzureKeyCredential

endpoint = "https://api.cognitive.microsofttranslator.com"
key = "TU_KEY"
region = "eastus"  # Requerido para el SDK

client = TextTranslationClient(endpoint=endpoint, credential=AzureKeyCredential(key), region=region)

targets = ["en", "ja"]
input_text = ["El motor está caliente"]

results = client.translate(content=input_text, to_languages=targets)
# results[0].translations[].text/to
```

#### Translate múltiples textos a múltiples idiomas

```python
input_text_elements = [InputTextItem(text="Hola"), InputTextItem(text="こんにちは")]
translation_results = client.translate(body=input_text_elements, to_language=["fr", "en"])

for idx, translation in enumerate(translation_results):
    input_text = input_text_elements[idx].text
    sourceLanguage = translation.detected_language
    for translated_text in translation.translations:
        print(f"'{input_text}' was translated from {sourceLanguage.language} to {translated_text.to} as '{translated_text.text}'.")
```

#### Ejemplo REST API

```python
import requests

url = "https://api.cognitive.microsofttranslator.com/translate?api-version=3.0&to=en&to=ja"
headers = {
    'Ocp-Apim-Subscription-Key': 'TU_KEY',
    'Ocp-Apim-Subscription-Region': 'TU_REGION',
    'Content-Type': 'application/json'
}
body = [{'text': 'El motor está caliente'}]
response = requests.post(url, headers=headers, json=body)
```

Para especificar el idioma de entrada:

```
https://api.cognitive.microsofttranslator.com/translate?api-version=3.0&from=es&to=en&to=ja
```

### Azure AI Speech (TTS y STT)

- **Speech sí requiere storage** para almacenar los archivos de audio.
- **TTS (Text To Speech):** se setea el nombre de la voz (`name`) y se puede aplicar un **estilo o efecto** (por ejemplo, `eq_car` para uso en auto).
- **STT (Speech To Text):** transcripción.
- **Speech Translation:** STT → Translator → TTS.
- Modelos: **Whisper** (Speech To Text).

```python
# Configurar idiomas
translation_cfg.speech_recognition_language = 'en-US'
translation_cfg.add_target_language('fr')
translation_cfg.add_target_language('ja')

# Configurar fuente de audio
audio_cfg = speech_sdk.AudioConfig(use_default_microphone=True)
```

---

## Knowledge Mining y extracción de información

### Azure AI Search

Azure AI Search es **minería de conocimiento**: en base a tus datos, expone un buscador. En su forma básica **no es inteligente** (devuelve el fragmento), pero puede integrarse con un LLM para RAG.

- **Para hacer RAG:** se habilita la opción, se va a Foundry, se crea un agente y se conecta vía `tools` al AI Search. En el setup de datos también se hace el grounding. Se habilita **búsqueda semántica** para mejorar la precisión.
- **Document Cracking:** si encuentra un PDF o un Word, internamente lo pasa a JSON para poder indexarlo y buscarlo.
- **Knowledge Store:** permite guardar los resultados en un **Data Lake**.
  - Proyecciones de **objetos** → se almacenan como **texto** (JSON).
  - Proyecciones de **tablas** → se almacenan como tablas para poder hacer SQL.
- **Strictness:** parámetro para indicar cuán estricto debe ser el sistema (qué tan irrelevante puede ser un resultado para descartarlo).
- **`queryType=full`** permite usar **wildcards** (comodines).
- **Pipeline básico:** `Document Intelligence (a texto) → AI Search (indexer) → LLM (RAG)`.
- **Skillset (AI Enrichment):** OCR, traducción, reconocimiento de entidades, generación de descripciones de imágenes, key phrases, etc. El reconocimiento de entidades genera JSONs auxiliares organizados por personas, organizaciones, ubicaciones (`EntityRecognitionSkill`).
- **Flujo completo:** `Document Cracking → AI Enrichment (Skillset) → Projections (guardar la info)`.
- **Si quieres conversar** sobre los datos del AI Search, usa Azure OpenAI **On Your Data**. Para juntar AI Search + un LLM custom también se puede usar **LangChain**.

#### Tipos de campos en el índice

- **Clave (key):** campos que definen la clave única para registros del índice.
- **Buscable (searchable):** campos consultables mediante búsqueda en texto completo.
- **Filtrable (filterable):** campos que pueden usarse en expresiones de filtro.
- **Ordenable (sortable):** campos que se pueden usar para ordenar los resultados.
- **Facetable:** campos que sirven para determinar valores de **facetas** (filtros por lista de valores conocidos).
- **Recuperable (retrievable):** campos que pueden incluirse en los resultados (por defecto, todos lo son, a menos que se elimine explícitamente).

### Document Intelligence

Soporta **PDFs, Microsoft Office e imágenes**. **No admite `.txt`**.

- **Tier estándar:** máx. **500 MB** por archivo.
- **Tier free:** máx. **4 MB** por archivo.
- **Imágenes:** entre **50x50** y **10.000x10.000** píxeles.
- **PDFs:** dimensiones menores a **17x17 pulgadas** (~A3). No protegidos por contraseña.
- El **Read Model** además acepta archivos de Microsoft Office.

#### Modelos disponibles

- **Read (Lectura):** perfecto para digitalizar libros y pasarlos a un buscador.
- **Layout (Diseño):** igual que Read pero respeta mejor el orden de tablas y geometría.
- **General Document:** más inteligente, detecta pares **clave-valor**. Ej: `Fecha: 12/02/2025` → key=`Fecha`, value=`12/02/2025`. Detecta unidades, teléfono, datetime.

#### Modelos precompilados

- **Invoices:** facturas (deuda).
- **Receipts:** recibos / boletas.
- **IDs:** documentos de identidad.

> Si se trata de **encuestas (surveys)** o algo no contemplado, se hace un **modelo custom**.

Los modelos custom solo aceptan **PDF e imágenes**. Se suben los documentos, se etiquetan en el Studio y luego se entrena con **`build mode = neural`** (varios tipos de documentos) o **`template`** (solo un tipo).

---

## Content Safety (Moderación de contenido)

**Azure AI Content Safety (Guardrails)** es una herramienta complementaria para evitar contenido dañino y **ataques de jailbreak** (cambios de reglas, simulacros de conversación, juegos de roles, ataques de codificación).

- Cuando se despliega, el guardrail se **ataca a un modelo** ya desplegado.
- Clasifica en **4 categorías:** odio, violencia, autolesión, sexual.
- Permite **blocklist** (matcheo simple de palabras a bloquear).
- Funciona para texto e imágenes.

#### Ejemplo SDK Python (texto + blocklist)

```python
from azure.ai.contentsafety import ContentSafetyClient
from azure.ai.contentsafety.models import (
    AnalyzeTextOptions, TextBlocklist, TextBlocklistItem
)
from azure.core.credentials import AzureKeyCredential

client = ContentSafetyClient(endpoint, AzureKeyCredential(key))

# Analizar texto
texto = 'HOY SOY YO'
request = AnalyzeTextOptions(text=texto)
response = client.analyze_text(request)

# Crear blocklist
list_name = "lista_prohibida_ingenieria"
description = "Palabras que no permitimos en reportes técnicos"

client.create_or_update_text_blocklist(
    blocklist_name=list_name,
    options=TextBlocklist(blocklist_name=list_name, description=description)
)

terminos = ["palabra_prohibida_1", "competidor_x", "termino_inadecuado"]
items = [TextBlocklistItem(text=t) for t in terminos]

client.add_or_update_blocklist_items(
    blocklist_name=list_name,
    options={"blocklistItems": items}
)

# response.categories_analysis[].category/severity
# response.blocklists_match
```

#### Texto + imagen

```python
from azure.ai.contentsafety.models import AnalyzeTextOptions, AnalyzeImageOptions, ImageData

client = ContentSafetyClient(endpoint, AzureKeyCredential(key))

# Texto
request = AnalyzeTextOptions(text=text)
response = client.analyze_text(request)

# Imagen
request = AnalyzeImageOptions(image=ImageData(content=img_data))
response = client.analyze_image(request)
```

Salida típica:

```json
{
  "categoriesAnalysis": [
    { "category": "Hate", "severity": 0 },
    { "category": "SelfHarm", "severity": 0 },
    { "category": "Sexual", "severity": 0 },
    { "category": "Violence", "severity": 4 }
  ]
}
```

#### Ejemplo REST API

```python
url = f"{endpoint}/contentsafety/text:analyze?api-version=2023-10-01"
headers = {
    "Ocp-Apim-Subscription-Key": key,
    "Content-Type": "application/json"
}
payload = {
    "text": "Texto a analizar",
    "categories": ["Hate", "Violence"],
    "blocklistNames": [],
    "haltOnBlock": False
}
```

---

## Supervisión y monitoreo

### Azure Monitor

Estado actual, métricas, latencia, peticiones, tokens gastados. Permite configurar **alertas** sobre cualquier recurso y disparar **acciones** (notificaciones por correo, webhooks, etc.).

- **Azure Log Analytics:** historial detallado de logs. Hay que **habilitar el Diagnostic Settings** del recurso.
- **Service Health:** estado global de Azure.
- **Microsoft Sentinel:** SIEM. Detector de patrones / amenazas sobre los datos de Log Analytics. Por ejemplo, si alguien se conecta desde Rusia y un minuto después desde Lima, dispara una alerta. Soporta **acciones inmediatas** (playbooks).

### Event Hubs

Para actuar rápido. Por ejemplo, enviar los mensajes negativos detectados a un storage en un Data Lake.

### Diagnostic Settings

Es una opción dentro del recurso de AI Services. Se ataca a un storage; los logs se ven en la sección de **Metrics**. Para hacer consultas tipo SQL se usa **Log Analytics Workspace**.

### Application Insights

Para **datos de seguimiento** de cada solicitud, agregar métricas y comentarios del usuario. Recomendado para aplicaciones que consumen IA.

---

## Curiosidades y extras

- Crear un **Compute** y entrar a Jupyter directamente desde ahí (Azure ML).
- Los **SDKs** son librerías que llaman a una API por detrás para facilitar su uso. Te conectas con la **key** del servicio, y ya. No hay entrenamiento.
- Para Azure Translator: `from azure.ai.translation.text import TextTranslationClient`.
- Dentro del servicio hay una sección de **Keys & Endpoints**. Key = acceso, Endpoint = a dónde se llama (URL del API).
- **Transformers** = arquitectura base (motor) de las LLMs (los "autos de carrera").
- **IA tradicional** se enfoca más en decisiones y automatizaciones. **Gen AI** se enfoca en creación de contenido, innovación, diseño.
- Las **redes recurrentes** son secuenciales (van avanzando y tienen que recordar para no perder contexto). Las **Transformers** procesan en paralelo, lo que va a juego con los núcleos de GPU. **CUDA** es la API de NVIDIA para paralelismo en GPU.
- Las LLMs vectorizan información para extraer "el certificado de párrafos" (embeddings).
- Te cobran por **tokens de input y output**.
- **Posicional encoding** es necesario para mantener el orden de las palabras.
- **Multimodal** significa varios modos de entrada (audio, video, imagen, texto).
- Desde AI Studio, dentro del chat hay un botón para **desplegar una app** con LLMs. Solo hay que enlazarlo a una suscripción y resource group. Luego aparece como un **App Service**. El grounding inicial va a una variable de entorno llamada `OPENAI_MESSAGE`.

### Databricks y key vault

- Databricks **enmascara las rutas del Key Vault con un `scope`**. Ejemplo: en código `A1` → Databricks resuelve internamente a `https://vault-seguro-finanzas-norte.vault.azure.net/` y saca el secreto llamado `AZUL`.

### Databricks: `/dbfs` y rutas

`/dbfs` es la "zona gris" que permite a los comandos de `os` ver archivos de la nube.

- Con `dbutils`: `dbutils.fs.ls("dbfs:/mnt/datos")`.
- Con `os`: `os.listdir("/dbfs/mnt/datos")`.

| Característica | `os` (Python) | `dbutils.fs` (Databricks) |
| --- | --- | --- |
| **Alcance** | Local. Solo ve el nodo "driver". | Global/distribuido. Ve DBFS, ADLS (Azure), S3 (AWS), Unity Catalog. |
| **Capacidad** | Limitada por el disco del nodo (pocos GB). | Virtualmente ilimitada (Data Lake). |
| **Protocolo** | Rutas estándar de Linux (`/tmp/archivo.txt`). | Rutas de nube (`abfss://`, `s3://`, `dbfs:/`). |
| **Uso principal** | Importar librerías, variables de entorno, archivos temporales. | Mover archivos de datos, listar carpetas, borrar tablas. |

### Service Principal

Se crea como un usuario nuevo en Azure. Se le asignan permisos. Su ID se puede guardar como secreto para parametrizar código. En Databricks se registra con un alias y se asigna a los workspaces (P01, P02, etc.).

### Wheels (`.whl`)

- El **`.whl`** es un precompilado que tiene los requirements y el código.
- En Databricks: `pip install /ruta/al/archivo.whl` y queda disponible para `import`.
- También se puede enviar el wheel a una ruta fija del Data Lake.
- Dentro del `.ini`/`pyproject.toml` se configura el **entry point** para ejecutar un `.py` específico.

```toml
[project]
name = "data_pipeline"
version = "1.0.0"
dependencies = ["pandas", "requests"]

# ENTRY POINTS
[project.scripts]
# Nombre del Comando = "ruta.al.archivo:nombre_de_la_funcion"
correr-ventas = "data_pipeline.process_sales:ejecutar_carga_diaria"
```

### Data Lake Gen 2

- Es una cuenta de almacenamiento. Adentro están los **file systems / contenedores**.
- Otra cuenta distinta es la de tipo **Blob**.
- Data Lake permite dar permisos a **rutas específicas**.
- En cada cuenta de almacenamiento se establece el **tier de acceso** (`hot`, `cool`, `archive`).

### Lectura de archivos en C#

```csharp
File.OpenRead("C:\\imagenes\\perro.jpg");
```

---

## Preguntas tipo Microsoft Learn

- El **System Message** (prompt inicial) es para definir personalidad y qué hacer. **NO** tanto para meter orígenes de datos.
- **Azure AI Search** es minería de conocimiento. **No es conversacional**: solo busca el texto que necesitas. También extrae texto de imágenes. Para conversar usa **Azure OpenAI**. Para juntar ambos: **On Your Data** o **LangChain**.
- Para permitir **wildcards** en Azure AI Search se usa `"queryType": "full"`.
- Si sale **error de coincidencia**, es porque se está usando la **Key del API incorrecta**.
- "**Información externa**" usualmente hace referencia a **Web Grounding**.

### Funciones de Azure y Agentes

- Los **agentes** son LLMs con brazos (functions/APIs).
- **Function calling** permite que la IA rellene plantillas que sirven como parámetros de entrada.
- En `tools` la `description` indica qué hace la función para que el LLM la entienda.
- `tool_choice="auto"` deja que el LLM decida cuándo usar la función.
- Para que no use siempre la función, refuerza la regla en el `system message`.

### Image Analysis examples

- `VisualFeatureTypes.description` (SDK antiguo `azure-cognitiveservices-vision-computervision`).
- `VisualFeatures.CAPTION` (SDK nuevo `azure-ai-vision-imageanalysis`).

Ejemplo de descripción de imagen: "Un perro Golden Retriever saltando para atrapar un disco rojo en una playa llena de gente."

Tags: `["perro", "animal", "mamífero", "golden retriever", "playa", "arena", "cielo", "frisbee", "jugar", "al aire libre", "verano", "saltar", "divertido", "agua"]`

### Inicialización de clientes

- Se inicia el cliente con **credencial** (Key/AzureKeyCredential) al Azure AI Project y AI Search. Para Search y Video Indexer **se requiere storage**.
- Translator se inicializa con **región**.

### Estrategias de prompting

> Pregunta tipo: "¿Qué tres estrategias de ingeniería de preguntas debes tener en cuenta al probar la aplicación?"
>
> - Descriptivo
> - Específico
> - Orden

### Application Insights

Para **datos de seguimiento** por solicitud, métricas y comentarios del usuario.

---
