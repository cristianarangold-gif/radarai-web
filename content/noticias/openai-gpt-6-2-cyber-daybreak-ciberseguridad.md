---
titulo: OpenAI presenta GPT-6.2 Cyber, su modelo para buscar y parchear vulnerabilidades, solo para clientes de Daybreak
descripcion: GPT-6.2 Cyber encuentra fallos y los corrige incluso sin código fuente. No es público: llega a clientes seleccionados de Daybreak, también vía Amazon Bedrock.
fecha: 2026-12-25
empresa: openai
herramientas: chatgpt
fuentes: https://openai.com/index/introducing-gpt-6-2-cyber
---

OpenAI presentó el 21 de diciembre de 2026 **GPT-6.2 Cyber**, un modelo especializado en ciberseguridad que, según la compañía, es el más potente que ha creado para encontrar exploits, parchear los fallos asociados y poner a prueba sus propios parches. No se puede contratar como el resto de modelos de [ChatGPT](/herramientas/chatgpt/): se ofrece a clientes seleccionados dentro de Daybreak, el programa de acceso de OpenAI para equipos de seguridad. Lo comentamos hoy porque, aunque no sea una herramienta de uso general, marca hacia dónde va la seguridad informática y qué pueden esperar las empresas que fabrican o mantienen software.

## Qué ha anunciado OpenAI

El anuncio tiene dos partes. La primera es el propio GPT-6.2 Cyber, que OpenAI pone a disposición de **clientes seleccionados de Daybreak Red**, también a través de Amazon Bedrock. La segunda es una ampliación de acceso a modelos generalistas con menos rechazos en tareas de seguridad: todos los clientes de Daybreak Red pasan a tener GPT-6.3 Astra en esa versión, y Daybreak Blue invita a más personas y empresas a probar GPT-6 Astra y GPT-6.1 Sol. Para el año que viene, la empresa dice que ampliará el acceso a muchos más defensores.

Según OpenAI, la novedad más llamativa es que el modelo trabaja bien **sin código fuente**. Puede analizar binarios y firmware, localizar vulnerabilidades, parchear el binario directamente y comprobar la corrección en un emulador que él mismo construye o en un dispositivo físico. La empresa lo resume como «escanear lo que envías», es decir, revisar el producto tal y como llega al usuario, incluidas las librerías de terceros.

Las cifras de rendimiento que da OpenAI proceden de sus propias evaluaciones y no las hemos verificado de forma independiente. Entre ellas, que GPT-6.2 Cyber logró ejecutar código arbitrario en el 82,7 % de los casos de ExploitBench Plus, frente al 63,5 % de Gemini Titanium y el 36,5 % de Mythos 5.2, y que completó el 100 % de las tareas de RemoteExploitBench, donde GPT-6.3 Astra obtuvo un 0 % porque rechaza ese tipo de pruebas ofensivas. OpenAI también cuenta que, con protecciones habituales en producción activadas, su tasa de éxito bajó solo 2,9 puntos porcentuales.

La compañía describe además hallazgos propios hechos con el modelo: cadenas de vulnerabilidades en un router, un punto de acceso Wi-Fi empresarial, cortafuegos corporativos y un sistema operativo móvil importante, que dice estar notificando a los fabricantes. Añade el aval de varios socios del sector, entre ellos NETGEAR, Intel y Trail of Bits.

## Por qué importa en España y Latinoamérica

Para el usuario de a pie, de momento, poco: no hay plan, precio ni fecha para el público general, y OpenAI no detalla en el anuncio en qué países está disponible Daybreak ni cómo se solicita fuera de EE. UU., así que no podemos afirmar si una empresa española o latinoamericana puede acceder hoy. Lo que sí es relevante es el contexto. Routers, cámaras, equipos de red y otros dispositivos que se venden en nuestros mercados dependen de firmware que casi nadie audita, y una herramienta capaz de revisarlo sin el código fuente cambia el equilibrio entre atacantes y defensores.

También importa para las pymes y los proveedores de software de la región. Como ya contamos con [el proyecto Shirudo de OpenAI y Cisco](/noticias/openai-cisco-shirudo-parches-linux/), el tiempo entre el descubrimiento de un fallo y su parche es el momento de mayor riesgo, y estos modelos pretenden acortarlo. Pero la misma capacidad sirve a quien ataca, algo que la propia OpenAI reconoce al hablar de cuentas comprometidas, uso malicioso y copia de capacidades.

## Qué cambia en la práctica

- **Acceso restringido.** El modelo requiere solicitar Daybreak y pasar controles. OpenAI dice haber reforzado la seguridad de las cuentas, la detección de mal uso y los bloqueos incluso para usuarios aprobados.
- **Programas de vista previa privada.** La empresa busca fabricantes de software, de dispositivos y operadores de infraestructuras críticas como socios de diseño para un servicio de escaneo de binarios, en el que sus investigadores trabajarían con el cliente.
- **Criptografía con límites.** OpenAI ha añadido salvaguardas para evitar que sus modelos se usen para atacar cifrados actuales o poscuánticos, y piensa abrir un piloto, Daybreak for Cryptography, para investigadores de confianza.
- **Sin cambios en ChatGPT.** Si usas ChatGPT para trabajar, nada de esto altera tu plan ni tus límites; si te preocupa qué datos compartes con estas herramientas, repasa nuestra [guía de privacidad en IA](/guias/privacidad-en-ia/).

## La opinión de Radar IA

Es un anuncio más relevante por lo que insinúa que por lo que ofrece hoy. Que un modelo parchee un router a partir del firmware, y lo verifique por su cuenta, es una promesa potente, pero todo lo que sabemos procede de OpenAI y de socios que ya trabajan con ella: faltan evaluaciones independientes y detalles de acceso. Lo prudente para una empresa de la región es no esperar milagros, mantener al día el parcheo habitual y vigilar si los fabricantes de sus equipos empiezan a anunciar auditorías de este tipo. Si el acceso se abre de verdad a más defensores en 2027, como se promete, volveremos sobre ello con datos de disponibilidad y precio.
