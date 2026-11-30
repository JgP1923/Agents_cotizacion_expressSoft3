# PLAN-<NNN> — <Nombre del incremento o producto>

| Campo | Valor |
|---|---|
| ID | PLAN-<NNN> |
| Versión | 0.1 |
| Estado | Borrador |
| Fecha | YYYY-MM-DD |
| Autor | Planning Agent |
| Revisado por | — |
| Aprobado por | — |
| SPEC de entrada | SPEC-<NNN> — <nombre> (versión, estado) |
| ARQ de entrada | ARQ-<NNN> — <nombre> (versión, estado) |
| Alcance | <MVP / incremento / release> |

> Estados permitidos: `Borrador`, `En revisión`, `Aprobado`, `Congelado`, `Obsoleto`.
> No marques `Aprobado` ni `Congelado` sin confirmación humana explícita.
> Toda propuesta de la IA queda como **Propuesta** hasta aprobación humana.

---

## 1. Identificación

<ID, versión, estado, fecha, autor, entradas y alcance.>

## 2. Resumen ejecutivo

<MVP en una frase, número de historias en el alcance (Must y, si las hay, Should incluidas), valor esperado y qué queda fuera. Debe poder leerse sin el resto del documento.>

## 3. Objetivo de producto y métricas de valor

**Objetivo:** <qué cambio concreto produce el producto en la operación del negocio>.

| ID | Métrica | Situación actual | Meta | Cómo se verifica |
|---|---|---|---|---|
| MET-001 | <…> | <…> | <…> | <…> |

## 4. Personas y trabajos por hacer

| Persona | Job-to-be-done | Dolor actual | Valor que recibe |
|---|---|---|---|
| <rol> | <…> | <…> | <…> |

## 5. Alcance del incremento

### 5.1 MVP

<Qué incluye y por qué es el mínimo que ya entrega valor. Si hay Should incluidas, dilo y marca que son recortables.>

### 5.2 Posterior (Incremento 2+)

<Qué se difiere y con qué condición se retoma.>

### 5.3 Fuera de alcance

<Qué NO se construye en este plan y por qué.>

## 6. Épicas y mapa de valor

| ID | Épica | Valor que entrega | Requisitos | Depende de |
|---|---|---|---|---|
| EP-001 | <…> | <…> | <RF> | <…> |

```mermaid
flowchart LR
  EP1[<Épica 1>] --> EP2[<Épica 2>]
  EP2 --> EP3[<Épica 3>]
```

## 7. Resumen de historias priorizadas

| ID | Historia | Prioridad | WSJF | Puntos | Requisito | Épica |
|---|---|---|---:|---:|---|---|
| US-001 | <…> | Must | <…> | <…> | <RF> | EP-001 |

## 8. Detalle de historias del MVP

### US-001 — <título>

| Campo | Valor |
|---|---|
| Historia | Como <rol>, quiero <acción>, para <valor> |
| Valor esperado | <…> |
| Prioridad | Must |
| WSJF | <puntaje> (<valor negocio> + <valor usuario> + <riesgo>) / <esfuerzo> |
| Estimación | <puntos> (<rango>) |
| Requisitos | <RF / RNF / BR> |
| Dependencias | <…> |
| Fuera de alcance | <…> |

**Criterios de aceptación**

- **AC-001.1** — Dado <contexto>, cuando <acción>, entonces <resultado>.
- **AC-001.2** — Dado <contexto>, cuando <acción>, entonces <resultado>.

**Casos de error**

- <qué debe pasar cuando falla>

**Trazabilidad:** <REQ> → US-001 → <AC> → <TEST>

## 9. Historias diferidas

| ID | Historia | Prioridad | Razón para diferir | Condición para retomar |
|---|---|---|---|---|
| US-0NN | <…> | Should | <…> | <…> |

## 10. Matriz de priorización

**Escala:** 1 = muy bajo; 5 = muy alto. **Esfuerzo invertido:** 5 = muy poco esfuerzo; 1 = mucho esfuerzo.

**WSJF = (Valor de negocio + Valor para el usuario + Reducción de riesgo) / Esfuerzo**

| ID | Valor negocio | Valor usuario | Reducción riesgo | Esfuerzo | WSJF | MoSCoW | Evidencia |
|---|---:|---:|---:|---:|---:|---|---|
| US-001 | <…> | <…> | <…> | <…> | <…> | Must | <…> |

## 11. Secuencia de entrega e incrementos

### Incremento 1 — MVP

- **Objetivo de valor:** <…>
- **Historias:** <US-…>
- **Demo:** <qué se podrá demostrar>
- **Riesgo principal:** <…>

### Incremento 2 — <nombre>

<Misma estructura.>

## 12. Dependencias y camino crítico

| Dependencia | Tipo | Historias afectadas | Riesgo | Mitigación |
|---|---|---|---|---|
| <…> | <técnica / negocio / externa> | <…> | <…> | <…> |

**Camino crítico:** <US-…> → <US-…> → <US-…>

## 13. Estimación y capacidad

| Supuesto | Valor |
|---|---|
| Equipo | <n> personas |
| Dedicación | <…> |
| Duración | <…> |
| Capacidad por incremento | <puntos> |
| Incertidumbre | <…> |

> La estimación es relativa. No es un compromiso en horas.

## 14. Definition of Ready y Definition of Done

### Definition of Ready

- [ ] La historia proviene de un requisito de la SPEC.
- [ ] Tiene criterios de aceptación verificables.
- [ ] Tiene dependencias identificadas.
- [ ] Está estimada.
- [ ] Se puede demostrar en una demo.

### Definition of Done

- [ ] Cumple todos los criterios de aceptación.
- [ ] Tiene pruebas automatizadas del nivel acordado.
- [ ] No rompe el aislamiento entre negocios.
- [ ] Está documentada.
- [ ] Fue revisada por el equipo.

## 15. Riesgos del plan

| ID | Riesgo | Probabilidad | Impacto | Mitigación | Responsable |
|---|---|---|---|---|---|
| RISK-P-001 | <…> | Alta / Media / Baja | Alto / Medio / Bajo | <…> | <…> |

## 16. Supuestos

| ID | Supuesto | Evidencia | Cómo validarlo | Estado |
|---|---|---|---|---|
| SUP-P-001 | <…> | <…> | <…> | Pendiente / Validado |

## 17. Preguntas abiertas

| ID | Pregunta | Impacto | Estado | Responsable |
|---|---|---|---|---|
| OPEN-P-001 | <…> | Alto / Medio / Bajo | Pendiente / Resuelta | <…> |

## 18. Trazabilidad

| Necesidad | REQ | SPEC | Épica | Historia | AC | TEST futuro |
|---|---|---|---|---|---|---|
| <…> | <RF> | SPEC-<NNN> | EP-001 | US-001 | AC-001 | TEST-001 |

## 19. Historial de cambios

| Versión | Fecha | Cambio | Autor | Aprobado por |
|---|---|---|---|---|
| 0.1 | YYYY-MM-DD | Versión inicial | Planning Agent | — |

---

## Anexo A — Backlog completo priorizado

<Todas las historias, incluidas las diferidas, ordenadas por WSJF.>

## Anexo B — Guion de demo del MVP

1. <paso>
2. <paso>
3. <resultado observable>

## Anexo C — Preguntas de defensa del plan

<Respuestas breves a las preguntas de la sección 15 de `AGENT.md`.>
