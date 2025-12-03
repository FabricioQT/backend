Backend Evaluación 3 - Spring Boot + MySQL

1) Crear base de datos:

CREATE DATABASE tienda CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

2) Configurar usuario y clave en src/main/resources/application.properties si no usas root sin password.

3) Para compilar y ejecutar:

mvn clean package
java -jar target/backend-eval3-0.0.1-SNAPSHOT.jar

API disponible en:
GET/POST/PUT/DELETE http://localhost:8080/api/v1/products
