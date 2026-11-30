# Checklist de calidad — Specification Agent

Se aplica antes de entregar cualquier SPEC y antes de solicitar aprobación humana.

## 1. Completitud

- [ ] Están identificados todos los actores y roles relevantes.
- [ ] Cada actor tiene responsabilidades y permisos delimitados.
- [ ] Los requisitos funcionales cubren el alcance declarado.
- [ ] Los requisitos no funcionales relevantes están definidos o marcados como pendientes.
- [ ] Existen flujos principales, alternativos, excepciones y casos límite.
- [ ] Las dependencias, restricciones y elementos fuera de alcance están documentados.

## 2. Consistencia

- [ ] No hay reglas que se contradigan entre sí.
- [ ] Los estados y transiciones no permiten caminos imposibles.
- [ ] Los flujos respetan las reglas de negocio.
- [ ] Los criterios de aceptación no contradicen los requisitos.
- [ ] Los identificadores no están duplicados ni reutilizados.

## 3. No ambigüedad

- [ ] No se usan términos subjetivos sin métrica (“rápido”, “fácil”, “amigable”).
- [ ] Cada término del dominio está definido en el glosario o es de uso común.
- [ ] Las condiciones están expresadas de forma observable.
- [ ] Los vacíos están registrados como `OPEN-Q`, no rellenados por inferencia.

## 4. Verificabilidad

- [ ] Cada requisito funcional es observable y comprobable.
- [ ] Cada requisito no funcional tiene atributo, métrica y condición.
- [ ] Cada criterio de aceptación puede convertirse en una prueba.
- [ ] Los criterios usan Given-When-Then cuando aporta claridad.

## 5. Trazabilidad

- [ ] Cada requisito relevante proviene de una necesidad o documento.
- [ ] Cada requisito relevante tiene al menos un criterio de aceptación.
- [ ] Cada regla de negocio está vinculada a los requisitos que afecta.
- [ ] La tabla de trazabilidad permite recorrer necesidad → requisito → criterio → prueba.

## 6. No invención

- [ ] Los hechos confirmados están separados de las inferencias y propuestas.
- [ ] Ninguna inferencia se convirtió en regla sin validación humana.
- [ ] Los valores no definidos (plazos, impuestos, límites) aparecen como `OPEN-Q`.
- [ ] Los supuestos están en el Anexo A con su forma de validación.

## 7. Delimitación

- [ ] No se eligieron tecnologías ni arquitectura.
- [ ] No se diseñaron bases de datos, clases, endpoints ni componentes.
- [ ] No se escribió código de producción.
- [ ] No se transformó la SPEC en un backlog técnico definitivo.

## 8. Utilidad

- [ ] Un agente de arquitectura podría diseñar la solución sin reinterpretar el problema.
- [ ] Un agente de planificación podría dividir el trabajo a partir de la SPEC.
- [ ] Un agente de QA podría derivar pruebas de los criterios de aceptación.
- [ ] El humano puede aprobar o rechazar con la información disponible.

## 9. Control de versión

- [ ] La versión y el estado son correctos (`v0.x` borrador, `v1.0` aprobada).
- [ ] El historial de cambios está actualizado.
- [ ] No se sobrescribió una versión aprobada o congelada.
- [ ] Si hubo cambio, se registró el análisis de impacto.

## 10. Punto de control humano

- [ ] Las preguntas de impacto alto están resueltas o explícitamente aceptadas como pendientes.
- [ ] La SPEC se presenta para revisión, no como aprobada.
- [ ] Se indicó qué decisiones requieren aprobación humana.
