# Contexto técnico — Cotización Express

> Fuente: `Documentos\Informacion del Proyecto 2.pdf`, `Documentos\Guia - Architecture Agent.pdf` y `DocumentosAgentes\SPEC-001-constructor-cotizaciones.md`.
> Este archivo es **contexto de partida**, no una arquitectura aprobada. Toda decisión debe validarse con el humano.

## 1. Producto

**Cotización Express** permite que distintos tipos de negocios elaboren, administren y compartan cotizaciones comerciales de forma rápida y organizada. No sustituye necesariamente un sistema contable o de facturación electrónica; su propósito central es elaborar y hacer seguimiento a propuestas comerciales.

## 2. Restricciones del proyecto

- **Telegram como interfaz principal:** bot con comandos, botones, menús, formularios conversacionales, mensajes, fotografías, documentos y notificaciones.
- **Mini App opcional:** solo cuando se requiera una experiencia visual más compleja, siempre dentro de Telegram.
- **Backend central:** lógica de negocio, validaciones, reglas, autenticación, autorización, persistencia y comunicación con servicios externos.
- **Controles críticos en backend:** no se confían únicamente a la interfaz del bot. Cada operación verifica usuario, rol, negocio y permisos.
- **Multinegocio:** información aislada por negocio o establecimiento; un usuario puede pertenecer a varios negocios y opera con un contexto activo.
- **Solución independiente:** las integraciones con otros aplicativos son complementarias, no requisito para el funcionamiento básico.
- **Protección de datos:** acceso solo a información autorizada; datos personales tratados según la política aprobada.

## 3. Roles

| Rol | Responsabilidad |
|---|---|
| Administrador del negocio | Configura datos comerciales, logo, usuarios, catálogo, impuestos, descuentos y condiciones. |
| Vendedor / asesor | Registra clientes, prepara cotizaciones, las envía y actualiza su seguimiento. |
| Cliente | Recibe la cotización, consulta sus conceptos y manifiesta aceptación, rechazo o solicitud de ajuste. |

## 4. Módulos funcionales

- Perfil comercial.
- Catálogo de productos y servicios.
- Clientes.
- Constructor de cotizaciones.
- Cálculo automático.
- Plantillas y PDF.
- Envío y compartición.
- Seguimiento y estados.
- Conversión a pedido u orden de servicio.
- Reportes.

## 5. Entrada arquitectónica: SPEC-001

La SPEC de entrada es `DocumentosAgentes\SPEC-001-constructor-cotizaciones.md`, versión **1.0**, estado **Aprobada**.

Incluye, entre otras decisiones:

- Cálculo en tiempo real en backend y PDF generado bajo demanda o al enviar.
- Borradores con guardado explícito, bloqueo al enviar, versionado y control de edición concurrente.
- Ítems de catálogo o conceptos libres; precio unitario congelado.
- Descuentos por línea/global, % o monto fijo, tope del 10 % con aprobación y auditoría.
- Moneda por negocio y multimoneda opcional; impuestos sobre neto; 4 decimales intermedios y Half-Even a 2.
- `DRAFT-XXXX` para borradores y `COT-YYYY-XXXX` al enviar; vigencia de 15 días y vencimiento automático.
- Cliente registrado o registro exprés, con datos congelados al emitir.
- Vendedor solo ve sus cotizaciones; administrador ve todo el negocio; aislamiento estricto por negocio.
- Recálculo ≤ 1 s p95; PDF ≤ 5 s p95; disponibilidad 99 % mensual.
- Retención de auditoría y documentos comerciales: 5 años.

> Consulta la SPEC completa para los 26 RF, 13 RNF, 31 BR y 37 criterios de aceptación.

## 6. Contexto técnico disponible

- **Stack tecnológico:** no decidido en la SPEC. El Architecture Agent debe proponer alternativas y no asumir tecnologías.
- **Infraestructura:** no definida. Debe declararse como restricción o pregunta abierta.
- **Integraciones:** Telegram es la principal; otras integraciones son complementarias.
- **Datos:** multinegocio, roles, cotizaciones, catálogo, clientes, auditoría y PDF.
- **Contexto académico:** proyecto de curso con tiempo y alcance limitados. La arquitectura debe ser adecuada, no la más compleja; evitar sobreingeniería.

## 7. Decisiones que el Architecture Agent debe obtener o proponer

- Estilo arquitectónico y fronteras de módulos.
- Estrategia de autenticación y autorización con Telegram.
- Aislamiento multinegocio y contexto activo.
- Persistencia, transacciones y concurrencia.
- Generación y almacenamiento de PDF.
- Numeración oficial y garantía de unicidad.
- Procesamiento de vencimientos y notificaciones.
- Auditoría y retención.
- Observabilidad, manejo de errores y reintentos.
- Estrategia de pruebas y despliegue.
- Stack tecnológico y justificación.

> Ninguna de estas decisiones está tomada todavía. El agente debe proponer alternativas, compararlas y dejar la aprobación al equipo.
