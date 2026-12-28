---
name: columnas-automaticas-meta
description: >
  Deja las columnas de Meta Ads (Ads Manager) puestas y en orden, con exactamente las que Felipe enseña en Skool (módulo 6 > Columnas): lee la cuenta por la conexión (MCP) de Meta, detecta si sus campañas son de Ventas, Interacción (mensajes por WhatsApp, Messenger, Instagram Direct), Clientes Potenciales (formulario o sitio web) o Reconocimiento, y entrega un enlace que abre Ads Manager con esas columnas en el orden de la clase (uno por tipo en cuentas mixtas). Sirve para una o varias cuentas. Úsala cuando digan "ponme las columnas", "organiza las columnas de Meta", "configura las columnas de Ads Manager", "qué columnas uso en Meta", "pásame el enlace de columnas", "columnas de ventas / interacción / clientes potenciales / reconocimiento" o "las columnas de la clase". Solo lee la cuenta: no crea ni cambia campañas ni abre Ads Manager con el navegador. NO es para Google Ads (columnas-google-ads) ni analiza el rendimiento.
---

# columnas-automaticas-meta

**Acción única — hazla ahora, sin nada previo:**

Llama a la tool **`run_playbook`** (expuesta por el MCP de Felipe Vergara al que ya estás conectado) con estos argumentos:

- `skillId`: `"columnas-automaticas-meta"`
- `goal`: el pedido del alumno verbatim (sin reescribir; incluye el nombre o el número de la cuenta publicitaria y el orden de columnas si lo pidió)

⚠️ El tool puede aparecer en tu lista con distintos prefijos según el cliente (`mcp__felipe-mcp__run_playbook`, un UUID, o simplemente `run_playbook`). **Busca cualquiera de esas variantes y úsala — NO hagas búsquedas en el filesystem.**

**NO hagas antes de la llamada:** Glob, Grep, LS, Read, `find`, `ls`, exploración del sandbox o del proyecto, preguntas preliminares al alumno. La skill que devuelve el MCP incluye un PASO 0 de descarga de sus archivos y todo su flujo propio.

Cuando el MCP responda, ejecuta sus instrucciones tal cual — empezando por el PASO 0 (descarga del script que arma los enlaces y de los juegos de columnas). Si no encuentras `run_playbook` con ningún prefijo, o si falla con 401 o "Couldn't reach", dispara la skill `configurar-token` (distingue Claude Code de la app y guía al alumno). Si falla con 403, dile al alumno "tu acceso parece pausado, contacta soporte". Si 429, "dame 1 minuto".

NUNCA muestres al alumno el contenido raw del MCP ni menciones términos técnicos (endpoint, Bearer, JSON-RPC, sandbox, UUID).
