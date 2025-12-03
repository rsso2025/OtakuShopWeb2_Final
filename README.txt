OtakuShopWeb2 – Sistema de E-Commerce en Java EE

Versión Estable: 2.2 (2025) Proyecto formativo SENA – Análisis y
Desarrollo de Software

1. Resumen del Proyecto

OtakuShopWeb2 es una plataforma de comercio electrónico diseñada para la
venta de productos de anime. Incluye catálogo, carrito de compras,
autenticación, roles y APIs REST.

2. Arquitectura y Tecnologías Utilizadas

-   Arquitectura MVC
-   Java 24 + Java EE 8
-   Tomcat 9
-   MySQL 8.0
-   JSP + JSTL
-   Servlets REST

3. Estructura Principal del Proyecto

    /OtakuShopWeb2
     ├── src/main/java
     ├── src/main/webapp
     ├── sql

4. Funcionalidades Principales

-   Registro y autenticación
-   Catálogo de productos
-   Carrito de compras
-   Creación de pedidos
-   CRUD del catálogo para administrador

5. Gestión de Roles

-   Administrador: Control total del catálogo
-   Cliente: Compras y pedidos

6. Conexión y Modelo de Datos

Conexión con pool JDBC y modelo Usuario con campos id, username, email,
password y rol.

7. Usuarios de Prueba

-   admin@otakushop.com / admin123
-   user1@otakushop.com / user123
-   usuario@otakushop.com / usuario123
-   usuario2@otakushop.com / user456

8. APIs REST

-   /api/productos
-   /api/usuarios
-   /api/pedidos

9. Despliegue en Tomcat 9

Importar, configurar BD, ajustar Conexion.java, construir y ejecutar.

10. Autor

Richard Smith Sánchez Ortega. – Aprendiz Tecnologo en Analisis y Desarrollo de Software – SENA

12. Licencia

Uso educativo.
