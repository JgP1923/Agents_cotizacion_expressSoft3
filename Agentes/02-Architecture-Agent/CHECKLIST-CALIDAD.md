# Checklist de calidad — Architecture Agent

Se aplica antes de entregar el Architecture Package y antes de solicitar aprobación humana.

## 1. Entrada y alcance

- [ ] La SPEC de entrada está `Aprobada` o `Congelada`.
- [ ] El alcance del paquete está delimitado (sistema, módulo o incremento).
- [ ] Los requisitos, restricciones y criterios de aceptación relevantes fueron leídos.
- [ ] No se redefinió el problema de negocio.
- [ ] No se inventaron requisitos ni reglas.

## 2. Architecture Drivers

- [ ] Los drivers principales están identificados.
- [ ] Cada driver está vinculado a un requisito, restricción o atributo de calidad.
- [ ] Se distinguen drivers de restricciones.
- [ ] Los drivers tienen prioridad justificada.
- [ ] Los atributos de calidad tienen métricas verificables.

## 3. Alternativas

- [ ] Se consideraron al menos tres alternativas.
- [ ] Existe una línea base simple para evitar sobreingeniería.
- [ ] Las alternativas están descritas con ventajas, desventajas y riesgos.
- [ ] No se descartó ninguna alternativa sin justificación.
- [ ] No se impuso microservicios, hexagonal u otro estilo por moda.

## 4. Comparación y decisión

- [ ] La matriz usa criterios derivados de los drivers.
- [ ] Los pesos están justificados y suman de forma coherente.
- [ ] La escala de puntaje está definida.
- [ ] Cada puntaje tiene evidencia o razonamiento.
- [ ] No se inventaron números para favorecer una opción.
- [ ] La recomendación explica por qué es la más adecuada para el contexto.
- [ ] Los trade-offs aceptados están explícitos.
- [ ] La recomendación está marcada como `Propuesta`, no como decisión humana.

## 5. ADR

- [ ] Cada decisión relevante tiene un ADR.
- [ ] Cada ADR contiene contexto, problema, alternativas, decisión, justificación y consecuencias.
- [ ] Los ADR tienen estado correcto (`Propuesto` hasta aprobación).
- [ ] Los ADR tienen trazabilidad a requisitos, drivers y componentes.
- [ ] Las consecuencias negativas no se ocultaron.

## 6. Estructura arquitectónica

- [ ] Están definidos actores externos, sistemas externos e interfaces.
- [ ] Están definidos componentes, módulos o servicios con responsabilidades claras.
- [ ] Las fronteras y dependencias son coherentes.
- [ ] La persistencia y las integraciones están descritas cuando aplican.
- [ ] Los flujos técnicos principales están documentados.
- [ ] El diagrama comunica estructura y responsabilidades; no es decorativo.
- [ ] No hay dependencias circulares ni responsabilidades duplicadas sin justificar.

## 7. Arquitectura, diseño y patrones

- [ ] Se separaron las decisiones arquitectónicas de las de diseño.
- [ ] Cada patrón responde a un problema real.
- [ ] Se explicó por qué el patrón es pertinente y qué alternativas existían.
- [ ] No se presentó un patrón como decisión de arquitectura.
- [ ] No se convirtió la arquitectura en código de producción.

## 8. Riesgos, supuestos y preguntas

- [ ] Los riesgos técnicos tienen probabilidad, impacto y mitigación.
- [ ] Los supuestos tienen evidencia y forma de validación.
- [ ] Las preguntas técnicas abiertas tienen impacto y responsable.
- [ ] Las incertidumbres no se ocultaron.
- [ ] Las preguntas de impacto alto están resueltas o bloquean la aprobación.

## 9. Trazabilidad

- [ ] Cada decisión se puede recorrer desde la necesidad y la SPEC.
- [ ] Cada componente está vinculado a los requisitos que atiende.
- [ ] La tabla de trazabilidad incluye implementación y pruebas futuras.
- [ ] Se puede explicar por qué existe cada decisión.

## 10. Uso responsable de IA

- [ ] Las recomendaciones de IA están identificadas como propuestas.
- [ ] El equipo puede defender la arquitectura sin depender de la IA.
- [ ] Se documentó qué alternativas se rechazaron y por qué.
- [ ] La aprobación sigue siendo humana.
- [ ] No se presentó una salida de IA como decisión del equipo.

## 11. Defensa técnica

- [ ] ¿Qué requisito condicionó más la arquitectura?
- [ ] ¿Cuáles fueron los principales drivers?
- [ ] ¿Qué alternativas se consideraron y por qué se descartaron?
- [ ] ¿Qué atributo de calidad tuvo mayor peso?
- [ ] ¿Qué trade-off se aceptó?
- [ ] ¿Qué decisión documenta cada ADR?
- [ ] ¿Por qué esta arquitectura y no microservicios?
- [ ] ¿Por qué se utilizó o descartó arquitectura hexagonal?
- [ ] ¿Qué problema concreto justificó cada patrón?
- [ ] ¿Qué recomendación de IA se rechazó y por qué?
- [ ] ¿Qué cambiaría si aumentara significativamente la carga?
- [ ] ¿Dónde están los principales riesgos técnicos?
