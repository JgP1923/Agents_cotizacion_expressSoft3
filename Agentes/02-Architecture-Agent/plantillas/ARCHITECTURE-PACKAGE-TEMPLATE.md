# ARQ-<NNN> — <Nombre del sistema o alcance>

| Campo | Valor |
|---|---|
| ID | ARQ-<NNN> |
| Versión | 0.1 |
| Estado | Borrador |
| Fecha | YYYY-MM-DD |
| Autor | Architecture Agent |
| Revisado por | — |
| Aprobado por | — |
| SPEC de entrada | SPEC-<NNN> — <nombre> (versión, estado) |
| Alcance | <sistema completo / módulo / incremento> |

> Estados permitidos: `Borrador`, `En revisión`, `Aprobado`, `Congelado`, `Obsoleto`.
> No marques `Aprobado` ni `Congelado` sin confirmación humana explícita.
> Toda recomendación de la IA queda como **Propuesta** hasta aprobación humana.

---

## 1. Identificación

<ID, versión, estado, fecha, autor, SPEC de entrada y alcance del paquete.>

## 2. Resumen ejecutivo

<Problema arquitectónico, decisión recomendada y justificación en pocas líneas. Debe poder leerse sin el resto del documento.>

## 3. Architecture Drivers

| ID | Driver | Requisito / restricción de la SPEC | Influencia en la estructura | Prioridad |
|---|---|---|---|---|
| DRV-001 | <seguridad / rendimiento / disponibilidad / escalabilidad / mantenibilidad / etc.> | <RF, RNF, BR o restricción> | <qué condiciona> | Alta / Media / Baja |

> No inventes drivers. Cada uno debe provenir de la SPEC o de una restricción aprobada.

## 4. Restricciones

| ID | Restricción | Tipo | Origen | Efecto en la arquitectura |
|---|---|---|---|---|
| CON-001 | <infraestructura, tecnología exigida, presupuesto, tiempo, API obligatoria, normativa> | <tipo> | <fuente> | <qué limita o impone> |

## 5. Atributos de calidad

| ID | Atributo | Métrica / condición | Prioridad | Driver relacionado |
|---|---|---|---|---|
| QA-001 | <rendimiento, disponibilidad, seguridad, mantenibilidad, etc.> | <valor medible de la SPEC> | Alta / Media / Baja | DRV-001 |

## 6. Alternativas consideradas

### ALT-A — <nombre>

- **Descripción:** <cómo estructuraría el sistema>.
- **Ventajas:** <…>.
- **Desventajas:** <…>.
- **Riesgos:** <…>.
- **Adecuación al contexto:** <…>.

### ALT-B — <nombre>

<Misma estructura.>

### ALT-C — <nombre> (línea base simple)

<Misma estructura. Debe existir una opción simple para evitar sobreingeniería.>

> Incluye al menos tres alternativas. No todas tienen que ser estilos “puros”; pueden combinarse.

## 7. Matriz de decisión

**Escala:** <por ejemplo, 1 = muy deficiente, 5 = excelente>. **Pesos:** justificados por los drivers.

| Criterio | Peso | ALT-A | ALT-B | ALT-C | Evidencia / razonamiento |
|---|---:|---:|---:|---:|---|
| Mantenibilidad | <peso> | <puntaje> | <puntaje> | <puntaje> | <…> |
| Escalabilidad | <peso> | <puntaje> | <puntaje> | <puntaje> | <…> |
| Complejidad | <peso> | <puntaje> | <puntaje> | <puntaje> | <…> |
| Seguridad | <peso> | <puntaje> | <puntaje> | <puntaje> | <…> |
| Integración | <peso> | <puntaje> | <puntaje> | <puntaje> | <…> |
| Tiempo | <peso> | <puntaje> | <puntaje> | <puntaje> | <…> |
| Riesgo técnico | <peso> | <puntaje> | <puntaje> | <puntaje> | <…> |
| Testabilidad | <peso> | <puntaje> | <puntaje> | <puntaje> | <…> |
| Observabilidad | <peso> | <puntaje> | <puntaje> | <puntaje> | <…> |
| **Total ponderado** | **100 %** | **<total>** | **<total>** | **<total>** | |

> Los pesos y puntajes deben estar justificados. No inventes números para favorecer una opción.

## 8. Arquitectura recomendada

- **Estilo / combinación:** <…>.
- **Justificación:** <por qué satisface mejor la SPEC y sus atributos de calidad>.
- **Trade-offs aceptados:** <…>.
- **Qué se descartó y por qué:** <…>.
- **Estado de la recomendación:** Propuesta (pendiente de aprobación humana).

## 9. Diagrama conceptual

```mermaid
flowchart LR
  A[<Actor externo>] --> B[<Interfaz / canal>]
  B --> C[<Componente>]
  C --> D[<Componente>]
  D --> E[(<Persistencia>)]
  C --> F[<Sistema externo>]
```

<Explica qué comunica el diagrama: actores, sistemas externos, componentes, fronteras e integraciones. No es decorativo.>

## 10. Componentes y responsabilidades

| Componente | Responsabilidad | Frontera | Dependencias | Requisitos que atiende |
|---|---|---|---|---|
| <nombre> | <qué hace y qué no hace> | <límite> | <…> | <RF / RNF> |

## 11. Integraciones y flujos técnicos

### INT-001 — <nombre>

- **Origen / destino:** <…>.
- **Propósito:** <…>.
- **Datos intercambiados:** <…>.
- **Errores y reintentos:** <…>.
- **Seguridad:** <…>.

### Flujo técnico FT-001 — <nombre>

1. <paso>
2. <paso>
3. <resultado>

## 12. Architecture Decision Records (ADR)

| ID | Título | Estado | Archivo |
|---|---|---|---|
| ADR-001 | <título> | Propuesto | `DocumentosAgentes/ADR-001-<slug>.md` |

> Cada decisión relevante debe tener su ADR. No marques `Aceptado` sin aprobación humana.

## 13. Decisiones de diseño

| ID | Decisión | Problema que resuelve | Alternativas | Patrón / enfoque | Justificación |
|---|---|---|---|---|---|
| DD-001 | <…> | <…> | <…> | <…> | <…> |

> Las decisiones de diseño se separan de las arquitectónicas. No las presentes como arquitectura.

## 14. Patrones

| ID | Problema real | Patrón propuesto | Alternativas | Justificación | Riesgo |
|---|---|---|---|---|---|
| PAT-001 | <…> | <Strategy / Adapter / Repository / …> | <…> | <…> | <…> |

> Un patrón solo se justifica si existe un problema concreto que resolver.

## 15. Riesgos técnicos

| ID | Riesgo | Probabilidad | Impacto | Mitigación | Responsable |
|---|---|---|---|---|---|
| RISK-001 | <…> | Alta / Media / Baja | Alto / Medio / Bajo | <…> | <…> |

## 16. Supuestos

| ID | Supuesto | Evidencia | Cómo validarlo | Estado |
|---|---|---|---|---|
| SUP-001 | <…> | <…> | <…> | Pendiente / Validado |

## 17. Preguntas técnicas abiertas

| ID | Pregunta | Impacto | Estado | Responsable |
|---|---|---|---|---|
| OPEN-T-001 | <…> | Alto / Medio / Bajo | Pendiente / Resuelta | <…> |

> Si una pregunta de impacto alto queda pendiente, la arquitectura no puede aprobarse.

## 18. Trazabilidad

| Necesidad | REQ | SPEC | Driver | Decisión | Componente | Implementación futura | TEST futuro |
|---|---|---|---|---|---|---|---|
| <…> | <RF> | SPEC-<NNN> | DRV-001 | ADR-001 | <componente> | <…> | TEST-001 |

## 19. Historial de cambios

| Versión | Fecha | Cambio | Autor | Aprobado por |
|---|---|---|---|---|
| 0.1 | YYYY-MM-DD | Versión inicial | Architecture Agent | — |

---

## Anexo A — Glosario técnico

| Término | Definición |
|---|---|
| <…> | <…> |

## Anexo B — Preguntas de defensa técnica

<Respuestas breves a las preguntas de la sección 15 de `AGENT.md`, para que el equipo pueda defender el diseño.>

## Anexo C — Evidencia de alternativas descartadas

<Resumen de por qué se descartaron las alternativas no seleccionadas, con criterios y evidencia.>
