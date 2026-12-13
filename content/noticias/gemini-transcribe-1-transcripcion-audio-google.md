titulo: Gemini Transcribe 1 y Transcribe Live 1: Google lanza dos modelos de voz a texto
descripcion: Google presenta Gemini Transcribe 1 (grabaciones de hasta 8 horas) y Transcribe Live 1 (streaming en 88 idiomas). Llegan a la API, Gemini y YouTube. Cifras del fabricante.
fecha: 2026-12-13
empresa: google
herramientas: gemini
fuentes: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/

Google presentó el **10 de diciembre de 2026** dos nuevos modelos de transcripción de voz a texto: **Gemini Transcribe 1**, pensado para grabaciones ya hechas, y **Gemini Transcribe Live 1**, diseñado para audio en tiempo real. Son los primeros modelos de audio de Gemini que estrenan un nuevo sistema de nombres y, según la compañía, mejoran la precisión de sus predecesores, Gemini 3.5 Transcribe y Gemini 3.5 Transcribe Live. Están disponibles desde ese mismo día para desarrolladores y empresas, y también se despliegan en la aplicación de [Gemini](/herramientas/gemini/) y en YouTube.

## Qué ha anunciado Google

Google reparte el trabajo entre dos modelos, cada uno para un tipo de uso:

- **Gemini Transcribe Live 1** está pensado para transcribir en directo, por ejemplo en asistentes de voz o centros de atención telefónica. Admite 88 idiomas, trabaja con audio de telefonía de 8 kHz y, según la empresa, reconoce mejor las respuestas cortas y con ruido de fondo, así como códigos con letras y números, como un número de cuenta.
- **Gemini Transcribe 1** procesa grabaciones de hasta **8 horas** en una sola petición, con marcas de tiempo palabra por palabra y compatibilidad con 93 idiomas. Puede separar hasta 8 interlocutores, aunque solo en grabaciones de menos de 15 minutos. Google dice que procesa audio ya grabado un 30 % más rápido que Gemini 3.5 Transcribe.
- **Vocabulario personalizado.** Ambos modelos aceptan hasta 1.000 términos específicos en una misma petición, útil para nombres de medicamentos, símbolos bursátiles o citas legales. Los modelos también devuelven la etiqueta del idioma detectado, de modo que una aplicación puede enrutar llamadas o elegir el formato regional sin pedirlo al usuario.

En cifras, Google asegura que Transcribe Live 1 queda primero en streaming en la clasificación Voice Arena, tanto en tasa de error de palabras como en precisión de entidades, y que alcanza un 2,6 % de error en streaming en Artificial Analysis. Transcribe 1 logra un 2,2 % en audio no streaming, frente al 2,6 % de su antecesor. **Todas estas cifras proceden del fabricante**, y no incluye evaluaciones independientes; los resultados pueden variar mucho según el idioma, el acento y la calidad de la grabación.

## Por qué importa en España y Latinoamérica

La noticia afecta al español de forma indirecta pero real. El anuncio menciona que ambos modelos cubren decenas de idiomas y publica resultados en 25 idiomas principales de la prueba FLEURS, pero no desglosa los datos del español ni de sus variantes regionales. Por eso no podemos decir si funcionará igual de bien con un acento andaluz, rioplatense o mexicano; conviene probarlo con audio propio antes de apostar por él.

Tampoco hay en el anuncio una lista de países. Habla de disponibilidad «hoy» en la API de Gemini, en Google AI Studio y en Gemini para empresas, pero no nombra a España ni a la Unión Europea, y no confirma si todas las funciones, como los subtítulos automáticos de YouTube o la aplicación de Gemini, llegan al mismo tiempo en todos los mercados. Las empresas europeas que graben conversaciones con clientes seguirán sujetas al RGPD, así que el simple hecho de que el modelo exista no resuelve la parte legal.

## Qué cambia en la práctica

- **Si desarrollas productos.** Puedes sustituir el modelo de transcripción por Transcribe 1 o Transcribe Live 1 desde la API de Gemini o Google AI Studio. Plataformas de voz como Pipecat, Agora, LiveKit y Stream ya están integrando Transcribe Live 1, según Google. El anuncio no incluye precios, así que habrá que consultar la tarifa en la documentación antes de calcular costes.
- **Si grabas reuniones o entrevistas.** Una grabación larga cabe en una sola petición, con marcas de tiempo, lo que simplifica trocear el audio. El límite de ocho interlocutores solo vale para fragmentos de menos de 15 minutos.
- **Si usas YouTube.** Google afirma que los nuevos modelos llegan a los subtítulos automáticos de todos los vídeos, incluidos los Shorts, sin que tengas que hacer nada.
- **Si manejas datos sensibles.** Antes de subir llamadas o consultas a un servicio externo, repasa la [guía de privacidad en IA](/guias/privacidad-en-ia/) y la política de datos del plan que uses.

## La opinión de Radar IA

La transcripción es una de esas funciones que no luce en una demostración, pero que se nota todos los días en reuniones, clases y llamadas. Que Google ponga el foco en el ruido de fondo, en los términos técnicos y en las grabaciones largas va en la dirección correcta: es donde suelen fallar estas herramientas en la vida real.

Aun así, conviene mantener la cautela. Los porcentajes de error son del propio fabricante, no hay desglose por idioma para el español y falta confirmación de disponibilidad por país y de precio. Para un uso profesional en España y Latinoamérica, lo sensato es hacer una prueba con tu propio material, comparar con lo que ya usas y revisar a mano los nombres propios y las cifras. Cuando Google publique la disponibilidad detallada por región, la reflejaremos en nuestra página de [funciones que funcionan en España](/funciona-en-espana/).
