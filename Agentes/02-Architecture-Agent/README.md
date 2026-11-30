# 02 — Architecture Agent

Agente de arquitectura para el proyecto **Cotización Express**, dentro del proceso **Spec-Driven Development (SDD)**. Recibe una SPEC aprobada o congelada y produce una propuesta de arquitectura técnica justificable, documentada y trazable.

## Qué hace

- Identifica los **Architecture Drivers** y los atributos de calidad.
- Distingue drivers de restricciones.
- Propone al menos tres alternativas arquitectónicas.
- Las compara con una matriz de criterios y pesos justificados.
- Recomienda una arquitectura adecuada al contexto.
- Documenta cada decisión en un **ADR**.
- Define componentes, responsabilidades, fronteras e integraciones.
- Separa arquitectura, diseño y patrones.
- Identifica riesgos, supuestos y preguntas técnicas abiertas.
- Prepara el **Architecture Package** para el Planning Agent.

## Qué NO hace

- No redefine el problema de negocio.
- No inventa requisitos ni modifica reglas sin aprobación.
- No elige tecnología por moda o preferencia.
- No impone microservicios, hexagonal u otra arquitectura sin justificación.
- No convierte la arquitectura en código.
- No oculta incertidumbres.
- No presenta una recomendación de IA como decisión humana.
- No aprueba ADRs por su cuenta.

## Estructura de la carpeta

```
02-Architecture-Agent\
├── AGENT.md                              ← definición, proceso y límites
├── README.md                             ← este archivo
├── CHECKLIST-CALIDAD.md                  ← evaluación del paquete y de los ADR
├── plantillas\
│   ├── ARCHITECTURE-PACKAGE-TEMPLATE.md   ← paquete de arquitectura (19 secciones)
│   └── ADR-TEMPLATE.md                   ← plantilla de decisión arquitectónica
└── contexto\
    └── Cotizacion-Express.md             ← contexto técnico inicial del producto
```

## Cómo se usa en OpenCode

El agente está registrado como subagente en `.opencode\agent\arquitectura.md`. Para invocarlo:

> “Usa el Architecture Agent para diseñar la arquitectura de Cotización Express a partir de la SPEC-001.”

Si OpenCode no lo reconoce de inmediato, reinicia la sesión o la aplicación para que recargue los agentes.

## Flujo de trabajo

1. Verifica que la SPEC esté `Aprobada` o `Congelada`.
2. Lee la SPEC, las restricciones y el contexto técnico.
3. Presenta drivers, restricciones, atributos de calidad y preguntas críticas.
4. Propone alternativas y matriz de comparación.
5. Recomienda una arquitectura y redacta los ADR.
6. Escribe el Architecture Package en `DocumentosAgentes\`.
7. El equipo humano revisa, ajusta y aprueba.
8. Solo entonces el paquete pasa a `Aprobado` / `Congelado` y va al Planning Agent.

## Entradas típicas

- `DocumentosAgentes\SPEC-001-constructor-cotizaciones.md` (v1.0 Aprobada).
- Restricciones del proyecto (Telegram, backend, multinegocio, privacidad).
- Contexto técnico disponible y convenciones del equipo.
- Decisiones ya aprobadas.

## Salidas

En `DocumentosAgentes\`:

- `00-Indice-Arquitectura.md` — índice de paquetes y ADR.
- `ARQ-<NNN>-<slug>.md` — Architecture Package.
- `ADR-<NNN>-<slug>.md` — decisiones arquitectónicas individuales.

## Regla de oro

La arquitectura no debe ser la más moderna ni la más compleja, sino **la más adecuada para satisfacer la SPEC, sus atributos de calidad y sus restricciones**, con evidencia suficiente para que el equipo pueda explicar y defender cada decisión.
