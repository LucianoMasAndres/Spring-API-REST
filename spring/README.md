# API REST para Gestión de Productos

## 📝 Descripción del proyecto
API REST para un sistema de e-commerce básico que permite gestionar productos.

## ⚙️ Tecnologías utilizadas
- Java 17
- Spring Boot 3.1.5
- Maven
- Spring Web
- Spring Data JPA
- H2 Database
- Lombok
- Spring Boot DevTools
- Springdoc OpenAPI

## 🚀 Instrucciones para clonar y ejecutar
1. Clonar el repositorio: `git clone <url-del-repositorio>`
2. Navegar al directorio del proyecto: `cd productos-api`
3. Ejecutar la aplicación: `mvn spring-boot:run`

## 🌐 Tabla de endpoints
| Método | Ruta | Descripción |
| --- | --- | --- |
| GET | /api/productos | Listar todos los productos |
| GET | /api/productos/{id} | Obtener producto por ID |
| GET | /api/productos/categoria/{categoria} | Filtrar por categoría |
| POST | /api/productos | Crear producto |
| PUT | /api/productos/{id} | Actualizar producto completo |
| PATCH | /api/productos/{id}/stock | Actualizar solo el stock |
| DELETE | /api/productos/{id} | Eliminar producto |

## 🔗 Instrucciones para acceder a Swagger UI y consola H2
- Swagger UI: [http://localhost:8080/swagger-ui/index.html](http://localhost:8080/swagger-ui/index.html)
- Consola H2: [http://localhost:8080/h2-console](http://localhost:8080/h2-console)
    - JDBC URL: `jdbc:h2:mem:testdb`
    - User Name: `sa`
    - Password: (dejar en blanco)

## 💭 Conclusiones personales sobre lo aprendido
En este trabajo práctico he aprendido a desarrollar una API REST completa y profesional con Spring Boot. He aplicado la arquitectura en capas, validaciones, manejo de errores, persistencia con Spring Data JPA y documentación con Swagger.

## 👤 Tu nombre y legajo
- Nombre: [Tu Nombre]
- Legajo: [Tu Legajo]
