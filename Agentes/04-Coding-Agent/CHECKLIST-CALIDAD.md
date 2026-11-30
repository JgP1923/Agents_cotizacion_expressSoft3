# Checklist de calidad — Coding Agent

Se aplica **antes de marcar una historia como `Implementada (pendiente de aceptación)`** y antes de solicitar la aceptación humana.

## 1. Entrada y alcance

- [ ] La SPEC-001 está `Aprobada` o `Congelada`.
- [ ] ARQ-001 está `Aprobado` o `Congelado`.
- [ ] Los ADR aplicables están `Aceptado`.
- [ ] PLAN-001 está `Aprobado`.
- [ ] Se trabajó **una sola historia**.
- [ ] La historia proviene de un requisito de la SPEC.
- [ ] No se implementaron historias fuera del plan (US-14, US-17, US-18, US-19, US-20).
- [ ] No se modificó ninguna línea base aprobada.

## 2. Definition of Ready

- [ ] La historia tiene criterios de aceptación verificables.
- [ ] Las dependencias están resueltas o planificadas.
- [ ] La historia cabe en el incremento.
- [ ] Se puede demostrar en el entorno de prueba.
- [ ] No depende de una decisión abierta de impacto alto sin supuesto aplicable.
- [ ] Si hay un bloqueo, está registrado y la historia está `Bloqueada`.

## 3. Arquitectura y capas

- [ ] La interfaz solo traduce y presenta; no contiene reglas ni cálculos.
- [ ] La aplicación orquesta; no calcula importes.
- [ ] El dominio no importa FastAPI, SQLAlchemy, aiogram ni infraestructura.
- [ ] La infraestructura implementa puertos; no al revés.
- [ ] No hay acceso directo a tablas de otro módulo.
- [ ] Los puertos/adaptadores se usan solo en Telegram, PDF, volumen, reloj y outbox.
- [ ] Las dependencias apuntan hacia el dominio.
- [ ] Se respetó el monolito modular; no se introdujeron microservicios ni brokers externos.
- [ ] El worker, si aplica, usa el mismo código y la misma base.

## 4. Dominio y reglas de negocio

- [ ] El dinero usa `Decimal`, nunca `float`.
- [ ] Hay una sola implementación del cálculo.
- [ ] Se usan 4 decimales intermedios y Half-Even a 2 decimales.
- [ ] El backend recalcula; no acepta totales del cliente.
- [ ] Los impuestos se calculan sobre la base neta.
- [ ] El tope de descuento se aplica correctamente.
- [ ] Un descuento igual al tope se acepta sin aprobación.
- [ ] Un descuento sobre el tope no se autoaprueba.
- [ ] El número oficial solo se asigna al enviar.
- [ ] El borrador usa `DRAFT-XXXX` y no consume número.
- [ ] Las versiones conservan el número base y no consumen consecutivo.
- [ ] La cotización enviada es inmutable.
- [ ] La cancelación es lógica y la restauración respeta los 30 días.
- [ ] Los límites de líneas, textos, cantidades y precios se validan.
- [ ] La visibilidad por rol y negocio se respeta.

## 5. Persistencia y transacciones

- [ ] Toda tabla de negocio tiene `negocio_id`.
- [ ] Toda consulta filtra por `negocio_id`.
- [ ] RLS está activa y probada donde aplica.
- [ ] Hay migración para cada cambio de esquema.
- [ ] La migración se validó contra PostgreSQL.
- [ ] No se usa SQLite para RLS, concurrencia, secuencias o `SKIP LOCKED`.
- [ ] La unidad de trabajo abarca cambio de negocio, auditoría y outbox.
- [ ] El snapshot se guarda en `JSONB` con versión y hash.
- [ ] El PDF no se guarda en la base; se guarda clave, hash y metadatos.
- [ ] Los datos semilla son solo para desarrollo, prueba o demo.

## 6. Seguridad y aislamiento

- [ ] Cada operación valida usuario, rol, negocio y permiso en el backend.
- [ ] No se confía en datos de rol, negocio o importes enviados por el cliente.
- [ ] Un usuario de otro negocio no puede leer ni operar.
- [ ] Un vendedor no puede operar sobre cotizaciones de otro vendedor.
- [ ] El administrador ve todas las del negocio, no las de otros negocios.
- [ ] El `callback_data` es corto y opaco.
- [ ] El webhook verifica su secreto en producción.
- [ ] No hay secretos ni tokens en el código.
- [ ] No se leen ni imprimen `.env` reales.
- [ ] Los logs no contienen PII ni secretos.
- [ ] El acceso a PDF se autoriza en el backend.

## 7. Concurrencia e idempotencia

- [ ] El guardado usa versión optimista (`row_version`).
- [ ] Dos guardados simultáneos: uno se acepta y el otro recibe conflicto.
- [ ] No se aplica "la última escritura gana".
- [ ] El envío es idempotente: repetirlo no duplica ni consume otro número.
- [ ] Las notificaciones y eventos del outbox son idempotentes.
- [ ] La numeración concurrente no produce duplicados.
- [ ] Las pruebas de concurrencia usan transacciones reales, no mocks.

## 8. Documento y PDF

- [ ] El PDF se genera desde el estado guardado o desde el snapshot.
- [ ] La generación no cambia el estado ni consume número en una vista previa.
- [ ] El PDF se escribe en staging y se promueve tras el commit.
- [ ] La clave es determinista e incluye negocio, cotización, versión y tipo.
- [ ] Se calcula y registra el hash.
- [ ] Un fallo de render no deja estado parcial ni número consumido.
- [ ] Los PDF huérfanos se limpian.
- [ ] La plantilla está versionada y referenciada en el snapshot.

## 9. Pruebas y trazabilidad

- [ ] Cada AC tiene al menos una prueba o verificación reproducible.
- [ ] Las pruebas están nombradas con el AC o TEST.
- [ ] Se cubren casos de error y borde, no solo el camino feliz.
- [ ] Las pruebas de integración usan PostgreSQL.
- [ ] Las pruebas de concurrencia son reales.
- [ ] No hay pruebas silenciadas, omitidas ni debilitadas.
- [ ] Pasa `pytest`.
- [ ] Pasa el lint (`ruff check`).
- [ ] Pasa la verificación de tipos (`mypy`), si está configurada.
- [ ] La trazabilidad `REQ → Historia → AC → TEST → Código` está actualizada.
- [ ] La evidencia permite reproducir la verificación.

## 10. Calidad de código

- [ ] El código es legible, pequeño y con nombres claros.
- [ ] No hay código especulativo ni carpetas vacías.
- [ ] No hay `TODO` críticos.
- [ ] No hay mocks permanentes en producción.
- [ ] Los errores son tipados y se traducen a mensajes claros.
- [ ] No se capturan excepciones sin manejarlas.
- [ ] No se duplican reglas de negocio.
- [ ] La configuración va por variables de entorno.
- [ ] `Aplicativo\README.md` está actualizado.
- [ ] El sistema arranca y se puede demostrar.

## 11. Evidencia y cierre

- [ ] La bitácora está actualizada.
- [ ] La historia está en `Implementada (pendiente de aceptación)`.
- [ ] Se registraron comandos y resultados.
- [ ] Se registraron archivos creados o modificados.
- [ ] Se registraron desviaciones, riesgos y bloqueos.
- [ ] Se indicó qué falta para la aceptación humana.
- [ ] No se marcó `Aceptada` sin confirmación humana.
- [ ] No se avanzó a la siguiente historia.

## 12. Uso responsable de IA

- [ ] El agente no aprobó la historia por su cuenta.
- [ ] El agente no inventó requisitos ni AC.
- [ ] El agente no cambió la arquitectura.
- [ ] El agente declaró lo que no sabe y lo que falta.
- [ ] El equipo puede defender la implementación sin depender de la IA.
- [ ] La aprobación sigue siendo humana.

## 13. Revisión final

- [ ] ¿La historia deja un resultado observable para el usuario?
- [ ] ¿Se puede demostrar en el entorno de prueba?
- [ ] ¿Se respetó el aislamiento entre negocios?
- [ ] ¿Se respetó la atomicidad del envío?
- [ ] ¿Se respetó la inmutabilidad de la cotización enviada?
- [ ] ¿Se respetó la auditoría?
- [ ] ¿Quedó claro qué no se implementó?
- [ ] ¿El siguiente paso es `/hu-cerrar`, `/hu-revisar` o `/hu-bloqueo`?
