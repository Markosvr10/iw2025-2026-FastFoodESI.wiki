# Diagrama de Contexto C4: FastFoodESI

<img width="1645" height="525" alt="image" src="https://github.com/user-attachments/assets/b9c24959-960c-4f27-9fd9-be5a285dc5e5" />


El sistema **FastFoodESI** centraliza todas las operaciones de un negocio de comida rápida. Su objetivo es reducir los tiempos de espera mediante la sincronización en tiempo real entre la toma de pedidos (online o presencial) y las estaciones de trabajo (cocina, barra y repartidores), además de automatizar el control administrativo.



##  Componentes y Actores

* **FastFoodESI:** El núcleo de la solución. Maneja la lógica de negocio, persistencia de datos y coordinación de pedidos.
* **Cliente Online:** Usuario externo que accede vía web para realizar pedidos a domicilio o para recoger.
* **Cliente Presencial:** Usuario que interactúa físicamente en el local para consumir en sitio.
* **Administrador:** Usuario con permisos totales para el mantenimiento del catálogo de comida y la plantilla de trabajadores.
* **Staff (Varios):** Empleados (Camarero, Cocinero, Barra, Repartidor) que utilizan el sistema para cumplir su rol operativo.
* **Visualización de los productos ofertados:** Servicio ofertado al consumidor, a través del cual se accede al menú.
* **Ofrece dirección de entrega:** Servicio ofertado al repartidor, a través del cual se le facilita la dirección del cliente.
* **Gestiona personal y productos ofertados:** Servicio ofertado al administrador, a través del cual puede gestionar el catálogo de comida y la plantilla de trabajadores.



##  Flujos de Operación

###  Gestión de Pedidos
El sistema recibe entradas de **Clientes (Online)** y **Camareros (Presencial)**. A su vez, distribuye la información instantáneamente a las pantallas de **Cocina**.

###  Ciclo de Trabajo
Los **Cocineros** y **Encargados de Barra** notifican al sistema cuando un producto está listo. El sistema cambia automáticamente el estado del pedido para su entrega.

###  Gestión Administrativa
El **Administrador** realiza operaciones de mantenimiento (CRUD): crear, consultar, actualizar o borrar sobre el catálogo de productos y el registro de empleados, asegurando el buen funcionamiento del negocio.![alt](url)
