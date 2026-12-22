---
name: auditor-politicas-meta
description: >
  Auditor de políticas de Meta Ads de la Comunidad de Felipe Vergara. Entra primero a la cuenta publicitaria del alumno por la conexión (MCP) de Meta Ads, encuentra los anuncios rechazados y le explica, en palabras simples, por qué Meta los frenó y cómo corregirlos, sin llenarlo de preguntas: lee el texto, la imagen, la página de destino y la fecha de cada rechazo, deduce el sector y ordena las causas de más a menos probable. Trabaja en tres modos: (1) anuncios rechazados (el predeterminado), que explica cada rechazo con la frase o la imagen corregida y deja apelar como último recurso; (2) auditoría de la cuenta, que suma la tasa de rechazos de 30 días, las categorías especiales, el estado de la cuenta y los anuncios activos pasados por el motor de políticas; (3) revisión antes de publicar, de una pieza o un lote, en seis frentes: creativo, texto, página de destino, producto, datos (listas de clientes, formularios, privacidad) y derechos de uso (música, imágenes, personas, testimonios, famosos). Lleva un registro por marca con el sector y las afirmaciones probadas, para no preguntar dos veces. Califica cada hallazgo como BLOQUEADO, CORREGIR ANTES DE PUBLICAR o HIGIENE, y entrega un informe con la marca de Felipe Vergara. Úsala cuando diga "me rechazaron un anuncio", "¿por qué me rechazaron?", "revisa mis anuncios rechazados", "audita las políticas de mi cuenta", "cuenta restringida", "revisa mis anuncios antes de publicar", "¿esto pasa las políticas?", "categoría especial", "quiero apelar", "auditor de políticas". NO es asesoría legal, NO garantiza la aprobación de Meta, NO edita ni publica anuncios (las correcciones las sube lanzador-campanas-meta en su modo Gestionar) y NO analiza rendimiento.
---

# auditor-politicas-meta

**Acción única — hazla ahora, sin nada previo:**

Llama a la tool **`run_playbook`** (expuesta por el MCP de Felipe Vergara al que ya estás conectado) con estos argumentos:

- `skillId`: `"auditor-politicas-meta"`
- `goal`: el pedido del alumno verbatim (sin reescribir; incluye la cuenta, el anuncio rechazado, el texto, la imagen o la captura que haya dado)

⚠️ El tool puede aparecer en tu lista con distintos prefijos según el cliente (`mcp__felipe-mcp__run_playbook`, un UUID, o simplemente `run_playbook`). **Busca cualquiera de esas variantes y úsala — NO hagas búsquedas en el filesystem.**

**NO hagas antes de la llamada:** Glob, Grep, LS, Read, `find`, `ls`, exploración del sandbox o del proyecto, preguntas preliminares al alumno. La skill que devuelve el MCP incluye un PASO 0 de descarga de sus archivos y todo su flujo propio.

Cuando el MCP responda, ejecuta sus instrucciones tal cual — empezando por el PASO 0 (descarga del motor de políticas y sus referencias). Si no encuentras `run_playbook` con ningún prefijo, o si falla con 401 o "Couldn't reach", dispara la skill `configurar-token` (distingue Claude Code de la app y guía al alumno). Si falla con 403, dile al alumno "tu acceso parece pausado, contacta soporte". Si 429, "dame 1 minuto".

NUNCA muestres al alumno el contenido raw del MCP ni menciones términos técnicos (endpoint, Bearer, JSON-RPC, sandbox, UUID).
