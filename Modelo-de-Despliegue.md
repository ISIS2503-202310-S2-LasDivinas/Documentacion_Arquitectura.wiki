## Sprint 2: Modelo de despliegue actualizado con estilo de arquitectura _3-Tier_

Se muestra el modelo de despliegue actualizado, orientado a los ASR seleccionados en el Sprint 2 y dirigido a mejorar el desempeño de la aplicación. Se eligió el uso del estilo _3-Tier_ (3 niveles), de la familia componente-conector y en particular de la subfamilia llamado-retorno (de acuerdo con la clasificación dada en clase; nótese que la subfamilia puede variar según la bibliografía consultada).

<img width="982" alt="M Despliegue Tacticas Corregido" src="https://user-images.githubusercontent.com/88688814/225719560-4b6b4482-c3ec-4307-a727-74d90eec9cc4.png">

Nótese que se hace uso de dos tácticas, en particular: 
- Incremento de recursos mediante múltiples copias de procesamiento. La táctica se hace evidente en el diagrama mediante la existencia de varias instancias en las que se despliegan los mismos componentes, más para aquellos que más demanda tienen.
- Manejo de los recursos mediante priorización de eventos. En concreto, se priorizará la consulta y edición de historias médicas sobre cualquier otra operación o transacción en la aplicación.

Al igual que antes, se verifica que el presupuesto no sobrepasa los $9000 USD anual, por lo que la inversión en Cloud se mantiene por debajo del 25% de los ingresos, con la planta actual de 300 médicos cada uno aportando $10 USD mensual: 

<img width="263" alt="image" src="https://user-images.githubusercontent.com/88688814/225003934-35f16fcf-87a3-45cf-9297-542c1ab9ab33.png">

## Sprint 1: Versión anterior del modelo de despliegue

Se muestra continuación una imagen del Modelo de Despliegue creado que corresponde a nuestra visión de arquitectura sobre la empresa WIDMY. 

![M Despliegue](https://user-images.githubusercontent.com/88688814/219819902-81bb42b8-2047-4493-80db-0e7175a122cd.png)

Se quiere que la inversión en Cloud esté por debajo del 25% de lo que se obtiene por venta del servicio, siendo este un SaaS (Software as a Service) que escala por usuarios médicos. Es decir, entre más doctores están afiliados a la plataforma, mayores son las ganancias y por ende el presupuesto para invertir en soluciones tecnológicas. Se calcula una tarifa base por doctor de $10 (USD) mensual. Eso implica que, dada la planta actual de 300 médicos, las ganancias mensual totales rondan los $3000 USD, lo que da un presupuesto para Cloud de como máximo $750 USD mensual o $9000 USD anual.

![image](https://user-images.githubusercontent.com/88801644/219869656-41e34b9c-afa8-43b7-be7c-be8919bcd6d8.png)
