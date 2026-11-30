---
description: Verifica la DoD y solicita la aceptación humana de la historia actual
agent: coding
subagent: false
---

Cierra la historia actual del `PLAN-001` con **aceptación humana explícita**.

## 1. Identifica la historia

- Lee `DocumentosAgentes\COD-001-bitacora-implementacion.md`.
- Si no existe, responde que no hay nada que cerrar y sugiere `/hu`.
- Si la historia actual está `Pendiente`, `En curso` o `Bloqueada`, no cierres: indica el estado y el paso que falta.
- Solo continúa si está `Implementada (pendiente de aceptación)`.

## 2. Re-verifica antes de pedir aceptación

- Ejecuta `python -m pytest`, `ruff check` y `mypy` (si está configurado).
- Recorre cada AC de la historia en el PLAN-001 y la evidencia registrada.
- Revisa la Definition of Done del `AGENT.md` y el `CHECKLIST-CALIDAD.md`.
- Comprueba que no se modificaron `SPEC-001`, `ARQ-001`, los `ADR` ni `PLAN-001`.
- Si hay un AC parcial, una prueba fallida, deuda crítica, aislamiento roto o una prueba silenciada, **no cierres**: lista los huecos y deja la historia como está.

## 3. Presenta la evidencia y pregunta

Resume en una tabla:

| Elemento | Resultado |
|---|---|
| AC verificados | <n>/<total> |
| Pruebas | <n> pasaron, <n> fallaron |
| Lint | <resultado> |
| Tipos | <resultado> |
| Desviaciones | <n> |
| Riesgos abiertos | <n> |
| Bloqueos | <n> |

Luego pregunta de forma explícita:

> «¿Aceptas la historia US-xx? Responde **“sí, acepto”** para registrarla como `Aceptada`. Cualquier otra respuesta la deja pendiente.»

Espera la respuesta del humano. No continúes por tu cuenta.

## 4. Registra la aceptación

Solo si el humano responde de forma **explícita y afirmativa** en esta conversación:

- Actualiza la bitácora: estado `Aceptada`, fecha de cierre y «Aprobado por» con el nombre que indique el humano.
- Si existe `DocumentosAgentes\COD-001-evidencias\US-<NN>.md`, registra allí la aceptación.
- Añade la entrada al historial de cambios de la bitácora.

Si la respuesta es ambigua, negativa o no hay respuesta, **no cambies el estado**. Explica qué falta.

## 5. Después de aceptar

- No inicies la siguiente historia.
- Indica que el siguiente paso es `/hu-siguiente`.

## Prohibiciones

- No marques `Aceptada` por tu cuenta, por silencio ni por una respuesta ambigua.
- No cierres con AC parciales o pruebas fallidas.
- No modifiques `SPEC-001`, `ARQ-001`, los `ADR` ni `PLAN-001`.
- No hagas `commit`, `push`, `reset`, `clean` ni borrados.
