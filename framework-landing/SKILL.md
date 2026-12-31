---
name: framework-landing
description: Framework & Research to position a SaaS feature or module and prepare its landing page and GTM materials. Use with "Framework landing", "research para la landing de [feature]" or "framework de [feature]".
---

# Framework Landing — Framework & Research para features de SaaS

> Skill original creada por Luciana Gonella.

Proceso de research para posicionar una feature/módulo de un producto SaaS e informar la landing page y futuros materiales de GTM. El output es un documento con la estructura de abajo, tono de trabajo interno (no copy final). Para un benchmark general o exploratorio de narrativa, usar la skill **Benchmark Lu**.

## Paso 0 — Contexto de producto (SIEMPRE primero)

1. Preguntarle al usuario dónde está la documentación de producto (por ejemplo una base de features, una wiki, specs, product definition, roadmap o el help center del propio producto) y buscar ahí la feature. Buscar variantes del nombre en ES/PT/EN.
2. Identificar: ¿es un producto, un módulo o una feature? ¿De qué módulo depende? Status, ETA, specs (si hay product definition, manda en detalles técnicos).
3. Registrar el nombre canónico por idioma (ES/PT/EN). Si hay inconsistencias de nombres entre docs, marcarlas como pendiente.
4. **Regla de oro: separar hechos documentados de deducciones.** Todo lo que no esté literal en una fuente se marca como "inferencia — validar con PM". Nunca presentar una inferencia como hecho.
5. **Buscar si el módulo ya tiene propuesta de valor** hecha con la skill **propuesta-de-valor** (página "Desarrollo de value proposition: [módulo]"): en la conversación, en los docs del usuario y en el proyecto. Si no aparece, preguntarle al usuario si existe y dónde está. Si existe, reutilizar también su research y su benchmark, y completar solo lo que falte. Si está rotulada como versión preliminar, o si el research nuevo la contradice, avisarlo y preguntar antes de cambiarla.

## Paso 1 — Benchmark web (SIEMPRE, con links)

Definir con el usuario la lista de competidores (directos, regionales y referencias globales de messaging aunque no compitan directo). Si ya hay un benchmark hecho con **Benchmark Lu** o **propuesta-de-valor**, partir de esa lista. Buscar en la web cuáles tienen la feature y **pasar los links reales**.

Para cada competidor relevante buscar: landing/página de producto de la feature, artículos de help center (prueban que la feature existe de verdad) y contenido SEO/blog. Clasificar en: **la tienen** (con link), **solo contenido marketing** (a verificar en demo), **no la tienen** (gap = oportunidad; buscar en sus feature-request boards públicos, por ejemplo Canny). Citar todos los links.

Buscar siempre con las variantes del nombre de la feature en ES/PT/EN.

## Paso 2 — Armar el documento [Framework & Research]

1. **Objetivo del research** — 2-3 líneas: posicionar [feature] frente a buyers de [áreas], identificar pains, mensajes de valor, referencias competitivas y diferenciación para informar la landing y GTM.
2. **Referencias** — los links del benchmark web (Paso 1).
3. **🎯 Focal points:**
   - **👥 Target** — buyer persona real vs usuario final: (a) dueños/C-level, (b) gerentes/jefes de área (¿de qué áreas?), (c) usuarios que operan la feature día a día.
   - **🤕 Pains del Target** — pains narrativos con consecuencia de negocio + tabla `Pain | Qué le pasa al cliente` con quotes en primera persona. Preguntarle al usuario dónde tiene entrevistas, grabaciones de llamadas o feedback de clientes para sacar quotes reales; si son inventadas, marcarlas como hipótesis.
   - **⭐ Outcomes/Benefits del producto** — bullets + tabla `Pain del Target | Feature | Outcome (beneficio percibido)`. Solo features documentadas.
   - **⭐ Propuesta de Valor Unificada** — 3 líneas máx. Si en el Paso 0 apareció una propuesta de valor hecha con la skill **propuesta-de-valor**, usar esa tal cual, con link a la página, y no escribir otra. Si no existe, redactarla acá.
   - **⭐ Valor para la Empresa** — bullets con lógica causa = efecto ("X = Y = menos costos").
   - **⭐ Valor para el Usuario final** — bullets cortos.
   - **⭐ Mensajes Clave** — tabla `Feature | Beneficio madre | Mensaje | Evidencia`. Statements declarativos simples (NUNCA empezar con verbo imperativo), una oración, no técnicos.
     **MATRIZ de beneficios madre:** antes de redactar, clasificar cada feature en uno de estos:
     - **Ahorro de tiempo** — reduce tareas manuales, seguimiento, carga administrativa.
     - **Claridad / visibilidad** — permite ver estado, avance, responsables, datos en tiempo real.
     - **Control / cumplimiento** — evita errores, valida reglas, deja trazabilidad.
     - **Autonomía del usuario** — permite que la persona resuelva sola.
     - **Adopción / experiencia** — proceso más simple, guiado, accesible, mobile-first.
     - **Escalabilidad** — crecer sin sumar caos, herramientas o procesos manuales.
     - **Ahorro / previsibilidad de costos** — reduce o hace predecible un costo directo; habla el idioma de Finanzas.
     - **Reducción de riesgo** — baja la exposición legal, de auditoría o de datos.
     - **Retención / clima** — mejora la percepción de justicia y transparencia; reduce rotación y conflicto.
     Si una feature cae en dos, elegir el dominante y anotar el secundario. Si varios mensajes caen en el mismo, fusionarlos o buscar más diversidad de ángulos.
   - **📋 Benchmark** — tabla `Competidor | Enfoque principal | Lo útil para nosotros | Lo que conviene evitar` (analizar messaging, no solo features).
   - **⭐ Diferenciadores** — con la comparación explícita entre paréntesis ("X tiene, Y no").
   - **🧱 Estructura** — cómo estructuran sus páginas los competidores: secciones ordenadas por pain con los claims de cada una.
   - **Tono** — verbos que usan en H1/H2, qué comunican, preposiciones ("for", "without", etc.).

## Paso 3 — Action items

Cerrar con **✅ Action items** en checklist (`- [ ]`), agrupados bajo `### Validar con PM`, `### Competencia`, `### Research de clientes`, `### GTM y timing`, `### Naming y housekeeping`. Cada item arranca con un verbo, es autocontenido (qué + con quién/dónde) y entra en una línea; los bloqueantes para publicar la landing van primero y marcados **(bloqueante)**. Nunca escribir esta sección como párrafo corrido.

Incluir: positioning statement formal (formato Moore) y validación de categoría; competidores que ameritan battle card o demo de verificación; qué quotes son hipótesis a validar y qué falta preguntar a clientes; timing (¿shippeada o en desarrollo? → CTA demo vs waitlist); lista de todo lo marcado como inferencia y de los claims de compliance (los claims por país se escriben como capacidad configurable, no como promesa de cobertura, salvo doc que lo respalde).

## Reglas de estilo del output

- Español rioplatense, directo, sin adjetivos de relleno (o el idioma que pida el usuario).
- Copy propuesto: statements declarativos de una oración, no imperativos, no técnicos.
- Nomenclatura por idioma explícita (ES/PT/EN) si aplica.
- Todo link de fuente citado.
- Contenido de compliance o legal de un país va en materiales de ese país, no en el genérico.
- Entregar como archivo .md descargable, no solo en el chat.
