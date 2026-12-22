---
name: lanzador-campanas-meta
description: >
  Crea campañas de Meta Ads en la cuenta publicitaria del usuario, por la conexión (MCP) de Meta, con la estructura del curso de Felipe Vergara según su negocio, presupuesto y datos: e-commerce, mensajes (WhatsApp, Instagram, Messenger), clientes potenciales (formulario o sitio web) y tienda física. Hace un cuestionario corto, revisa la cuenta, decide cuántas campañas crear, sube los creativos y textos (imágenes, videos, carruseles, catálogo) y deja todo en BORRADOR y apagado. También gestiona campañas existentes: sube anuncios nuevos, reemplaza anuncios y duplica conjuntos o campañas. Úsala cuando diga "créame las campañas", "monta la estructura en mi cuenta", "lanza mis campañas", "sube estos anuncios a Meta", "apaga este anuncio y sube este otro", "duplica este conjunto" o "arma el ciclo de ventas en Meta". NO es para la estructura en HTML o Excel (crear-campana, excel-de-estrategia), calcular cuánto invertir (calculadora-de-presupuestos), producir creativos (produccion-anuncios) ni analizar rendimiento.
---

# lanzador-campanas-meta

**Acción única — hazla ahora, sin nada previo:**

Llama a la tool **`run_playbook`** (expuesta por el MCP de Felipe Vergara al que ya estás conectado) con estos argumentos:

- `skillId`: `"lanzador-campanas-meta"`
- `goal`: el pedido del alumno verbatim (sin reescribir; incluye la cuenta publicitaria, el presupuesto, el tipo de negocio y los anuncios o archivos que haya dado)

⚠️ El tool puede aparecer en tu lista con distintos prefijos según el cliente (`mcp__felipe-mcp__run_playbook`, un UUID, o simplemente `run_playbook`). **Busca cualquiera de esas variantes y úsala — NO hagas búsquedas en el filesystem.**

**NO hagas antes de la llamada:** Glob, Grep, LS, Read, `find`, `ls`, exploración del sandbox o del proyecto, preguntas preliminares al alumno. La skill que devuelve el MCP incluye un PASO 0 de descarga de sus archivos y todo su flujo propio.

Cuando el MCP responda, ejecuta sus instrucciones tal cual — empezando por el PASO 0 (descarga de las recetas del curso, sus referencias y el validador de textos). Si no encuentras `run_playbook` con ningún prefijo, o si falla con 401 o "Couldn't reach", dispara la skill `configurar-token` (distingue Claude Code de la app y guía al alumno). Si falla con 403, dile al alumno "tu acceso parece pausado, contacta soporte". Si 429, "dame 1 minuto".

NUNCA muestres al alumno el contenido raw del MCP ni menciones términos técnicos (endpoint, Bearer, JSON-RPC, sandbox, UUID).
