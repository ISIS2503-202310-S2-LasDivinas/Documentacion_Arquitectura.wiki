## ASR: Detectar creación de historias clínicas

Para comprobar que siempre que se intenta realizar una edición de historia clínica se utiliza la táctica de autenticación para evitar que actores no autorizados realicen esa acción, se diseñó el siguiente escenario de prueba:

1. **No autenticación**: Se intenta realizar la creación de una historia clínica sin haberse autenticado previamente. El resultado esperado de este escenario de prueba es que no se permite la edición de las historias clínicas y se obtiene un mensaje que indica la falta de autorización del usuario actual.
2. **Autenticación sin el rol apropiado**: Se realiza el proceso de autenticación, pero con una cuenta que no cuenta con el rol necesario para crear historias clínicas, en concreto, con una cuenta que no tiene el rol de médico. El resultado esperado de esta prueba es idéntico a la anterior: se espera obtener un mensaje que indica la falta autorización del usuario actual para realizar la acción que intenta.
3. **Autenticación y rol apropiado**: Se realiza el proceso de autenticación con una cuenta que si tiene los permisos esperados para poder realizar la creación de historias clínicas, es decir, con una cuenta que tiene el rol de médico. El resultado esperado de esta prueba es que después de una autenticación exitosa, el usuario sea capaz de realizar la acción intentada.

## ASR: Registrar usuario que crea historias clínicas

