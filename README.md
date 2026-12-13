# checkpoint4-n8n-gaston-villaro
# Checkpoint 4 — Sincronización del Cerebro Agéntico con Ecosistemas de Negocio

Workflow de n8n exportado en [`checkpoint4_gaston_villaro.json`](./checkpoint4_gaston_villaro.json), partiendo de la base con agente y memoria del Módulo 3 e integrando CRM, casilla de correo y canal de notificaciones.

## Controles y arquitectura del flujo

- **Entrada (`Entrada Gmail`):** escucha correos no leídos (`readStatus: "unread"`, `maxResults: 3`, cada minuto).
- **Filtro anti auto-reply (`Filtrar correos automaticos`):** nodo `IF` inmediato tras el disparador que descarta asuntos con `auto-reply`, `out of office` o `undeliverable` y remitentes `no-reply@` o `noreply@`, cortando bucles automáticos por la rama `true`.
- **Limpieza y validación de payload (`Limpiar y validar datos` + `Validar email`):** nodo `Set` que conserva únicamente `email`, `remitente`, `asunto` y `cuerpo` sin binarios ni encabezados crudos, seguido de un `IF` que verifica que `email` no esté vacío y contenga `@`.
- **Búsqueda previa en CRM (`Buscar contacto HubSpot` + `Existe contacto`):** consulta por email (`operation: "search"`, `alwaysOutputData: true`) antes de escribir en HubSpot, bifurcando entre `Actualizar contacto` y `Crear contacto` para prevenir duplicados.
- **Agente y memoria (`AI Agent`):** redacta respuestas breves en español usando `Google Gemini Chat Model` (`models/gemini-3.5-flash-lite`) y `Simple Memory` indexada por el `email` del remitente (`customKey`).
- **Barrera Human-in-the-loop (`Crear borrador Gmail`):** utiliza `resource: "draft"` sobre el mismo `threadId` con asunto `Re: ...`, dejando la respuesta como borrador para revisión humana antes de enviarla.
- **Notificación liviana (`Notificar equipo`):** envía a Telegram únicamente `remitente`, `email` y `asunto` desde el nodo `Set`, con `appendAttribution: false`.

## Credenciales activas en n8n

HubSpot (`HubSpot account`) y Gmail (`Gmail account 4`) se conectan mediante OAuth2 (`Managed OAuth2`). Telegram (`Telegram account 2`) cumple el rol de canal de avisos mediante token de Bot API sobre HTTPS (`https://api.telegram.org`), ya que los bots de Telegram no utilizan OAuth2.

### HubSpot (`HubSpot account` — HubSpot OAuth2 API)
![HubSpot account](Captura%20de%20pantalla%202026-12-13%20200709.png)

### Gmail (`Gmail account 4` — Gmail OAuth2 API)
![Gmail account 4](Captura%20de%20pantalla%202026-12-13%20200754.png)

### Telegram (`Telegram account 2` — Telegram API)
![Telegram account 2](Captura%20de%20pantalla%202026-12-13%20200506.png)
