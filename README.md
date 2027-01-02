# ¡Hola! Soy Ignacio Melero Bohoyo

Desarrollador junior finalizando el Grado Superior en **Desarrollo de Aplicaciones Multiplataforma (DAM)**, enfocado en backend con **Java y Spring Boot** y en bases de datos con **SQL**.

Estoy consolidando lo aprendido en el ciclo con proyectos pequeños y frecuentes, y avanzando paso a paso hacia temas más completos: APIs REST bien estructuradas, persistencia con JPA, tests, seguridad y despliegue.

## Tecnologías

- **Lenguajes:** Java 17/21, SQL, TypeScript, JavaScript, Kotlin, HTML5, CSS3
- **Backend:** Spring Boot, APIs REST, JDBC, DAO, Hibernate
- **Frontend y móvil:** Angular, Android con Kotlin
- **Bases de datos:** PostgreSQL, MySQL, SQLite
- **Herramientas:** Git, GitHub, Maven, Docker, GitHub Actions, IntelliJ IDEA, VS Code

## Proyectos destacados

### 🎮 Tierra Muerta — supervivencia cooperativa en el navegador

**[▶ Jugar ahora](https://ignaciomelerobohoyo.github.io/supervivencia-2d-coop/3d.html)** · [Código fuente](https://github.com/IgnacioMeleroBohoyo/supervivencia-2d-coop)

Videojuego 3D de supervivencia cooperativo que se juega directamente en el navegador, sin registro: creas una partida, compartes un código de 6 letras y hasta 8 amigos se unen desde su casa. Exploras **Isla Amanecer**, una isla con bosque denso, ciudad portuaria, pueblos, puerto, cuevas y montaña nevada, buscando a tu hijo desaparecido mientras saqueas, cazas, cocinas, reclutas supervivientes y levantas tu asentamiento. Incluye primera y tercera persona (tecla V), construcción con troncos tipo The Forest (talas, cargas el tronco al hombro y construyes muros, puertas, torres y cabañas tronco a tronco), armas saqueables, misiones, perro compañero, ciclo día/noche, guardado local y menú de ajustes con teclas reasignables. Es un proyecto personal de aprendizaje con gráficos low-poly estilizados, iterado con feedback de amigos.

- **Tecnologías:** JavaScript, Three.js (WebGL), WebRTC con PeerJS para el cooperativo, HTML5/CSS3, GitHub Pages. El repositorio incluye además una versión descargable en Java y un proyecto Unity.

- [spring-boot-rate-limiting-api](https://github.com/IgnacioMeleroBohoyo/spring-boot-rate-limiting-api) — Spring Boot: límite de peticiones por cliente con interceptor, cabecera `X-RateLimit-Remaining` y respuesta 429 con `Retry-After`, con tests.
- [java-excepciones-personalizadas-cuentas](https://github.com/IgnacioMeleroBohoyo/java-excepciones-personalizadas-cuentas) — Java: excepciones personalizadas y validación de importes con `BigDecimal` en cuentas de ejemplo, con tests JUnit 5.
- [spring-boot-async-notificaciones](https://github.com/IgnacioMeleroBohoyo/spring-boot-async-notificaciones) — Spring Boot: notificaciones asíncronas con `@Async`, `CompletableFuture` y respuesta 202 Accepted, con tests.
- [java-colecciones-comparadores-inventario](https://github.com/IgnacioMeleroBohoyo/java-colecciones-comparadores-inventario) — Java: colecciones (`HashMap`, `TreeSet`), `Comparator` compuesto y `Map.merge` en un inventario, con tests JUnit 5.
- [spring-boot-subida-ficheros-documentos](https://github.com/IgnacioMeleroBohoyo/spring-boot-subida-ficheros-documentos) — Spring Boot: subida y descarga segura de ficheros con `MultipartFile`, validación de extensión, tamaño máximo y nombre saneado, con tests MockMvc.
- [spring-boot-jpa-informes-ventas](https://github.com/IgnacioMeleroBohoyo/spring-boot-jpa-informes-ventas) — Spring Data JPA: informes de ventas agrupados por categoría con `@Query`, `GROUP BY` y proyecciones de interfaz, con tests `@DataJpaTest`.
- [spring-boot-aop-auditoria-acciones](https://github.com/IgnacioMeleroBohoyo/spring-boot-aop-auditoria-acciones) — Spring AOP: auditoría transversal con anotación propia `@Auditable`, duración y registro de errores sin tocar el código de negocio, con tests MockMvc.
- [spring-boot-jpa-especificaciones-productos](https://github.com/IgnacioMeleroBohoyo/spring-boot-jpa-especificaciones-productos) — Spring Data JPA: filtros dinámicos combinables con `Specification` (categoría, precio máximo, stock y nombre) sobre un catálogo de productos, con tests de integración.
- [spring-boot-eventos-pedidos](https://github.com/IgnacioMeleroBohoyo/spring-boot-eventos-pedidos) — Spring Boot: eventos de dominio con `ApplicationEventPublisher` y `@EventListener` al crear pedidos.
- [java-patrones-diseno-tienda](https://github.com/IgnacioMeleroBohoyo/java-patrones-diseno-tienda) — Java: patrones de diseño Strategy, Factory y Observer aplicados a una tienda, con tests JUnit 5.
- [spring-boot-transacciones-pedidos](https://github.com/IgnacioMeleroBohoyo/spring-boot-transacciones-pedidos) — Spring Boot/JPA: transacciones con rollback al crear pedidos.
- [spring-boot-batch-importacion-csv](https://github.com/IgnacioMeleroBohoyo/spring-boot-batch-importacion-csv) — Spring Batch: importación de clientes desde CSV por bloques, saltando filas inválidas.
- [spring-boot-restclient-consumo-api](https://github.com/IgnacioMeleroBohoyo/spring-boot-restclient-consumo-api) — Spring Boot: consumo de una API externa con RestClient, timeouts y manejo de errores 404/502, con tests usando MockRestServiceServer.
- [spring-boot-validacion-dto-registro](https://github.com/IgnacioMeleroBohoyo/spring-boot-validacion-dto-registro) — Spring Boot: validación avanzada de DTOs con validador propio de DNI y validación de contraseñas que coinciden, errores por campo y tests MockMvc.
- [spring-boot-flyway-migraciones-productos](https://github.com/IgnacioMeleroBohoyo/spring-boot-flyway-migraciones-productos) — Spring Boot: migraciones de base de datos versionadas con Flyway (V1 esquema, V2 datos) e Hibernate en modo validate.
- [java-virtual-threads-descargas](https://github.com/IgnacioMeleroBohoyo/java-virtual-threads-descargas) — Java 21: hilos virtuales (Project Loom) con descargas simuladas en paralelo y tests que comprueban isVirtual().
- [spring-boot-openapi-actuator-productos](https://github.com/IgnacioMeleroBohoyo/spring-boot-openapi-actuator-productos) — Spring Boot: documentación OpenAPI con springdoc/Swagger UI y endpoints de Actuator (`health`, `info`, `metrics`), con tests MockMvc.
- [java-sealed-records-pagos](https://github.com/IgnacioMeleroBohoyo/java-sealed-records-pagos) — Java 21: sealed interface, records con validación y switch con pattern matching modelando métodos de pago.
- [spring-boot-cache-tareas-programadas](https://github.com/IgnacioMeleroBohoyo/spring-boot-cache-tareas-programadas) — Spring Boot: caché con `@Cacheable`/`@CacheEvict` y tarea programada con `@Scheduled` para el informe de stock, con tests de integración.
- [sql-funciones-ventana-ventas](https://github.com/IgnacioMeleroBohoyo/sql-funciones-ventana-ventas) — SQL: funciones ventana (`ROW_NUMBER`, `RANK`, `LAG`, `NTILE`, total acumulado y media móvil) sobre ventas de una tienda.
- [kotlin-corrutinas-lista-tareas](https://github.com/IgnacioMeleroBohoyo/kotlin-corrutinas-lista-tareas) — Kotlin: corrutinas con `async`/`await`, sealed class para el estado de pantalla y tests con `runTest`.
- [java-httpclient-consumo-api](https://github.com/IgnacioMeleroBohoyo/java-httpclient-consumo-api) — Java 21: consumir una API REST con `HttpClient`, records, `Optional` y tests JUnit 5.
- [docker-github-actions-api-productos](https://github.com/IgnacioMeleroBohoyo/docker-github-actions-api-productos) — API Spring Boot de productos empaquetada con Docker, levantada junto a PostgreSQL con Docker Compose y comprobada en cada push con GitHub Actions.
- [angular-rutas-guards-panel](https://github.com/IgnacioMeleroBohoyo/angular-rutas-guards-panel) — Panel Angular 18 con rutas protegidas por guard `canActivate`, login con formulario reactivo y datos con `HttpClient`.
- [junit5-mockito-servicio-pedidos](https://github.com/IgnacioMeleroBohoyo/junit5-mockito-servicio-pedidos) — Tests unitarios con JUnit 5 y Mockito: mocks, `verify`, `ArgumentCaptor`, tests parametrizados y casos de error sobre un servicio de pedidos.
- [spring-boot-api-paginacion-filtros](https://github.com/IgnacioMeleroBohoyo/spring-boot-api-paginacion-filtros) — API de catálogo con Spring Boot: paginación con `Pageable`, filtros opcionales combinables, ordenación, DTO y Spring Data JPA.
- [spring-boot-api-errores-perfiles](https://github.com/IgnacioMeleroBohoyo/spring-boot-api-errores-perfiles) — Spring Boot 3: manejo global de errores con `@RestControllerAdvice`, validación por campos, perfiles dev/prod y tests con MockMvc.
- [java-genericos-concurrencia-inventario](https://github.com/IgnacioMeleroBohoyo/java-genericos-concurrencia-inventario) — Java moderno: genéricos con límites, enums con comportamiento, records y concurrencia básica con `ExecutorService`.
- [api-biblioteca-spring-boot](https://github.com/IgnacioMeleroBohoyo/api-biblioteca-spring-boot) — API REST completa de biblioteca: Spring Boot 3, JPA con relaciones, DTO, validación, paginación, préstamos y tests con JUnit/Mockito.
- [biblioteca-angular-frontend](https://github.com/IgnacioMeleroBohoyo/biblioteca-angular-frontend) — Frontend Angular + TypeScript que consume la API de biblioteca: listado, búsqueda y formularios reactivos.
- [java-optional-fechas-ficheros](https://github.com/IgnacioMeleroBohoyo/java-optional-fechas-ficheros) — Agenda de eventos en Java moderno: Optional, java.time, ficheros NIO, records y enums.
- [sql-consultas-tienda](https://github.com/IgnacioMeleroBohoyo/sql-consultas-tienda) — Consultas SQL de una tienda: JOIN, GROUP BY, HAVING, subconsultas, índices y transacciones.
- [supervivencia-2d-coop](https://github.com/IgnacioMeleroBohoyo/supervivencia-2d-coop) — **Tierra Muerta**: supervivencia cooperativa 3D en el navegador (Three.js + WebRTC), isla explorable, construcción con troncos y primera/tercera persona. [Jugar en el navegador](https://ignaciomelerobohoyo.github.io/supervivencia-2d-coop/3d.html)
- [spring-boot-api-tareas](https://github.com/IgnacioMeleroBohoyo/spring-boot-api-tareas) — API REST CRUD de tareas con Spring Boot 3, validación y códigos HTTP.
- [java-streams-practica](https://github.com/IgnacioMeleroBohoyo/java-streams-practica) — Streams, records y lambdas en Java 21.
- [Spring_angular_bliblioteca](https://github.com/IgnacioMeleroBohoyo/Spring_angular_bliblioteca) — Proyecto Spring Boot + Angular.
- [Tienda-Comparadora-Back](https://github.com/IgnacioMeleroBohoyo/Tienda-Comparadora-Back) — Backend de una tienda comparadora de precios.
- [Chambita1](https://github.com/IgnacioMeleroBohoyo/Chambita1) — Proyecto final de DAM: web y aplicación móvil para encontrar prácticas.
- [ESCRICH-WEB3](https://github.com/IgnacioMeleroBohoyo/ESCRICH-WEB3) — Página web y base de datos para una administración de fincas.
- [portfolio-dam1](https://github.com/IgnacioMeleroBohoyo/portfolio-dam1) — Portfolio personal de DAM.

## Ruta de aprendizaje por materias

### Java: fundamentos, POO y colecciones

- [Ejercicios-Basicos-Java-POO](https://github.com/IgnacioMeleroBohoyo/Ejercicios-Basicos-Java-POO)
- [Ejercicios-POO-Herencia-e-Interfaces](https://github.com/IgnacioMeleroBohoyo/Ejercicios-POO-Herencia-e-Interfaces)
- [Ejercicios-Colecciones-Java](https://github.com/IgnacioMeleroBohoyo/Ejercicios-Colecciones-Java)
- [codigo_simple_try_catch](https://github.com/IgnacioMeleroBohoyo/codigo_simple_try_catch)
- [Conversor_unidades](https://github.com/IgnacioMeleroBohoyo/Conversor_unidades)
- [Ejercicio-Examen-Java](https://github.com/IgnacioMeleroBohoyo/Ejercicio-Examen-Java)
- [java-streams-practica](https://github.com/IgnacioMeleroBohoyo/java-streams-practica)
- [java-optional-fechas-ficheros](https://github.com/IgnacioMeleroBohoyo/java-optional-fechas-ficheros)
- [java-genericos-concurrencia-inventario](https://github.com/IgnacioMeleroBohoyo/java-genericos-concurrencia-inventario)
- [java-httpclient-consumo-api](https://github.com/IgnacioMeleroBohoyo/java-httpclient-consumo-api) — HttpClient y consumo de APIs REST.
- [java-sealed-records-pagos](https://github.com/IgnacioMeleroBohoyo/java-sealed-records-pagos) — Sealed, records y pattern matching.
- [java-virtual-threads-descargas](https://github.com/IgnacioMeleroBohoyo/java-virtual-threads-descargas) — Hilos virtuales y concurrencia.
- [java-patrones-diseno-tienda](https://github.com/IgnacioMeleroBohoyo/java-patrones-diseno-tienda) — Patrones Strategy, Factory y Observer.
- [java-colecciones-comparadores-inventario](https://github.com/IgnacioMeleroBohoyo/java-colecciones-comparadores-inventario) — Colecciones, comparadores y agrupación por categoría.
- [java-excepciones-personalizadas-cuentas](https://github.com/IgnacioMeleroBohoyo/java-excepciones-personalizadas-cuentas) — Excepciones personalizadas y validación con BigDecimal.

### SQL y persistencia: consultas, JDBC, DAO, SQLite e Hibernate

- [sql-consultas-tienda](https://github.com/IgnacioMeleroBohoyo/sql-consultas-tienda)
- [sql-funciones-ventana-ventas](https://github.com/IgnacioMeleroBohoyo/sql-funciones-ventana-ventas) — Funciones ventana y CTE.

- [Ejercicios_conexion_BBDD](https://github.com/IgnacioMeleroBohoyo/Ejercicios_conexion_BBDD)
- [Ejercicios_JDBC_y_SQLite](https://github.com/IgnacioMeleroBohoyo/Ejercicios_JDBC_y_SQLite)
- [Java_uso_persistencia_SQLite](https://github.com/IgnacioMeleroBohoyo/Java_uso_persistencia_SQLite)
- [Persistencia-con-JDBC-y-Base-de-Datos-SQLit](https://github.com/IgnacioMeleroBohoyo/Persistencia-con-JDBC-y-Base-de-Datos-SQLit)
- [programa_uso_dao](https://github.com/IgnacioMeleroBohoyo/programa_uso_dao)
- [Examen_DAO](https://github.com/IgnacioMeleroBohoyo/Examen_DAO)
- [Prueba_Ejercicio_DAOLV2](https://github.com/IgnacioMeleroBohoyo/Prueba_Ejercicio_DAOLV2)
- [Prueva_de_VuelosDAO](https://github.com/IgnacioMeleroBohoyo/Prueva_de_VuelosDAO)
- [Prueba-de-ejercicio-completo-y-manejando-errores-de-veiculos-](https://github.com/IgnacioMeleroBohoyo/Prueba-de-ejercicio-completo-y-manejando-errores-de-veiculos-)
- [Prueba_primera_aplicaci-n](https://github.com/IgnacioMeleroBohoyo/Prueba_primera_aplicaci-n)
- [CONEXIONES_DEFINITIVA-CON-ANDRES](https://github.com/IgnacioMeleroBohoyo/CONEXIONES_DEFINITIVA-CON-ANDRES)
- [Examen-Hibernate-Andres-11-12-2026](https://github.com/IgnacioMeleroBohoyo/Examen-Hibernate-Andres-11-12-2026)

### Spring Boot y APIs REST

- [Progrmas_SpringBoot](https://github.com/IgnacioMeleroBohoyo/Progrmas_SpringBoot)
- [ejercicios_springboot](https://github.com/IgnacioMeleroBohoyo/ejercicios_springboot)
- [Ejercicios_springboot1](https://github.com/IgnacioMeleroBohoyo/Ejercicios_springboot1)
- [Ejercicios_springboot2](https://github.com/IgnacioMeleroBohoyo/Ejercicios_springboot2)
- [Api](https://github.com/IgnacioMeleroBohoyo/Api)
- [spring-boot-api-tareas](https://github.com/IgnacioMeleroBohoyo/spring-boot-api-tareas)
- [api-biblioteca-spring-boot](https://github.com/IgnacioMeleroBohoyo/api-biblioteca-spring-boot)
- [spring-boot-api-errores-perfiles](https://github.com/IgnacioMeleroBohoyo/spring-boot-api-errores-perfiles)
- [spring-boot-api-paginacion-filtros](https://github.com/IgnacioMeleroBohoyo/spring-boot-api-paginacion-filtros)
- [junit5-mockito-servicio-pedidos](https://github.com/IgnacioMeleroBohoyo/junit5-mockito-servicio-pedidos) — Tests con JUnit 5 y Mockito.
- [spring-data-jpa-relaciones-tienda](https://github.com/IgnacioMeleroBohoyo/spring-data-jpa-relaciones-tienda)
- [spring-security-jwt-api-usuarios](https://github.com/IgnacioMeleroBohoyo/spring-security-jwt-api-usuarios)
- [docker-github-actions-api-productos](https://github.com/IgnacioMeleroBohoyo/docker-github-actions-api-productos) — Docker, Docker Compose y GitHub Actions.
- [spring-boot-cache-tareas-programadas](https://github.com/IgnacioMeleroBohoyo/spring-boot-cache-tareas-programadas) — Caché y tareas programadas.
- [spring-boot-openapi-actuator-productos](https://github.com/IgnacioMeleroBohoyo/spring-boot-openapi-actuator-productos) — OpenAPI/Swagger UI y Actuator.
- [spring-boot-flyway-migraciones-productos](https://github.com/IgnacioMeleroBohoyo/spring-boot-flyway-migraciones-productos) — Migraciones Flyway versionadas.
- [spring-boot-validacion-dto-registro](https://github.com/IgnacioMeleroBohoyo/spring-boot-validacion-dto-registro) — Validación avanzada de DTOs y validadores personalizados.
- [spring-boot-restclient-consumo-api](https://github.com/IgnacioMeleroBohoyo/spring-boot-restclient-consumo-api) — Consumo de APIs externas con RestClient.
- [spring-boot-transacciones-pedidos](https://github.com/IgnacioMeleroBohoyo/spring-boot-transacciones-pedidos) — Transacciones JPA y rollback.
- [spring-boot-batch-importacion-csv](https://github.com/IgnacioMeleroBohoyo/spring-boot-batch-importacion-csv) — Spring Batch e importación CSV por bloques.
- [spring-boot-eventos-pedidos](https://github.com/IgnacioMeleroBohoyo/spring-boot-eventos-pedidos) — Eventos de dominio con ApplicationEventPublisher.
- [spring-boot-jpa-especificaciones-productos](https://github.com/IgnacioMeleroBohoyo/spring-boot-jpa-especificaciones-productos) — Filtros dinámicos con JPA Specifications.
- [spring-boot-aop-auditoria-acciones](https://github.com/IgnacioMeleroBohoyo/spring-boot-aop-auditoria-acciones) — Auditoría transversal con Spring AOP.
- [spring-boot-jpa-informes-ventas](https://github.com/IgnacioMeleroBohoyo/spring-boot-jpa-informes-ventas) — Informes agrupados con proyecciones JPA.
- [spring-boot-subida-ficheros-documentos](https://github.com/IgnacioMeleroBohoyo/spring-boot-subida-ficheros-documentos) — Subida y descarga segura de ficheros.
- [spring-boot-async-notificaciones](https://github.com/IgnacioMeleroBohoyo/spring-boot-async-notificaciones) — Tareas asíncronas con @Async y CompletableFuture.
- [spring-boot-rate-limiting-api](https://github.com/IgnacioMeleroBohoyo/spring-boot-rate-limiting-api) — Límite de peticiones por cliente y respuesta 429.

### Angular y TypeScript

- [Ejercicio-1-Angular](https://github.com/IgnacioMeleroBohoyo/Ejercicio-1-Angular)
- [ejercicio2_angular](https://github.com/IgnacioMeleroBohoyo/ejercicio2_angular)
- [mi-actividad-1](https://github.com/IgnacioMeleroBohoyo/mi-actividad-1)
- [Spring_angular_bliblioteca](https://github.com/IgnacioMeleroBohoyo/Spring_angular_bliblioteca)
- [Tienda-Comparadora-Back](https://github.com/IgnacioMeleroBohoyo/Tienda-Comparadora-Back)
- [biblioteca-angular-frontend](https://github.com/IgnacioMeleroBohoyo/biblioteca-angular-frontend)
- [angular-rutas-guards-panel](https://github.com/IgnacioMeleroBohoyo/angular-rutas-guards-panel) — Rutas y guards.

### Kotlin y Android

- [Ejercicio1_Kotlin](https://github.com/IgnacioMeleroBohoyo/Ejercicio1_Kotlin)
- [Ejercicio2-Kotlin-Calculadora](https://github.com/IgnacioMeleroBohoyo/Ejercicio2-Kotlin-Calculadora)
- [Ejercicio1_Android](https://github.com/IgnacioMeleroBohoyo/Ejercicio1_Android)
- [Ejercicio2_Android](https://github.com/IgnacioMeleroBohoyo/Ejercicio2_Android)
- [Ejercicio3_Android](https://github.com/IgnacioMeleroBohoyo/Ejercicio3_Android)
- [Tarea_Ejercicios_Android](https://github.com/IgnacioMeleroBohoyo/Tarea_Ejercicios_Android)
- [kotlin-corrutinas-lista-tareas](https://github.com/IgnacioMeleroBohoyo/kotlin-corrutinas-lista-tareas) — Corrutinas y estado de pantalla con sealed class.

### Proyectos web y completos

- [supervivencia-2d-coop](https://github.com/IgnacioMeleroBohoyo/supervivencia-2d-coop) — Tierra Muerta, videojuego de supervivencia cooperativo en el navegador. [Jugar](https://ignaciomelerobohoyo.github.io/supervivencia-2d-coop/3d.html)
- [Escrich](https://github.com/IgnacioMeleroBohoyo/Escrich)
- [ESCRICH-WEB3](https://github.com/IgnacioMeleroBohoyo/ESCRICH-WEB3)
- [Chambita1](https://github.com/IgnacioMeleroBohoyo/Chambita1)
- [portfolio-dam1](https://github.com/IgnacioMeleroBohoyo/portfolio-dam1)

## En qué estoy avanzando

Estoy pasando de ejercicios sueltos a proyectos cada vez más completos:

1. Consolidar Java moderno: streams, records, Optional, fechas, ficheros, genéricos y concurrencia básica. ✔
2. APIs REST con Spring Boot: validación, DTO, manejo global de errores, perfiles y paginación. ✔
3. Persistencia con Spring Data JPA y PostgreSQL. ✔
4. Tests con JUnit y Mockito. ✔
5. Seguridad básica con Spring Security y JWT. ✔
6. Angular con formularios, rutas y consumo de APIs. ✔
7. Docker y GitHub Actions para ejecutar y comprobar los proyectos. ✔
8. Kotlin/Android: corrutinas y listas, y consumo de APIs desde el cliente Java. ✔
9. Profundizar: SQL con funciones ventana, Spring Boot con caché/tareas programadas, OpenAPI/Actuator y migraciones Flyway, Java moderno con sealed/records/pattern matching e hilos virtuales, validación avanzada de DTOs, consumo de APIs externas con RestClient, transacciones y Spring Batch, patrones de diseño, eventos de dominio, filtros dinámicos con JPA Specifications, auditoría con Spring AOP, informes JPA, subida de ficheros, tareas asíncronas, excepciones personalizadas y límite de peticiones en la API.

## Contacto

- LinkedIn: https://www.linkedin.com/in/ignacio-melero-bohoyo-desarrollador-de-aplicaciones-multiplataforma/
- Correo: ignaciomelerobohoyo@gmail.com
- Portfolio: https://ignaciomelerobohoyo.github.io/portfolio-dam1/
