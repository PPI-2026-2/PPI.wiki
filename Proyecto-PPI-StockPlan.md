Descripción:

StockPlan es una aplicación web orientada a la gestión integrada de inventarios y pedidos, diseñada para facilitar el control de las existencias, la recepción de mercancía y el seguimiento de los pedidos hasta su entrega en tienda. El proyecto surge como respuesta a las dificultades que pueden presentarse en el control de entradas y salidas de productos, el registro de mercancía rechazada por condiciones de calidad y el seguimiento de las solicitudes realizadas por los clientes. La falta de un registro centralizado puede generar diferencias entre las cantidades disponibles y las existencias reales, retrasos en la atención de los pedidos y poca información para anticipar el agotamiento de determinados productos.

La solución permitirá gestionar productos, registrar la recepción de mercancía diferenciando las cantidades recibidas, aceptadas y rechazadas. Además, contará con alertas para identificar productos con niveles bajos o agotados y un componente de reposición inteligente, basado en el historial de consumo, el cálculo del consumo promedio y la estimación de la cobertura del inventario, con el propósito de generar recomendaciones de reposición. El sistema estará orientado a un entorno controlado y contemplará posteriormente su implementación mediante Docker y servicios de AWS para validar aspectos básicos de despliegue, monitoreo y disponibilidad.

Problema:

En la gestión de inventarios y pedidos se presentan dificultades relacionadas con el control de existencias, el registro de entradas y salidas, la identificación de productos rechazados por condiciones de calidad y el seguimiento de los pedidos. La ausencia de un registro centralizado puede generar inconsistencias entre las cantidades disponibles y las cantidades reales, así como retrasos en la atención de los pedidos y falta de
información para anticipar el agotamiento de determinados productos.

<img width="864" height="434" alt="image" src="https://github.com/user-attachments/assets/2a63e13b-345d-44e3-a85a-9c64d34dd046" />


Alcance:

StockPlan contempla el desarrollo de una aplicación web para la gestión de productos, inventario y pedidos en un entorno controlado. La solución contará con roles, donde cada uno tendrá funciones de acuerdo con sus responsabilidades dentro del sistema. Se incluirán procesos para el registro de productos, recepción de mercancía, control de existencias, movimientos de inventario, gestión y seguimiento de pedidos, registro de productos rechazados, generación de alertas y recomendaciones de reposiciones basadas en el consumo histórico.

Objetivo: 

Desarrollar una aplicación web para la gestión integrada de inventarios y pedidos que permita controlar las entradas, salidas, ventas y rechazos de productos, realizar el seguimiento de los pedidos hasta su entrega en tienda y generar recomendaciones de reposición a partir del historial de consumo, con el fin de mejorar la trazabilidad del inventario.

<img width="867" height="296" alt="image" src="https://github.com/user-attachments/assets/4378fa47-edc2-48a1-aaab-328d377193aa" />


Objetivos específicos:

1. Diseñar e implementar un módulo para la gestión de productos e inventario que permita controlar las existencias y registrar sus diferentes movimientos.

2. Implementar un proceso de recepción de mercancía que permita registrar las cantidades recibidas, aceptadas y rechazadas, incluyendo el motivo del rechazo cuando corresponda.

3. Desarrollar un módulo de gestión de pedidos que permita registrar las solicitudes de los clientes y realizar el seguimiento de su estado hasta la entrega en tienda.

4. Implementar un mecanismo de alertas que permita identificar productos con niveles bajos de inventario y productos agotados.

5. Desarrollar el componente de reposición inteligente mediante el análisis del historial de consumo, el cálculo del consumo promedio y la estimación de la cobertura del inventario.

6. Implementar y evaluar la solución inicialmente en un entorno local y posteriormente mediante Docker y servicios de AWS, con el propósito de validar su funcionamiento y las condiciones básicas de despliegue, monitoreo y disponibilidad.



<img width="864" height="572" alt="image" src="https://github.com/user-attachments/assets/4f00f443-c5f6-4619-85a2-ced6f02d544e" />

Herramientas que se va a utilizar:

Conjunto de manera local: React.js + Node.js/Express + Oracle 19c + Docker + Git/GitHub + Postman.

Conjunto en AWS: EC2 + RDS Oracle + Auto Scaling + Route 53

