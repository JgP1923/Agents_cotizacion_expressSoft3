# Evidencia de aceptación — US-<NN>

> Evidencia reproducible de una historia del PLAN-001. Se guarda en `DocumentosAgentes\COD-001-evidencias\US-<NN>.md` o se resume en la bitácora `COD-001`. No sustituye la revisión humana.

## 1. Identificación

| Campo | Valor |
|---|---|
| Historia | US-<NN> — <título> |
| Incremento | <1 / 2 / 3 / 4> |
| Puntos | <n> |
| Fecha | YYYY-MM-DD |
| Autor | Coding Agent |
| Estado de la historia | Implementada (pendiente de aceptación) |
| SPEC de referencia | SPEC-001 v1.0 `Aprobada` |
| ARQ de referencia | ARQ-001 v1.0 `Aprobado`; ADR aplicables |
| Plan de referencia | PLAN-001 v2.0 `Aprobado` |

## 2. Resultado observable

<Qué puede hacer ahora el usuario que antes no podía. Debe poder demostrarse en el entorno de prueba.>

## 3. Criterios de aceptación

| AC | Descripción breve | Tipo de verificación | Prueba o comando | Resultado | Fecha |
|---|---|---|---|---|---|
| AC-<NN>.1 | <…> | Automática / Manual / Mixta | `pytest …` | Verificado | YYYY-MM-DD |
| AC-<NN>.2 | <…> | Automática / Manual / Mixta | <…> | Parcial | YYYY-MM-DD |

Estados permitidos: `Verificado`, `Parcial`, `No verificado`, `Bloqueado`.

## 4. Pruebas ejecutadas

| Comando | Alcance | Resultado | Salida relevante |
|---|---|---|---|
| `python -m pytest tests/… -q` | Unitario / integración / flujo | <n> pasaron, <n> fallaron | <resumen> |
| `ruff check` | Estilo y errores | Sin hallazgos | — |
| `mypy` | Tipos | Sin errores | — |

> Adjunta el comando exacto y el resultado. No resumas como “todo pasa” sin la salida.

## 5. Verificación manual reproducible

1. <Paso 1: comando o acción.>
2. <Paso 2: dato de entrada.>
3. <Paso 3: resultado esperado.>

**Resultado observado:** <qué se vio realmente.>

## 6. Casos de error y borde

| Caso | Resultado esperado | Verificado | Evidencia |
|---|---|---|---|
| <…> | <…> | Sí / No | <prueba o paso> |
| <…> | <…> | Sí / No | <prueba o paso> |

## 7. Trazabilidad

| Necesidad | REQ | Historia | AC | TEST | Código |
|---|---|---|---|---|---|
| <…> | <RF / RNF / BR> | US-<NN> | AC-<NN>.<n> | TEST-<NNN> | `Aplicativo\…` |

## 8. Desviaciones y riesgos

| Tipo | Descripción | Impacto | Mitigación o decisión |
|---|---|---|---|
| Desviación | <…> | <…> | <…> |
| Riesgo | <…> | <…> | <…> |

## 9. Pendientes para la aceptación humana

- [ ] <Pendiente 1.>
- [ ] <Pendiente 2.>

Si no hay pendientes, escribe: “Sin pendientes técnicos; falta la aceptación humana.”

## 10. Firma de aceptación humana

| Campo | Valor |
|---|---|
| Aceptada por | — |
| Rol | — |
| Fecha | — |
| Observaciones | — |

> **Regla:** el Coding Agent no firma ni marca `Aceptada`. Solo el responsable humano puede hacerlo, de forma explícita, después de revisar esta evidencia.
