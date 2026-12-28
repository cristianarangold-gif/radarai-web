titulo: Google añade salvaguardas a Gemini para que no sirva para romper criptografía
descripcion: Google DeepMind actualiza su política de uso y activa filtros en Gemini contra el criptoanálisis dañino. Dice que el trabajo defensivo y educativo seguirá igual.
fecha: 2026-12-28
empresa: google
herramientas: gemini
fuentes: https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/, https://techcrunch.com/2026/12/27/google-says-its-adding-guardrails-to-prevent-gemini-from-weakening-cryptography/

Google DeepMind anunció el 27 de diciembre de 2026 que va a actualizar su política de usos prohibidos de la IA generativa y que ya ha empezado a desplegar salvaguardas específicas en sus modelos Gemini más recientes, que la compañía identifica como Carbon y Neon. El objetivo es que nadie pueda usar Gemini para romper esquemas criptográficos de uso generalizado. Afecta sobre todo a quien trabaja con seguridad y matemáticas, no al usuario de a pie.

## Qué ha anunciado Google DeepMind

Según el comunicado oficial de la compañía, los puntos clave son estos:

- **Política más explícita.** Google dice que ya prohibía usar sus modelos para ciberataques o para riesgos químicos, biológicos, radiológicos y nucleares, y que ahora aclara por escrito que reducir la seguridad de la criptografía de uso extendido también está vetado.
- **Salvaguardas técnicas en los modelos.** Han comenzado a desplegarse en los Gemini más recientes. Su finalidad es impedir que el modelo ayude a romper esquemas criptográficos, a debilitar las hipótesis de dificultad matemática en las que se apoyan o a reducir la distancia entre clases de complejidad computacional de forma que afecte a la criptografía.
- **Contexto de seguridad.** Google enmarca la medida en un aviso del 2 de diciembre de la NSA, la CISA y la Oficina del Director Nacional de Ciberseguridad de EE. UU., que pedía acelerar la migración al cifrado poscuántico. La compañía añade que se sumó, junto con otras siete empresas, a un compromiso para apoyar esa transición.
- **Efecto limitado, según Google.** La empresa afirma que ha cuidado el diseño para afectar a «un número limitado de peticiones muy concretas» y reconoce que estos filtros pueden provocar rechazos innecesarios que seguirá corrigiendo.

Lo que Google dice que seguirá funcionando: portar código a criptografía poscuántica, asegurar software con bibliotecas criptográficas, hacer revisiones de seguridad, reescribir partes de un sistema para reforzarlo, estudiar criptografía y criptoanálisis a nivel de manual, y generar o comprobar demostraciones matemáticas. Como ejemplo cita su trabajo para verificar formalmente el protocolo de Signal con AlphaProof Code.

## Por qué importa en España y Latinoamérica

La criptografía sostiene la banca en línea, el certificado digital, el DNI electrónico, las VPN corporativas o las actualizaciones de software, y esos estándares son los mismos a ambos lados del Atlántico. Que un laboratorio como Google decida limitar de forma expresa lo que su modelo puede hacer en este terreno indica hacia dónde va la industria: capacidades de IA tratadas como material sensible, con reglas específicas por sector.

Para los profesionales hispanohablantes de la ciberseguridad hay una lectura práctica. Los equipos de seguridad de bancos, administraciones y pymes que usen [Gemini](/herramientas/gemini/) para auditar código o planificar la migración a algoritmos poscuánticos deberían poder seguir haciéndolo, según Google. La compañía no ha detallado, sin embargo, cómo se comportan los filtros en español ni si hay diferencias por región, y tampoco ha publicado una lista de peticiones bloqueadas. Por eso no tocamos nuestra tabla de disponibilidad: Google no habla de países ni de planes.

Este anuncio enlaza con la declaración conjunta de OpenAI y Anthropic de principios de mes, que ya contamos en nuestra [noticia sobre las debilidades en la criptografía de internet](/noticias/openai-anthropic-debilidades-criptografia-internet/).

## Qué cambia en la práctica

Para quien usa Gemini a diario, para escribir, resumir, programar o estudiar, **no cambia nada apreciable**. Los filtros apuntan a un tipo de petición muy específico: intentar que el modelo encuentre formas de atacar cifrados de uso común.

Si trabajas en seguridad, investigación o docencia, estas son las pautas razonables:

- **Espera algún rechazo puntual.** Google admite que los filtros pueden equivocarse. Si una consulta legítima sobre criptografía te sale rechazada, reformúlala indicando el contexto defensivo o educativo.
- **No cambia la política de tu contrato.** El aviso afecta a la política de usos prohibidos y a los modelos; no hemos encontrado en la fuente oficial ningún cambio de precios, planes ni funciones.
- **Mantén tu plan de migración.** Que la IA pueda acelerar el criptoanálisis es el motivo del aviso de las agencias estadounidenses. Si gestionas sistemas, pregunta a tu proveedor por su calendario de transición a criptografía poscuántica. Para el uso cotidiano de asistentes con datos sensibles, repasa nuestra guía de [privacidad en IA](/guias/privacidad-en-ia/).

## La opinión de Radar IA

Nos parece una medida razonable y bien explicada: Google describe qué bloquea, qué no y reconoce abiertamente que habrá falsos positivos. Esa franqueza es poco habitual y ayuda a quien depende de la herramienta para trabajar.

También hay límites que señalar. Se trata de una declaración de la propia empresa: no sabemos cuántas peticiones se rechazan ni con qué criterio exacto, y es difícil evaluar desde fuera si una frontera tan fina entre investigación legítima y ataque puede mantenerse con filtros automáticos. Además, la salvaguarda solo cubre a Gemini; no impide que otros modelos, incluidos los abiertos, se usen para lo mismo.

Lo más relevante es el patrón: tres grandes laboratorios han reaccionado en pocas semanas al mismo riesgo. Para el lector hispanohablante, la conclusión práctica sigue siendo la de siempre: mantener todo actualizado y exigir a quien custodia nuestros datos un plan claro hacia el cifrado poscuántico.
