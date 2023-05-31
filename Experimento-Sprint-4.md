## Escenarios de prueba

### ASR 1: Corregir Bug de forma aislada

No se realiza un experimento para el ASR de corregir un bug de manera aislada. Sin embargo, el diseño utilizado para el componente de historias clínicas es posible satisfacer el ASR dado.

### ASR 2: Impedir creación no autorizada de historias clínicas

Para comprobar que siempre que se intenta realizar una creación de historia clínica se utiliza la táctica de autenticación para evitar que actores no autorizados realicen esa acción, se diseñó el siguiente escenario de prueba, que consiste de tres momentos:

1. **No autenticación**: Se intenta realizar la edición de una historia clínica sin haberse autenticado previamente. El resultado esperado de este escenario de prueba es que no se permite la creación de las historias clínicas y se obtiene un mensaje que indica la falta de autorización del usuario actual.
2. **Autenticación sin el rol apropiado**: Se realiza el proceso de autenticación, pero con una cuenta que no cuenta con el rol necesario para crear historias clínicas, en concreto, con una cuenta que no tiene el rol de médico. El resultado esperado de esta prueba es idéntico a la anterior: se espera obtener un mensaje que indica la falta autorización del usuario actual para realizar la acción que intenta.
3. **Autenticación y rol apropiado**: Se realiza el proceso de autenticación con una cuenta que si tiene los permisos esperados para poder realizar la creación de historias clínicas, es decir, con una cuenta que tiene el rol de médico. El resultado esperado de esta prueba es que después de una autenticación exitosa, el usuario sea capaz de realizar la acción intentada.

### ASR 3: Consultar información

Se insertaron estratégicamente pacientes y pacientes prioritarios en la base de datos. Se realizó la inserción con los siguientes parámetros:
- El enunciado de WIDMY, que estipula que se manejan 50.000 pacientes.
- Las estadísticas nacionales de pacientes con obesidad de grado I, II o III, del 18%.
Se realiza la consulta y se espera que satisfaga el ASR. 

Se realizan pruebas en Jmeter para comprobar que se satisface el ASR tras usar los patrones adecuados en la base de datos documental.

## Implementación de la prueba

[Sprint 4](https://github.com/ISIS2503-202310-S2-LasDivinas/Sprint-4)

### ASR 3: Consultar información

En primer lugar, se presenta a continuación la información utilizada para las pruebas realizadas en Jmeter. Se realiza un GET al servidor de Kong del API Gateway, específicamente en la ruta de pacientes prioritarios que cumplen con los requisitos de la consulta del ASR (prioritario18):
 
![WhatsApp Image 2023-05-31 at 12 06 05 AM](https://github.com/ISIS2503-202310-S2-LasDivinas/Documentacion_Arquitectura/assets/88801644/bf9d35b9-ce97-40c7-8e0b-5e36246d6f75)
