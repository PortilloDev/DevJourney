---
feature: api-contenido-mcp
estado: aprobada
creada: 2026-11-25
aprobada: 2026-11-26
---

# Servidor MCP para crear y editar contenido

## Por qué

Hoy la única forma de dar de alta posts y challenges es el panel de Filament. Un
agente (Claude Code, Claude Desktop) solo puede hacerlo manejando el navegador e
inyectando estado de Livewire, lo que es frágil —el slug se regenera desde el
título, los ids de tags hay que buscarlos a mano— y no deja rastro de qué se
escribió por esa vía. Un servidor MCP en la propia aplicación, protegido por un
token, permite crear, editar y consultar contenido con validación y con los mismos
efectos que el panel.

## Requisitos

### R1 — Acceso solo con token

El sistema DEBE rechazar con `401` toda petición al servidor MCP que no incluya el token configurado como credencial `Bearer`.

**Escenario R1-E1:** DADO un token configurado / CUANDO se envía una petición al servidor MCP sin cabecera `Authorization` / ENTONCES responde `401` y no se ejecuta ninguna herramienta

**Escenario R1-E2:** DADO un token configurado / CUANDO se envía una petición con un token distinto / ENTONCES responde `401` y no se ejecuta ninguna herramienta

**Escenario R1-E3:** DADO un token configurado / CUANDO se envía una petición con ese token que lista las herramientas / ENTONCES responde con la lista de herramientas disponibles

### R2 — Cerrado si no hay token

El sistema NO DEBE aceptar peticiones al servidor MCP cuando no hay ningún token configurado, en ningún entorno.

**Escenario R2-E1:** DADO que no hay token configurado / CUANDO se envía una petición con cualquier cabecera `Authorization` / ENTONCES responde `401` y no se ejecuta ninguna herramienta

### R3 — Crear un post

El sistema DEBE crear un post a partir de título, cuerpo en Markdown, extracto, título y descripción SEO, categoría, tags, nivel de inglés, estado, fecha de publicación y destacado, y devolver su slug, su URL pública, su estado y su fecha de publicación.

**Escenario R3-E1:** DADO datos válidos con estado publicado y fecha pasada / CUANDO se invoca la herramienta de crear post / ENTONCES el post existe con esos datos, la respuesta incluye su slug y su URL, y la URL pública del post responde `200` con el Markdown renderizado

**Escenario R3-E2:** DADO datos válidos con estado borrador / CUANDO se invoca la herramienta de crear post / ENTONCES el post existe en borrador y su URL pública responde `404`

### R4 — Slug respetado

El sistema DEBE usar el slug indicado en la petición tal cual y, si no se indica, generarlo a partir del título.

**Escenario R4-E1:** DADO un slug indicado distinto del que se derivaría del título / CUANDO se crea el contenido / ENTONCES el contenido queda con exactamente el slug indicado

**Escenario R4-E2:** DADO un slug ya usado por otro contenido del mismo tipo / CUANDO se intenta crear con ese slug / ENTONCES se devuelve un error de validación sobre el slug y no se crea nada

### R5 — Categoría y tags por nombre

El sistema DEBE resolver la categoría por su slug y los tags por su nombre, creando los tags que no existan.

**Escenario R5-E1:** DADO un tag existente y un nombre de tag que no existe / CUANDO se crea un post con ambos / ENTONCES el post queda asociado a los dos tags y el tag nuevo existe una sola vez

**Escenario R5-E2:** DADO un slug de categoría que no existe / CUANDO se intenta crear un post con él / ENTONCES se devuelve un error de validación sobre la categoría y no se crea nada

### R6 — Crear un challenge

El sistema DEBE crear un challenge a partir de título, enunciado, solución y explicación en Markdown, tema, dificultad, nivel de inglés, tags, estado y fecha de publicación, y devolver su slug, su URL pública y su estado.

**Escenario R6-E1:** DADO datos válidos con estado publicado y fecha pasada / CUANDO se invoca la herramienta de crear challenge / ENTONCES el challenge existe con esos datos y su URL pública responde `200`

### R7 — Edición parcial por slug

El sistema DEBE actualizar un post o un challenge identificado por su slug modificando únicamente los campos enviados.

**Escenario R7-E1:** DADO un post publicado / CUANDO se actualiza enviando solo un extracto nuevo / ENTONCES el extracto cambia y el resto de campos, incluidos tags, categoría y fecha, se conservan

**Escenario R7-E2:** DADO un slug que no existe / CUANDO se intenta actualizar / ENTONCES se devuelve un error de contenido no encontrado y no cambia nada

### R8 — Consulta de contenido y catálogos

El sistema DEBE permitir listar posts y challenges (con filtro opcional por estado), leer un post o un challenge completo por su slug, y listar las categorías, los temas y dificultades de challenge, los niveles de inglés y los tags disponibles.

**Escenario R8-E1:** DADO posts en borrador y publicados / CUANDO se listan los posts filtrando por borrador / ENTONCES la respuesta contiene solo los borradores, con slug, título, estado y fecha

**Escenario R8-E2:** DADO un post existente / CUANDO se lee por su slug / ENTONCES la respuesta incluye su Markdown, su categoría y sus tags tal como están guardados

### R9 — Validación sin efectos parciales

El sistema DEBE rechazar datos inválidos con un mensaje por campo y sin crear ni modificar nada.

**Escenario R9-E1:** DADO una petición con un nivel de inglés que no existe y sin cuerpo / CUANDO se intenta crear un post / ENTONCES la respuesta indica el error de ambos campos y no existe ningún post nuevo

### R10 — Mismos efectos que el panel

El sistema DEBE producir al guardar por esta vía los mismos efectos que al guardar desde el panel: Markdown prerenderizado, minutos de lectura, invalidación de la caché pública e indexado para el chat.

**Escenario R10-E1:** DADO una página pública servida desde la caché / CUANDO se publica un post nuevo por el servidor MCP / ENTONCES la siguiente carga del listado del journal incluye el post nuevo

**Escenario R10-E2:** DADO un post creado por el servidor MCP / CUANDO se consulta / ENTONCES tiene el HTML renderizado y los minutos de lectura calculados

### R11 — Sin borrado

El sistema NO DEBE ofrecer ninguna operación de borrado de contenido a través del servidor MCP.

**Escenario R11-E1:** DADO el servidor MCP / CUANDO se listan sus herramientas / ENTONCES ninguna permite borrar contenido

**Escenario R11-E2:** DADO un post existente / CUANDO se invoca una herramienta de borrado inexistente con su slug / ENTONCES se devuelve un error y el post sigue existiendo

### R12 — Rastro de las escrituras

El sistema DEBERÍA registrar en el log de aplicación cada creación o edición hecha por el servidor MCP, indicando el tipo de contenido, el slug y la operación.

**Escenario R12-E1:** DADO una creación de post por el servidor MCP / CUANDO termina / ENTONCES el log de aplicación tiene una entrada con el tipo, el slug y la operación, y sin el token

### R13 — Límite de frecuencia

El sistema DEBE limitar el número de peticiones por minuto al servidor MCP y responder `429` al superarlo.

**Escenario R13-E1:** DADO un cliente que ya agotó el límite por minuto / CUANDO envía otra petición válida / ENTONCES responde `429`

## Fuera de alcance

- Conector remoto para claude.ai con OAuth (spec posterior; este servidor queda
  preparado para ello).
- Un API REST/JSON aparte del servidor MCP.
- Borrar contenido, cambiar el slug de un contenido existente o archivarlo
  masivamente.
- Imágenes destacadas, documentos de referencia, proyectos e hitos.
- Vincular challenges con posts.
- Varios tokens, tokens por usuario o gestión de tokens desde el panel.

## Enmiendas

(ninguna)
