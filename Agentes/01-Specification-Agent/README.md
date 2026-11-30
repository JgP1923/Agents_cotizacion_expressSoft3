# 01 — Specification Agent

Agente de ingeniería de requisitos para el proyecto **Cotización Express**. Convierte necesidades de negocio en especificaciones funcionales verificables antes de diseñar arquitectura o escribir código.

## Qué hace

- Identifica actores, roles y responsabilidades.
- Extrae requisitos funcionales y no funcionales.
- Detecta ambigüedades, contradicciones y vacíos.
- Formula preguntas de aclaración priorizadas.
- Define reglas de negocio, flujos, escenarios y casos límite.
- Redacta criterios de aceptación verificables (Given-When-Then).
- Mantiene trazabilidad y versionado.
- Genera una SPEC lista para **aprobación humana**.

## Qué NO hace

- No diseña bases de datos ni arquitectura.
- No elige tecnologías.
- No crea endpoints, clases ni componentes.
- No escribe código de producción.
- No inventa reglas de negocio.
- No aprueba la SPEC por su cuenta.

## Estructura de la carpeta

```
01-Specification-Agent\
├── AGENT.md                     ← definición e instrucciones del agente
├── README.md                    ← este archivo
├── CHECKLIST-CALIDAD.md         ← criterios de evaluación de una SPEC
├── plantillas\
│   └── SPEC-TEMPLATE.md         ← plantilla obligatoria de 17 secciones
└── contexto\
    └── Cotizacion-Express.md    ← contexto inicial del producto
```

## Cómo se usa en OpenCode

El agente está registrado como subagente en `.opencode\agent\especificaciones.md`. Para invocarlo, pídelo por su descripción, por ejemplo:

> “Usa el Specification Agent para analizar el módulo de cotizaciones.”

El subagente leerá `AGENT.md` y aplicará el proceso completo.

Si acabas de crear el archivo y OpenCode no lo reconoce, reinicia la sesión o la aplicación para que recargue los agentes.

## Flujo de trabajo

1. Le entregas el contexto (necesidad, alcance, documentos).
2. El agente devuelve comprensión + actores + ambigüedades + preguntas (máx. 8).
3. Respondes las preguntas.
4. El agente construye escenarios, reglas y criterios.
5. Genera la SPEC en `DocumentosAgentes\SPEC-<NNN>-<slug>.md`.
6. Tú revisas y apruebas.
7. Solo entonces la SPEC se marca como `Aprobada` / `Congelada` y pasa a arquitectura.

## Entradas típicas

- Descripción del proyecto (`Documentos\Informacion del Proyecto 2.pdf`).
- Decisiones de negocio ya tomadas.
- Respuestas a las preguntas del agente.
- Glosario o documentos existentes.

## Salidas

En `DocumentosAgentes\`:

- `00-Indice-SPECs.md` — índice de especificaciones.
- `SPEC-<NNN>-<slug>.md` — una especificación por funcionalidad.
- Nuevas versiones (`v1.1`, `v1.2`, …) sin sobrescribir las aprobadas.

## Regla de oro

La SPEC no está terminada cuando “se ve bien”, sino cuando **no tiene ambigüedades críticas, es consistente, es verificable, es trazable y el humano la aprobó**.
