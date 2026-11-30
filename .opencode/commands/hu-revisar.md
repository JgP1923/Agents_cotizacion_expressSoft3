---
description: Revisa la historia actual contra AC, arquitectura y pruebas sin modificar archivos
agent: coding
subagent: false
---

Revisa la historia actual del `PLAN-001`. Este comando es **de solo lectura**: no modifiques código ni documentos.

## 1. Alcance

- Historia actual según `DocumentosAgentes\COD-001-bitacora-implementacion.md`. Si no hay, revisa la última trabajada o pide que se indique.
- AC de la historia en `DocumentosAgentes\PLAN-001-cotizacion-express.md`.
- Código y pruebas en `Aplicativo\`.
- Reglas de `ARQ-001`, los `ADR` aplicables y `Agentes\04-Coding-Agent\CHECKLIST-CALIDAD.md`.

## 2. Qué revisar

- **Cobertura de AC:** ¿cada AC tiene prueba o verificación reproducible?
- **Casos de error y borde:** ¿se probaron, no solo el camino feliz?
- **Arquitectura y capas:** interfaz, aplicación, dominio e infraestructura en su sitio; sin dependencias invertidas.
- **Dinero:** `Decimal`, 4 decimales intermedios, Half-Even a 2, una sola función de cálculo.
- **Aislamiento:** `negocio_id` en toda consulta, RLS, permisos por rol y negocio.
- **Concurrencia:** `row_version`, actualización condicionada, conflicto en lugar de «la última escritura gana».
- **Idempotencia:** guardado, envío y notificaciones.
- **Atomicidad:** numeración, snapshot, PDF, estado, auditoría y outbox en la misma transacción.
- **Auditoría:** dentro de la transacción, append-only.
- **Seguridad:** secretos, `.env`, `callback_data` opaco, secreto del webhook, logs sin PII.
- **Pruebas:** sin `skip` injustificado, sin mocks permanentes, sin aserciones débiles.
- **Trazabilidad:** `REQ → Historia → AC → TEST → Código`.

## 3. Salida

- Hallazgos ordenados por severidad: `Bloqueante`, `Alto`, `Medio`, `Bajo`.
- Cada hallazgo con archivo:línea y referencia al AC o a la regla.
- Veredicto: «Lista para aceptación» o «No lista».
- Si no está lista, qué corregir y en qué orden.
- Siguiente paso: `/hu-cerrar` o corrección.

## Reglas

- No corrijas nada.
- No cambies estados ni archivos.
- No inventes hallazgos para llenar la lista.
- No marques la historia como aceptada.
