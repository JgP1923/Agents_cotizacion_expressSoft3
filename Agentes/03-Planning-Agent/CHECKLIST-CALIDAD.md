# Checklist de calidad — Planning Agent

Se aplica antes de entregar el plan y antes de solicitar aprobación humana.

## 1. Entrada y alcance

- [ ] La SPEC de entrada está `Aprobada` o `Congelada`.
- [ ] La arquitectura de entrada está `Aprobada` o `Congelada`.
- [ ] El alcance del incremento está delimitado.
- [ ] No se redefinió el problema de negocio.
- [ ] No se inventaron requisitos ni criterios de aceptación.
- [ ] No se modificó la arquitectura.

## 2. Objetivo y valor

- [ ] El objetivo de producto se entiende en una frase.
- [ ] Hay 2–4 métricas de valor verificables.
- [ ] Las personas son las de la SPEC.
- [ ] Cada persona tiene un job-to-be-done claro.
- [ ] Cada épica declara el valor que entrega.

## 3. Historias

- [ ] Cada historia proviene de un requisito de la SPEC.
- [ ] Cada historia es vertical y demostrable.
- [ ] Cada historia cumple INVEST.
- [ ] Ninguna historia supera los 5 criterios de aceptación principales.
- [ ] Las historias técnicas están marcadas como habilitador y justificadas.
- [ ] No hay historias duplicadas ni solapadas.

## 4. Priorización

- [ ] El método está explícito (WSJF + MoSCoW).
- [ ] La escala y el significado de cada puntaje están definidos.
- [ ] Cada puntaje tiene evidencia o razonamiento.
- [ ] La seguridad, el aislamiento y la integridad son Must.
- [ ] El orden final se explica y se defiende.
- [ ] No se priorizó por facilidad ni preferencia tecnológica.

## 5. MVP

- [ ] El MVP tiene como máximo 10 historias Must.
- [ ] Si hay historias Should incluidas en el alcance, están marcadas como recortables y tienen criterios propios.
- [ ] Existe un walking skeleton end-to-end.
- [ ] Cada historia Must es necesaria para el recorrido.
- [ ] Cada historia Must se puede demostrar en la demo.
- [ ] Está escrito qué NO se construye en este incremento.
- [ ] Lo diferido tiene razón y condición para retomarse.
- [ ] El MVP entrega valor real, no solo piezas técnicas.

## 6. Criterios de aceptación

- [ ] Cada historia Must tiene criterios Given/When/Then.
- [ ] Los criterios están vinculados a AC o BR de la SPEC.
- [ ] Se cubren casos de error y borde relevantes.
- [ ] Los criterios son verificables, no ambiguos.
- [ ] No se inventaron criterios que la SPEC no respalde.

## 7. Secuencia y dependencias

- [ ] Los incrementos tienen objetivo de valor.
- [ ] Las dependencias están explícitas.
- [ ] El camino crítico está identificado.
- [ ] El orden respeta las dependencias.
- [ ] Cada incremento deja el sistema en un estado demostrable.

## 8. Estimación

- [ ] La estimación es relativa (puntos), no horas comprometidas.
- [ ] Se declara la capacidad supuesta del equipo.
- [ ] Se declara el rango de incertidumbre.
- [ ] Las historias grandes están divididas.
- [ ] No se presentan estimaciones como compromisos.

## 9. Calidad y riesgos

- [ ] Definition of Ready está definida.
- [ ] Definition of Done está definida.
- [ ] Los riesgos tienen probabilidad, impacto y mitigación.
- [ ] Los supuestos tienen evidencia y validación.
- [ ] Las preguntas abiertas tienen impacto y responsable.
- [ ] Las incertidumbres no se ocultaron.

## 10. Trazabilidad

- [ ] Cada historia se puede recorrer desde la necesidad y la SPEC.
- [ ] Cada historia tiene AC y TEST futuro.
- [ ] La tabla de trazabilidad está completa.
- [ ] Se puede explicar por qué existe cada historia.

## 11. Uso responsable de IA

- [ ] El plan está marcado como propuesta hasta aprobación humana.
- [ ] El equipo puede defender el plan sin depender de la IA.
- [ ] Se documentó qué se recortó y por qué.
- [ ] La aprobación sigue siendo humana.

## 12. Defensa del plan

- [ ] ¿Cuál es el MVP y por qué ese?
- [ ] ¿Qué valor entrega?
- [ ] ¿Qué quedó fuera y por qué?
- [ ] ¿Cómo se priorizó?
- [ ] ¿Cuál es la historia más importante?
- [ ] ¿Cuál es el camino crítico?
- [ ] ¿Qué riesgo se aceptó al recortar?
- [ ] ¿Qué historia se puede eliminar sin romper el MVP?
- [ ] ¿Cómo se verifica que el MVP funciona?
- [ ] ¿Qué se haría en el Incremento 2?
