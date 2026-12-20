# Interpretación de Machine Learning

Javier Garrido - Data Analyst

## Comparación de modelos

Hemos comparado un baseline, una regresión logística
y un árbol de decisión.

Los tres enfoques han obtenido una accuracy del
91,95 % en el conjunto de evaluación.

Sin embargo, ninguno ha conseguido clasificar
correctamente los 2.610 clientes de la clase 1.

Esto significa que los modelos entrenados no han
mejorado los resultados del baseline.

## Interpretación de las métricas

La accuracy es elevada debido a que la mayoría de
los clientes pertenecen a la clase 0.

El recall y el F1 de la clase 1 son iguales a cero.
La precision se representa como cero porque no
existen predicciones positivas.

Por tanto, debemos analizar varias métricas y no
solamente el porcentaje total de aciertos.

## Utilidad empresarial

Los resultados permiten identificar las limitaciones
de los modelos utilizados para estudiar el cumplimiento
contractual de los clientes.

Actualmente, los modelos no serían adecuados para
detectar casos de la clase minoritaria.

No recomendamos utilizarlos para tomar decisiones
reales sobre clientes.

## Limitaciones

Existe un desequilibrio importante entre las clases.

Solo hemos utilizado los ingresos y el importe
del producto contratado como variables del modelo.

No podemos garantizar que toda la información
estuviera disponible antes del incumplimiento.

Por ello, los resultados corresponden a un análisis
de clasificación retrospectiva y no a una predicción
futura validada.

## Posibles mejoras

En futuros experimentos se podría estudiar el
tratamiento del desequilibrio, utilizar otras
variables justificadas y comparar nuevas
configuraciones de los modelos.