titulo: Google confirma que unos atacantes copiaron código de Gemini 4 Hydrogen y Carbon en Navidad
descripcion: Google reconoce una intrusión en un entorno de pruebas los días 24 y 25 de diciembre. Qué asegura que no se ha tocado, qué no ha aclarado y qué implica para los usuarios.
fecha: 2026-12-30
empresa: google
herramientas: gemini
fuentes: https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/
    https://hipertextual.com/inteligencia-artificial/google-confirma-el-robo-de-codigo-de-gemini-4-hydrogen-y-carbon/

Google ha confirmado en su blog oficial, el 29 de diciembre de 2026, que un atacante entró los días 24 y 25 de diciembre en un entorno de pruebas en la nube donde se alojaban modelos Gemini y se llevó copias de código de **Gemini 4 Hydrogen** y **Gemini 4 Carbon**. El aviso lo firman Heather Adkins, vicepresidenta de Ingeniería de Seguridad, y Chris Betz, director de seguridad de Google Cloud. La compañía afirma que no hay indicios de que se haya tocado ningún dato de clientes ni de usuarios.

## Qué ha anunciado Google

Según el comunicado, el atacante aprovechó una vulnerabilidad relacionada con la credencial de un empleado para acceder a un entorno de pruebas independiente. Los equipos de seguridad de la compañía bloquearon después ese acceso.

Lo que Google asegura, con sus propias palabras y sin verificación externa:

- **No hay señales** de manipulación de los modelos ni de participación de personal interno.
- **No hay acceso** a datos de clientes, de usuarios ni de entrenamiento.
- **No ha visto indicios** de que el responsable llegara a otros modelos, incluidos los de próxima generación que aún no se han lanzado.
- Los productos y las operaciones **funcionan con normalidad**.
- Colabora con las fuerzas del orden para identificar al autor.

La empresa añade que ha detectado «varios intentos» de acceder a código de modelos, destilarlos o sacarlos de la empresa, tanto en Google como en otras compañías de IA. Para frenarlos dice combinar detección automática, muestreo contra la destilación y bloqueo rápido de cuentas, además de los controles de su marco de seguridad para IA (SAIF).

Conviene fijarse también en lo que el comunicado no cuenta. Habla de «copias de código» de los dos modelos, pero no precisa qué parte se ha copiado ni si entre ello hay pesos, es decir, los parámetros entrenados que constituyen el modelo. Tampoco da una cifra de lo sustraído. Esas lagunas son las que han señalado medios como Xataka.

## Por qué importa en España y Latinoamérica

- **Para quien usa Gemini:** el mensaje oficial es tranquilizador. Según Google, no se han visto afectadas cuentas, conversaciones ni datos de usuarios, y por tanto no hay una acción que tomar más allá de las precauciones habituales.
- **Para empresas que trabajan con la API:** si tu organización ha incorporado modelos de Google en sus procesos, este tipo de incidentes forma parte del análisis de riesgos de proveedor. El comunicado no menciona a clientes afectados.
- **Para el contexto europeo:** el texto no dice si la intrusión se ha notificado a autoridades de la UE ni si afecta a datos personales de residentes europeos; solo habla de la colaboración con las fuerzas del orden, sin indicar en qué país.

## Qué cambia en la práctica

- **Para usuarios de la app de Gemini:** nada cambia en el servicio. Google dice que sus productos operan con normalidad.
- **Si usas Gemini en el trabajo:** merece la pena preguntar a tu proveedor o a tu equipo de seguridad si hay novedades y repasar qué información sensible se envía a cualquier servicio de IA. Tenemos una guía sobre [privacidad al usar IA](/guias/privacidad-en-ia/).
- **Para la comunidad de seguridad:** Google insiste en la «defensa colectiva» y en compartir inteligencia sobre amenazas, lo que apunta a nuevas alertas sectoriales en las próximas semanas.

Ambos modelos ya los presentamos en su día, y puedes ver la ficha de [Gemini](/herramientas/gemini/) para consultar qué ofrece cada plan.

## La opinión de Radar IA

El incidente es menos grave de lo que sugieren algunos titulares si se cumple lo que Google dice: nada de datos de usuarios y un entorno aislado. Pero «copias de código» sin más detalle es una formulación amplia, y hasta que la empresa aclare si hay pesos de por medio, lo prudente es no dar el asunto por cerrado. Que haya revelado el incidente unos días después de producirse y en pleno periodo navideño también invita a pedir más transparencia sobre plazos.

Lo más interesante es el trasfondo: los modelos se han convertido en un activo que atrae a los atacantes igual que el código fuente o las bases de datos. Esperamos que esa presión se traduzca en más controles de acceso, auditorías y, tarde o temprano, obligaciones de notificación más claras para los proveedores de IA. Mientras tanto, este es un buen momento para recordar que ningún servicio, por grande que sea, está libre de incidentes: conviene no volcar en él información que no querrías ver expuesta.
