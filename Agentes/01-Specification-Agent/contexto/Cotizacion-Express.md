# Contexto del producto — Cotización Express

> Fuente: `Documentos\Informacion del Proyecto 2.pdf` (Aplicativo 5) y orientaciones generales del documento.
> Este archivo es **contexto de partida**, no una especificación aprobada. Toda decisión debe validarse con el humano.

## 1. Descripción general

Permitir que distintos tipos de negocios elaboren, administren y compartan cotizaciones comerciales de manera rápida y organizada.

## 2. Problema que resuelve

Muchos negocios preparan cotizaciones manualmente en documentos o mensajes. Esto produce:

- errores de cálculo,
- formatos inconsistentes,
- pérdida del historial,
- dificultad para hacer seguimiento a las propuestas enviadas.

## 3. Usuarios y responsabilidades

| Rol | Responsabilidades |
|---|---|
| Administrador del negocio | Configura datos comerciales, logo, usuarios, catálogo, impuestos, descuentos y condiciones. |
| Vendedor o asesor | Registra clientes, prepara cotizaciones, las envía y actualiza su seguimiento. |
| Cliente | Recibe la cotización, consulta sus conceptos y manifiesta aceptación, rechazo o solicitud de ajuste. |

## 4. Módulos y funcionalidades principales

- **Perfil comercial:** razón social o nombre comercial, identificación, dirección, contactos, logo y datos que aparecerán en el documento.
- **Catálogo de productos y servicios:** categorías, descripciones, referencias, unidades y precios configurables.
- **Clientes:** registro y consulta de datos de personas o empresas a quienes se dirige la cotización.
- **Constructor de cotizaciones:** selección de conceptos, cantidades, precios, descuentos, impuestos y observaciones.
- **Cálculo automático:** subtotal, descuentos, impuestos, costos adicionales y total, aplicando reglas configuradas.
- **Plantillas y PDF:** generación de cotizaciones con presentación profesional, numeración, fecha, vigencia y condiciones.
- **Envío y compartición:** distribución del documento mediante Telegram y otros medios que se integren.
- **Seguimiento y estados:** borrador, enviada, vista (si se dispone de esa evidencia), aceptada, rechazada, vencida o convertida.
- **Conversión:** transformación de una cotización aceptada en pedido u orden de servicio, cuando el negocio lo requiera.
- **Reportes:** cotizaciones por periodo, cliente, vendedor, estado y valor.

## 5. Flujo general de operación

1. El usuario selecciona o registra un cliente.
2. Agrega productos o servicios y define cantidades.
3. El sistema calcula valores, descuentos, impuestos y total.
4. El usuario revisa las condiciones y genera el PDF.
5. La cotización se comparte con el cliente y queda registrada.
6. El negocio realiza seguimiento y actualiza el estado según la respuesta.

## 6. Alcance y límites

- Debe ser flexible y configurable para distintos sectores económicos; no debe quedar limitado a un único tipo de negocio.
- No sustituye necesariamente un sistema contable o de facturación electrónica.
- Su propósito central es elaborar y hacer seguimiento a propuestas comerciales.
- Las integraciones con otros aplicativos son complementarias, no un requisito para el funcionamiento básico.

## 7. Orientaciones tecnológicas y de interacción

- **Telegram** es la interfaz principal: bot con comandos, botones, menús, formularios conversacionales, mensajes, fotografías, documentos y notificaciones.
- Se puede incorporar una **Telegram Mini App** cuando se requiera una experiencia visual más compleja, manteniendo la experiencia dentro de Telegram.
- El **backend** concentra lógica de negocio, validaciones, reglas de operación, autenticación, autorización, persistencia y comunicación con servicios externos.
- No se deben confiar controles críticos únicamente a la interfaz del bot. Cada operación verifica usuario, rol, negocio y permisos.
- La información de cada negocio o establecimiento debe estar separada.

## 8. Criterios comunes de diseño

- Separación de la información por negocio o establecimiento.
- Gestión de usuarios, roles y permisos según responsabilidades reales.
- Validación de datos y prevención de duplicados o inconsistencias.
- Registro de fechas, estados y responsables para trazabilidad.
- Mensajes claros y confirmaciones antes de operaciones importantes.
- Manejo de errores, cancelaciones y situaciones excepcionales.
- Reportes básicos para consultar la operación y apoyar decisiones.
- Protección de datos personales y acceso solo a información autorizada.

## 9. Vacíos que el agente debe preguntar (no asumir)

- Moneda, impuestos por defecto y reglas de redondeo.
- Numeración de cotizaciones y su unicidad por negocio.
- Vigencia por defecto y tratamiento de cotizaciones vencidas.
- Reglas de descuentos (por línea, por total, topes, aprobaciones).
- Condiciones comerciales y textos legales del PDF.
- Qué significa “vista” y cómo se evidencia.
- Quién puede cambiar cada estado y en qué momento.
- Qué datos exactos se comparten con el cliente y por qué canal.
- Alcance real de la conversión a pedido/orden de servicio.
- Reportes requeridos: dimensiones, filtros, formatos y frecuencia.
- Política de datos personales y retención.
- Límites de uso y comportamiento ante fallos de Telegram o del backend.
