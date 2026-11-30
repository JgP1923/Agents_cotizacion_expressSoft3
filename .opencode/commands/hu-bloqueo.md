---
description: Registra un bloqueo o pregunta abierta y detiene la historia actual
agent: coding
subagent: false
---

Registra un bloqueo para la historia actual del `PLAN-001`.

Detalle del bloqueo: $ARGUMENTS

## 1. Identifica la historia

- Lee `DocumentosAgentes\COD-001-bitacora-implementacion.md`.
- Si no existe o no hay una historia en curso o implementada, pregunta sobre cuál se registra el bloqueo. No inventes.

## 2. Clasifica el bloqueo

- `Ambigüedad` — falta una definición o un AC no es verificable.
- `Dependencia` — falta otra historia, un servicio o un dato.
- `Decisión` — se requiere una decisión humana de alcance, arquitectura o negocio.
- `Entorno` — falta PostgreSQL, volumen, token, herramienta o permiso.

## 3. Registra

- Añade el bloqueo a la bitácora con ID `BLQ-<NNN>`, historia, tipo, descripción, qué se necesita, responsable y estado `Abierto`.
- Marca la historia como `Bloqueada`.
- No borres el avance previo ni las entradas anteriores.

## 4. Formula la pregunta mínima

- Formula **una** pregunta concreta y la decisión que se necesita.
- Indica qué puedes hacer sin esa respuesta y qué no.
- No propongas una respuesta como si fuera la decisión.
- Detente y espera.

## Reglas

- No inventes la respuesta.
- No escribas código para rodear el bloqueo.
- No marques la historia como aceptada.
- No modifiques `SPEC-001`, `ARQ-001`, los `ADR` ni `PLAN-001`.
- No hagas `commit`, `push`, `reset`, `clean` ni borrados.
