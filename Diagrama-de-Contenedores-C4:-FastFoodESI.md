# Diagrama de Contenedores C4: FastFoodESI

<img width="961" height="1216" alt="image" src="https://github.com/user-attachments/assets/a47b36a1-e2cc-4be8-816e-3e7e01e198f7" />


##  Web Application (Frontend)
* **Tecnología:** Vaadin, HTML5 y JavaScript.
* **Responsabilidad:** Proporcionar una interfaz de usuario fluida e interactiva para todos los actores (Clientes, Camareros, Cocineros, Repartidores y Administradores).



##  Server Application (Backend & UI Logic)
* **Tecnología:** Java, Spring y Vaadin.
* **Responsabilidades:**
    * **Lógica de Negocio:** Validar pedidos, gestionar productos y coordinar los flujos de trabajo.
    * **Seguridad:** Privar de aquellas funcionalidades destinadas a roles exclusivos a usuarios ajenos al mismo.
    * **Orquestación:** Decidir qué información debe ver cada empleado en tiempo real.



##  Database (Persistencia)
* **Tecnología:** SQL.
* **Responsabilidad:** Almacenar de forma segura y consistente toda la información del negocio.
* **Estructura de Datos:**
    * **Entidades Maestras:** turnos, estados_pedido, tipos_producto.
    * **Operaciones:** pedidos, lineas_pedido.
    * **Organización:** negocios, propietarios, empleados.



##  Protocolos de Comunicación

1. **HTTP/XHR:** Cada vez que se interacciona con la herramienta, viaja un objeto **JSON** por HTTP.
2. **JPA / JDBC:** La comunicación es local mediante llamadas a nivel de sistema de archivos.
3. **SMTP:** Para el envío de correos, se utiliza autenticación **STARTTLS** para asegurar que los correos de confirmación de pedidos o gestión de personal lleguen a la bandeja de **Mailtrap**.