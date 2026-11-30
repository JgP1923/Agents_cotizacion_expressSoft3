# COD-001 — Bitácora de implementación

| Campo | Valor |
|---|---|
| ID | COD-001 |
| Documento | Bitácora de implementación del PLAN-001 |
| Versión | 0.1 |
| Estado | En curso |
| Fecha de creación | YYYY-MM-DD |
| Autor | Coding Agent |
| SPEC de entrada | SPEC-001 — Constructor de cotizaciones (v1.0, Aprobada) |
| ARQ de entrada | ARQ-001 — Cotización Express (v1.0, Aprobado); ADR-001 a ADR-014 (Aceptados) |
| PLAN de entrada | PLAN-001 — Cotización Express (v2.0, Aprobado) |
| Alcance | 15 historias (10 Must + 5 Should incluidas), 49 puntos, 4 incrementos |

> Estados de una historia: `Pendiente`, `En curso`, `Implementada (pendiente de aceptación)`, `Aceptada`, `Bloqueada`.
> Solo el humano acepta una historia. El agente nunca marca `Aceptada` por su cuenta.
> No se modifican SPEC-001, ARQ-001, los ADR ni PLAN-001.

---

## 1. Resumen de avance

| Métrica | Valor |
|---|---|
| Historias totales | 15 |
| Historias aceptadas | 0 |
| Historias implementadas (pendientes de aceptación) | 0 |
| Historias en curso | 0 |
| Historias bloqueadas | 0 |
| Historias pendientes | 15 |
| Puntos aceptados | 0 / 49 |
| Incremento actual | 1 — Base operativa |
| Historia actual | — |
| Última actualización | YYYY-MM-DD |

---

## 2. Estado por historia

| Orden | Historia | Incremento | Prioridad | Puntos | Estado | AC verificados | Pruebas | Bloqueos |
|---:|---|---:|---|---:|---|---|---|---|
| 1 | US-01 — Acceder y operar en el negocio activo con el rol correcto | 1 | Must | 3 | Pendiente | 0/5 | — | — |
| 2 | US-02 — Configurar lo mínimo del negocio para cotizar | 1 | Must | 2 | Pendiente | 0/4 | — | — |
| 3 | US-03 — Seleccionar o registrar el cliente del negocio | 1 | Must | 3 | Pendiente | 0/4 | — | — |
| 4 | US-04 — Disponer de productos y precios del negocio | 1 | Must | 2 | Pendiente | 0/4 | — | — |
| 5 | US-05 — Crear un borrador sin número oficial | 1 | Must | 1 | Pendiente | 0/3 | — | — |
| 6 | US-06 — Componer líneas de catálogo y conceptos libres | 2 | Must | 5 | Pendiente | 0/7 | — | — |
| 7 | US-07 — Calcular subtotal, descuentos, impuestos y total | 2 | Must | 5 | Pendiente | 0/7 | — | — |
| 8 | US-08 — Guardar, recuperar y listar borradores según rol | 2 | Must | 4 | Pendiente | 0/6 | — | — |
| 9 | US-09 — Generar el PDF de la cotización | 3 | Must | 3 | Pendiente | 0/5 | — | — |
| 10 | US-10 — Enviar la cotización de forma atómica con número y PDF | 3 | Must | 5 | Pendiente | 0/10 | — | — |
| 11 | US-11 — Aprobar descuentos sobre el tope con auditoría | 4 | Should incluida | 5 | Pendiente | 0/6 | — | — |
| 12 | US-12 — Crear una nueva versión de una cotización enviada | 4 | Should incluida | 3 | Pendiente | 0/5 | — | — |
| 13 | US-13 — Vencer automáticamente y prorrogar la vigencia | 4 | Should incluida | 3 | Pendiente | 0/5 | — | — |
| 14 | US-15 — Duplicar un borrador | 4 | Should incluida | 2 | Pendiente | 0/4 | — | — |
| 15 | US-16 — Cancelar y restaurar un borrador | 4 | Should incluida | 3 | Pendiente | 0/4 | — | — |

---

## 3. Estado por incremento

| Incremento | Historias | Puntos | Estado | Criterio de salida | Demo |
|---|---|---:|---|---|---|
| 1 — Base operativa | US-01 a US-05 | 11 | Pendiente | AC-01.* a AC-05.* verificados | Acceso, configuración, cliente exprés, catálogo y `DRAFT-0001`. |
| 2 — Cotización calculada | US-06, US-07, US-08 | 14 | Pendiente | AC-06.* a AC-08.* verificados | Líneas, descuento, IVA, total, guardado y conflicto. |
| 3 — Emisión | US-09, US-10 | 8 | Pendiente | AC-09.* y AC-10.* verificados | `COT-2026-0001`, PDF, estado Enviada, reenvío idempotente. |
| 4 — Ciclo comercial | US-11, US-12, US-13, US-15, US-16 | 16 | Pendiente | AC-11.*, AC-12.*, AC-13.*, AC-15.* y AC-16.* verificados | Aprobación, versión V2, vencimiento, duplicado y cancelación. |

---

## 4. Detalle por historia

> Copia este bloque por cada historia trabajada. No borres las historias anteriores.

### US-<NN> — <título>

| Campo | Valor |
|---|---|
| Estado | Pendiente / En curso / Implementada (pendiente de aceptación) / Aceptada / Bloqueada |
| Fecha de inicio | YYYY-MM-DD |
| Fecha de cierre | YYYY-MM-DD |
| Aprobado por | — |
| Puntos | <n> |

**Objetivo:** <resultado observable para el usuario.>

**Criterios de aceptación**

| AC | Estado | Evidencia |
|---|---|---|
| AC-<NN>.1 | Pendiente | <prueba, comando o verificación> |
| AC-<NN>.2 | Pendiente | <prueba, comando o verificación> |

**Tareas realizadas**

| # | Tarea | AC | Archivos |
|---:|---|---|---|
| 1 | <…> | AC-<NN>.1 | <…> |

**Archivos creados o modificados**

| Archivo | Cambio |
|---|---|
| `Aplicativo\…` | <…> |

**Pruebas y comandos**

| Comando | Resultado | Fecha |
|---|---|---|
| `pytest -q` | <…> | YYYY-MM-DD |
| `ruff check` | <…> | YYYY-MM-DD |
| `mypy` | <…> | YYYY-MM-DD |

**Desviaciones**

| Descripción | Impacto | Decisión |
|---|---|---|
| <…> | <…> | <…> |

**Riesgos y bloqueos**

| ID | Descripción | Estado | Responsable |
|---|---|---|---|
| <…> | <…> | Abierto / Resuelto | <…> |

**Cierre**

- [ ] AC verificados.
- [ ] DoD completa.
- [ ] Evidencia registrada.
- [ ] Historia `Implementada (pendiente de aceptación)`.
- [ ] Aceptación humana pendiente.

---

## 5. Bloqueos y preguntas abiertas

| ID | Historia | Tipo | Descripción | Qué se necesita | Responsable | Estado |
|---|---|---|---|---|---|---|
| BLQ-001 | <US-xx> | Ambigüedad / Dependencia / Decisión / Entorno | <…> | <…> | <…> | Abierto / Resuelto |

---

## 6. Decisiones y supuestos aplicados

| ID | Historia | Decisión / supuesto | Fuente | Impacto |
|---|---|---|---|---|
| DEC-001 | <US-xx> | <…> | SPEC / ARQ / ADR / PLAN | <…> |

---

## 7. Historial de cambios

| Versión | Fecha | Cambio | Autor |
|---|---|---|---|
| 0.1 | YYYY-MM-DD | Creación de la bitácora desde la plantilla. | Coding Agent |

---

## 8. Reglas de la bitácora

- Es la fuente única del estado de implementación.
- Se actualiza al empezar y al terminar cada historia, y al registrar un bloqueo.
- No se marca `Aceptada` sin confirmación humana explícita.
- No se borran entradas anteriores; se añaden.
- No se usa para modificar el alcance del PLAN-001.
