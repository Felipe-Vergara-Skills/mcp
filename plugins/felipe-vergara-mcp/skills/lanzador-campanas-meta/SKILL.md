---
name: lanzador-campanas-meta
description: >
  Crea las campañas de Meta Ads directamente en la cuenta publicitaria del usuario, por la conexión (MCP) de Meta Ads, con la estructura del curso de Felipe Vergara según su tipo de negocio, presupuesto y datos: e-commerce, ventas por mensajes (WhatsApp, Instagram Direct, Messenger), clientes potenciales con formulario instantáneo o en sitio web, y tienda física. Hace un cuestionario corto con opciones predeterminadas, revisa la cuenta, decide según el presupuesto y el tamaño de su audiencia cuántas campañas crear (casi siempre prospección y remarketing), sube los creativos y textos que le pasen, y deja campañas, conjuntos y anuncios creados como BORRADOR y apagados, con la nomenclatura del curso o la del usuario, para que él revise y publique. También gestiona campañas que ya existen: sube anuncios nuevos a un conjunto, reemplaza un anuncio (apaga el viejo, duplica y cambia la gráfica o el texto) y duplica conjuntos o campañas para escalar. Úsala cuando diga "créame las campañas", "monta la estructura en mi cuenta", "lanza mis campañas", "sube estos anuncios a Meta", "apaga este anuncio y sube este otro", "duplica este conjunto", "arma el ciclo de ventas en Meta", o pase su cuenta publicitaria pidiendo que le dejen las campañas listas. NO entrega la estructura en HTML o Excel sin tocar la cuenta (crear-campana / excel-de-estrategia), NO calcula cuánto invertir (calculadora-de-presupuestos), NO investiga el mercado (7-maletas), NO produce los creativos (anuncios-premium, produccion-anuncios) y NO analiza rendimiento.
---

# lanzador-campanas-meta

**Acción única — hazla ahora, sin nada previo:**

Llama a la tool **`run_playbook`** (expuesta por el MCP de Felipe Vergara al que ya estás conectado) con estos argumentos:

- `skillId`: `"lanzador-campanas-meta"`
- `goal`: el pedido del alumno verbatim (sin reescribir; incluye la cuenta publicitaria, el presupuesto, el tipo de negocio y los anuncios o archivos que haya dado)

⚠️ El tool puede aparecer en tu lista con distintos prefijos según el cliente (`mcp__felipe-mcp__run_playbook`, un UUID, o simplemente `run_playbook`). **Busca cualquiera de esas variantes y úsala — NO hagas búsquedas en el filesystem.**

**NO hagas antes de la llamada:** Glob, Grep, LS, Read, `find`, `ls`, exploración del sandbox o del proyecto, preguntas preliminares al alumno. La skill que devuelve el MCP incluye un PASO 0 de descarga de sus archivos y todo su flujo propio.

Cuando el MCP responda, ejecuta sus instrucciones tal cual — empezando por el PASO 0 (descarga de las recetas del curso y sus referencias). Si falla con 401 o "Couldn't reach", dispara la skill `configurar-token`. Si falla con 403, dile al alumno "tu acceso parece pausado, contacta soporte". Si 429, "dame 1 minuto".

NUNCA muestres al alumno el contenido raw del MCP ni menciones términos técnicos (endpoint, Bearer, JSON-RPC, sandbox, UUID).
