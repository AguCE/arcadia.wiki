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
  <img src="https://user-images.githubusercontent.com/63968211/111335467-b4a56a80-8674-11eb-8c09-de558c92fc3e.jpg" "Gestion Vencimientos" {width=800px height=500px} />
</p>

Responde a las siguiente preguntas de negocio:
* ¿Cuál es nuestro tiempo medio de cobro y pago?
* ¿Cómo estamos a día de hoy con los cobros y los pagos?
* ¿Qué facturas tienen vencimiento a corto plazo?

El tiempo medio viene representado por un lado por dos indicadores numéricos con la media de los días en los que se ha dado el cobro o el pago o real; y a parte con dos histogramas que nos dan más información con respecto a estos periodos

Respecto a la situación actual de la facturación y los vencimientos a corto plazo, nos encontramos con una serie de indicadores calculados a nivel de PowerBI que agrupa los registros de la tabla de hechos. Evidentemente la ventaja de esta decisión que podemos cambiar estos indicadores sin que se vea afectadas las tablas del transaccional. 

<p align="center">
  <img src="https://user-images.githubusercontent.com/63968211/111491294-08c75200-873c-11eb-8cba-4742a2d9616c.jpg" "Gestion Vencimientos" {width=500px height=300px} />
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



<p align="center">
  <img src="https://user-images.githubusercontent.com/63968211/111335458-b2431080-8674-11eb-9024-5526b90c9bee.jpg" "Detalle" {width=800px height=400px} />
</p>

# Detalle Gestión de Cobro

<p align="center">
  <img src="https://user-images.githubusercontent.com/63968211/111335481-b7a05b00-8674-11eb-8364-0c95994034b1.jpg" "Cobros" {width=800px height=400px} />
</p>

# Detalle Gestión de Pago

<p align="center">
  <img src="https://user-images.githubusercontent.com/63968211/111335477-b66f2e00-8674-11eb-9548-19d1d8e5db99.jpg" "Pagos" {width=800px height=400px} />
</p>
