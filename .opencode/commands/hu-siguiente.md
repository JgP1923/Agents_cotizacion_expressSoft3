---
description: Avanza a la siguiente historia del PLAN-001 cuando la actual ya fue aceptada
agent: coding
subagent: false
---

Avanza a la **siguiente historia** del `PLAN-001`.

## 1. Verifica el estado

- Lee `DocumentosAgentes\COD-001-bitacora-implementacion.md`.
- Si no existe, no hay historias trabajadas: responde que primero se ejecute `/hu` y detente.
- Identifica la historia actual: la que esté `En curso`, `Implementada (pendiente de aceptación)` o `Bloqueada`; si no hay, la última `Aceptada`.

## 2. Condición para avanzar

- Solo avanza si la historia actual está `Aceptada`.
- Si está `Implementada (pendiente de aceptación)`, responde que falta la aceptación humana y sugiere `/hu-revisar` o `/hu-cerrar`. No avances.
- Si está `En curso` o `Bloqueada`, no avances: retoma esa historia o registra el bloqueo.
- Si todas están `Pendiente`, toma US-01.

## 3. Ejecuta la siguiente historia

- Toma la primera `Pendiente` en la secuencia aprobada: US-01 → US-02 → US-03 → US-04 → US-05 → US-06 → US-07 → US-08 → US-09 → US-10 → US-11 → US-12 → US-13 → US-15 → US-16.
- Si ya no quedan historias pendientes, informa que las 15 historias del plan están cerradas y recuerda que US-14, US-17, US-18, US-19 y US-20 están fuera del plan. No las implementes.
- Aplica exactamente el mismo flujo de `/hu` para la historia elegida: Definition of Ready, bitácora, plan de tareas, corte vertical, pruebas, verificación de AC y DoD, evidencia y reporte.
- Marca la historia como `Implementada (pendiente de aceptación)` y **detente**.

## Prohibiciones

- No marques `Aceptada`.
- No avances si la historia anterior no está aceptada.
- No modifiques `SPEC-001`, `ARQ-001`, los `ADR` ni `PLAN-001`.
- No hagas `commit`, `push`, `reset`, `clean` ni borrados.
