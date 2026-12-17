titulo: Gemini Live Duplex 1: la IA de Google que escucha, ve y habla a la vez
descripcion: Google presenta Gemini Live 1 y Gemini Live Duplex 1, modelos de voz y vídeo en tiempo real. El primero ya llega a la app de Gemini; el segundo, a AI Studio.
fecha: 2026-12-17
empresa: google
herramientas: gemini
fuentes: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/, https://deepmind.google/blog/introducing-gemini-live-duplex-1-and-gemini-live-1/

Google anunció el 16 de diciembre de 2026 **Gemini Live 1** y **Gemini Live Duplex 1**, dos modelos para conversar con la IA por voz y con vídeo en tiempo real. Comparten base con Gemini 4 Live, el modelo de voz que la compañía presentó a principios de mes. La novedad más llamativa es Duplex: según Google, es su primer modelo «full-duplex», capaz de ver, escuchar y hablar al mismo tiempo, sin esperar a que el usuario termine su turno.

## Qué ha anunciado Google

Según el blog oficial de Google, cada modelo tiene un papel distinto:

- **Gemini Live Duplex 1** está pensado como un colaborador en directo. Escucha mientras habla, acepta interrupciones y comentarios breves («ya», «vale») sin cortarse, suelta señales de atención como «mm-hmm» y puede intervenir por su cuenta, por ejemplo para señalar un error o rebatir una idea. También sigue mirando la cámara o la pantalla mientras habla. Está optimizado sobre todo para inglés y admite más de 2.000 voces.
- **Gemini Live 1** es la evolución del modelo de producción para agentes de voz: más de 70 idiomas, más de 2.000 voces, mejor finalización de tareas en varios idiomas y una narración más fluida mientras ejecuta llamadas a herramientas en varios pasos, evitando frases repetitivas como «déjame buscarlo».
- **Coste para desarrolladores:** ambos modelos admiten almacenamiento implícito de contexto, con un 95 % de descuento en los tokens de entrada que se reutilizan. Es relevante en sesiones largas de voz.

En cuanto a las cifras, Google afirma que Duplex ocupa el primer puesto del índice Speech-to-Speech de Artificial Analysis y que Live 1 es tercero; que Duplex lidera Full-Duplex-Bench v1.5 con una media del 88,4 %; y que Live 1 sube del 79,2 % al 88,0 % en Tau-Bench 3.0 Voice. **Todos estos datos proceden de la propia Google** (y de las pruebas que cita) y no los hemos verificado de forma independiente. La compañía presenta además LiveAV-Bench, un nuevo banco de pruebas propio para medir conversación con vídeo en directo.

Todo el audio generado lleva la marca de agua invisible SynthID, y Google dice haber adaptado sus pruebas de seguridad a este tipo de interacción continua.

## Por qué importa en España y Latinoamérica

Para el usuario hispanohablante hay dos lecturas distintas. **Gemini Live 1**, que ya se despliega en Gemini Live dentro de la aplicación móvil, es la que puede notarse primero: Google habla de más de 70 idiomas y de mejor voz y mejor ejecución de tareas, aunque el anuncio no detalla qué nivel alcanza cada idioma ni menciona España o Latinoamérica por separado.

**Duplex**, en cambio, está optimizado principalmente para inglés. Eso significa que, hoy, la conversación realmente simultánea es una promesa más cercana a quien la use en inglés que a quien quiera hablar en español. Por prudencia, no modificamos la fila de Gemini Live en [¿Funciona en España?](/funciona-en-espana/#gemini-live): el anuncio no incluye una confirmación expresa sobre España o la Unión Europea para estas versiones.

## Qué cambia en la práctica

- **Si usas Gemini Live en el móvil:** el despliegue de Gemini Live 1 es gradual («rolling out now», según Google). Puede tardar en llegar a tu cuenta. Google asegura que la aplicación gestionará tareas en segundo plano, como terminar un encargo después de colgar o dejar varias tareas pendientes a la vez.
- **Si quieres probar Duplex:** de momento está en Google AI Studio y a través de la API de Live (modelo `gemini-live-duplex-1`), no en la aplicación de Gemini. Es una vía pensada para quien programa o experimenta.
- **Si desarrollas agentes de voz:** el descuento por contexto en caché y la mejora en tareas multilingües son lo más práctico. Google cita integraciones con Agora, LiveKit, Pipecat, Stream Agents, Vercel y Fishjam. Consulta la página de precios de Google antes de calcular costes: el anuncio solo remite a ella.
- **Si te preocupa la privacidad:** una IA que mira la cámara o la pantalla mientras habla merece una revisión previa de [qué datos comparte](/guias/privacidad-en-ia/).

## La opinión de Radar IA

Que una IA deje de funcionar por turnos es un cambio real de experiencia: cualquiera que haya usado un asistente de voz conoce la frustración de que se calle al decirle «sí» a mitad de frase. Duplex ataca justo eso, y en vídeo, que es donde más útil puede ser, por ejemplo para pedir ayuda sobre algo que tienes delante. Pero en esta primera entrega mandan dos matices: el modelo más innovador está centrado en inglés y las pruebas que lo colocan en cabeza son de Google o de terceros que ella misma cita. Para el usuario de España y Latinoamérica, lo sensato es esperar a ver cómo se comporta en español antes de dar por hecho el salto. Puedes consultar planes y límites actuales en la [ficha de Gemini](/herramientas/gemini/).
