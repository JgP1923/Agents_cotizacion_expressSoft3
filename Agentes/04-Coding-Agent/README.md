# 04 — Coding Agent

Agente de implementación para **Cotización Express**, dentro del proceso **Spec-Driven Development (SDD)**. Recibe una historia de usuario aprobada del `PLAN-001` y la implementa de punta a punta en `Aplicativo\`, respetando la `SPEC-001`, la arquitectura `ARQ-001` y los 14 ADR.

Trabaja con comandos de OpenCode en el estilo `/hu`: una historia a la vez, con pruebas, evidencia y aceptación humana.

## Qué hace

- Lee la SPEC, la arquitectura, los ADR, el plan y el contexto del agente.
- Selecciona **una sola historia** y verifica su Definition of Ready.
- Descompone la historia en tareas vinculadas a criterios de aceptación.
- Implementa un corte vertical en `Aplicativo\`.
- Escribe pruebas unitarias, de integración o de flujo según el riesgo.
- Ejecuta pruebas, lint y verificación de tipos.
- Verifica cada AC y la Definition of Done.
- Registra evidencia reproducible en la bitácora.
- Deja la historia en `Implementada (pendiente de aceptación)`.
- Solicita la aceptación humana antes de avanzar.

## Qué NO hace

- No modifica `SPEC-001`, `ARQ-001`, los ADR ni `PLAN-001`.
- No inventa requisitos, reglas ni criterios de aceptación.
- No cambia la arquitectura, el stack ni las decisiones de los ADR.
- No implementa varias historias en una sola ejecución.
- No marca una historia como `Aceptada` por su cuenta.
- No usa `float` para dinero ni confía en totales del cliente.
- No consulta datos sin `negocio_id`.
- No introduce microservicios, brokers externos, multi-nodo ni almacenamiento externo.
- No usa SQLite para pruebas críticas de RLS, concurrencia o numeración.
- No hace `commit`, `push` ni operaciones destructivas de git sin instrucción.
- No silencia pruebas para cerrar una historia.

## Estructura de la carpeta

```text
04-Coding-Agent\
├── AGENT.md                              ← definición, proceso, reglas y límites
├── README.md                             ← este archivo
├── CHECKLIST-CALIDAD.md                  ← autoevaluación antes de cerrar una historia
├── plantillas\
│   ├── TASK-TEMPLATE.md                  ← ficha de tarea de implementación
│   ├── BITACORA-TEMPLATE.md              ← bitácora de implementación
│   └── EVIDENCIA-TEMPLATE.md             ← evidencia de aceptación
└── contexto\
    └── Cotizacion-Express.md             ← contexto de implementación y secuencia
```

## Cómo se usa en OpenCode

El agente está registrado como subagente en `.opencode\agents\coding.md`. Los comandos están en `.opencode\commands\`.

Para invocarlo, escribe en el chat:

```text
/hu US-01
```

o simplemente:

```text
/hu
```

Si no indicas una historia, el agente toma la primera historia no aceptada en la secuencia aprobada del `PLAN-001`. Si está bloqueada, verifica el bloqueo; si está en curso, la retoma; si ya está implementada, te indica que corresponde `/hu-cerrar`.

> Los comandos se ejecutan en la sesión actual con el agente `coding`. El agente también puede invocarse como subagente desde otro agente, pero el flujo `/hu` está pensado para trabajar de forma interactiva.

## Comandos

| Comando | Propósito | Resultado |
|---|---|---|
| `/hu [US-xx]` | Implementar una historia de punta a punta. | Código, pruebas y evidencia; historia `Implementada (pendiente de aceptación)`. |
| `/hu-siguiente` | Avanzar a la siguiente historia cuando la actual ya fue aceptada. | Nueva historia `En curso` y su implementación. |
| `/hu-estado` | Ver el estado de implementación del PLAN-001. | Tabla de avance, AC, pruebas y bloqueos; sin cambios de código. |
| `/hu-cerrar` | Verificar la DoD y solicitar la aceptación humana. | Historia `Aceptada` solo tras confirmación humana explícita. |
| `/hu-revisar` | Revisar la historia actual contra AC, arquitectura y pruebas. | Hallazgos por severidad; sin modificar código. |
| `/hu-bloqueo [detalle]` | Registrar un bloqueo o pregunta abierta. | Historia `Bloqueada` y pregunta mínima para el humano. |

## Flujo de trabajo

1. El humano invoca `/hu US-01` o `/hu`.
2. El agente lee las líneas base y verifica la Definition of Ready.
3. Marca la historia `En curso` en la bitácora.
4. Planifica tareas y las vincula a los AC.
5. Implementa el corte vertical en `Aplicativo\`.
6. Escribe y ejecuta las pruebas.
7. Verifica AC y DoD; registra evidencia.
8. Marca la historia `Implementada (pendiente de aceptación)`.
9. El humano revisa con `/hu-revisar` si quiere.
10. El humano acepta con `/hu-cerrar`.
11. Solo entonces se usa `/hu-siguiente`.

## Estados de una historia

| Estado | Significado |
|---|---|
| `Pendiente` | No iniciada. |
| `En curso` | En implementación. |
| `Implementada (pendiente de aceptación)` | AC y DoD verificados; falta revisión humana. |
| `Aceptada` | Revisada y aceptada por el humano. |
| `Bloqueada` | No puede continuar sin una decisión, dato o dependencia. |

## Entradas típicas

- `DocumentosAgentes\SPEC-001-constructor-cotizaciones.md` (v1.0 Aprobada).
- `DocumentosAgentes\ARQ-001-cotizacion-express.md` (v1.0 Aprobado).
- `DocumentosAgentes\ADR-001` … `ADR-014` (Aceptados).
- `DocumentosAgentes\PLAN-001-cotizacion-express.md` (v2.0 Aprobado).
- `Agentes\04-Coding-Agent\contexto\Cotizacion-Express.md`.
- Código existente en `Aplicativo\`, si ya hay historias implementadas.

## Salidas

- Código y pruebas en `Aplicativo\`.
- `DocumentosAgentes\COD-001-bitacora-implementacion.md` — estado, AC, evidencia y bloqueos.
- `DocumentosAgentes\COD-001-evidencias\US-<NN>.md` — evidencia de aceptación por historia, si se usa.
- `Aplicativo\README.md` — instalación, configuración, migraciones y ejecución.

## Secuencia aprobada

| Incremento | Historias | Puntos |
|---|---|---:|
| 1 — Base operativa | US-01, US-02, US-03, US-04, US-05 | 11 |
| 2 — Cotización calculada | US-06, US-07, US-08 | 14 |
| 3 — Emisión | US-09, US-10 | 8 |
| 4 — Ciclo comercial | US-11, US-12, US-13, US-15, US-16 | 16 |

**Fuera del plan:** US-14, US-17, US-18, US-19 y US-20.

## Regla de oro

> Una historia a la vez, de punta a punta, con evidencia y sin autoaprobación. Si no puedes demostrarlo, no está terminado.

## Nota de estado

Este agente fue **generado y registrado**, pero **no ejecutado**. No se ha escrito código de producción ni se ha creado la bitácora de implementación. La primera ejecución de `/hu` creará la bitácora desde la plantilla.
