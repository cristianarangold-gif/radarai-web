titulo: Qwen 4: Alibaba lanza un modelo abierto multimodal con licencia Apache 2.0
descripcion: Qwen4-35B-A3B, de Alibaba, llega con pesos abiertos, licencia Apache 2.0, contexto de 1 millón de tokens y soporte inmediato en llama.cpp, vLLM y MLX.
fecha: 2026-12-04
herramientas: huggingface
fuentes: https://huggingface.co/blog/qwen4

El equipo Qwen de Alibaba ha publicado **Qwen4-35B-A3B**, un modelo abierto que entiende texto, imágenes y vídeo y que se puede descargar y ejecutar por cuenta propia. Hugging Face lo presentó el 4 de diciembre de 2026 en su blog, con soporte desde el primer día en las herramientas más usadas para correr modelos en local. Es una noticia más para desarrolladores y aficionados que para el usuario de la app de turno, pero marca hasta dónde llegan hoy los modelos que no dependen de una suscripción.

## Qué ha anunciado Alibaba

Según el artículo de Hugging Face, que es la fuente que hemos leído, Qwen4-35B-A3B es un modelo de «mezcla de expertos» (MoE): tiene unos 35.000 millones de parámetros principales, pero solo activa unos 3.800 millones por cada token. A eso se suman unos 20.500 millones de parámetros de una tabla de incrustaciones por capa, hasta un total aproximado de 56.000 millones. Dicho sin tecnicismos: es grande «en el disco», pero calcula como uno pequeño, y por eso aspira a funcionar en equipos modestos.

Los datos principales:

- **Entradas:** texto, imagen y vídeo; la salida es texto.
- **Contexto:** 1 millón de tokens de ventana nativa, es decir, documentos muy largos de una sola vez.
- **Licencia:** Apache 2.0, una de las más permisivas, que permite uso comercial y modificación.
- **Razonamiento ajustable:** cuatro niveles (`xhigh`, `high`, `low` y `off`) para decidir cuánto «piensa» antes de responder; por defecto, `high`.
- **Formatos:** versiones BF16, FP8, OMLX y GGUF cuantizadas en 4, 6 y 8 bits.
- **Soporte inmediato:** transformers, llama.cpp, vLLM, SGLang, MLX, Inference Providers e Inference Endpoints de Hugging Face.

Hugging Face afirma que el modelo «rinde muy por encima de su tamaño» y que es comparable, o mejor en algunas tareas, a Qwen 3.8 Flash Next, un modelo mucho mayor. Las cifras completas están en la ficha del modelo y **proceden del fabricante**; el propio artículo solo recoge una selección. Hugging Face añade que, con un decodificador especulativo de varios tokens, la generación subió un 22 % en un Mac con chip M5 usando la cuantización de 4 bits: es una medición de Hugging Face, no un resultado independiente.

## Por qué importa en España y Latinoamérica

Un modelo con licencia Apache 2.0 se puede usar en una empresa sin pedir permiso ni pagar por token. Para una pyme, un despacho o una administración en España o Latinoamérica, ejecutarlo en servidores propios significa que los datos no salen de casa, algo relevante con el RGPD y con la Ley de IA europea como telón de fondo. Si te preocupa qué ocurre con la información que escribes en un chat, nuestra [guía de privacidad en IA](/guias/privacidad-en-ia/) explica los riesgos de los servicios en la nube.

También interesa a quien estudia o programa y no quiere depender de planes de pago. Eso sí, la fuente no detalla la calidad del modelo en español ni cuánta memoria hace falta para cada versión, así que conviene comprobarlo antes de planificar nada.

## Qué cambia en la práctica

- **Si no programas:** de momento, poco. No hay una app oficial en esta noticia; lo normal es que acabe integrado en programas de terceros.
- **Si eres desarrollador:** puedes probarlo con transformers, llama.cpp o MLX en Mac con chip Apple, y alojarlo en [Hugging Face](/herramientas/huggingface/), que además ofrece su inferencia como servicio. Es una alternativa abierta para tareas de [programación](/mejor-ia-para-programar/) con agentes.
- **Si eres una empresa:** la licencia lo hace viable para uso comercial, pero hay que medir si la calidad y el hardware necesario compensan frente a una API de pago.

El artículo incluye también una receta para ajustar el modelo con aprendizaje por refuerzo en un caso de ciberdefensa. Es un ejemplo ilustrativo: en esa muestra de 12 tareas, el mejor punto de control resolvió 6, frente a 4 del modelo base, y uno posterior bajó a 3. Sirve más como aviso de que entrenar más no siempre mejora el resultado que como prueba de rendimiento.

## La opinión de Radar IA

Que un modelo con contexto de un millón de tokens, visión y vídeo llegue con licencia Apache 2.0 es una buena noticia para la competencia, porque abarata y democratiza capacidades que hace poco eran exclusivas de los grandes laboratorios. Pero hay que mantener los pies en el suelo: casi todo lo que sabemos procede de las cifras del fabricante y de un artículo de un socio que celebra el lanzamiento. Radar IA no ha medido su rendimiento, y no hay datos todavía sobre su calidad en español.

Mi recomendación: si trabajas con datos sensibles o quieres independencia de un proveedor, merece la pena seguir las primeras comparativas independientes durante las próximas semanas. Si solo quieres un asistente para el día a día, las aplicaciones de siempre siguen siendo la opción más cómoda.
