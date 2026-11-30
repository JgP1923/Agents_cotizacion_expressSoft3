# Contexto de planificación — Cotización Express

> Fuente: `Documentos\Informacion del Proyecto 2.pdf`, `DocumentosAgentes\SPEC-001-constructor-cotizaciones.md` (v1.0 Aprobada) y `DocumentosAgentes\ARQ-001-cotizacion-express.md` (v1.0 Aprobado).
> Este archivo es **contexto de partida**. No sustituye la lectura de la SPEC ni de la arquitectura.

## 1. Producto

**Cotización Express** permite que distintos negocios elaboren, administren y compartan cotizaciones comerciales por Telegram, de forma rápida y organizada. No sustituye un sistema contable ni de facturación electrónica.

## 2. Usuarios y roles

| Rol | Necesidad principal |
|---|---|
| Administrador del negocio | Configurar el negocio, usuarios, catálogo, impuestos y condiciones. |
| Vendedor / asesor | Crear, guardar, enviar y hacer seguimiento a cotizaciones. |
| Cliente | Recibir la cotización y manifestar aceptación, rechazo o ajuste. |

## 3. Flujo de valor principal

1. El vendedor inicia sesión y elige el negocio activo.
2. Selecciona o registra un cliente.
3. Agrega productos del catálogo o conceptos libres.
4. El sistema calcula subtotales, descuentos e impuestos.
5. Guarda el borrador.
6. Envía la cotización: se asigna número oficial, se genera el PDF y cambia el estado.
7. El cliente recibe la cotización.
8. El vendedor consulta el estado y da seguimiento.

El MVP debe cubrir este flujo de punta a punta, aunque sea con la versión más simple de cada paso.

## 4. Alcance profundo y módulos de apoyo

- **Constructor de cotizaciones:** especificado en detalle en SPEC-001 (26 RF, 13 RNF, 31 BR, 38 AC).
- **Clientes, Catálogo, Configuración y Seguimiento:** implementación simplificada y monolítica en la misma base (D-ARQ-03). Su alcance completo requiere SPECs posteriores.
- **Envío y compartición:** se modela como frontera; la entrega final al cliente puede quedar para un incremento posterior.

## 5. Restricciones que condicionan el plan

- **Tiempo:** proyecto académico de un semestre, equipo pequeño (2–4 personas, dedicación parcial).
- **Stack decidido:** Python + FastAPI, PostgreSQL, aiogram, WeasyPrint (D-ARQ-01).
- **Infraestructura:** instancia única en PaaS/VPS, HTTPS gestionado, volumen persistente local (D-ARQ-02).
- **Disponibilidad:** 99 % best-effort con respaldos y ventanas de mantenimiento (D-ARQ-04).
- **Sin multi-nodo, sin balanceador, sin microservicios.**
- **Seguridad:** aislamiento estricto por negocio y validación en backend.

## 6. Reglas de negocio que más afectan el plan

- El cálculo debe ser reproducible y con redondeo Half-Even a 2 decimales.
- El número oficial se asigna solo al enviar: `COT-YYYY-XXXX`.
- El envío es atómico: número, PDF y estado; si falla algo, la cotización sigue en Borrador.
- La cotización enviada es inmutable (snapshot).
- El vendedor solo ve sus cotizaciones; el administrador ve todo el negocio.
- Los descuentos superiores al 10 % requieren aprobación y auditoría.
- La vigencia es de 15 días y el vencimiento es automático.
- La auditoría y los documentos comerciales se retienen 5 años.

## 7. Decisiones de arquitectura que el plan debe respetar

- Monolito modular con capas y puertos/adaptadores selectivos.
- API + worker del mismo artefacto.
- PostgreSQL como sistema de registro; SQLite solo en desarrollo.
- Snapshot inmutable al enviar; concurrencia optimista.
- Outbox para trabajo asíncrono.
- PDF en volumen persistente local.
- Observabilidad con logs estructurados y métricas.

## 8. Criterio de recorte para el MVP

El MVP no es “toda la SPEC en pequeño”. Es el **recorrido end-to-end más delgado que ya entrega valor**:

> Un vendedor puede crear una cotización con ítems, ver el total correcto, guardarla, enviarla con número y PDF, y consultarla después.

Todo lo que no sea necesario para ese recorrido se difiere, aunque la SPEC lo exija. Lo obligatorio que no entra en el MVP se planifica en el Incremento 2, no se elimina.

## 9. Riesgos típicos de planificación

- Intentar cubrir los 26 RF en el primer incremento.
- Incluir la Mini App antes de validar el flujo del bot.
- Construir reportes, conversión o multi-moneda antes del flujo principal.
- Depender del envío real al cliente para demostrar valor.
- Estimar en horas y tratar la estimación como compromiso.

> Si una funcionalidad no cambia el resultado para el usuario ni reduce un riesgo crítico, no pertenece al MVP.
