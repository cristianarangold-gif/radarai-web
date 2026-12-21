titulo: Google lanza Gemini Helium, el sucesor de Hydrogen: más rápido y con menos tokens por tarea
descripcion: Helium llega a la API, a la app Gemini y a AI Mode: 1,50 $ por millón de tokens de entrada, 7,50 de salida y un millón de contexto, según Google.
fecha: 2026-12-20
empresa: google
herramientas: gemini
fuentes: https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/

Google presentó el 18 de diciembre de 2026 **Gemini Helium**, su nuevo modelo pensado para tareas de mucho volumen, flujos de trabajo con varios pasos y ayuda cotidiana. Sustituye a Hydrogen como modelo rápido de la familia y se despliega desde ese mismo día en la API de Gemini, Google AI Studio, Google Antigravity, Gemini para empresas, la app Gemini y, para suscriptores Pro y Ultra, el Modo IA de Búsqueda. Aunque la noticia se publicó hace un par de días, la recogemos hoy porque aún no la habíamos cubierto.

## Qué ha anunciado Google

Según la compañía, Helium rinde más que Hydrogen con menos latencia y menos coste. Las cifras que da son suyas o de pruebas internas, así que conviene leerlas como referencia del fabricante y no como comparación independiente:

- **Menos *tokens* por tarea:** en su nivel de razonamiento por defecto iguala la puntuación máxima de Hydrogen usando más de un 40 % menos de *tokens* de salida.
- **Programación:** en pruebas internas de programación en vivo, Google afirma que el coste estimado baja entre un 20 % y un 30 % en razonamiento medio y que los turnos de código terminan hasta dos veces más rápido en el nivel más alto. También dice que los desarrolladores cancelan o revierten sus ediciones un 40 % menos.
- **Trabajo de oficina y agentes:** cita un 52,0 % en AutomationBench v1.5 de Zapier y un 74,3 % en Agents' Last Exam (67,3 % para Hydrogen). Para contexto largo, un 86,8 % frente al 58,5 % de Hydrogen entre 256.000 y un millón de *tokens*.
- **Índices de terceros:** 55 puntos en el Artificial Analysis Intelligence Index v5.1 (50 para Hydrogen) y 1.755 puntos en la clasificación WebDev de Code Arena, que según Google lo convierte en el modelo más rápido del top 10.
- **Seguridad:** asegura que resiste mejor los ataques de inyección de instrucciones (1,3 % de ataques con éxito frente al 3,7 % de Hydrogen en la prueba que cita) y que se salta menos las restricciones en tareas imposibles.

Google lo presenta además como el modelo ideal para trabajar como subagente en paralelo mientras un modelo mayor, como [Neon](/noticias/gemini-4-neon-google/), planifica y coordina. Y recupera para la API un nivel de razonamiento «mínimo» pensado para tareas sensibles a la latencia.

## Precio y disponibilidad

El precio en la API es de **1,50 dólares por millón de *tokens* de entrada y 7,50 por millón de salida**, con una ventana de contexto de un millón de *tokens*. Es la misma tarifa que publicamos para Hydrogen en [nuestra noticia sobre ese modelo](/noticias/gemini-4-hydrogen-google/), de modo que el ahorro que reivindica Google no viene de una rebaja del precio unitario, sino de que Helium necesita menos *tokens* para terminar el trabajo.

Quién puede probarlo, según el anuncio:

- **Desarrolladores:** Gemini API, Google AI Studio y Google Antigravity.
- **Empresas:** Gemini para empresas, por API y desde el agente, y algunas funciones de Google Workspace que se activarán en suscripciones empresariales elegibles.
- **Todos los usuarios de la app Gemini:** los usuarios gratuitos lo recibirán mediante la selección automática de modelo, cuando Gemini lo considere adecuado para la pregunta; no podrán elegirlo a mano.
- **Suscriptores Google AI Pro y Ultra:** también en el Modo IA de Búsqueda y en funciones de Workspace.

Helium es además el modelo por defecto del nuevo agente de Gemini, lanzado a comienzos de esa misma semana, que puede por ejemplo buscar documentos en Gmail, comparar seguros y rellenar formularios en el navegador con permiso del usuario antes de dejar que la persona termine el trámite.

## Por qué importa en España y Latinoamérica

Google habla de un despliegue «global», pero el anuncio no enumera países ni menciona expresamente a España, la Unión Europea ni Latinoamérica. Por eso no podemos confirmar que todas las funciones, en especial las de Búsqueda y Workspace o el agente, estén ya activas en tu cuenta. Lo que sí está claro es que la API y AI Studio son el camino más directo para quien desarrolla desde cualquier país, con facturación en dólares.

Para el usuario gratuito hispanohablante la novedad es sutil: es posible que ya reciba respuestas de Helium sin saberlo, porque la app decide el modelo. Para quien paga Pro o Ultra, el valor está en un modelo rápido para el día a día sin gastar el cupo de uno más pesado.

## Qué cambia en la práctica

- **Si usas la app Gemini gratis:** no hay nada que activar; el modelo se asigna de forma automática y Google no ha dicho cuándo.
- **Si pagas Pro o Ultra:** revisa el selector de modelos y el Modo IA; el despliegue puede ser gradual.
- **Si desarrollas:** compara el coste por tarea completa y no solo por *token*. Si venías de modelos Flash para enrutado o clasificación de alto volumen, prueba el nivel de razonamiento mínimo.
- **Si coordinas agentes:** Google propone un modelo grande que planifica y Helium que ejecuta en paralelo; ahí es donde más se nota la diferencia de coste.

## La opinión de Radar IA

Helium confirma el patrón de Google de lanzar un modelo rápido que mejora al anterior sin subir tarifas. Es una buena noticia para quien tiene muchas peticiones pequeñas, y el hecho de que el precio por *token* se mantenga hace fácil estimar el ahorro. Aun así, casi todas las cifras proceden de Google o de pruebas internas, y varias comparaciones se hacen contra su propio modelo anterior. Antes de migrar un flujo importante, merece la pena medir coste y calidad con tus propios casos. Y si en tu país o plan algo no aparece, no lo des por fallo tuyo: Google aún no ha precisado el calendario por regiones.

Puedes consultar los planes y límites vigentes en la [ficha de Gemini](/herramientas/gemini/) y ver alternativas en [la mejor IA para productividad](/mejor-ia-para-productividad/).
