# Contexto de implementación — Cotización Express

> Fuente: `DocumentosAgentes\SPEC-001-constructor-cotizaciones.md` (v1.0 Aprobada), `DocumentosAgentes\ARQ-001-cotizacion-express.md` (v1.0 Aprobado), `DocumentosAgentes\ADR-001` a `ADR-014` (Aceptados) y `DocumentosAgentes\PLAN-001-cotizacion-express.md` (v2.0 Aprobado).
> Este archivo es **contexto de partida para el Coding Agent**. No sustituye la lectura de la SPEC, la arquitectura, los ADR ni el plan.

## 1. Producto

**Cotización Express** permite que distintos negocios elaboren, administren y compartan cotizaciones comerciales por Telegram, de forma rápida y organizada. No sustituye un sistema contable ni de facturación electrónica.

## 2. Usuarios y roles

| Rol | Necesidad principal |
|---|---|
| Administrador del negocio | Configurar el negocio, usuarios, catálogo, impuestos y condiciones; aprobar excepciones; supervisar las cotizaciones. |
| Vendedor / asesor | Crear, calcular, guardar, enviar y hacer seguimiento a sus cotizaciones. |
| Cliente | Recibir la cotización y manifestar aceptación, rechazo o ajuste (fuera de este plan). |

## 3. Líneas base aprobadas

| Documento | Versión | Estado | Uso en esta etapa |
|---|---|---|---|
| SPEC-001 — Constructor de cotizaciones | 1.0 | Aprobada | Fuente de RF, RNF, BR, FA, CL y AC. No se modifica. |
| ARQ-001 — Cotización Express | 1.0 | Aprobado | Fuente de componentes, integraciones, flujos, decisiones y patrones. No se modifica. |
| ADR-001 a ADR-014 | — | Aceptado | Decisiones técnicas obligatorias. No se modifican. |
| PLAN-001 — Plan de entrega | 2.0 | Aprobado | Fuente de historias, AC locales, secuencia y DoD. No se modifica. |

## 4. Stack decidido

- **Lenguaje:** Python 3.12.
- **API:** FastAPI + Pydantic v2.
- **Persistencia:** PostgreSQL 16 + SQLAlchemy 2 + Alembic.
- **Bot:** aiogram 3.
- **PDF:** Jinja2 + WeasyPrint.
- **Pruebas:** pytest.
- **Observabilidad:** structlog + Prometheus/OpenTelemetry.
- **Infraestructura:** instancia única en PaaS/VPS (Render, Railway o DigitalOcean), HTTPS gestionado, volumen persistente local para PDF, sin CDN, sin balanceador y sin multi-nodo.
- **Desarrollo:** SQLite solo para pruebas unitarias locales que no dependan de RLS, concurrencia ni numeración; PostgreSQL para integración y producción.
- **Alternativa documentada:** Node.js/TypeScript con NestJS/Express es equivalente, pero **no se implementa en paralelo**.

## 5. Arquitectura en una frase

**Monolito modular** con capas (interfaz/adaptadores → aplicación → dominio → infraestructura) y puertos/adaptadores **selectivos** en las fronteras volátiles: Telegram, PDF, volumen persistente, reloj y outbox. Un despliegue de API y un worker con el mismo código. PostgreSQL como sistema de registro. PDF en volumen persistente local. Snapshot inmutable al enviar.

## 6. Módulos

| Módulo | Responsabilidad | Historias que lo usan |
|---|---|---|
| Identidad y Tenancy | Usuario, sesión, membresía, rol, negocio activo, permisos. | US-01 y todas. |
| Clientes | Alta y consulta de clientes del negocio, registro exprés. | US-03, US-10. |
| Catálogo | Productos y precios vigentes. | US-04, US-06. |
| Configuración del negocio | Moneda, impuestos, tope, vigencia, zona horaria, permisos. | US-02, US-07, US-10, US-13. |
| Cotizaciones | Borrador, líneas, guardado, state machine, envío, versiones, duplicado, cancelación. | US-05 a US-16. |
| Cálculo | Función pura de subtotales, descuentos, impuestos, totales y redondeo. | US-07, US-10. |
| Aprobaciones | Solicitud, decisión y expiración de descuentos sobre el tope. | US-11. |
| Documentos y PDF | Plantilla versionada, render, almacenamiento local, hash. | US-09, US-10. |
| Numeración | Consecutivo atómico por negocio y año. | US-10, US-12. |
| Auditoría | Registro append-only dentro de la transacción. | US-06, US-07, US-10, US-11, US-12, US-13, US-16. |
| Notificaciones | Mensajes de Telegram y outbox. | US-10, US-11, US-13. |
| Worker | Vencimientos, timeouts de aprobación, outbox, retención y limpieza. | US-13. |

## 7. Reglas de negocio que más afectan el código

- El cálculo es reproducible: **4 decimales intermedios** y **Half-Even a 2 decimales**.
- El número oficial se asigna solo al enviar: `COT-YYYY-XXXX`, único y consecutivo por negocio y año.
- El borrador usa `DRAFT-XXXX`, único por negocio, sin número oficial.
- El envío es atómico: número, snapshot, PDF, estado, auditoría y outbox; si falla algo, la cotización sigue en `Borrador`.
- La cotización enviada es inmutable; para cambiarla se crea una nueva versión con sufijo `-Vn`.
- El vendedor solo ve sus cotizaciones; el administrador ve todas las del negocio.
- Los descuentos superiores al 10 % requieren aprobación por cotización y versión, con auditoría.
- La aprobación no se reutiliza, no se autoaprueba y expira a las 24 horas.
- La vigencia es de 15 días calendario en la zona horaria del negocio; el vencimiento es automático.
- La cancelación es lógica y la restauración solo es posible dentro de 30 días.
- La auditoría y los documentos comerciales se retienen 5 años.
- Límites: 200 líneas, 500 caracteres por descripción, 2000 en observaciones, cantidad ≤ 999.999,99 con 2 decimales, precio ≤ 999.999.999,99.

## 8. Decisiones de arquitectura obligatorias

| ADR | Decisión | Implicación práctica |
|---|---|---|
| ADR-001 | Monolito modular con capas y puertos/adaptadores selectivos. | No microservicios; fronteras por módulo y reglas de dependencia. |
| ADR-002 | Python + FastAPI + aiogram + WeasyPrint; instancia única en PaaS/VPS. | Un despliegue de API y un worker; HTTPS gestionado; volumen local. |
| ADR-003 | PostgreSQL con esquema compartido y `negocio_id`. | RLS, claves compuestas, migraciones validadas en PostgreSQL. |
| ADR-004 | Aislamiento multinegocio con contexto obligatorio y RLS. | Toda consulta y operación exige `negocio_id`; defensa en profundidad. |
| ADR-005 | Autenticación con Telegram, sesión de servidor y RBAC. | Invitación de un solo uso; autorización por operación. |
| ADR-006 | Borrador normalizado + snapshot inmutable + versiones. | Snapshot en JSONB; la cotización enviada no se edita. |
| ADR-007 | Concurrencia optimista. | `row_version` y actualización condicional; conflicto 409. |
| ADR-008 | PDF con plantilla HTML versionada y volumen persistente local. | Clave determinista, hash, staging + rename, respaldo. |
| ADR-009 | Numeración oficial con contador atómico. | Secuencia por negocio/año e índice único. |
| ADR-010 | Envío atómico e idempotente: render previo y transacción corta. | PDF a staging antes de la transacción; no consumir número si falla. |
| ADR-011 | Worker periódico para vencimientos y timeouts. | `SKIP LOCKED`, lotes pequeños, evaluación perezosa. |
| ADR-012 | Auditoría append-only y retención de 5 años. | Auditoría en la misma transacción; sin updates ni deletes. |
| ADR-013 | Observabilidad con logs estructurados, métricas y trazas. | `trace_id`, p95 de cálculo y PDF, alertas de fallo. |
| ADR-014 | Bot con máquina de estados; Mini App diferida. | Webhook con secreto en producción; polling en desarrollo. |

## 9. Estructura de referencia

```text
Aplicativo\
├── pyproject.toml
├── README.md
├── .env.example
├── alembic.ini
├── docker-compose.yml
├── migrations\
├── templates\pdf\
├── src\cotizacion_express\
│   ├── main.py
│   ├── worker.py
│   ├── config.py
│   ├── platform\
│   ├── identity\
│   ├── clients\
│   ├── catalog\
│   ├── business_config\
│   ├── quotes\domain\
│   ├── quotes\application\
│   ├── quotes\infrastructure\
│   ├── quotes\interface\
│   ├── calculation\
│   ├── approvals\
│   ├── documents\
│   ├── numbering\
│   ├── audit\
│   ├── notifications\
│   └── outbox\
└── tests\
    ├── unit\
    ├── integration\
    └── e2e\
```

La primera historia (`US-01`) crea el esqueleto ejecutable. Las demás añaden solo lo que necesitan. No generes carpetas vacías ni código especulativo.

## 10. Secuencia de implementación

| Orden | Historia | Incremento | Puntos | Depende de |
|---:|---|---|---:|---|
| 1 | US-01 — Acceso y negocio activo con rol correcto | 1 | 3 | — |
| 2 | US-02 — Configuración mínima del negocio | 1 | 2 | US-01 |
| 3 | US-03 — Cliente registrado o exprés | 1 | 3 | US-01, US-02 |
| 4 | US-04 — Productos y precios | 1 | 2 | US-01 |
| 5 | US-05 — Borrador sin número oficial | 1 | 1 | US-01 |
| 6 | US-06 — Líneas de catálogo y conceptos libres | 2 | 5 | US-03, US-04, US-05 |
| 7 | US-07 — Cálculo de totales | 2 | 5 | US-06 |
| 8 | US-08 — Guardado, recuperación y concurrencia | 2 | 4 | US-05, US-06 |
| 9 | US-09 — PDF de la cotización | 3 | 3 | US-07, US-08 |
| 10 | US-10 — Envío atómico con número y PDF | 3 | 5 | US-07, US-08, US-09 |
| 11 | US-11 — Aprobación de descuentos | 4 | 5 | US-07, US-10 |
| 12 | US-12 — Nueva versión | 4 | 3 | US-10 |
| 13 | US-13 — Vencimiento y prórroga | 4 | 3 | US-10 |
| 14 | US-15 — Duplicar borrador | 4 | 2 | US-05, US-06 |
| 15 | US-16 — Cancelar y restaurar | 4 | 3 | US-05, US-08 |

**No implementes:** US-14, US-17, US-18, US-19 ni US-20.

## 11. Estrategia de pruebas

| Nivel | Qué debe cubrir | Base de datos |
|---|---|---|
| Unitario | Cálculo, redondeo, state machine, validadores, formato de numeración. | Ninguna o SQLite si no depende de PostgreSQL. |
| Integración | RLS, concurrencia, numeración, envío atómico, idempotencia, auditoría, outbox. | PostgreSQL 16. |
| Flujo/E2E | Recorrido del bot con adaptador fake de Telegram. | PostgreSQL 16. |

- Cada AC debe tener al menos una prueba o una verificación manual reproducible.
- Nombra las pruebas con el AC o TEST: `test_ac_10_4_numeracion_concurrente`.
- No uses SQLite para RLS, `SKIP LOCKED`, secuencias o concurrencia.
- No silencies pruebas inestables.
- Reporta comandos y resultados exactos.

## 12. Comandos de trabajo

| Comando | Cuándo usarlo |
|---|---|
| `/hu [US-xx]` | Implementar una historia de punta a punta. |
| `/hu-siguiente` | Avanzar cuando la historia actual ya fue aceptada. |
| `/hu-estado` | Ver avance, AC, pruebas y bloqueos. |
| `/hu-cerrar` | Verificar DoD y solicitar aceptación humana. |
| `/hu-revisar` | Revisar la historia actual sin modificar código. |
| `/hu-bloqueo [detalle]` | Registrar un bloqueo o pregunta abierta. |

## 13. Estados de una historia

`Pendiente` → `En curso` → `Implementada (pendiente de aceptación)` → `Aceptada`.

Si algo impide continuar: `Bloqueada`.

Solo el humano acepta. El agente nunca marca `Aceptada` por su cuenta.

## 14. Preguntas abiertas del PLAN y supuestos aplicables

| Pregunta | Supuesto aplicable | Efecto en el código |
|---|---|---|
| OPEN-P-001 — aprovisionamiento de usuarios y negocios | SUP-P-003: flujo mínimo de invitación (FT-001). | Implementa invitación de un solo uso; no inventes un portal de administración. |
| OPEN-P-002 — alta mínima de productos y configuración | Alta mínima + datos semilla para demo. | Implementa el mínimo del constructor; no construyas gestión completa de catálogo. |
| OPEN-P-004 — entrega del PDF al cliente | Entrega manual durante este plan. | Genera y muestra/descarga el PDF; no implementes correo ni enlaces públicos. |
| OPEN-P-005 — envío real por Telegram o PDF mostrado | La demo puede generar y mostrar el PDF. | No bloquees la historia por el token real; usa fake en pruebas. |
| OPEN-P-006 — capacidad del equipo | No afecta el código de una historia. | No recortes AC por capacidad; el recorte es decisión humana. |

Si una respuesta cambia el alcance de la historia, registra el bloqueo y no la inventes.

## 15. Riesgos típicos de implementación

- Intentar implementar toda la arquitectura antes de la primera historia.
- Duplicar el cálculo en varios casos de uso.
- Usar `float` o redondear con `round()` de Python sin Half-Even.
- Consultar sin `negocio_id` y confiar en el filtro de la interfaz.
- Asignar el número antes de validar o antes de que el PDF esté listo.
- Guardar el PDF en la base o en una ruta sin control.
- Resolver la concurrencia con "la última escritura gana".
- Registrar auditoría como log best-effort.
- Autoaprobar descuentos o reutilizar una aprobación.
- Usar SQLite para probar RLS o concurrencia.
- Silenciar pruebas para cerrar la historia.
- Implementar US-14, US-17, US-18, US-19 o US-20 "porque son fáciles".

## 16. Regla de oro

> Una historia a la vez, de punta a punta, con evidencia y sin autoaprobación. Si no puedes demostrarlo, no está terminado.
