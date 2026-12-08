---
titulo: GitHub lanza Copilot Fusion: un agente de código que elige el modelo en cada paso
descripcion: Copilot Fusion, ya disponible en todos los planes de Copilot, decide en cada turno qué modelos usar y con qué esfuerzo. Qué promete GitHub, cuánto cuesta y qué hay que matizar.
fecha: 2026-12-08
empresa: github-copilot
herramientas: github-copilot
fuentes: https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/
---

GitHub anunció el 7 de diciembre de 2026 la disponibilidad general de **Copilot Fusion**, una nueva opción dentro de [GitHub Copilot](/herramientas/github-copilot/) que no es un modelo, sino un sistema que decide, paso a paso, qué modelos de IA intervienen en una tarea de programación y con qué nivel de razonamiento. Según la compañía, nace del proyecto de investigación HydraFusion y ya está disponible en todos los planes de Copilot. Las cifras de rendimiento y coste que siguen proceden de GitHub y de las pruebas que la propia empresa cita; no las hemos verificado por nuestra cuenta.

## Qué ha anunciado GitHub

El punto de partida es un problema práctico: una tarea de programación de una hora puede implicar cientos de llamadas a un modelo, y la mayoría son rutinarias (leer un archivo, lanzar un test, corregir una importación). Mandarlas todas al modelo más potente sale caro; mandarlas todas a uno barato puede hacer fallar los pasos difíciles. Fusion intenta distinguirlos en cada turno.

Para ello elige un «plan» con tres posibles formas de trabajar, según GitHub:

- **Single:** un solo modelo resuelve el turno. Es lo que ocurre en la mayoría de los casos.
- **Cascade:** un modelo eficiente intenta la tarea y un juez de solo lectura puntúa el resultado de 1 a 5; con 3 o más se acepta, y con menos se pasa el trabajo a un modelo más fuerte.
- **Critique:** un modelo redacta, hasta tres críticos de otra familia de modelos lo revisan y el autor original corrige.

El usuario solo elige un nivel de esfuerzo: **Standard** para ediciones y consultas cotidianas, **High** para la mayoría del trabajo de desarrollo y depuración, y **Max** para refactorizaciones largas, migraciones o tareas difíciles de terminal. GitHub añade que los administradores pueden decidir qué modelos puede usar Fusion y fijarlo como opción por defecto.

En cuanto a resultados, GitHub destaca que Fusion Max ocupa el primer puesto, con 60 puntos, en el Coding Agent Index v2.1 de Artificial Analysis (evaluación del 4 de diciembre), con un coste por tarea de 4,13 dólares frente a los 12,61 de Claude Code con Claude Opus 5.5 y los 15,47 de Claude Code con Claude Fable 5.2. También afirma haber logrado un 71,2 % en Terminal-Bench 4.1. Conviene leerlo con cautela: la diferencia en la puntuación global es de uno o dos puntos sobre sus rivales, y la ventaja se concentra, según la propia GitHub, en tareas largas y verificables de terminal. Además, la empresa reconoce que en conversaciones de varios turnos ningún flujo con varios modelos mejoró al mejor modelo individual.

## Por qué importa en España y Latinoamérica

Para quien programa en español, ya sea por trabajo, como autónomo o en una startup, el gasto en agentes de código se ha convertido en una partida real, y se factura en dólares. Un sistema que promete bajar el coste por tarea sin perder calidad tiene interés directo, sobre todo en equipos pequeños donde cada mes cuenta.

El anuncio no menciona disponibilidad por países ni por regiones, así que no podemos confirmar si hay alguna limitación en España, la UE o Latinoamérica; no hemos tocado nuestra tabla de [¿Funciona en España?](/funciona-en-espana/) por ese motivo. GitHub afirma que está en todos los planes de Copilot, pero no detalla excepciones.

## Qué cambia en la práctica

Para probarlo basta actualizar el cliente de Copilot, abrir el selector de modelos y elegir Copilot Fusion con un nivel de esfuerzo. Lo importante es el modelo de cobro, según GitHub: se factura cada modelo que Fusion utiliza a su tarifa estándar, no un precio fijo propio. Hasta el 31 de diciembre de 2026, los planes de pago tienen un 30 % de descuento sobre esos costes. Es decir, el coste final depende de qué plan elija el sistema en cada turno, y no hay una cifra cerrada por adelantado.

Conviene también tener presente que GitHub compara costes a precios de lista de la API, sin descuentos ni suscripciones, de modo que lo que pague un usuario con un plan concreto puede no parecerse al ahorro anunciado. Si usas Copilot con créditos de IA, la mejor referencia sigue siendo nuestra [ficha de GitHub Copilot](/herramientas/github-copilot/) y, si dudas entre asistentes, la comparativa [Cursor frente a GitHub Copilot](/cursor-vs-github-copilot/).

## La opinión de Radar IA

La idea de un enrutador que ahorra gastando el modelo caro solo cuando hace falta es sensata, y que GitHub reconozca que en conversaciones multiturno no supera al mejor modelo individual es una señal de honestidad que se agradece. Aun así, estamos ante un anuncio con datos del fabricante y un índice de terceros evaluado en una fecha concreta; que el sistema esté «primero» por un par de puntos no significa que vaya a ser el mejor para tu proyecto. Lo más interesante, a nuestro juicio, es el control de costes y la gestión por administradores, más que el puesto en la clasificación.

Lo razonable es esperar a ver facturas reales de usuarios y a que termine el descuento promocional antes de decidir si cambia tu forma de trabajar.
