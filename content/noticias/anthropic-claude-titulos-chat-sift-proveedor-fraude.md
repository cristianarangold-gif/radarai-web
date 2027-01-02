titulo: Anthropic admite que envió títulos de chats de Claude y algo de ubicación a un proveedor antifraude
descripcion: Claude mandó títulos de chats, proyectos y artefactos a Sift entre 2024 y 2026. Qué datos, a quién afectó, qué dice Anthropic y qué puedes hacer tú hoy.
fecha: 2027-01-02
empresa: anthropic
herramientas: claude
fuentes: https://support.claude.com/en/articles/19350237-chat-titles-and-location-data-erroneously-shared-with-our-fraud-prevention-provider
    https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude
    https://www.theverge.com/ai-artificial-intelligence/1063985/anthropic-claude-chat-location-data-sift

Anthropic, la empresa que desarrolla el asistente Claude, ha reconocido en su centro de ayuda que envió «sin querer» títulos de chats, proyectos y artefactos a Sift, un proveedor que usa para detectar cuentas falsas y fraude, y que en algunos casos limitados compartió también la ubicación del móvil. La propia compañía admite que Sift no necesita esos datos y que no debería haberlos enviado. El aviso se dio a conocer a finales de diciembre de 2026 y la prensa tecnológica lo recogió el 1 de enero de 2027.

## Qué ha anunciado Anthropic

Según su página de ayuda, lo compartido con Sift incluye tres cosas. La primera son los títulos de chats, proyectos y artefactos: normalmente son resúmenes cortos que genera Claude, pero Anthropic advierte de que pueden reproducir literalmente lo que escribiste y de que el usuario puede editarlos. Las conversaciones completas no se compartieron. La segunda son las direcciones de página: si abriste Claude desde un enlace con un prompt ya rellenado, la dirección pudo contener ese texto; en la Consola, también términos de búsqueda, filtros de uso o el inicio de un prompt de un enlace compartido del Playground. La tercera es la ubicación, en casos limitados: si habías dado acceso a la ubicación a la app móvil, Sift pudo recoger la posición del dispositivo en las versiones publicadas entre septiembre de 2025 y julio de 2026.

El periodo cambia según el producto. Para Claude en la web y Claude Desktop, en todos los planes, va de junio de 2024 a diciembre de 2026. Para Claude Code en la web, de enero a mayo de 2026; para Claude Code en Claude Desktop, durante 2026; y para Claude Duet en la web y en el escritorio, de septiembre a diciembre de 2026. Anthropic asegura que no se enviaron títulos desde la API, Amazon Bedrock, Google Vertex AI, Microsoft Foundry, Claude Code en la terminal, Claude Desktop en modo de terceros ni Claude for Government, y que las peticiones y respuestas de la API no se compartieron.

Sobre el uso posterior, la empresa dice que Sift le ha asegurado que no emplea los títulos para entrenar sus modelos y que está colaborando para borrar cuanto antes los datos. Todo esto son declaraciones de la compañía: no hay verificación independiente de que el borrado se haya completado. Anthropic añade que sigue investigando y que actualizará la página si encuentra más envíos indebidos, y que está auditando los datos que comparte con el resto de sus proveedores.

Hay un segundo aviso relacionado. Otra página de ayuda explica que la compañía retiró de Claude Desktop una prueba antifraude que se ejecutó del 15 al 27 de diciembre en menos del 10 % de las cuentas Free, Pro, Max y Ultra. Según Anthropic, recogía datos del equipo (identificadores de dispositivo cifrados en el propio ordenador, hardware, ajustes de sistema y red, zona horaria e idioma) pero no leía chats, documentos ni lo que escribías, y los datos se están borrando. La propia empresa reconoce que el código era más amplio de lo necesario y que generó confusión.

## Por qué importa en España y Latinoamérica

Un título de chat parece inofensivo, pero es justo lo que la gente escribe al hablar con un asistente: dudas de salud, problemas laborales, borradores de contratos o nombres de clientes. Si un título reproduce el prompt palabra por palabra, es contenido personal. Para quien usa Claude en el trabajo desde una cuenta personal, el riesgo se multiplica: Anthropic precisa que la prueba antifraude pudo alcanzar a cuentas personales aunque se usaran en un equipo de empresa.

En España y la UE, además, el tratamiento de datos personales por terceros es un asunto sensible. Anthropic no ha dicho nada, en las páginas que hemos leído, sobre si hubo usuarios europeos o latinoamericanos concretos afectados, ni sobre obligaciones legales derivadas; no conviene inferir más de lo que la compañía ha publicado. Lo que sí consta es que el periodo y los planes afectados son amplios.

## Qué cambia en la práctica

- **Actualiza.** Si usas Claude en iOS o Android, comprueba que tienes la versión 1.260709 o posterior. En la web, recarga las pestañas abiertas y, en Claude Desktop, reinícialo y actualiza a la última versión.
- **No tienes que pedir el borrado.** Anthropic dice que borra los datos de la prueba antifraude y que trabaja con Sift para eliminar los títulos. Las páginas que hemos leído no ofrecen una forma de consultar qué títulos concretos se enviaron.
- **Revisa qué escribes.** Evita meter datos identificables en los títulos y en los enlaces con prompt rellenado. Nuestra guía de [privacidad al usar IA](/guias/privacidad-en-ia/) explica qué no compartir y cómo ajustar el uso de datos.
- **Revisa permisos.** Si no necesitas que la app móvil acceda a tu ubicación, puedes retirarlo en los ajustes del teléfono. Y si quieres repasar planes y condiciones, está la ficha de [Claude](/herramientas/claude/).
- **Nada cambia en precios ni disponibilidad**: el aviso no menciona ninguna modificación de planes ni restricciones por región.

## La opinión de Radar IA

Reconocer el error por escrito y con detalle de fechas y productos es lo correcto, y conviene decirlo. Pero dos años enviando títulos a un tercero que no los necesitaba indican que los controles internos de qué datos salen de la aplicación no funcionaban como debían, y que la transparencia llegó tras el hallazgo de usuarios, no antes. El director de tecnología de la compañía, Rahul Patil, ha anunciado en X que publicarán principios de privacidad y revisarán a sus proveedores, según informa The Verge; habrá que ver si se concretan.

Nuestro consejo es práctico: no dejes de usar Claude por esto, pero trata los títulos y los enlaces como información que puede salir de tu dispositivo, actualiza las apps y vigila las próximas actualizaciones de la página de ayuda. Este artículo se basa en la documentación oficial de Anthropic a fecha de 2 de enero de 2027; no hemos podido comprobar de forma independiente el alcance real del envío ni el borrado.
