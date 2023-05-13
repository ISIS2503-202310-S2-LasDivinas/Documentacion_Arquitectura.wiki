# Decisiones de arquitectura para satisfacer los ASR

## Disponibilidad

- Para detectar el fallo, se usa la táctica de monitoreo, haciendo uso de _health checks_, en concreto de la modalidad ping-echo. Cada una de las instancias recibe constantemente peticiones que para conocer su correcto funcionamiento.
- Una vez un _health check_ a una máquina falla, se genera la notificación.

## Seguridad, Integridad

- **Autenticar actores**: Se utiliza autenticación con el fin de garantizar que el usuario que está ingresando al sistema es quien dice ser: identificar su identidad.
- Con eso, se usa la táctica de **autorizar actores**: Con base en la identidad, se le asignan permisos de que puede o no hacer. 

## Seguridad, Confidencialidad

- Se hace uso de la táctica de **identificar actores**, asignándoles un número único y registrando cada vez que crean una historia clínica de la mano de un log.
- Se cifran los registros.