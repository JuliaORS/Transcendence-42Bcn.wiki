### Por que hemos usado Docker en este proyecto?

Sin profundizar mucho en el tema, Docker crea un entorno aislado para cada servicio que creas. Esto tiene distintas ventajas, entre las que destacan:

   - El aislamiento entre servicios: los problemas que pueda tener un servicio no afectan a otro.
   - La escalabilidad: para afrontar una elevado numero de peticiones, se pueden crean mas contenedores para ese servicio, sin necesidad de modificar los otros.
   - Consistencia y portabilidad: los servicios se instalan dentro de los contenedores, usando siempre el mismo metodo (mediante la imagen). Esto permite que la aplicacion funcione igual en distintos entornos y plataformas.

### Con que criterio hemos creado los contenedores?

A la hora de decidir si algo deberia tener su propio contenedor de Docker o no, hay que hacerse 4 preguntas:

1. Tiene una funcionalidad claramente diferenciada y puede funcionar de forma independiente?
2. Tiene muchos requisitos o dependencias distintas?
3. Necesita ser escalado? Necesita un escalado _personalizado_?
4. Tiene un ciclo de vida distinto? En otras palabras, es posible que reciba actualizaciones a un ritmo distinto de los otros servicios?

Una vez respondidas estas preguntas, decidimos crear 2 contenedores: uno para el backend y otro para el frontend.

El contenedor para el backend ha sido creado a partir de una imagen de Python y hemos instalado Django.
Por otro lado, el contenedor para el frontend ha sido creado a partir de una imagen de Nginx.
