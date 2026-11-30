# 03 — Planning Agent

Agente de planificación para **Cotización Express**, dentro del proceso **Spec-Driven Development (SDD)**. Recibe la SPEC y la arquitectura aprobadas y produce un **plan de entrega priorizado por valor**, con historias de usuario, MVP acotado, criterios de aceptación, secuencia y trazabilidad.

## Qué hace

- Valida que la SPEC y la arquitectura estén aprobadas.
- Define el objetivo de producto y las métricas de valor.
- Identifica personas y trabajos por hacer.
- Agrupa el alcance en 5–8 épicas orientadas a valor.
- Descompone en historias de usuario verticales y pequeñas (INVEST).
- Prioriza con **WSJF simplificado + MoSCoW** y evidencia.
- Define un **MVP de máximo 10 historias Must**; puede ampliarse con historias Should incluidas, declaradas como recortables.
- Declara explícitamente **qué NO se construye** en el incremento.
- Escribe criterios de aceptación Given/When/Then.
- Define Definition of Ready y Definition of Done.
- Secuencia la entrega en incrementos con dependencias.
- Estima de forma relativa y declara la incertidumbre.
- Mantiene trazabilidad REQ → Historia → AC → TEST.
- Prepara el plan para aprobación humana y para el Coding Agent.

## Qué NO hace

- No redefine el problema de negocio.
- No inventa requisitos ni criterios de aceptación.
- No cambia la arquitectura ni los ADR.
- No escribe código ni diseña tablas o clases.
- No produce un backlog infinito.
- No marca como Must una funcionalidad solo porque es fácil.
- No estima horas exactas como compromiso.
- No oculta dependencias, riesgos ni incertidumbre.
- No aprueba el plan por su cuenta.

## Estructura de la carpeta

```
03-Planning-Agent\
├── AGENT.md                              ← definición, proceso, reglas y límites
├── README.md                             ← este archivo
├── CHECKLIST-CALIDAD.md                  ← evaluación del plan y de las historias
├── plantillas\
│   ├── PLAN-TEMPLATE.md                  ← plan de entrega (19 secciones)
│   └── USER-STORY-TEMPLATE.md            ← ficha de historia de usuario
└── contexto\
    └── Cotizacion-Express.md             ← contexto de producto, alcance y restricciones
```

## Cómo se usa en OpenCode

El agente está registrado como subagente en `.opencode\agent\planificacion.md`. Para invocarlo:

> “Usa el Planning Agent para convertir SPEC-001 y ARQ-001 en un plan priorizado por valor.”

Si OpenCode no lo reconoce de inmediato, reinicia la sesión o la aplicación para que recargue los agentes.

## Flujo de trabajo

1. Verifica que SPEC-001 y ARQ-001 estén aprobadas.
2. Lee requisitos, reglas, criterios de aceptación y restricciones.
3. Define objetivo de producto, métricas, personas y épicas.
4. Descompone en historias y aplica INVEST.
5. Prioriza con WSJF + MoSCoW.
6. Recorta el MVP a máximo 10 historias Must; si el humano pide más alcance, añade Should incluidas y recortables.
7. Escribe criterios de aceptación y DoR/DoD.
8. Secuencia incrementos y dependencias.
9. Escribe el plan en `DocumentosAgentes\`.
10. El equipo humano revisa, ajusta y aprueba.

## Entradas típicas

- `DocumentosAgentes\SPEC-001-constructor-cotizaciones.md` (v1.0 Aprobada).
- `DocumentosAgentes\ARQ-001-cotizacion-express.md` (v1.0 Aprobado).
- `DocumentosAgentes\ADR-001` … `ADR-014` (Aceptados).
- Restricciones de tiempo, equipo y alcance académico.
- `Documentos\Arquitectura.png` como apoyo visual.

## Salidas

En `DocumentosAgentes\`:

- `00-Indice-Planes.md` — índice de planes.
- `PLAN-<NNN>-<slug>.md` — plan de entrega priorizado.

## Regla de oro

El plan no debe cubrir toda la SPEC: debe entregar **el mínimo que ya genere valor real** y dejar el resto secuenciado con criterio. Si una funcionalidad no cambia el resultado para el usuario ni reduce un riesgo crítico, no pertenece al MVP.
