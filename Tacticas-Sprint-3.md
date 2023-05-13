# Decisiones de arquitectura para satisfacer los ASR

- Se usa la táctica *spare*, haciendo uso de Redundancia activo/activo (*Hot spare*). Además del componente principal, paralelamente se ejecutarán otros dos que procesan las mismas peticiones sincrónicamente. Así pues, si el principal falla, alguno de los redundantes completa las operaciones vigentes.
- Se emplea un circuit breaker, que permita que la aplicación enmascare posibles fallos.
- Se utiliza la táctica de autenticar actores, con el propósito de intentar garantizar que quien accede al sistema es quien dice ser.
- Se hace uso de la tácitica de identificar actores, asignándoles un número único y registrando algunas de sus acciones de la mano de un log.