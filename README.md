# API REST - Gestión de Productos

##  Descripción del proyecto
Este proyecto implementa una **API REST completa en Spring Boot** para la gestión de productos de un sistema de e-commerce.  
Permite realizar operaciones CRUD sobre los productos, incluyendo creación, actualización, eliminación, búsqueda por categoría y actualización parcial de stock.  

El desarrollo sigue una **arquitectura en capas profesional** (modelo, repositorio, servicio, controlador, DTOs y manejo global de excepciones)  
e integra **validaciones automáticas**, **persistencia con H2**, **documentación interactiva con Swagger**, y **manejo centralizado de errores** con `@ControllerAdvice`.  

El objetivo fue poner en práctica todos los conceptos vistos en la materia **Programación III**, integrando buenas prácticas de diseño, modularidad y documentación de APIs REST.

---

##  Tecnologías utilizadas
- **Java 22**
- **Spring Boot 3.3.5**
- **Spring Web** – para exponer los endpoints REST
- **Spring Data JPA** – para la persistencia de datos
- **H2 Database** – base de datos en memoria para pruebas
- **Bean Validation (Jakarta Validation)** – para validar datos de entrada
- **Lombok** – para reducir código repetitivo
- **Spring Boot DevTools** – para recarga automática
- **Springdoc OpenAPI (Swagger UI)** – para documentar y probar la API
- **Maven** – como herramienta de construcción y gestión de dependencias

---

 Instrucciones para acceder a Swagger UI y consola H2
 Swagger UI (Documentación interactiva)

Permite explorar y probar los endpoints sin Postman.
 URL: http://localhost:8080/swagger-ui/index.html

 Consola H2 (Base de datos en memoria)

Permite visualizar y ejecutar consultas SQL sobre la base de datos en memoria.
 URL: http://localhost:8080/h2-console

Parámetros de conexión:

JDBC URL: jdbc:h2:mem:productosdb

User: sa

Password: (dejar vacío)

 Conclusiones personales sobre lo aprendido

Este trabajo me permitió integrar todos los conceptos teóricos y prácticos de desarrollo de APIs REST con Spring Boot, comprendiendo cómo se comunican las capas de una aplicación moderna.

Aprendí a:

Diseñar una arquitectura en capas clara y mantenible.

Utilizar DTOs para desacoplar el modelo interno de la interfaz pública.

Aplicar validaciones automáticas con Bean Validation.

Manejar errores de forma centralizada y estandarizada con @ControllerAdvice.

Implementar persistencia con Spring Data JPA y bases de datos H2.

Documentar profesionalmente la API con Swagger/OpenAPI, lo que facilita su comprensión y prueba.

Usar Swagger UI como una herramienta visual poderosa para depurar y demostrar el funcionamiento de los endpoints.

En conjunto, este proyecto refuerza la importancia de la modularidad, la claridad del código y la documentación, habilidades fundamentales para el desarrollo profesional de software backend.

Juan Lucas Retamales Lazo
51053   3K9   2025