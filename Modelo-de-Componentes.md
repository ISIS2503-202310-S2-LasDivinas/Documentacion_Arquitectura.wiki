## Sprint 3: Modelo de componentes actualizado, aplicando la táctica 

![M Componentes - Monitor](https://user-images.githubusercontent.com/88688814/228978960-1da182b0-51fb-408c-90b1-e4dee30aec21.png)

Tanto el modelo de componentes, arriba expuesto, como el modelo de despliegue, se rediseñaron teniendo en mente la aplicación de las siguientes tácticas de arquitectura orientadas a favorecer la disponibilidad:
- Detección: Se agrega un monitor para aplicar la táctica de votación, haciendo uso del patrón *Triple Modular Redundancy*. Se tendrán tres instancias, de forma que sea posible detectar una falla en caso que una de las instancias produzca resultados discordantes con las otras 2.
- Corrección: Se usa la táctica *spare*, haciendo uso de Redundancia activo/activo (*Hot spare*). Además del componente principal, paralelamente se ejecutarán otros dos que procesan las mismas peticiones sincrónicamente. Así pues, si el principal falla, alguno de los redundantes completa las operaciones vigentes.

Nótese que se realizan cambios únicamente en el modelo de componentes, debido a que es este el modelo del que depende la disponibilidad funcional, aquella que puede ser abordada haciendo uso de software y por ende la que nos ocupa en el curso

## Sprint 2: Modelo de componentes actualizado con estilo de arquitectura _3-Tier_

Se muestra el modelo de componentes actualizado, orientado a los ASR seleccionados en el Sprint 2 y dirigido a mejorar el desempeño de la aplicación. Se eligió el uso del estilo _3-Tier_ (3 niveles), de la familia componente-conector y en particular de la subfamilia llamado-retorno (de acuerdo con la clasificación dada en clase; nótese que la subfamilia puede variar según la bibliografía consultada).

![M Componentes sin API](https://user-images.githubusercontent.com/88688814/228974325-13cd8262-f767-435e-b8d2-11f03a97515e.png)

Aunque resulta poco evidente en el modelo de componentes, puesto que no es la vista idónea para representar eso (véase para este propósito el modelo de despliegue), el modelo se realiza pensando en dos tácticas, en particular: 
- Incremento de recursos mediante múltiples copias de procesamiento. La táctica se hace evidente en el diagrama mediante la existencia de varias instancias en las que se despliegan los mismos componentes, más para aquellos que más demanda tienen.
- Manejo de los recursos mediante priorización de eventos. En concreto, se priorizará la consulta y edición de historias médicas sobre cualquier otra operación o transacción en la aplicación.

## Sprint 1: Versión anterior del modelo de despliegue

Se muestra continuación una imagen del Modelo de Componentes creado que corresponde a nuestra visión de arquitectura sobre la empresa WIDMY.

![M Componentes](https://user-images.githubusercontent.com/88688814/219819881-0d01fa32-e206-4533-b9e8-509230a9f5fb.png)
