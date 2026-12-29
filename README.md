# Álvaro La Porta

**Backend y automatización de procesos** · Ingeniería en Sistemas de Información en la UTN FRC

Desarrollo APIs y automatizaciones para resolver tareas cotidianas, desde coordinar un pedido por WhatsApp hasta extender una estadía en recepción. Me interesa diseñar sistemas que sepan cuándo pedir una confirmación y cómo evitar operaciones duplicadas.

Busco mi primera **pasantía part-time** en Córdoba Capital o en modalidad remota. [Contactame por LinkedIn](https://www.linkedin.com/in/alvaro-gaspar-la-porta/)

## Proyectos destacados

### Encontrarte Infusiones · Pedidos por WhatsApp

[Agente de pedidos](https://github.com/AlvaroLaPorta/agentes-pagina-mate) · [Código de la demo local](https://github.com/AlvaroLaPorta/agentes-pagina-mate/blob/main/scripts/demo-local.ts)

Participé en el desarrollo de una tienda de mates con catálogo, carrito y panel de administración. Al registrar un pedido, la tienda reserva el stock por 24 horas. El comprador continúa por WhatsApp para coordinar el pago y la entrega.

Desarrollé un agente en **TypeScript** que verifica que el pedido corresponda al teléfono del comprador, revisa el comprobante y señala diferencias de monto. El administrador aprueba la transferencia. Para evitar que un reintento registre dos veces el mismo cobro, la API recibe una clave de idempotencia.

La demo local simula tres recorridos con datos de prueba y sin servicios externos. Podés seguir un envío, un reclamo y un retiro en el local con `npm run demo` después de instalar las dependencias.

**Tecnologías** · TypeScript, Node.js, WhatsApp Cloud API, React, Express, PostgreSQL en Supabase y AWS.

### Hotel Karim · Recepción y gestión de estadías

[Aplicación de escritorio](https://github.com/AlvaroLaPorta/Hotel-proyecto) · [Agente de recepción](https://github.com/AlvaroLaPorta/agente-hotel) · [Flujo de n8n](https://github.com/AlvaroLaPorta/agente-hotel/blob/main/workflows/agente-hotel-karim.json)

Desarrollé una aplicación de escritorio para que recepción pueda consultar la ocupación en los planos de dos pisos, ver próximas salidas y revisar el historial de huéspedes sin conexión a internet.

Conecté un agente de **n8n** a la API REST local. Si un huésped quiere quedarse una noche más, el agente resume la habitación y las fechas, pide confirmación y solicita la ampliación. Si la API detecta un cruce con otra estadía, el agente informa el conflicto y vuelve a consultar a recepción.

**Tecnologías** · n8n, Electron, React, Node.js, Express y SQLite.

## Otros proyectos

| Proyecto | Enfoque técnico |
| --- | --- |
| [Debates y votaciones](https://github.com/AlvaroLaPorta/Trabajo-Practico-Backend) | Microservicios con Spring Boot, permisos por rol con Keycloak e integración con PostgreSQL y Redis. |
| [Gestión de viandas](https://github.com/AlvaroLaPorta/Sistema-gestion-viandas) | Catálogo, pedidos y control de cupos diarios con React, Express y SQLite. |
| [Recepción de documentación](https://github.com/AlvaroLaPorta/PPAI_DSI) | Seguimiento de documentos con el patrón State y pruebas automatizadas en Java. |
