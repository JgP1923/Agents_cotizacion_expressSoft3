---
description: Implementa una historia del PLAN-001 de punta a punta, con pruebas y evidencia
agent: coding
subagent: false
---

Implementa **una sola historia** del `PLAN-001` de punta a punta.

Historia solicitada: $ARGUMENTS

Si no se indicó una historia, toma la primera historia **no `Aceptada`** en la secuencia aprobada del PLAN-001: US-01 → US-02 → US-03 → US-04 → US-05 → US-06 → US-07 → US-08 → US-09 → US-10 → US-11 → US-12 → US-13 → US-15 → US-16.

Si esa historia está `Bloqueada`, verifica si el bloqueo se resolvió; si está `En curso`, retómala; si está `Implementada (pendiente de aceptación)`, indica que corresponde `/hu-cerrar` y detente.

## Antes de empezar

Lee y aplica íntegramente:

- `Agentes\04-Coding-Agent\AGENT.md`
- `Agentes\04-Coding-Agent\contexto\Cotizacion-Express.md`
- `Agentes\04-Coding-Agent\CHECKLIST-CALIDAD.md`
- `Agentes\04-Coding-Agent\plantillas\TASK-TEMPLATE.md`
- `Agentes\04-Coding-Agent\plantillas\BITACORA-TEMPLATE.md`
- `Agentes\04-Coding-Agent\plantillas\EVIDENCIA-TEMPLATE.md`
- `DocumentosAgentes\PLAN-001-cotizacion-express.md` (v2.0 `Aprobado`)
- La parte de `DocumentosAgentes\SPEC-001-constructor-cotizaciones.md` que la historia referencia.
- Los componentes, flujos y `ADR` de `DocumentosAgentes\ARQ-001-cotizacion-express.md` que la historia necesita.

No leas todo el repositorio sin necesidad.

## Flujo obligatorio

### 1. Selecciona y valida la historia

- Confirma que la historia existe en el PLAN-001 v2.0 y que no es una historia diferida (US-14, US-17, US-18, US-19, US-20).
- Verifica la Definition of Ready: proviene de la SPEC, tiene AC verificables, sus dependencias están resueltas o planificadas, cabe en el incremento, se puede demostrar y no depende de una decisión abierta de impacto alto sin supuesto aplicable.
- Si la historia está `Bloqueada`, comprueba si el bloqueo se resolvió. Si no, detente.
- Si no está lista, registra el bloqueo y detente.

### 2. Abre o actualiza la bitácora

- Si no existe `DocumentosAgentes\COD-001-bitacora-implementacion.md`, créala copiando `Agentes\04-Coding-Agent\plantillas\BITACORA-TEMPLATE.md` y ajusta la fecha.
- Marca la historia como `En curso` y registra la fecha de inicio.
- No borres entradas anteriores.

### 3. Planifica

- Escribe un plan de **máximo 7 tareas**.
- Vincula cada tarea a un AC o a una regla concreta.
- Indica archivos o módulos, prueba y riesgo.
- Si una tarea no se puede vincular a un AC o a una regla, elimínala.

### 4. Implementa el corte vertical

- Implementa solo lo que la historia necesita: contrato de entrada, caso de uso, dominio, persistencia y respuesta.
- Escribe únicamente en `Aplicativo\` y en `DocumentosAgentes\COD-*`.
- No implementes módulos futuros ni código especulativo.
- Mantén el dominio libre de FastAPI, SQLAlchemy, aiogram e infraestructura.
- Usa puertos/adaptadores solo en Telegram, PDF, volumen persistente, reloj y outbox.
- Si es US-01, establece el esqueleto ejecutable: configuración, base de datos, migraciones, arranque de FastAPI, adaptador fake de Telegram y arnés de pruebas. Nada más.

### 5. Prueba

- Escribe pruebas del nivel adecuado: unitarias, integración o flujo.
- Cada AC debe tener al menos una prueba o una verificación manual reproducible.
- Nombra las pruebas con el AC o TEST: `test_ac_07_6_half_even_rounding`.
- No uses SQLite para RLS, concurrencia, secuencias ni `SKIP LOCKED`.
- Ejecuta `python -m pytest`, `ruff check` y `mypy` (si está configurado).
- No silencies, omitas ni debilites pruebas para que pasen.

### 6. Verifica AC y Definition of Done

- Marca cada AC como `Verificado`, `Parcial`, `No verificado` o `Bloqueado`.
- Revisa la DoD del `AGENT.md` y el `CHECKLIST-CALIDAD.md`.
- Si algo no se cumple, no cierres la historia.

### 7. Registra y reporta

- Actualiza la bitácora: estado, AC, tareas, archivos, comandos, resultados, desviaciones, riesgos y bloqueos.
- Si aporta, crea `DocumentosAgentes\COD-001-evidencias\US-<NN>.md` desde `EVIDENCIA-TEMPLATE.md`.
- Marca la historia como `Implementada (pendiente de aceptación)`.
- Entrega el informe de 8 puntos del `AGENT.md` y **detente**.

## Prohibiciones

- No modifiques `SPEC-001`, `ARQ-001`, los `ADR` ni `PLAN-001`.
- No marques la historia como `Aceptada`.
- No empieces otra historia.
- No uses `float` para dinero ni confíes en totales del cliente.
- No consultes ni escribas datos sin `negocio_id`.
- No hagas `commit`, `push`, `reset`, `clean` ni borrados.
- No inventes requisitos, AC ni decisiones de arquitectura.
