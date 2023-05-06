## ASR: Detectar creación de historias clínicas

Para comprobar que siempre que se intenta realizar una edición de historia clínica se utiliza la táctica de autenticación para evitar que actores no autorizados realicen esa acción, se diseñó el siguiente escenario de prueba, que consiste de tres momentos:

1. **No autenticación**: Se intenta realizar la creación de una historia clínica sin haberse autenticado previamente. El resultado esperado de este escenario de prueba es que no se permite la edición de las historias clínicas y se obtiene un mensaje que indica la falta de autorización del usuario actual.
2. **Autenticación sin el rol apropiado**: Se realiza el proceso de autenticación, pero con una cuenta que no cuenta con el rol necesario para crear historias clínicas, en concreto, con una cuenta que no tiene el rol de médico. El resultado esperado de esta prueba es idéntico a la anterior: se espera obtener un mensaje que indica la falta autorización del usuario actual para realizar la acción que intenta.
3. **Autenticación y rol apropiado**: Se realiza el proceso de autenticación con una cuenta que si tiene los permisos esperados para poder realizar la creación de historias clínicas, es decir, con una cuenta que tiene el rol de médico. El resultado esperado de esta prueba es que después de una autenticación exitosa, el usuario sea capaz de realizar la acción intentada.

## ASR: Registrar usuario que crea historias clínicas

Para cerciorarse que cuando un usuario crea una historia clínica se guarda el registro de quién y en qué momento realizó dicha creación, se diseñó el siguiente escenario de prueba:
1. **Se crea una nueva historia clínica**. Se tienen en cuenta las restricciones impuestas por el ASR anterior, es decir, se realiza previamente el proceso de autenticación con un usuario que tiene el rol apropiado para crear historias clínicas.

El resultado esperado esta prueba es que el identificador único del usuario, así como el identificador de la historia clínica que fue creada y la fecha de creación, sean cifradas simétricamente y queden almacenadas en un archivo de registro. El archivo se maneja en formato JSON. 

La prueba finaliza tomando el cifrado simétrico y realizando el proceso de cifrado, para corroborar que la información almacenada en el archivo de registro sí corresponde con el usuario y el momento en el que se creó la historia clínica.
