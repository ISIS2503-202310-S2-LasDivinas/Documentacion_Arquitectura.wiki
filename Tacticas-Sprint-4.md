# Decisiones de arquitectura para satisfacer los ASR

## Facilidad de modificación



## Seguridad, Integridad

- **Autenticar actores**: Se utiliza autenticación con el fin de garantizar que el usuario que está ingresando al sistema es quien dice ser: identificar su identidad.
- Con eso, se usa la táctica de **autorizar actores**: Con base en la identidad, se le asignan permisos de que puede o no hacer. 

## Desempeño, Latencia de la base de datos

- Subset: Se implementó el patrón subset para incorporar una nueva categoría de pacientes llamada "pacientes prioritarios". Este subconjunto se creó con el objetivo de mejorar la eficiencia en la atención médica de aquellos pacientes que cumplen con criterios específicos. Los pacientes prioritarios son aquellos mayores de edad que padecen de obesidad u obesidad mórbida. Mediante el uso del patrón subset, se extrajeron y seleccionaron únicamente aquellos pacientes que se ajustaban a estas condiciones, lo que permitió agilizar y enfocar la consulta de nuestro ASR de desempeño en dicha población. 
- Computed