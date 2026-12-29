---
name: alpha-prompt
description: >
  Writes a brand's Alpha Prompt: its visual world, so every image and video looks like the same brand. Needs a folder of ~10 reference images of the look (required) plus brand context from any source: brand manual, website, social profiles or a conversation (no website needed; brands that sell only on WhatsApp and Instagram are a normal case). From one reading of the references it delivers the Alpha PAGE (for anything that reads it and writes its own prompts: the Ad Wizard Brain page "Alpha Prompt", Looki, a Claude or GPT project) and the STYLE LOCK (a short block pasted in front of each scene, which produccion-anuncios uses), and proves the page with a free same-world test. Talks Spanish by default. Use when they say alpha prompt, ADN visual, mundo visual de la marca, sistema visual, "que todas las imágenes se vean iguales", convertir o actualizar el Alpha de una marca, /alpha-prompt. Does not generate images and does not write the prompt of each image.
---

# alpha-prompt

**Acción única — hazla ahora, sin nada previo:**

Llama a la tool **`run_playbook`** (expuesta por el MCP de Felipe Vergara al que ya estás conectado) con estos argumentos:

- `skillId`: `"alpha-prompt"`
- `goal`: el pedido del alumno verbatim (sin reescribir; incluye la marca, la carpeta de imágenes de referencia y la web o las redes si las dio)

⚠️ El tool puede aparecer en tu lista con distintos prefijos según el cliente (`mcp__felipe-mcp__run_playbook`, un UUID, o simplemente `run_playbook`). **Busca cualquiera de esas variantes y úsala — NO hagas búsquedas en el filesystem.**

**NO hagas antes de la llamada:** Glob, Grep, LS, Read, `find`, `ls`, exploración del sandbox o del proyecto, preguntas preliminares al alumno. La skill que devuelve el MCP incluye un PASO 0 de descarga de sus archivos y todo su flujo propio.

Cuando el MCP responda, ejecuta sus instrucciones tal cual — empezando por el PASO 0 (descarga de los scripts que revisan el moodboard y el Alpha, y de sus guías). Si no encuentras `run_playbook` con ningún prefijo, o si falla con 401 o "Couldn't reach", dispara la skill `configurar-token` (distingue Claude Code de la app y guía al alumno). Si falla con 403, dile al alumno "tu acceso parece pausado, contacta soporte". Si 429, "dame 1 minuto".

NUNCA muestres al alumno el contenido raw del MCP ni menciones términos técnicos (endpoint, Bearer, JSON-RPC, sandbox, UUID).
