
<p align="center">
  <img src="https://user-images.githubusercontent.com/63968211/110991210-a3a6e180-8374-11eb-83b8-2e4a50418adc.gif" />
</p>


Este es un ejemplo de un **cuadro de mando orientado a los KPI del área de operaciones** realizado con **PowerBI**. Búsca ser una herramienta de fácil utilización por parte de los interlocutores, por ello se ha definido su navegación en 3 niveles de granularidad. 
Respecto al modelo de datos, indicar que es bastante simple. Está compuesto por una tabla de hechos, y algunas tablas de dimensiones. Concretamente es un excel que está en Sharepoint, pero al igual podría ser una tabla de CDS (Common Data Service), una base de datos operacional on un Datalake.

La tabla de hechos contiene información sobre las tareas y las características asociadas: trabajador asignado, proyecto, codigo de la tarea, descripción, fechas planificadas, fechas reales, % de avance, horas acumuladas.... La idea era utilizar un modelo de registros y atributos, simple, común a la mayoria de las aplicaciones de gestión de proyectos o  archivos excel tan habituales en pequeñas empresas. 

### Finalidad:
* Normalizar, digitalizar, y automatizar el cálculo de indicadores de la operación. Es decir, desacoplar esta tarea de los usuarios que pueden ser considereados como responsables del proceso. Evidentemente esto genera como beneficio ahorro de tiempos, disminución de errores de cálculo...
* Permitir la navegación hacia el detalle (Drill Down) para que el usuario pueda decidir a que nivel quiere mantenerse

# Nivel 1: Visión General

Esta pantalla inicial es por la cual se comienza la navegación en el cuadro, y su enfoque es ver la totalidad de la cartera de proyectos y mostrar indicadores a nivel global.

[![CMJP_1](https://user-images.githubusercontent.com/63968211/110802861-e2f30680-827e-11eb-8163-fe00419be64a.jpg)](https://www.youtube.com/watch?v=DSZq8_tGM6M "CMO-PB")


En este nivel a excepción de los nombre de los jefe de proyecto, su fotografía o los nombres de los proyectos, el resto son medidas calculada en PowerBI (conteos, agrupaciones, porcentajes o algunas más complejas como la estimación del tiempo para acabar el proyecto).

### Secciones
Está dividido en tres secciones: **indicadores numéricos; gráficas de evolución, y tablas**.
* Dentro de los **indicadores númericos**: tenemos el contejo del numero de proyectos en ejecución, el estado de las tareas desde distintas perspectivas (total de tareas, tareas cerrradas, abiertas, no empezadas, retrasadas y no retrasadas); y por último los porcentajes de avance. Son  dos  indicadores, por un lado el porcentaje de avance declarado global y por otro lado el porcentaje de avance consumido real.
* El **%Avande Declarado** es calculado de manera ponderada, a través los avances registrados en cada una de las tareas por el trabajador que las tienen asignada.  En cambio el **%Avance consumido** es un calculo a partir de las horas declaradas y las horas planificadas. Por lo tanto si "%Avance consumido > Avande Declarado" se está consumiendo más recursos (horas hombre) de lo que se planificó.

<p align="center">
  <img src="https://user-images.githubusercontent.com/63968211/110811827-57ca3e80-8287-11eb-830e-1dbdfa209bd1.jpg" />
</p>

* La **gráficas de evolución** vienen a complementar a los *% de Avance*. Es el mimso indicador pero cambiando de variable una está espresada en terminos monetarios (Euros) y la otra en tiempo.  El valor mínimo del gráfico muestra el valor teórico (el tiempo o los euros que deberiamos llevar consumidos) el valor central que es equivalente al área azul, es la cantidad que llevamos consumida de la magnitud. El número en color dorado representado también por una línea dorada es el valor planificado; y el máximo es la estimación calculada de lo que vamos a necesitar para ejecutar  el resto de las tareas que tenemos en el backlog. Es decir, el máximo de la gráfica nos indica el importe de tiempo o económico al que vamos a llegar si seguimos ejecutando a este ritmo.

* Tabla 1: **Resumen de jefes de proyecto**
Esta tabla está formada por la selección de los nombres y fotografías de los jefes de proyecto y los indicadores de resumen calculados en PBI. Podemos ver el numero de proyectos vivos asiganados a cada JP, el coste planificado, el coste estimado para terminar la ejecución del proyecto y el gap entre ambas magnitudes.

* Tabla 2: **Resumen de los proyectos**
En esta tabla se agrupa la información por proyectos. Horas planificadas, horas consumidas, % Avance declarado y GAP de horas. A parte la primera columna en una clasificación ascendente de los proyectos. Esta variable enumera cada proyecto en un intervalo de 1 a el numero total de proyectos en función a un parámetro que podemos seleccionar a través del desplegable encima de la tabla. 
Al seleccionar una u otra magnitud ( "%Avance declarado" y "GAP de horas") se clasificarán los proyectos acorde a su estado con esa variable.

<p align="center">
  <img src="https://user-images.githubusercontent.com/63968211/110938822-bbf70c00-8334-11eb-87b4-2040443cd12b.gif" />
</p>


Este nivel es mandado de manera automática, diariamente a las cuentas de correo designadas como pertinentes (CPO, CEO..). Así conseguimos que a parte de poder acceder al servicio de PowerBI, a estos usuarios les llegue un correo todas la mañanas con un pdf adjunto de este nivel, así como el link al cuadro de mando.

# Nivel 2: Detalle de JP

Para acceder al nivel de Jefe de Proyectos, hay que pulsar sobre el nombre del jefe de proyecto que se desee en la tabla de agregación. Esto genera dinámicamente la hoja especifica del JP seleccionado. 
Toda la información que aparezca en esta nueva página será exclusiva del JP seleccionado, por lo tanto no tendremos que filtrar para acotar la información correspondiente de la carteara del JP.

![CMJP_3](https://user-images.githubusercontent.com/63968211/110803511-8e9c5680-827f-11eb-92c6-ee2f25ea0812.jpg)

Hay ciertos indicadores que son reutilizados  pero segmentados a la cartera del JP, como pueden ser el número de proyectos en ejecución, % de avance...
El estado de las tareas, se han convertido en la sección del estado de backlog. Este está compuesto por dos gráficos sectoriales con el estado de las tareas.
Como nuevos indicadores aparecen:
* Los proyectos se muestran a través de un diagrama de burbujas que tiene como ejes el % Avance declarado en las tareas, y el cálculo de % de recursos (horas) que se han consumido sobre la planificación. Cada burbuja es un proyecto y su diámetro es el importe de coste planificado. Por lo tanto en un vistazo vemos que proyectos están sufriendo retraso, así cuales son los proyectos que tienen comprometidos más recursos.
* Un gráfico de barras donde se compra el consumo de horas reales con el consumo teórico acorde a la planificación y el grado de avance, agrupados por tipología de tareas.

<p align="center">
  <img src="https://user-images.githubusercontent.com/63968211/110958570-2156f700-834d-11eb-9135-3a1e762ec55b.jpg"/>
</p>

* La tabla de indicadores muestra para las variables tiempo y coste, los valores planificados, los consumos reales, el gap entre la  planificación y el consumo real, así como la estimación del esfuerzo que queda por hacer para finalizar todas las tareas, así como la estimación del coste total de horas y euros de finalizar la pila de trabajo.


# Nivel 3: Detalle de Proyecto

Al seleccionar un proyecto podremos ver el detalle del mismo. Podremos navegar a este nivel tanto desde el nivel general como desde el nivel de jefe de proyecto.

![CMJP_5](https://user-images.githubusercontent.com/63968211/110803589-a1169000-827f-11eb-8909-1f98646c46d9.jpg)

En este nivel veremos la imagen del JP responsable del proyecto, el nombre del proyecto, su descripción. La mayoría de los indicadores, provienen de los otros niveles, y adicionalmente se incluye el una tabla con los trabajadores que forman parte del proyecto y el estado de las tareas que tienen asignadas.