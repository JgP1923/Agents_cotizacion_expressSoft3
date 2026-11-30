# SPEC-<NNN> — <Nombre de la funcionalidad>

| Campo | Valor |
|---|---|
| ID | SPEC-<NNN> |
| Versión | 0.1 |
| Estado | Borrador |
| Fecha | YYYY-MM-DD |
| Autor | Specification Agent |
| Revisado por | — |
| Aprobado por | — |
| Módulo | <módulo del aplicativo> |
| Funcionalidad | <nombre corto> |

> Estados permitidos: `Borrador`, `En revisión`, `Aprobada`, `Congelada`, `Obsoleta`.
> No marques `Aprobada` ni `Congelada` sin confirmación humana explícita.

---

## 1. Objetivo

<Qué se busca con esta funcionalidad y para qué. Una o dos frases verificables.>

## 2. Contexto

<Situación actual, problema de negocio, antecedentes y por qué esta funcionalidad es necesaria.>

## 3. Alcance

<Qué incluye esta SPEC. Delimita la funcionalidad para que no se mezcle con otras.>

## 4. Actores

| Actor | Responsabilidad | Permisos de alto nivel |
|---|---|---|
| <actor> | <qué hace> | <qué puede y qué no puede> |

## 5. Requisitos funcionales

| ID | Requisito | Prioridad | Origen |
|---|---|---|---|
| RF-001 | El sistema debe <comportamiento observable>. | Alta / Media / Baja | <necesidad o documento> |

> Un requisito por fila. Sin términos ambiguos (“rápido”, “fácil”, “óptimo”).

## 6. Requisitos no funcionales

| ID | Atributo | Métrica y condición | Estado |
|---|---|---|---|
| RNF-001 | <rendimiento / seguridad / disponibilidad / usabilidad> | <valor medible o OPEN-Q> | Confirmado / Propuesto / Pendiente |

> Si el valor no está definido por el negocio, no lo inventes: referencia un `OPEN-Q`.

## 7. Reglas de negocio

| ID | Regla | Justificación | Estado |
|---|---|---|---|
| BR-001 | <regla del dominio, sin tecnología> | <por qué existe> | Confirmada / Propuesta |

## 8. Flujos principales

### FL-001 — <nombre del flujo>

1. <paso>
2. <paso>
3. <resultado observable>

### Estados y transiciones (si aplica)

| Estado actual | Evento | Actor | Condición | Estado siguiente |
|---|---|---|---|---|
| <estado> | <evento> | <actor> | <condición> | <estado> |

> Documenta estados terminales y transiciones prohibidas.

## 9. Flujos alternativos

### FA-001 — <nombre>

- **Condición:** <cuándo ocurre>
- **Comportamiento esperado:** <qué debe hacer el sistema>
- **Resultado:** <estado o mensaje observable>

> Incluye rechazos, cancelaciones, expiraciones y falta de permisos.

## 10. Casos límite

| ID | Situación | Comportamiento esperado | Decisión |
|---|---|---|---|
| CL-001 | <concurrencia, duplicados, límites, datos incompletos> | <qué debe pasar> | <confirmado o OPEN-Q> |

## 11. Criterios de aceptación

### AC-001 — <nombre>

```gherkin
Dado <precondición>
Y <precondición adicional>
Cuando <acción del actor>
Entonces <resultado observable>
Y <resultado adicional>
```

> Cada criterio debe poder convertirse en una prueba. No uses criterios subjetivos.

## 12. Dependencias

| ID | Dependencia | Tipo | Impacto si no está disponible |
|---|---|---|---|
| DEP-001 | <módulo, servicio, decisión o documento> | Interna / Externa | <impacto> |

## 13. Restricciones

| ID | Restricción | Tipo | Origen |
|---|---|---|---|
| RES-001 | <restricción legal, operativa, tecnológica o de negocio> | <tipo> | <fuente> |

## 14. Fuera de alcance

| ID | Elemento excluido | Motivo | Etapa o SPEC donde se tratará |
|---|---|---|---|
| OOS-001 | <elemento> | <motivo> | <etapa / SPEC> |

## 15. Preguntas abiertas

| ID | Pregunta | Impacto | Estado | Responsable |
|---|---|---|---|---|
| OPEN-Q-001 | <pregunta concreta> | Alto / Medio / Bajo | Pendiente / Resuelta | <rol o persona> |

> Si una pregunta de impacto alto sigue pendiente, la SPEC no puede aprobarse.

## 16. Trazabilidad

| Necesidad | Requisito | SPEC | Regla / Criterio | Prueba futura |
|---|---|---|---|---|
| <necesidad> | RF-001 | SPEC-<NNN> | BR-001 / AC-001 | TEST-001 |

## 17. Historial de cambios

| Versión | Fecha | Cambio | Autor | Aprobado por |
|---|---|---|---|---|
| 0.1 | YYYY-MM-DD | Versión inicial | Specification Agent | — |

---

## Anexo A — Supuestos e inferencias

| ID | Supuesto o inferencia | Evidencia | Cómo validarlo | Estado |
|---|---|---|---|---|
| SUP-001 | <supuesto> | <fuente o razonamiento> | <pregunta o documento> | Pendiente / Validado |

## Anexo B — Glosario

| Término | Definición acordada |
|---|---|
| <término> | <definición> |

## Anexo C — Notas de revisión

<Observaciones de la revisión humana, decisiones tomadas y fecha.>
