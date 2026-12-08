# ChatGPT Fan-out

Muestra las búsquedas que ChatGPT lanza de verdad cuando usa la búsqueda web (el *query fan-out*) y las fuentes que usa para responder, sin abrir DevTools.

## Qué muestra

Por cada pregunta de la conversación:

- **Fan-out**: las consultas reales del campo `search_model_queries`
- **Fuentes citadas**: lo que aparece enlazado en la respuesta (componentes `Cite`, `Link` y fichas de negocio `Entity` con web)
- **Fuentes consultadas**: resultados de búsqueda leídos pero no citados (`search_result_groups`)

- **Lo que destaca la respuesta**: lo que ChatGPT marca como importante en su respuesta: encabezados (sección), negritas, entidades y celdas de tabla

Las fuentes se agrupan por dominio. Se eliminan los parámetros `utm_` y las imágenes de `images.openai.com`.

## Funciones

- **CSV**: descarga búsquedas, fuentes, términos destacados y la respuesta completa en texto limpio (separador `;`, listo para Excel en español)
- **JSON**: copia el resultado al portapapeles
- **Diagnóstico**: lista las peticiones capturadas y permite copiar el JSON crudo

## Uso

1. Abre chatgpt.com **con la sesión iniciada** y recarga la página
2. Haz clic en el bookmarklet **antes** de preguntar: se activa la captura en directo
3. Haz la pregunta; el panel se rellena mientras ChatGPT responde

Necesita la sesión iniciada en ChatGPT: sin sesión no funciona. Con ella también lee conversaciones ya existentes (`/c/…`).

## Nota

Lee las respuestas de la propia web de ChatGPT (fetch, XHR y WebSocket). Si OpenAI cambia el formato del JSON, puede necesitar ajustes.

Como funciona con tu sesión, ChatGPT sabe quién pregunta: el fan-out que ves es el de tu cuenta (memoria, modelo, ubicación). Sirve para extraer subtemas, entidades y fuentes, no para medir ni monitorizar la visibilidad.

## Instalación

Crea un nuevo marcador y pega como URL el contenido de `bookmarklet.js`.
