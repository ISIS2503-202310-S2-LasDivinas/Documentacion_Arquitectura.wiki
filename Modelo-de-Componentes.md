## Sprint 2: Modelo de componentes actualizado con estilo de arquitectura _3-Tier_

Se muestra el modelo de componentes actualizado, orientado a los ASR seleccionados en el Sprint 2 y dirigido a mejorar el desempeño de la aplicación. Se eligió el uso del estilo _3-Tier_ (3 niveles), de la familia componente-conector y en particular de la subfamilia llamado-retorno (de acuerdo con la clasificación dada en clase; nótese que la subfamilia puede variar según la bibliografía consultada).

![M Componentes 3Tier](https://user-images.githubusercontent.com/88688814/225005282-be3401a7-de73-4abf-8f62-e8091b92d4cf.png)

Aunque resulta poco evidente en el modelo de componentes, puesto que no es la vista idónea para representar eso (véase para este propósito el modelo de despliegue), el modelo se realiza pensando en dos tácticas, en particular: 
- Incremento de recursos mediante múltiples copias de procesamiento. La táctica se hace evidente en el diagrama mediante la existencia de varias instancias en las que se despliegan los mismos componentes, más para aquellos que más demanda tienen.
- Manejo de los recursos mediante priorización de eventos. En concreto, se priorizará la consulta y edición de historias médicas sobre cualquier otra operación o transacción en la aplicación.

## Sprint 1: Versión anterior del modelo de despliegue

Se muestra continuación una imagen del Modelo de Componentes creado que corresponde a nuestra visión de arquitectura sobre la empresa WIDMY.

![M Componentes](https://user-images.githubusercontent.com/88688814/219819881-0d01fa32-e206-4533-b9e8-509230a9f5fb.png)
