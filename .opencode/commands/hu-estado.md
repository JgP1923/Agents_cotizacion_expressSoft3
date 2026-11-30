---
description: Muestra el estado de implementación del PLAN-001 sin modificar archivos
agent: coding
subagent: false
---

Informa el estado de implementación del `PLAN-001`. Este comando es **de solo lectura**: no modifiques código ni documentos.

## 1. Fuentes

- `DocumentosAgentes\COD-001-bitacora-implementacion.md`, si existe.
- `DocumentosAgentes\PLAN-001-cotizacion-express.md` v2.0.

## 2. Si la bitácora no existe

- Informa: «No hay implementación iniciada. Las 15 historias del PLAN-001 están `Pendiente`.»
- Muestra la secuencia planificada y el primer paso: `/hu US-01`.
- No crees la bitácora.

## 3. Si existe, reporta

### Resumen

| Métrica | Valor |
|---|---|
| Historias totales | 15 |
| Aceptadas | <n> |
| Implementadas (pendientes de aceptación) | <n> |
| En curso | <n> |
| Bloqueadas | <n> |
| Pendientes | <n> |
| Puntos aceptados | <n> / 49 |
| Incremento actual | <n> |
| Historia actual | <US-xx o —> |
| Última actualización | <YYYY-MM-DD> |

### Historias

| Orden | Historia | Incremento | Prioridad | Puntos | Estado | AC | Pruebas | Bloqueos |
|---:|---|---:|---|---:|---|---|---|---|

Usa los datos reales de la bitácora y del PLAN-001. No inventes avance.

### Incrementos

| Incremento | Historias | Puntos | Estado | Criterio de salida |
|---|---|---:|---|---|

### Bloqueos abiertos

| ID | Historia | Tipo | Descripción | Qué se necesita | Responsable |
|---|---|---|---|---|---|

Si no hay bloqueos, escribe «Sin bloqueos abiertos».

### Siguiente paso

Indica el comando que corresponde:

- `/hu US-xx` si hay una historia pendiente o bloqueada que se puede retomar.
- `/hu-revisar` o `/hu-cerrar` si hay una historia implementada pendiente de aceptación.
- `/hu-siguiente` si la historia actual está aceptada.
- «Plan cerrado» si las 15 historias están aceptadas.

## Reglas

- No cambies estados ni archivos.
- No inventes métricas.
- Si detectas inconsistencias entre la bitácora y el código, señálalas y recomienda `/hu-revisar`.
