Descripción:

StockPlan es una aplicación web orientada a centralizar la gestión de inventarios y pedidos, facilitando el control de productos, existencias, recepción de mercancía y seguimiento de pedidos hasta su entrega en tienda. El sistema permitirá al administrador gestionar las principales operaciones del inventario, registrar las cantidades recibidas, aceptadas y rechazadas durante la recepción de mercancía, controlar los movimientos de productos y consultar el estado de los pedidos. Por su parte, el cliente podrá realizar pedidos y consultar su estado, mientras que el empleado será responsable de preparar los pedidos y actualizar su disponibilidad para la entrega.

El proyecto incorpora como elemento diferenciador un mecanismo de detección de excepciones, generación de alertas y acciones sugeridas, orientado principalmente al administrador. Mediante reglas de negocio, el sistema podrá identificar situaciones que requieran atención y presentar recomendaciones para facilitar su gestión, incluyendo posibles acciones de reposición. Estas recomendaciones podrán complementarse con información obtenida del historial de consumo, el consumo promedio y la cobertura estimada del inventario. La decisión final permanecerá bajo responsabilidad del administrador, quien podrá revisar y gestionar cada situación desde la aplicación

Problema:

En la gestión de inventarios y pedidos se presentan dificultades relacionadas con el control de existencias, el registro de entradas y salidas, la identificación de productos rechazados por condiciones de calidad y el seguimiento de los pedidos. La ausencia de un registro centralizado puede generar inconsistencias entre las cantidades disponibles y las cantidades reales, así como retrasos en la atención de los pedidos y falta de
información para anticipar el agotamiento de determinados productos.

<img width="864" height="434" alt="image" src="https://github.com/user-attachments/assets/2a63e13b-345d-44e3-a85a-9c64d34dd046" />


Alcance:

StockPlan contempla el desarrollo de una aplicación web para la gestión integrada de productos, inventario y pedidos en un entorno controlado. La solución contará con los roles de cliente, empleado y administrador, cada uno con funciones de acuerdo con sus responsabilidades. El administrador tendrá el enfoque principal del sistema, con funcionalidades para gestionar productos, controlar existencias y movimientos de inventario, recibir mercancía, registrar cantidades aceptadas y rechazadas, consultar pedidos y supervisar las operaciones relacionadas con el inventario. El cliente podrá consultar productos, realizar pedidos y consultar su estado, mientras que el empleado podrá gestionar la preparación y disponibilidad de los pedidos para su entrega en tienda.

Como elemento diferenciador, StockPlan incorporará un mecanismo de detección de excepciones mediante reglas de negocio, capaz de identificar situaciones como productos con inventario bajo o agotado, pedidos con existencias insuficientes, diferencias en la recepción de mercancía y productos rechazados. Estas situaciones generarán alertas y acciones sugeridas para que el administrador pueda revisarlas y decidir si ejecuta, modifica o descarta la recomendación. Además, se contempla un componente de reposición basado en el historial de consumo, el consumo promedio y la cobertura del inventario. Inicialmente, la solución será desarrollada de forma local utilizando React.js, Node.js, Express.js y PostgreSQL, y posteriormente se podrá evaluar su despliegue mediante Docker y servicios de AWS.

Objetivo: 

Desarrollar una aplicación web para la gestión integrada de inventarios y pedidos que permita controlar las entradas, salidas, ventas y rechazos de productos, realizar el seguimiento de los pedidos hasta su entrega en tienda y proporcionar al administrador alertas, recomendaciones de reposición y acciones sugeridas a partir de las situaciones detectadas en la operación y del historial de consumo, con el fin de mejorar la trazabilidad del inventario y apoyar la toma de decisiones.

<img width="867" height="296" alt="image" src="https://github.com/user-attachments/assets/4378fa47-edc2-48a1-aaab-328d377193aa" />


Objetivos específicos:

1. Diseñar e implementar un módulo para la gestión de productos e inventario que permita controlar las existencias y registrar los diferentes movimientos generados por las operaciones del sistema.

2. Implementar un proceso de recepción de mercancía que permita registrar las cantidades recibidas, aceptadas y rechazadas, incluyendo el motivo del rechazo cuando corresponda.

3. Desarrollar un módulo de gestión de pedidos que permita registrar las solicitudes de los clientes y realizar el seguimiento de su estado hasta la preparación y entrega en tienda.

4. Implementar las funcionalidades necesarias para que el administrador pueda consultar y supervisar el estado del inventario, los pedidos, las recepciones y los movimientos registrados en el sistema.

5. Implementar un mecanismo basado en reglas de negocio que permita detectar situaciones excepcionales relacionadas con el inventario, los pedidos y la recepción de mercancía, tales como productos agotados, niveles bajos de existencias, pedidos con inventario insuficiente y diferencias en las cantidades recibidas.

6. Desarrollar un sistema de alertas y acciones sugeridas que informe al administrador sobre las excepciones detectadas y facilite la revisión, ejecución, modificación o descarte de las acciones propuestas.

7. Desarrollar el componente de reposición inteligente mediante el análisis del historial de consumo, el cálculo del consumo promedio y la estimación de la cobertura del inventario, con el propósito de generar recomendaciones de reposición para apoyar la gestión administrativa.

8. Implementar y evaluar la solución inicialmente en un entorno local utilizando React.js, Node.js, Express.js y PostgreSQL, y posteriormente mediante Docker y servicios de AWS, con el propósito de validar su funcionamiento y las condiciones básicas de despliegue, monitoreo y disponibilidad.


<img width="1592" height="988" alt="Flujo integral de StockPlan" src="https://github.com/user-attachments/assets/4f9b76fe-0353-40cc-bffb-fe81e5521a2b" />


Herramientas que se va a utilizar:

Conjunto de manera local: React.js + Node.js/Express + Oracle 19c + Docker + Git/GitHub + Postman.


