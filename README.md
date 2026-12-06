# ⚙️ Tienda de Electrodomésticos — Config Repository

Repositorio centralizado de configuración externa gestionado mediante **Spring Cloud Config Server** para la plataforma de microservicios de una tienda de electrodomésticos online.

Su objetivo es desacoplar la configuración operativa (conexiones a bases de datos, registro en Eureka, enrutamiento del API Gateway y políticas de resiliencia) del código fuente de cada microservicio.

## 📂 Estructura del repositorio

Cada archivo corresponde al `spring.application.name` de su respectivo servicio dentro del ecosistema:

* `application.yml` — Propiedades globales compartidas por todos los microservicios (ej. configuración común del cliente de Eureka).
* `eureka-sv.yml` — Configuración del servidor de descubrimiento de servicios (**Eureka Server**).
* `api-gateway.yml` — Definición de rutas dinámicas, predicados y filtros para **Spring Cloud Gateway**.
* `productos-service.yml` — Configuración y conexión a base de datos del catálogo de productos.
* `carrito-service.yml` — Configuración de persistencia y reglas de **Resilience4J** (Circuit Breaker / Retry) para el servicio de carrito.
* `ventas-service.yml` — Configuración de persistencia y políticas de tolerancia a fallos para el servicio de ventas.

## 🔐 Gestión de credenciales y entornos

Por buenas prácticas de seguridad, este repositorio **no almacena contraseñas ni tokens en texto plano**. Los valores sensibles se inyectan en tiempo de ejecución mediante variables de entorno (por ejemplo, `${DB_USER}`, `${DB_PASSWORD}`), definidas localmente o a través de Docker Compose.

## 🔗 Repositorio principal del proyecto

El código fuente de los microservicios, los `Dockerfile` y la orquestación con Docker Compose se encuentran en el repositorio principal:
 *https://github.com/GuilleRivas4/tienda-electrodomesticos.git*