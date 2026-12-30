# Álvaro La Porta

**Backend, Cloud (AWS) y Automatización** · Ingeniería en Sistemas de Información en la UTN FRC *(4.º año en 2027)*

Desarrollo APIs, servicios backend y automatizaciones orientadas a la operación diaria — desde microservicios en Java/Spring Boot hasta agentes de pedidos por WhatsApp y gestión hotelera offline. Me interesa diseñar sistemas que sepan cuándo pedir una confirmación humana y cómo evitar operaciones duplicadas.

Trabajo en equipo con Git (ramas `feat/` y Pull Requests) y busco mi primera **pasantía part-time** en Córdoba Capital o en modalidad remota. [Contactame por LinkedIn](https://www.linkedin.com/in/alvaro-gaspar-la-porta/)

## Proyectos destacados

### Plataforma de debates y votaciones · Microservicios en Java

[Repositorio](https://github.com/AlvaroLaPorta/Trabajo-Practico-Backend) · [Guía de Postman](https://github.com/AlvaroLaPorta/Trabajo-Practico-Backend/blob/main/postman/README.md)

Backend colaborativo desarrollado para la UTN FRC con arquitectura de microservicios (`API Gateway`, `User Service`, `Debate Service` y `Voting Service`). Desarrollé e integré el microservicio **debate-service** (programación, inscripciones, mediadores y ciclo de vida).

Cada servicio maneja su esquema en **PostgreSQL**; **Keycloak** gestiona autenticación y roles, **Redis** aplica rate limiting y estados de cuenta, y **Quartz** programa cambios de estado junto a eventos persistidos con reintentos, **Docker Compose** y pruebas de integración (`mvn verify`).

**Tecnologías** · Java 17, Spring Boot, Spring Cloud Gateway, PostgreSQL, Redis, Keycloak, Quartz y Docker Compose.

### Encontrarte Infusiones · E-commerce y Agente de Pedidos por WhatsApp

[Agente de pedidos](https://github.com/AlvaroLaPorta/agentes-pagina-mate) · [Código de la demo local](https://github.com/AlvaroLaPorta/agentes-pagina-mate/blob/main/scripts/demo-local.ts)

En la tienda online (desarrollo colaborativo por ramas `feat/` y Pull Requests), trabajé en el módulo mayorista, notificaciones con **AWS SES**, distribución **CloudFront** dedicada para `/admin`, despliegue en **AWS Lambda / S3 / Secrets Manager** con **OIDC** y backups portables de **PostgreSQL 17**.

Además desarrollé en **TypeScript / Node.js 22** un agente operativo sobre **WhatsApp Cloud API** con **DynamoDB** (*single-table*, GSI y TTL), máquina de estados con aprobación humana, cobros idempotentes (`Idempotency-Key` UUID v5), verificación **HMAC-SHA256** y protección anti-IDOR/SSRF. La demo local simula tres recorridos sin servicios externos ejecutando `npm run demo`.

**Tecnologías** · TypeScript, Node.js, WhatsApp Cloud API, React, Express, PostgreSQL/Supabase y AWS (Lambda, DynamoDB, CloudFront, S3, SES, Secrets Manager).

### Hotel Karim · Recepción y gestión de estadías

[Aplicación de escritorio](https://github.com/AlvaroLaPorta/Hotel-proyecto) · [Agente de recepción](https://github.com/AlvaroLaPorta/agente-hotel) · [Flujo de n8n](https://github.com/AlvaroLaPorta/agente-hotel/blob/main/workflows/agente-hotel-karim.json)

Migré el backend a **Node.js / Express + SQLite** y desarrollé una aplicación de escritorio offline (**Electron + React**) para que recepción consulte la ocupación en planos interactivos 2D/2.5D, gestione check-in grupal y revise el historial de huéspedes sin conexión a internet.

Conecté un agente en **n8n** a la API REST local: si un huésped solicita extender su estadía, el agente valida conflictos de superposición, resume la habitación y las fechas y pide confirmación humana antes de aplicar el cambio.

**Tecnologías** · JavaScript, Electron, React, Node.js, Express, SQLite y n8n.

## Stack técnico

- **Lenguajes:** Java, TypeScript, JavaScript, SQL · Python *(base académica en Algoritmos y Estructuras de Datos)*
- **Backend y arquitectura:** Spring Boot, Spring Cloud Gateway, Node.js, Express, APIs REST, microservicios, idempotencia, webhooks, JWT/OAuth2 (Keycloak) y RBAC
- **Datos y persistencia:** PostgreSQL, MySQL, SQLite, Redis, DynamoDB y Supabase
- **Cloud, DevOps y automatización:** AWS (Lambda, CloudFront, S3, SES, DynamoDB, Secrets Manager, OIDC), Docker Compose, Git/GitHub (`feat/` y PRs), Linux, Bash y n8n
- **Frontend:** React, Tailwind CSS, Electron, HTML y CSS

## Otros proyectos

| Proyecto | Enfoque técnico |
| --- | --- |
| [Recepción de documentación](https://github.com/AlvaroLaPorta/PPAI_DSI) | Seguimiento de documentos con el patrón State y pruebas automatizadas en Java. |
| [Gestión de viandas](https://github.com/AlvaroLaPorta/Sistema-gestion-viandas) | Catálogo, pedidos y control de cupos diarios con React, Node.js, Express y SQLite. |
