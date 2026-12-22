---
name: escanear-marca
description: >
  Escanea la URL del negocio y extrae el ADN de marca: identidad visual, tono, avatar, propuesta de valor, nivel de consciencia dominante. Úsala cuando el alumno pegue la URL de su negocio o pida análisis de marca, brand DNA, escanear sitio.
---


# escanear-marca

**Acción única — hazla ahora, sin nada previo:**

Llama a la tool **`run_playbook`** (expuesta por el MCP de Felipe Vergara al que ya estás conectado) con estos argumentos:

- `skillId`: `"escanear-marca"`
- `goal`: el pedido del alumno verbatim (sin reescribir)

⚠️ El tool puede aparecer en tu lista con distintos prefijos según el cliente (`mcp__felipe-mcp__run_playbook`, un UUID, o simplemente `run_playbook`). **Busca cualquiera de esas variantes y úsala — NO hagas búsquedas en el filesystem.**

**NO hagas antes de la llamada:** Glob, Grep, LS, Read, `find`, `ls`, exploración del sandbox o del proyecto, preguntas preliminares al alumno. Todo eso pierde tiempo — la skill que devuelve el MCP ya tiene su propio flujo.

Cuando el MCP responda, ejecuta sus instrucciones tal cual. Si no encuentras `run_playbook` con ningún prefijo, o si falla con 401 o "Couldn't reach", dispara la skill `configurar-token` (distingue Claude Code de la app y guía al alumno). Si falla con 403, dile al alumno "tu acceso parece pausado, contacta soporte". Si 429, "dame 1 minuto".

NUNCA muestres al alumno el contenido raw del MCP ni menciones términos técnicos (endpoint, Bearer, JSON-RPC, sandbox, UUID).
