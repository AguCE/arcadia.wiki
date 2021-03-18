La **gestión de cobros y pagos** siempre es una **tarea tediosa** en todas las empresas y que además cada organización tiene **criterios de presentar la información de manera muy específica**. 
Estas características hace que para las compañías que disponen de sistemas como ERP o herramientas de contabilidad, la forma de estructurar los registros no suele acomodarse a sus necesidades. En muchas ocasiones volvemos a la utilización de excel para hacer informes con una periodicidad diaria, semanal, que nos consumen al final del mes muchas horas en tratamiento de datos. Por ello las herramientas de BI como PowerBI es una buena opción para generar los indicadores que muestren la información adecuada.

# Objetivo y alcance
Este cuadro de mando tiene como finalidad ser una **herramienta** operativa, es decir** para el día a día**, en la cual vamos a encontrar la información para llevar acabo la gestión de cobro. Por eso su diseño trata de ser lo más sencillo posible, no tienen filtros dentro del diseño (sí en el panel de filtros) y cuenta sólo 4 pantallas.
A parte se incluyen una serie de tablas,  para la exportación a excel, de los registros que se suelen solicitar y manipulara con bastante frecuencia.

Está **orientado para** que los usuarios se encuadren dentro de uno de estos roles:
* Un **Responsable de tesorería**, el cual dispone en la primera ventana el estado de la situación de los cobros y pagos a nivel agregado
* **Técnicos en la gestión de cobro**, que disponen de niveles de detalle mayores para conocer la situación específica de cada factura.

Insisto,**su finalidad no es hacer un análisis financiero** de rentabilidad, solvencia o liquidez de diferentes unidades organizativas. Su objetivo es ser una herramienta de uso diario para responder a la pregunta **¿cómo vamos en relación a los cobros y pagos?**
</p>

# Evolución de vencimientos
Esta primer hoja trata de ser muy sintética, mostrando sólo los indicadores globales y permitiendo con este diseño su impresión en una única hoja

<p align="center">
  <img src="https://user-images.githubusercontent.com/63968211/111335467-b4a56a80-8674-11eb-8c09-de558c92fc3e.jpg" "Gestion Vencimientos" />
</p>

Responde a las siguiente preguntas de negocio:
* ¿Cuál es nuestro tiempo medio de cobro y pago?
* ¿Cómo estamos a día de hoy con los cobros y los pagos?
* ¿Qué facturas tienen vencimiento a corto plazo?

El tiempo medio viene representado por un lado por dos indicadores numéricos con la media de los días en los que se ha dado el cobro o el pago o real; y a parte con dos histogramas que nos dan más información con respecto a estos periodos

Respecto a la situación actual de la facturación y los vencimientos a corto plazo, nos encontramos con una serie de indicadores calculados a nivel de PowerBI que agrupa los registros de la tabla de hechos. Evidentemente la ventaja de esta decisión que podemos cambiar estos indicadores sin que se vea afectadas las tablas del transaccional. 

<p align="center">
  <img src="https://user-images.githubusercontent.com/63968211/111491294-08c75200-873c-11eb-8cba-4742a2d9616c.jpg" "Gestion Vencimientos"  />
</p>

Así nos encontramos en la primera tabla:
*  **Cobros teóricos del ejercicio**: el importe económico cuya fecha de vencimiento es en este ejercicio, independientemente de su fecha de emisión
*  **Cobros realizados en el ejercicio**: Importes cobrados  en el ejercicio actual independientemente de sus fechas de emisión y vencimiento
*  **Cobros vencidos pendientes del ejercicio**: Un subgrupo de los "Cobros teóricos del ejercicio", concretamente aquellos que están pendientes y han vencido.
*  **Cobros pendientes de ejercicios previos**: Toma todas aquellas facturas pendiente de cobro, cuyo vencimiento es anterior a este ejercicio.
Con respecto a los pagos, siguen los mismos criterios que los indicadores anteriores, pero sobre las factura que debemos da pagar.

La segunda tabla,
* es exclusiva de los **importes pendiente de cobro y de pagos**, agrupando el importe económico en** por intervalos de tiempo**: "**< 0**" son aquellas facturas vencidas; "**0**" que vencen hoy; "**10**", "**20**";"**30**" que vencen en menos de 10, 20, 30 días respectivamente; "**>30**" por encima de los 30 días

Por último, el gráfico de barras muestra el importe económico de los "Cobros Teóricos", "Cobros Pendientes", "Pagos teóricos" y "Pagos pendientes" agrupados por fecha.

# Detalle de todos los vencimientos

Realmente esta ventana  aparece al pulsar sobre el botón de información  de la ventana de vencimientos, que está al lado de la primera tabla. Representa el nivel de granularidad más bajo ya que muestra el detalle de todos los registros casi igual a la tabla de datos del transaccional. 
La finalidad es tener el detalle de todas y cada una de las facturas y poder realizar exportaciones a xls.


<p align="center">
  <img src="https://user-images.githubusercontent.com/63968211/111335458-b2431080-8674-11eb-9024-5526b90c9bee.jpg" "Detalle" />
</p>

Los indicadores muy sencillos. Dos indicadores numéricos el importe pendiente de cobro,  el porcentaje que supone  es importe (%VPC); un gráfico del tipo treemap con el importe económico por el estado que aparece en la fuente de los datos; y en la parte inferior una tabla con el detalle de cada factura.

Analizando la tabla vemos que las filas hacen referencia a las facturas y como atributos nos encontramos datos de identificación de la factura, si es de gasto o de ingreso, unidad organizativa a la que pertenece (unidad funcional y territorial), proyecto, estado (aceptada, pagada, pendiente..), si se encuentra vencida, fechas, importe económico. 

Las variables anteriores hacen referencia a métricas que o bien son del transacional, o lo hemos calculado con el ELT, y muy vinculadas a los metadatos propios de la factura.  Las dos últimas columnas de la tabla (Seguimiento, y VectorS) son especialmente interesantes por dos motivos:
1. Son registros relacionados con los procesos de seguimiento del estado de cada factura. Es decir miden el número de comunicaciones con el tercero (cliente o proveedor) sobre cada factura; y además tiene una evaluación de si ese contacto fue positivo, neutro o negativo.
2. Son registros que proceden de otra tabla totalmente distinta que es generada, en este caso por una aplicación de PowerApps.

# Detalle Gestión de Cobro
En esta página se muestra exclusivamente la información referente a las facturas de cobros. A diferencia de las ventanas anteriores si se incluye un filtro, a modo de selección de rango de fechas que determina el periodo de tiempo.

<p align="center">
  <img src="https://user-images.githubusercontent.com/63968211/111335481-b7a05b00-8674-11eb-8364-0c95994034b1.jpg" "Cobros"  />
</p>

Esta página de detalle muestra  por un lado dos indicadores generales, independientes al filtro de tiempo, que son los "Pendientes de Cobro" y los "Pendientes de cobro vencido". Estos datos permanecen estáticos a diferencia del resto de indicadores de esta página que se calculan  para el periodo seleccionado.  Por lo tanto los indicadores sobre "Vencimientos", "Cobros", "Pendientes de Cobro", "Pendientes de Cobro Vencido", "%VPC"; el gráfico setorial y la tabla de detalle, se calculan en función del rango del tiempo. 


# Detalle Gestión de Pago

<p align="center">
  <img src="https://user-images.githubusercontent.com/63968211/111335477-b66f2e00-8674-11eb-9548-19d1d8e5db99.jpg" "Pagos"/>
</p>
