# Tarea de implementación — US-<NN>

> Ficha de trabajo para una historia del PLAN-001. Se usa durante `/hu` y se resume en la bitácora. No sustituye la historia del plan.

## 1. Identificación

| Campo | Valor |
|---|---|
| Historia | US-<NN> — <título> |
| Incremento | <1 / 2 / 3 / 4> |
| Prioridad | Must / Should incluida |
| Puntos | <n> |
| Estado | Pendiente / En curso / Implementada (pendiente de aceptación) / Aceptada / Bloqueada |
| Fecha de inicio | YYYY-MM-DD |
| Autor | Coding Agent |

## 2. Objetivo

<Qué resultado observable debe tener el usuario al terminar esta historia.>

## 3. Definition of Ready

- [ ] Proviene de un requisito de la SPEC.
- [ ] Tiene criterios de aceptación verificables.
- [ ] Las dependencias están resueltas o planificadas.
- [ ] Cabe en el incremento.
- [ ] Se puede demostrar.
- [ ] No depende de una decisión abierta sin supuesto aplicable.

## 4. Criterios de aceptación

| AC | Descripción breve | Cómo se verifica | Estado |
|---|---|---|---|
| AC-<NN>.1 | <…> | <prueba o verificación> | Pendiente |
| AC-<NN>.2 | <…> | <prueba o verificación> | Pendiente |

Estados: `Pendiente`, `Verificado`, `Parcial`, `No verificado`, `Bloqueado`.

## 5. Plan de tareas

| # | Tarea | AC que cubre | Archivos / módulos | Prueba | Riesgo |
|---:|---|---|---|---|---|
| 1 | <…> | AC-<NN>.1 | <…> | <…> | <…> |
| 2 | <…> | AC-<NN>.2 | <…> | <…> | <…> |

Máximo 7 tareas. Si necesitas más, la historia está mal cortada o el plan debe revisarse con el humano.

## 6. Diseño mínimo

- **Entrada:** <comando de Telegram, endpoint, evento o caso de uso.>
- **Aplicación:** <caso de uso y transacción.>
- **Dominio:** <entidad, regla, state machine o cálculo.>
- **Infraestructura:** <repositorio, migración, adaptador.>
- **Salida:** <respuesta, mensaje, PDF, evento.>

## 7. Pruebas

| Nivel | Prueba | AC / TEST | Comando |
|---|---|---|---|
| Unitario | <…> | AC-<NN>.1 | `pytest …` |
| Integración | <…> | AC-<NN>.2 | `pytest …` |
| Flujo | <…> | AC-<NN>.3 | `pytest …` |

## 8. Evidencia

| Comando | Resultado | Fecha |
|---|---|---|
| `pytest -q` | <…> | YYYY-MM-DD |
| `ruff check` | <…> | YYYY-MM-DD |
| `mypy` | <…> | YYYY-MM-DD |

## 9. Desviaciones y riesgos

| Tipo | Descripción | Impacto | Mitigación / decisión |
|---|---|---|---|
| Desviación | <…> | <…> | <…> |
| Riesgo | <…> | <…> | <…> |

## 10. Bloqueos

| ID | Descripción | Qué se necesita | Responsable | Estado |
|---|---|---|---|---|
| BLQ-<NN> | <…> | <…> | <…> | Abierto / Resuelto |

## 11. Cierre

- [ ] Todos los AC están verificados.
- [ ] La DoD está completa.
- [ ] La bitácora está actualizada.
- [ ] La historia está `Implementada (pendiente de aceptación)`.
- [ ] La aceptación humana está pendiente.

**Aprobado por:** <nombre> — <fecha> (solo tras confirmación humana).
