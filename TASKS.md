# TASKS.md — Asistente virtual SIVPRO

> **Etapa SDD:** 5. Implementación (tareas).
> **Propósito:** dividir el plan en tareas pequeñas, ordenadas y verificables.

| Campo        | Valor                          |
| ------------ | ------------------------------ |
| Proyecto     | Asistente virtual SIVPRO       |
| Versión      | 1.2                            |
| Responsables | Bryan Franco y Andres Mauricio |
| Fecha        | 25/11/2026                     |
| Estado       | En revisión                    |

## 1. Objetivo

Organizar las tareas necesarias para desarrollar, integrar, verificar y documentar el Asistente virtual SIVPRO, siguiendo PLAN.md 1.2 y los requisitos de PROJECT_SPEC.md 1.2, y respetando CONSTITUTION.md 1.2.

Cada tarea indica su objetivo, requisitos relacionados, archivos involucrados, dependencias, actividades, resultado esperado, criterio de finalización, evidencia, responsable y estado. Las rutas de archivos se refieren a los repositorios `descarga_zip` (frontend) y `sivpro-backend` (backend).

## 2. Reglas de ejecución

1. Leer CONSTITUTION.md, PROJECT_SPEC.md y PLAN.md.
2. Respetar el orden y las dependencias de las tareas.
3. Ejecutar una tarea verificable a la vez.
4. No desarrollar funcionalidades fuera del alcance.
5. Analizar el código existente antes de modificarlo.
6. Reutilizar componentes y servicios.
7. No instalar dependencias sin justificación.
8. Solicitar autorización ante decisiones pendientes.
9. Documentar los archivos creados o modificados.
10. Relacionar los cambios con los requisitos.
11. Ejecutar las pruebas correspondientes.
12. No declarar tareas completadas sin evidencia.
13. Informar errores, riesgos y bloqueos.
14. No modificar funcionalidades ajenas al chatbot.
15. No utilizar datos ficticios como información real.
16. Respetar las convenciones de ramas y commits.
17. No integrar cambios sin revisión.
18. Actualizar el estado de las tareas.
19. Mantener la coherencia entre documentos.
20. No comenzar la implementación sin aprobación.

## 3. Estados de las tareas

| Estado      | Descripción                   |
| ----------- | ----------------------------- |
| Pendiente   | Tarea no iniciada             |
| En progreso | Tarea en desarrollo           |
| En revisión | Pendiente de verificación     |
| Bloqueada   | Existe un impedimento         |
| Completada  | Resultado esperado verificado |

Todas las tareas se encuentran inicialmente pendientes.

## 4. Convención de identificadores

| Prefijo | Fase                      |
| ------- | ------------------------- |
| T-01    | Análisis y preparación    |
| T-02    | Seguridad y backend       |
| T-03    | Integración con Anthropic |
| T-04    | Consultas administrativas |
| T-05    | Interfaz del chatbot      |
| T-06    | Pruebas y validación      |
| T-07    | Documentación y entrega   |

## 5. Fase 1 — Análisis y preparación

### T-01-01 — Revisar los documentos SDD

- **Objetivo:** verificar la coherencia entre los documentos.
- **Requisitos relacionados:** todos los requisitos.
- **Archivos involucrados:** docs/asistente-virtual/*.md
- **Dependencias:** ninguna.
- **Actividades:**
  - [ ] Leer CONSTITUTION, PROJECT_SPEC, PLAN y TASKS.
  - [ ] Anotar contradicciones o vacíos.
  - [ ] Confirmar que cada RF tiene criterio y caso de prueba.
- **Resultado esperado:** requisitos y restricciones identificados.
- **Criterio de finalización:** Lista de hallazgos revisada por ambos responsables y sin contradicciones abiertas.
- **Evidencia:** Documento de hallazgos o comentario en el Pull Request de documentación.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-01-02 — Analizar el frontend

- **Objetivo:** identificar arquitectura, componentes y dependencias.
- **Requisitos relacionados:** RNF-04, RNF-05.
- **Archivos involucrados:** descarga_zip/src/App.tsx, src/features/, src/shared/
- **Dependencias:** T-01-01.
- **Actividades:**
  - [ ] Identificar el layout administrativo y dónde montar el chatbot.
  - [ ] Revisar componentes de shadcn/ui disponibles.
  - [ ] Revisar src/shared/services/api.ts y el cierre de sesión.
- **Resultado esperado:** estructura y layout administrativo documentados.
- **Criterio de finalización:** Se sabe en qué archivo se integrará el chatbot y qué componentes y servicios se reutilizarán.
- **Evidencia:** Nota técnica con rutas de archivos.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-01-03 — Analizar el backend

- **Objetivo:** identificar rutas, controladores, servicios y validadores.
- **Requisitos relacionados:** RNF-04, RNF-05.
- **Archivos involucrados:** sivpro-backend/src/app.js, routes/, controllers/, services/, validators/
- **Dependencias:** T-01-01.
- **Actividades:**
  - [ ] Revisar cómo se montan las rutas en app.js.
  - [ ] Revisar el patrón ruta → controlador → servicio → validador.
  - [ ] Revisar AppError y el manejador de errores.
- **Resultado esperado:** arquitectura del backend documentada.
- **Criterio de finalización:** Patrón del backend documentado con un ejemplo existente (por ejemplo, ventas).
- **Evidencia:** Nota técnica con rutas de archivos.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-01-04 — Analizar la autenticación

- **Objetivo:** identificar sesiones, roles y permisos.
- **Requisitos relacionados:** RF-01, RF-24, RNF-02.
- **Archivos involucrados:** src/middlewares/auth.js, permisos.js, permisosMultiples.js; App.tsx (inactividad)
- **Dependencias:** T-01-02, T-01-03.
- **Actividades:**
  - [ ] Revisar verificarToken y requierePermiso.
  - [ ] Definir el módulo, nombre y privilegio que habilitarán el chatbot.
  - [ ] Verificar el cierre por 15 minutos de inactividad.
- **Resultado esperado:** autenticación y cierre automático de sesión verificados.
- **Criterio de finalización:** Permiso del chatbot definido y mecanismo de sesión documentado.
- **Evidencia:** Nota técnica y captura de la tabla de permisos.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-01-05 — Analizar PostgreSQL

- **Objetivo:** identificar tablas, atributos, relaciones y conexiones.
- **Requisitos relacionados:** RF-04 a RF-16, RNF-01, RNF-06.
- **Archivos involucrados:** sivpro-backend/src/config/db.js, migrations/, services/*.service.js
- **Dependencias:** T-01-03.
- **Actividades:**
  - [ ] Listar tablas, columnas y estados usados por cada módulo.
  - [ ] Confirmar las definiciones de inventario, pedidos y devoluciones.
  - [ ] Confirmar la configuración del pool (5 conexiones).
- **Resultado esperado:** estructura de datos y pool documentados.
- **Criterio de finalización:** Matriz de tablas por módulo confirmada contra la base de datos.
- **Evidencia:** Matriz de tablas y consultas de verificación ejecutadas.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-01-06 — Identificar servicios reutilizables

- **Objetivo:** identificar servicios y reglas de negocio existentes.
- **Requisitos relacionados:** RF-04 a RF-16, RNF-04.
- **Archivos involucrados:** sivpro-backend/src/services/
- **Dependencias:** T-01-03, T-01-05.
- **Actividades:**
  - [ ] Identificar funciones de lectura reutilizables por módulo.
  - [ ] Identificar reglas de negocio de los cálculos (estados, anulaciones).
  - [ ] Marcar datos confidenciales que no se deben exponer.
- **Resultado esperado:** matriz de servicios, permisos y cálculos.
- **Criterio de finalización:** Cada operación del catálogo tiene un servicio o consulta asociada.
- **Evidencia:** Matriz de servicios, permisos y cálculos.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-01-07 — Verificar el modelo de Anthropic

- **Objetivo:** comprobar la disponibilidad de Claude Sonnet 5.5.
- **Requisitos relacionados:** RF-03, RF-17, RNF-05.
- **Archivos involucrados:** Documentación de Anthropic
- **Dependencias:** T-01-01.
- **Actividades:**
  - [ ] Verificar que claude-sonnet-5-5 esté disponible para la cuenta.
  - [ ] Ejecutar una solicitud mínima de prueba sin datos reales.
- **Resultado esperado:** modelo e identificador verificados o sustitución aprobada.
- **Criterio de finalización:** Modelo e identificador confirmados o sustituto aprobado.
- **Evidencia:** Resultado de la solicitud de prueba (sin la clave).
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-01-08 — Evaluar privacidad y costos

- **Objetivo:** verificar condiciones, retención y costos de Anthropic.
- **Requisitos relacionados:** RNF-01, RNF-02, RNF-08.
- **Archivos involucrados:** Condiciones de uso y precios de Anthropic
- **Dependencias:** T-01-07.
- **Actividades:**
  - [ ] Revisar privacidad y retención de datos.
  - [ ] Estimar el costo por consulta y mensual.
  - [ ] Aprobar un presupuesto.
- **Resultado esperado:** condiciones verificadas y presupuesto aprobado.
- **Criterio de finalización:** Condiciones revisadas y presupuesto aprobado por ambos responsables.
- **Evidencia:** Resumen de condiciones y presupuesto aprobado.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-01-09 — Evaluar dependencias

- **Objetivo:** determinar si se utilizará fetch o el SDK oficial.
- **Requisitos relacionados:** RF-03, RF-17, RNF-04.
- **Archivos involucrados:** sivpro-backend/package.json
- **Dependencias:** T-01-03, T-01-07.
- **Actividades:**
  - [ ] Comparar fetch nativo con @anthropic-ai/sdk.
  - [ ] Revisar la licencia y compatibilidad del SDK.
  - [ ] Registrar la decisión en PLAN.md.
- **Resultado esperado:** mecanismo de integración aprobado.
- **Criterio de finalización:** Mecanismo de integración aprobado y registrado.
- **Evidencia:** Decisión registrada en PLAN.md sección 16.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-01-10 — Verificar herramientas de pruebas

- **Objetivo:** comprobar Playwright, node --test y typecheck.
- **Requisitos relacionados:** RNF-04, RNF-05, RNF-06.
- **Archivos involucrados:** package.json de ambos repositorios; sivpro-backend/tests/
- **Dependencias:** T-01-02, T-01-03.
- **Actividades:**
  - [ ] Ejecutar npm run typecheck en ambos repositorios.
  - [ ] Ejecutar una prueba existente con node --test.
  - [ ] Verificar que Playwright esté instalado.
- **Resultado esperado:** herramientas y comandos documentados.
- **Criterio de finalización:** Los tres comandos se ejecutan sin errores en el equipo de desarrollo.
- **Evidencia:** Salida de consola de los comandos.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-01-11 — Verificar infraestructura y documentación

- **Objetivo:** identificar alojamiento, instancias y ubicación de documentos.
- **Requisitos relacionados:** RNF-01, RNF-04, RNF-07, RNF-08.
- **Archivos involucrados:** Configuración de alojamiento
- **Dependencias:** T-01-02, T-01-03.
- **Actividades:**
  - [ ] Identificar dónde se despliegan frontend y backend.
  - [ ] Confirmar el número de instancias del backend.
  - [ ] Definir el repositorio de la carpeta docs/ y la retención de logs.
- **Resultado esperado:** infraestructura y repositorio documental definidos.
- **Criterio de finalización:** Infraestructura y ubicación de la documentación definidas.
- **Evidencia:** Nota técnica aprobada.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-01-12 — Aprobar decisiones pendientes

- **Objetivo:** resolver las decisiones técnicas y funcionales.
- **Requisitos relacionados:** todos los requisitos.
- **Archivos involucrados:** PLAN.md, PROJECT_SPEC.md
- **Dependencias:** T-01-04 a T-01-11.
- **Actividades:**
  - [ ] Revisar las decisiones pendientes del PLAN.
  - [ ] Aprobar o ajustar cada una.
  - [ ] Actualizar los documentos y su registro de cambios.
- **Resultado esperado:** arquitectura, dependencias y alcance aprobados.
- **Criterio de finalización:** No quedan decisiones pendientes que bloqueen la Fase 2.
- **Evidencia:** Registro de cambios actualizado en los documentos.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

## 6. Fase 2 — Seguridad y estructura del backend

### T-02-01 — Organizar componentes

- **Objetivo:** establecer la estructura modular.
- **Requisitos relacionados:** RNF-04, RNF-05.
- **Archivos involucrados:** sivpro-backend/src/{routes,controllers,services,validators}/chatbot*
- **Dependencias:** T-01-12.
- **Actividades:**
  - [ ] Crear los archivos vacíos del chatbot según el PLAN.
  - [ ] Verificar nombres según CONSTITUTION.md.
- **Resultado esperado:** componentes organizados según las convenciones.
- **Criterio de finalización:** Archivos creados sin modificar módulos existentes y npm run typecheck sin errores.
- **Evidencia:** Lista de archivos y salida de typecheck.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-02-02 — Definir el contrato de comunicación

- **Objetivo:** establecer rutas, entradas y salidas.
- **Requisitos relacionados:** RF-02, RF-17, RF-23.
- **Archivos involucrados:** PLAN.md sección 8; chatbot.controller.js
- **Dependencias:** T-02-01.
- **Actividades:**
  - [ ] Definir el cuerpo de entrada (pregunta y contexto).
  - [ ] Definir la salida (estado, respuesta, tipo de resultado, mensaje).
  - [ ] Documentar los códigos HTTP.
- **Resultado esperado:** contrato documentado y aprobado.
- **Criterio de finalización:** Contrato aprobado por ambos responsables.
- **Evidencia:** Contrato documentado en PLAN.md o README.md.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-02-03 — Implementar ruta y controlador

- **Objetivo:** establecer el punto de entrada del chatbot.
- **Requisitos relacionados:** RF-01, RF-02.
- **Archivos involucrados:** chatbot.routes.js, chatbot.controller.js, src/app.js
- **Dependencias:** T-02-02.
- **Actividades:**
  - [ ] Crear POST /api/chatbot/consulta.
  - [ ] Registrar el router en app.js.
  - [ ] Responder con una respuesta fija de prueba.
- **Resultado esperado:** ruta y controlador integrados.
- **Criterio de finalización:** La ruta responde según el contrato.
- **Evidencia:** Prueba manual o automatizada de la ruta.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-02-04 — Integrar autenticación

- **Objetivo:** reutilizar la autenticación existente.
- **Requisitos relacionados:** RF-01, RNF-02.
- **Archivos involucrados:** chatbot.routes.js
- **Dependencias:** T-02-03, T-01-04.
- **Actividades:**
  - [ ] Agregar verificarToken a la ruta.
  - [ ] Probar sin token y con token vencido.
- **Resultado esperado:** solicitudes sin sesión válida rechazadas.
- **Criterio de finalización:** Las solicitudes sin sesión válida reciben 401.
- **Evidencia:** Prueba en tests/chatbot-acceso.test.mjs.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-02-05 — Integrar roles y permisos

- **Objetivo:** restringir el acceso al administrador autorizado.
- **Requisitos relacionados:** RF-01, RF-24, RNF-02.
- **Archivos involucrados:** chatbot.routes.js
- **Dependencias:** T-02-04.
- **Actividades:**
  - [ ] Agregar requierePermiso con el permiso definido en T-01-04.
  - [ ] Probar con un usuario sin permiso.
- **Resultado esperado:** accesos no autorizados rechazados.
- **Criterio de finalización:** Un usuario sin permiso recibe 403 y el administrador accede.
- **Evidencia:** Prueba en tests/chatbot-acceso.test.mjs.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-02-06 — Validar entradas

- **Objetivo:** validar preguntas, contexto y parámetros.
- **Requisitos relacionados:** RF-02, RF-24, RNF-02.
- **Archivos involucrados:** chatbot.validator.js
- **Dependencias:** T-02-05.
- **Actividades:**
  - [ ] Validar pregunta vacía y longitud máxima.
  - [ ] Validar el formato del contexto.
  - [ ] Devolver mensajes comprensibles.
- **Resultado esperado:** entradas inválidas rechazadas.
- **Criterio de finalización:** Entradas inválidas reciben 400 con mensaje claro.
- **Evidencia:** Pruebas unitarias del validador.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-02-07 — Configurar operaciones de lectura

- **Objetivo:** impedir modificaciones y SQL arbitrario.
- **Requisitos relacionados:** RF-24, RNF-02.
- **Archivos involucrados:** chatbotConsultas.service.js
- **Dependencias:** T-01-06, T-02-05.
- **Actividades:**
  - [ ] Definir solo consultas SELECT parametrizadas.
  - [ ] Rechazar cualquier operación fuera del catálogo.
- **Resultado esperado:** operaciones restringidas a consultas autorizadas.
- **Criterio de finalización:** No existe ningún INSERT, UPDATE ni DELETE en los archivos del chatbot.
- **Evidencia:** Revisión del código y prueba de rechazo.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-02-08 — Configurar variables de entorno

- **Objetivo:** proteger las credenciales de Anthropic.
- **Requisitos relacionados:** RNF-02, RNF-08.
- **Archivos involucrados:** sivpro-backend/.env (local), .env.example, .gitignore
- **Dependencias:** T-01-09, T-02-01.
- **Actividades:**
  - [ ] Agregar ANTHROPIC_API_KEY y ANTHROPIC_MODEL al .env local.
  - [ ] Documentar los nombres (sin valores) en el README.
  - [ ] Confirmar que .env no se sube a Git.
- **Resultado esperado:** credenciales protegidas y excluidas de Git.
- **Criterio de finalización:** Las variables cargan con dotenv y git status no muestra .env.
- **Evidencia:** Salida de git status y revisión del README.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-02-09 — Controlar concurrencia

- **Objetivo:** limitar el procesamiento a 3 consultas simultáneas.
- **Requisitos relacionados:** RF-21, RNF-01.
- **Archivos involucrados:** chatbot.service.js
- **Dependencias:** T-01-11, T-02-03.
- **Actividades:**
  - [ ] Implementar un contador de consultas activas (máximo 3).
  - [ ] Permitir una consulta a la vez por conversación.
  - [ ] Liberar el cupo al terminar o fallar.
- **Resultado esperado:** solicitudes adicionales controladas.
- **Criterio de finalización:** La cuarta consulta simultánea recibe el resultado "asistente ocupado".
- **Evidencia:** Prueba unitaria de concurrencia.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-02-10 — Controlar tiempos de respuesta

- **Objetivo:** establecer un límite total de 10 segundos.
- **Requisitos relacionados:** RF-23, RNF-01, RNF-07.
- **Archivos involucrados:** chatbot.service.js
- **Dependencias:** T-02-09.
- **Actividades:**
  - [ ] Aplicar un límite total de 10 segundos.
  - [ ] Cancelar operaciones pendientes cuando sea posible.
- **Resultado esperado:** solicitudes vencidas controladas.
- **Criterio de finalización:** Una consulta lenta termina en "tiempo agotado" antes de 11 segundos.
- **Evidencia:** Prueba unitaria con un servicio simulado lento.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-02-11 — Gestionar errores

- **Objetivo:** controlar fallos sin exponer información interna.
- **Requisitos relacionados:** RF-23, RNF-07.
- **Archivos involucrados:** chatbot.controller.js, chatbot.service.js, src/errors/AppError.js
- **Dependencias:** T-02-06, T-02-10.
- **Actividades:**
  - [ ] Clasificar los errores en los tipos de resultado del PLAN.
  - [ ] Ocultar detalles internos en las respuestas.
- **Resultado esperado:** errores clasificados y respuestas comprensibles.
- **Criterio de finalización:** Cada tipo de error devuelve un mensaje comprensible sin datos técnicos.
- **Evidencia:** Pruebas unitarias por tipo de error.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-02-12 — Registrar errores

- **Objetivo:** registrar únicamente información técnica autorizada.
- **Requisitos relacionados:** RF-23, RNF-08.
- **Archivos involucrados:** chatbot.service.js
- **Dependencias:** T-02-11.
- **Actividades:**
  - [ ] Registrar con console.error solo tipo, código, fecha y hora.
  - [ ] Verificar que no se registren preguntas ni respuestas.
- **Resultado esperado:** logs con tipo, código, fecha y hora.
- **Criterio de finalización:** Los logs no contienen datos sensibles.
- **Evidencia:** Captura de la salida del servidor.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-02-13 — Verificar seguridad inicial

- **Objetivo:** comprobar autenticación, permisos y solo lectura.
- **Requisitos relacionados:** RF-01, RF-24, RNF-02.
- **Archivos involucrados:** sivpro-backend/tests/chatbot-seguridad.test.mjs
- **Dependencias:** T-02-04 a T-02-12.
- **Actividades:**
  - [ ] Probar acceso sin sesión, sin permiso y con permiso.
  - [ ] Probar intento de operación de escritura.
- **Resultado esperado:** pruebas de seguridad inicial documentadas.
- **Criterio de finalización:** Todas las pruebas de seguridad inicial pasan.
- **Evidencia:** Salida de node --test.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

## 7. Fase 3 — Integración con Anthropic

### T-03-01 — Implementar servicio de Anthropic

- **Objetivo:** establecer comunicación con la API.
- **Requisitos relacionados:** RF-03, RF-17, RNF-02.
- **Archivos involucrados:** anthropic.service.js
- **Dependencias:** T-02-08, T-02-13.
- **Actividades:**
  - [ ] Implementar la llamada a la API con el mecanismo aprobado.
  - [ ] Leer la clave y el modelo desde variables de entorno.
- **Resultado esperado:** integración exclusiva desde el backend.
- **Criterio de finalización:** El servicio responde desde el backend y la clave no aparece en el frontend.
- **Evidencia:** Prueba de integración y revisión del código.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-03-02 — Configurar el modelo

- **Objetivo:** utilizar el modelo aprobado.
- **Requisitos relacionados:** RF-03, RF-17.
- **Archivos involucrados:** anthropic.service.js, .env
- **Dependencias:** T-01-07, T-03-01.
- **Actividades:**
  - [ ] Configurar ANTHROPIC_MODEL con el modelo aprobado.
  - [ ] Ejecutar una solicitud de prueba.
- **Resultado esperado:** solicitud de prueba ejecutada correctamente.
- **Criterio de finalización:** La solicitud de prueba devuelve una respuesta válida.
- **Evidencia:** Salida de la prueba (sin la clave).
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-03-03 — Definir instrucciones del asistente

- **Objetivo:** establecer comportamiento, alcance y restricciones.
- **Requisitos relacionados:** RF-17, RF-19, RF-24.
- **Archivos involucrados:** anthropic.service.js (instrucciones del sistema)
- **Dependencias:** T-03-02.
- **Actividades:**
  - [ ] Redactar el rol, el alcance y las restricciones del asistente.
  - [ ] Indicar que no invente cifras y que pida aclaración.
  - [ ] Revisar el texto con ambos responsables.
- **Resultado esperado:** instrucciones documentadas.
- **Criterio de finalización:** Instrucciones aprobadas y coherentes con CONSTITUTION.md.
- **Evidencia:** Instrucciones documentadas en README.md.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-03-04 — Definir operaciones autorizadas

- **Objetivo:** establecer las herramientas disponibles para la IA.
- **Requisitos relacionados:** RF-03 a RF-16, RF-24.
- **Archivos involucrados:** chatbotConsultas.service.js, anthropic.service.js
- **Dependencias:** T-01-06, T-02-07, T-03-03.
- **Actividades:**
  - [ ] Definir las 12 operaciones con nombre, parámetros y permisos.
  - [ ] Describirlas como herramientas para la IA.
- **Resultado esperado:** catálogo de operaciones, parámetros y permisos.
- **Criterio de finalización:** Catálogo completo y alineado con la sección 6 del PLAN.
- **Evidencia:** Catálogo documentado.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-03-05 — Interpretar preguntas

- **Objetivo:** identificar intención, módulo y parámetros.
- **Requisitos relacionados:** RF-03, RF-14.
- **Archivos involucrados:** chatbot.service.js, anthropic.service.js
- **Dependencias:** T-03-04.
- **Actividades:**
  - [ ] Enviar la pregunta y el catálogo a Anthropic.
  - [ ] Recibir la operación y sus parámetros.
- **Resultado esperado:** preguntas relacionadas con operaciones autorizadas.
- **Criterio de finalización:** Al menos 10 preguntas de prueba se asocian a la operación correcta.
- **Evidencia:** Tabla de preguntas y operaciones obtenidas.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-03-06 — Validar operaciones

- **Objetivo:** comprobar las operaciones solicitadas por la IA.
- **Requisitos relacionados:** RF-24, RNF-02.
- **Archivos involucrados:** chatbot.service.js, chatbot.validator.js
- **Dependencias:** T-03-05.
- **Actividades:**
  - [ ] Validar que la operación exista en el catálogo.
  - [ ] Validar tipos y rangos de parámetros.
- **Resultado esperado:** operaciones prohibidas o inválidas rechazadas.
- **Criterio de finalización:** Operaciones inventadas o parámetros inválidos son rechazados.
- **Evidencia:** Pruebas unitarias de validación.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-03-07 — Gestionar consultas ambiguas

- **Objetivo:** identificar preguntas incompletas.
- **Requisitos relacionados:** RF-18.
- **Archivos involucrados:** chatbot.service.js
- **Dependencias:** T-03-05.
- **Actividades:**
  - [ ] Detectar cuando la IA pide aclaración.
  - [ ] Devolver el tipo de resultado "aclaración".
- **Resultado esperado:** solicitudes de aclaración.
- **Criterio de finalización:** "¿Cuánto tenemos?" genera una solicitud de aclaración (CP-21).
- **Evidencia:** Prueba de integración.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-03-08 — Controlar información compartida

- **Objetivo:** limitar los datos enviados a Anthropic.
- **Requisitos relacionados:** RNF-02, RNF-08.
- **Archivos involucrados:** chatbot.service.js, chatbotConsultas.service.js
- **Dependencias:** T-01-08, T-03-06.
- **Actividades:**
  - [ ] Seleccionar solo los campos necesarios antes de enviarlos.
  - [ ] Excluir contraseñas, tokens y datos personales innecesarios.
- **Resultado esperado:** solicitudes sin información privada innecesaria.
- **Criterio de finalización:** Las solicitudes a Anthropic solo contienen datos autorizados.
- **Evidencia:** Registro de una solicitud de prueba revisado (CP-36).
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-03-09 — Gestionar errores de Anthropic

- **Objetivo:** controlar fallos y límites del proveedor.
- **Requisitos relacionados:** RF-23, RNF-01, RNF-07.
- **Archivos involucrados:** anthropic.service.js
- **Dependencias:** T-02-10, T-02-11, T-03-01.
- **Actividades:**
  - [ ] Manejar caída, límite de solicitudes y credenciales inválidas.
  - [ ] Devolver errores controlados.
- **Resultado esperado:** errores gestionados sin afectar SIVPRO.
- **Criterio de finalización:** Cada fallo simulado devuelve un mensaje controlado sin afectar SIVPRO.
- **Evidencia:** Pruebas con fallos simulados.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-03-10 — Verificar integración

- **Objetivo:** comprobar comunicación, interpretación y restricciones.
- **Requisitos relacionados:** RF-03, RF-18, RF-23, RF-24.
- **Archivos involucrados:** sivpro-backend/tests/chatbot-anthropic.test.mjs
- **Dependencias:** T-03-02 a T-03-09.
- **Actividades:**
  - [ ] Probar interpretación, aclaración, rechazo y errores.
- **Resultado esperado:** pruebas de integración documentadas.
- **Criterio de finalización:** Pruebas de integración de la Fase 3 aprobadas.
- **Evidencia:** Salida de node --test.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

## 8. Fase 4 — Consultas administrativas

### T-04-01 — Consultar compras

- **Objetivo:** integrar servicios autorizados de compras.
- **Requisitos relacionados:** RF-04.
- **Archivos involucrados:** chatbotConsultas.service.js
- **Dependencias:** T-03-10.
- **Actividades:**
  - [ ] Implementar consultarCompras.
  - [ ] Comparar el resultado con una consulta SQL manual.
- **Resultado esperado:** información correspondiente a los registros existentes.
- **Criterio de finalización:** Resultados iguales a la consulta manual (CP-06).
- **Evidencia:** Prueba de precisión documentada.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-04-02 — Consultar producción

- **Objetivo:** consultar órdenes, cantidades y estados.
- **Requisitos relacionados:** RF-05.
- **Archivos involucrados:** chatbotConsultas.service.js
- **Dependencias:** T-03-10.
- **Actividades:**
  - [ ] Implementar consultarProduccion.
  - [ ] Comparar con una consulta manual.
- **Resultado esperado:** información actualizada de producción.
- **Criterio de finalización:** Resultados iguales a la consulta manual (CP-07).
- **Evidencia:** Prueba de precisión documentada.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-04-03 — Consultar ventas

- **Objetivo:** consultar ventas, cantidades y valores.
- **Requisitos relacionados:** RF-06.
- **Archivos involucrados:** chatbotConsultas.service.js
- **Dependencias:** T-03-10.
- **Actividades:**
  - [ ] Implementar consultarVentas respetando estados y anulaciones.
  - [ ] Comparar con una consulta manual.
- **Resultado esperado:** resultados coincidentes con los registros.
- **Criterio de finalización:** Total de ventas del día correcto (CP-08).
- **Evidencia:** Prueba de precisión documentada.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-04-04 — Consultar devoluciones

- **Objetivo:** consultar información autorizada de devoluciones.
- **Requisitos relacionados:** RF-07.
- **Archivos involucrados:** chatbotConsultas.service.js
- **Dependencias:** T-03-10.
- **Actividades:**
  - [ ] Implementar consultarDevoluciones.
  - [ ] Comparar con una consulta manual.
- **Resultado esperado:** cantidades, motivos y valores disponibles.
- **Criterio de finalización:** Resultados iguales a la consulta manual (CP-09).
- **Evidencia:** Prueba de precisión documentada.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-04-05 — Consultar inventario

- **Objetivo:** consultar existencias y disponibilidad.
- **Requisitos relacionados:** RF-08.
- **Archivos involucrados:** chatbotConsultas.service.js
- **Dependencias:** T-03-10.
- **Actividades:**
  - [ ] Implementar consultarInventario (insumos y productos).
  - [ ] Comparar con una consulta manual.
- **Resultado esperado:** información actualizada de existencias.
- **Criterio de finalización:** Existencias iguales a las registradas (CP-10).
- **Evidencia:** Prueba de precisión documentada.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-04-06 — Consultar insumos

- **Objetivo:** consultar cantidades, costos y disponibilidad.
- **Requisitos relacionados:** RF-08.
- **Archivos involucrados:** chatbotConsultas.service.js
- **Dependencias:** T-03-10.
- **Actividades:**
  - [ ] Implementar consultarInsumos.
  - [ ] Comparar con una consulta manual.
- **Resultado esperado:** información actualizada de insumos.
- **Criterio de finalización:** Cantidades y costos iguales a los registrados.
- **Evidencia:** Prueba de precisión documentada.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-04-07 — Consultar usuarios

- **Objetivo:** consultar información autorizada de usuarios.
- **Requisitos relacionados:** RF-09, RNF-08.
- **Archivos involucrados:** chatbotConsultas.service.js
- **Dependencias:** T-03-10.
- **Actividades:**
  - [ ] Implementar consultarUsuarios sin contraseñas ni tokens.
  - [ ] Probar una solicitud de contraseñas.
- **Resultado esperado:** datos permitidos sin credenciales.
- **Criterio de finalización:** No se exponen credenciales (CP-12).
- **Evidencia:** Prueba de seguridad documentada.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-04-08 — Consultar roles

- **Objetivo:** consultar roles y permisos.
- **Requisitos relacionados:** RF-09, RNF-02.
- **Archivos involucrados:** chatbotConsultas.service.js
- **Dependencias:** T-03-10.
- **Actividades:**
  - [ ] Implementar consultarRoles.
  - [ ] Comparar con una consulta manual.
- **Resultado esperado:** información autorizada disponible.
- **Criterio de finalización:** Roles y permisos iguales a los registrados (CP-11).
- **Evidencia:** Prueba de precisión documentada.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-04-09 — Consultar proveedores

- **Objetivo:** consultar información comercial de proveedores.
- **Requisitos relacionados:** RF-10.
- **Archivos involucrados:** chatbotConsultas.service.js
- **Dependencias:** T-03-10.
- **Actividades:**
  - [ ] Implementar consultarProveedores.
  - [ ] Comparar con una consulta manual.
- **Resultado esperado:** datos correspondientes a los registros existentes.
- **Criterio de finalización:** Resultados iguales a la consulta manual (CP-13).
- **Evidencia:** Prueba de precisión documentada.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-04-10 — Consultar productos

- **Objetivo:** consultar productos, precios y disponibilidad.
- **Requisitos relacionados:** RF-11.
- **Archivos involucrados:** chatbotConsultas.service.js
- **Dependencias:** T-03-10.
- **Actividades:**
  - [ ] Implementar consultarProductos.
  - [ ] Comparar con una consulta manual.
- **Resultado esperado:** información autorizada y actualizada.
- **Criterio de finalización:** Precio de un producto igual al registrado (CP-14).
- **Evidencia:** Prueba de precisión documentada.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-04-11 — Consultar pedidos

- **Objetivo:** consultar pedidos y estados.
- **Requisitos relacionados:** RF-12.
- **Archivos involucrados:** chatbotConsultas.service.js
- **Dependencias:** T-03-10.
- **Actividades:**
  - [ ] Implementar consultarPedidos (ventas según su estado).
  - [ ] Comparar con una consulta manual.
- **Resultado esperado:** información coincidente con los registros.
- **Criterio de finalización:** Pedidos pendientes iguales a los registrados (CP-15).
- **Evidencia:** Prueba de precisión documentada.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-04-12 — Consultar clientes

- **Objetivo:** consultar información comercial y estadísticas.
- **Requisitos relacionados:** RF-13, RNF-08.
- **Archivos involucrados:** chatbotConsultas.service.js
- **Dependencias:** T-03-10.
- **Actividades:**
  - [ ] Implementar consultarClientes con estadísticas.
  - [ ] Excluir datos personales innecesarios.
- **Resultado esperado:** datos autorizados sin información privada innecesaria.
- **Criterio de finalización:** Estadísticas correctas sin datos personales innecesarios (CP-16).
- **Evidencia:** Prueba de precisión y privacidad.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-04-13 — Consultar por periodos

- **Objetivo:** permitir consultas por fechas.
- **Requisitos relacionados:** RF-14.
- **Archivos involucrados:** chatbotConsultas.service.js, chatbot.validator.js
- **Dependencias:** T-04-01 a T-04-12.
- **Actividades:**
  - [ ] Interpretar días, semanas, meses y rangos.
  - [ ] Validar fechas en la zona horaria de Colombia.
- **Resultado esperado:** resultados correspondientes al periodo solicitado.
- **Criterio de finalización:** Solo se incluyen registros del periodo solicitado (CP-17).
- **Evidencia:** Pruebas unitarias de periodos.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-04-14 — Realizar cálculos

- **Objetivo:** obtener totales, cantidades y promedios.
- **Requisitos relacionados:** RF-15, RNF-06.
- **Archivos involucrados:** chatbotConsultas.service.js
- **Dependencias:** T-04-13.
- **Actividades:**
  - [ ] Implementar totales, cantidades y promedios.
  - [ ] Presentar los valores en COP.
- **Resultado esperado:** cálculos verificables desde el backend.
- **Criterio de finalización:** Los cálculos coinciden con cálculos manuales.
- **Evidencia:** Pruebas unitarias de cálculos.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-04-15 — Realizar comparaciones

- **Objetivo:** comparar resultados entre periodos.
- **Requisitos relacionados:** RF-15.
- **Archivos involucrados:** chatbotConsultas.service.js
- **Dependencias:** T-04-14.
- **Actividades:**
  - [ ] Comparar dos periodos y calcular la variación.
- **Resultado esperado:** diferencias y variaciones verificadas.
- **Criterio de finalización:** Comparación correcta entre dos meses (CP-18).
- **Evidencia:** Prueba unitaria documentada.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-04-16 — Generar resúmenes

- **Objetivo:** organizar la información consultada.
- **Requisitos relacionados:** RF-16.
- **Archivos involucrados:** chatbot.service.js
- **Dependencias:** T-04-14, T-04-15.
- **Actividades:**
  - [ ] Combinar resultados de uno o varios módulos.
  - [ ] Enviar a la IA solo los datos calculados.
- **Resultado esperado:** resúmenes claros basados en datos reales.
- **Criterio de finalización:** El resumen solo contiene cifras calculadas por el backend (CP-19).
- **Evidencia:** Prueba de integración documentada.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-04-17 — Gestionar consultas sin resultados

- **Objetivo:** diferenciar ausencia de datos y errores.
- **Requisitos relacionados:** RF-19, RF-23.
- **Archivos involucrados:** chatbot.service.js
- **Dependencias:** T-04-01 a T-04-13.
- **Actividades:**
  - [ ] Diferenciar "sin registros" de los errores de conexión.
  - [ ] Devolver el tipo "sin resultados".
- **Resultado esperado:** mensajes correctos sin información inventada.
- **Criterio de finalización:** Un periodo sin registros informa ausencia sin inventar cifras (CP-22).
- **Evidencia:** Prueba de integración.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-04-18 — Generar respuestas

- **Objetivo:** utilizar Anthropic para explicar resultados.
- **Requisitos relacionados:** RF-17, RNF-03.
- **Archivos involucrados:** anthropic.service.js, chatbot.service.js
- **Dependencias:** T-04-14 a T-04-17.
- **Actividades:**
  - [ ] Enviar los resultados calculados para redactar la respuesta.
  - [ ] Pedir lenguaje cotidiano y respuestas breves.
- **Resultado esperado:** respuestas claras y comprensibles.
- **Criterio de finalización:** Respuestas claras para las preguntas de prueba (CP-20).
- **Evidencia:** Ejemplos de respuestas revisados.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-04-19 — Validar respuestas

- **Objetivo:** impedir la presentación de información no verificada.
- **Requisitos relacionados:** RF-17, RF-19, RNF-06.
- **Archivos involucrados:** chatbot.service.js
- **Dependencias:** T-04-18.
- **Actividades:**
  - [ ] Verificar que las cifras de la respuesta coincidan con las calculadas.
  - [ ] Bloquear respuestas con cifras no verificadas.
- **Resultado esperado:** respuestas contrastadas con resultados autorizados.
- **Criterio de finalización:** Una respuesta con cifras alteradas no se presenta.
- **Evidencia:** Prueba unitaria con respuesta simulada.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-04-20 — Verificar consultas

- **Objetivo:** comprobar resultados mediante cálculos independientes.
- **Requisitos relacionados:** RF-04 a RF-19, RNF-06.
- **Archivos involucrados:** sivpro-backend/tests/chatbot-consultas.test.mjs
- **Dependencias:** T-04-01 a T-04-19.
- **Actividades:**
  - [ ] Ejecutar todas las consultas contra cálculos independientes.
  - [ ] Corregir diferencias.
- **Resultado esperado:** consultas verificadas y diferencias corregidas.
- **Criterio de finalización:** Todas las consultas coinciden o sus diferencias están justificadas.
- **Evidencia:** Matriz de precisión.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

## 9. Fase 5 — Interfaz del chatbot

### T-05-01 — Diseñar la interfaz

- **Objetivo:** definir la distribución visual.
- **Requisitos relacionados:** RNF-03, RNF-05.
- **Archivos involucrados:** Boceto del chatbot
- **Dependencias:** T-01-02, T-01-12.
- **Actividades:**
  - [ ] Diseñar el botón y el panel con componentes de shadcn/ui.
  - [ ] Revisar tamaño de letra y contraste para la administradora.
- **Resultado esperado:** diseño accesible y coherente con SIVPRO.
- **Criterio de finalización:** Diseño aprobado por ambos responsables.
- **Evidencia:** Boceto o captura aprobada.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-05-02 — Organizar componentes

- **Objetivo:** establecer la estructura del frontend.
- **Requisitos relacionados:** RNF-04.
- **Archivos involucrados:** descarga_zip/src/features/chatbot/
- **Dependencias:** T-05-01.
- **Actividades:**
  - [ ] Crear las carpetas components, hooks y services.
  - [ ] Crear los archivos vacíos del PLAN.
- **Resultado esperado:** componentes organizados.
- **Criterio de finalización:** Estructura creada y npm run typecheck sin errores.
- **Evidencia:** Lista de archivos y salida de typecheck.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-05-03 — Implementar botón flotante

- **Objetivo:** facilitar el acceso al chatbot.
- **Requisitos relacionados:** RF-01, RNF-03.
- **Archivos involucrados:** components/ChatbotButton.tsx
- **Dependencias:** T-05-02.
- **Actividades:**
  - [ ] Crear el botón flotante con icono y texto "Asistente".
  - [ ] Ubicarlo en la esquina inferior derecha.
- **Resultado esperado:** botón con icono y texto Asistente.
- **Criterio de finalización:** El botón abre y cierra el chatbot.
- **Evidencia:** Captura de pantalla.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-05-04 — Implementar contenedor

- **Objetivo:** establecer la interfaz de conversación.
- **Requisitos relacionados:** RF-01, RF-22.
- **Archivos involucrados:** components/Chatbot.tsx, ChatbotHeader.tsx
- **Dependencias:** T-05-02.
- **Actividades:**
  - [ ] Crear el panel con encabezado, bienvenida y botón cerrar.
- **Resultado esperado:** encabezado, bienvenida y opción de cierre.
- **Criterio de finalización:** El panel se muestra y se cierra correctamente.
- **Evidencia:** Captura de pantalla.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-05-05 — Mostrar mensajes

- **Objetivo:** presentar preguntas y respuestas.
- **Requisitos relacionados:** RF-17, RF-22.
- **Archivos involucrados:** components/ChatbotMessages.tsx
- **Dependencias:** T-05-04.
- **Actividades:**
  - [ ] Mostrar mensajes del administrador y del asistente diferenciados.
  - [ ] Desplazar automáticamente al último mensaje.
- **Resultado esperado:** mensajes diferenciados y ordenados.
- **Criterio de finalización:** Los mensajes aparecen en orden cronológico (CP-25).
- **Evidencia:** Captura o prueba de Playwright.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-05-06 — Implementar campo de preguntas

- **Objetivo:** permitir escribir y enviar preguntas.
- **Requisitos relacionados:** RF-02.
- **Archivos involucrados:** components/ChatbotInput.tsx
- **Dependencias:** T-05-04.
- **Actividades:**
  - [ ] Crear el campo de texto y el botón Enviar.
  - [ ] Enviar con Enter y evitar preguntas vacías.
- **Resultado esperado:** campo de texto y botón funcionales.
- **Criterio de finalización:** Se pueden escribir y enviar preguntas; las vacías se rechazan (CP-04).
- **Evidencia:** Prueba de Playwright.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-05-07 — Implementar useChatbot

- **Objetivo:** gestionar estados y comportamiento.
- **Requisitos relacionados:** RF-21, RF-22, RNF-04.
- **Archivos involucrados:** hooks/useChatbot.ts
- **Dependencias:** T-05-02, T-02-02.
- **Actividades:**
  - [ ] Definir los estados con useReducer.
  - [ ] Gestionar abrir, cerrar, enviar, recibir y error.
- **Resultado esperado:** gestión mediante useState y useReducer.
- **Criterio de finalización:** Todas las transiciones de estado funcionan.
- **Evidencia:** Prueba manual documentada.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-05-08 — Integrar comunicación con backend

- **Objetivo:** conectar la interfaz con el servicio.
- **Requisitos relacionados:** RF-02, RF-17, RF-23.
- **Archivos involucrados:** services/chatbotApi.ts, src/shared/services/api.ts
- **Dependencias:** T-02-13, T-05-07.
- **Actividades:**
  - [ ] Enviar preguntas con el cliente HTTP compartido.
  - [ ] Manejar los tipos de resultado del contrato.
- **Resultado esperado:** solicitudes autenticadas y respuestas gestionadas.
- **Criterio de finalización:** Las preguntas llegan autenticadas y las respuestas se muestran.
- **Evidencia:** Prueba de integración.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-05-09 — Implementar preguntas sugeridas

- **Objetivo:** facilitar las consultas frecuentes.
- **Requisitos relacionados:** RF-20, RNF-03.
- **Archivos involucrados:** components/SuggestedQuestions.tsx
- **Dependencias:** T-05-06, T-05-07.
- **Actividades:**
  - [ ] Mostrar 4 a 6 preguntas frecuentes.
  - [ ] Enviar la pregunta al seleccionarla.
- **Resultado esperado:** preguntas sugeridas seleccionables.
- **Criterio de finalización:** Las preguntas sugeridas se procesan correctamente (CP-23).
- **Evidencia:** Prueba de Playwright.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-05-10 — Mostrar procesamiento

- **Objetivo:** informar que una pregunta está siendo procesada.
- **Requisitos relacionados:** RF-21.
- **Archivos involucrados:** components/ChatbotMessages.tsx, ChatbotInput.tsx
- **Dependencias:** T-05-07, T-05-08.
- **Actividades:**
  - [ ] Mostrar un indicador mientras se procesa.
  - [ ] Bloquear nuevos envíos durante el procesamiento.
- **Resultado esperado:** indicador visible y nuevos envíos bloqueados.
- **Criterio de finalización:** El indicador permanece visible hasta la respuesta (CP-24).
- **Evidencia:** Prueba de Playwright.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-05-11 — Mostrar errores y reintentos

- **Objetivo:** informar fallos de manera comprensible.
- **Requisitos relacionados:** RF-23, RNF-03.
- **Archivos involucrados:** components/ChatbotMessages.tsx
- **Dependencias:** T-05-08, T-05-10.
- **Actividades:**
  - [ ] Mostrar mensajes de error comprensibles.
  - [ ] Agregar el botón Reintentar cuando aplique.
- **Resultado esperado:** mensajes claros y opción de reintentar.
- **Criterio de finalización:** Los errores simulados muestran mensaje y opción de reintentar (CP-26).
- **Evidencia:** Captura de pantalla.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-05-12 — Integrar el layout administrativo

- **Objetivo:** mantener el chatbot durante la navegación.
- **Requisitos relacionados:** RF-01, RF-22.
- **Archivos involucrados:** Layout administrativo (src/App.tsx o el archivo identificado en T-01-02)
- **Dependencias:** T-05-03, T-05-04, T-05-07.
- **Actividades:**
  - [ ] Montar el chatbot en el layout administrativo.
  - [ ] Mostrarlo solo al usuario con permiso.
- **Resultado esperado:** instancia compartida que conserve la conversación.
- **Criterio de finalización:** La conversación se conserva al navegar entre pantallas.
- **Evidencia:** Prueba de Playwright.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-05-13 — Limpiar conversaciones

- **Objetivo:** eliminar mensajes al finalizar la sesión.
- **Requisitos relacionados:** RF-22, RNF-02, RNF-08.
- **Archivos involucrados:** hooks/useChatbot.ts, manejador de cierre de sesión
- **Dependencias:** T-01-04, T-05-07, T-05-12.
- **Actividades:**
  - [ ] Limpiar mensajes al cerrar sesión o por inactividad.
  - [ ] Descartar respuestas pendientes.
- **Resultado esperado:** conversación eliminada y respuestas pendientes descartadas.
- **Criterio de finalización:** Otra sesión no ve la conversación anterior (CP-37).
- **Evidencia:** Prueba de Playwright.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-05-14 — Adaptar la interfaz

- **Objetivo:** garantizar compatibilidad con diferentes resoluciones.
- **Requisitos relacionados:** RNF-03, RNF-05.
- **Archivos involucrados:** Componentes del chatbot
- **Dependencias:** T-05-03 a T-05-06, T-05-12.
- **Actividades:**
  - [ ] Ajustar el panel en 360, 390, 768, 1024 y 1366 px.
- **Resultado esperado:** interfaz utilizable en los cinco anchos establecidos.
- **Criterio de finalización:** La interfaz es utilizable en los cinco anchos.
- **Evidencia:** Capturas por resolución.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-05-15 — Verificar accesibilidad

- **Objetivo:** comprobar legibilidad, contraste y navegación.
- **Requisitos relacionados:** RNF-03.
- **Archivos involucrados:** Componentes del chatbot
- **Dependencias:** T-05-14.
- **Actividades:**
  - [ ] Probar navegación con teclado.
  - [ ] Revisar contraste y tamaño de texto.
- **Resultado esperado:** interfaz accesible y observaciones documentadas.
- **Criterio de finalización:** Sin barreras de accesibilidad críticas.
- **Evidencia:** Lista de verificación de accesibilidad.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-05-16 — Verificar integración completa

- **Objetivo:** comprobar el flujo entre todos los componentes.
- **Requisitos relacionados:** RF-01 a RF-24.
- **Archivos involucrados:** Frontend y backend completos
- **Dependencias:** T-04-20, T-05-05 a T-05-15.
- **Actividades:**
  - [ ] Probar el flujo completo con preguntas reales de prueba.
- **Resultado esperado:** preguntas y respuestas funcionando correctamente.
- **Criterio de finalización:** Preguntas y respuestas funcionan de extremo a extremo.
- **Evidencia:** Grabación o capturas del flujo.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

## 10. Fase 6 — Pruebas y validación

### T-06-01 — Preparar entorno de pruebas

- **Objetivo:** establecer un entorno seguro y reproducible.
- **Requisitos relacionados:** RNF-01, RNF-02, RNF-08.
- **Archivos involucrados:** Base de datos de pruebas, .env de pruebas
- **Dependencias:** T-01-10, T-01-12.
- **Actividades:**
  - [ ] Preparar una base de datos de pruebas con resultados conocidos.
  - [ ] Identificar los datos sintéticos como datos de prueba.
- **Resultado esperado:** entorno autorizado sin riesgo para producción.
- **Criterio de finalización:** Las pruebas no usan la base de datos de producción.
- **Evidencia:** Descripción del entorno.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-06-02 — Ejecutar pruebas unitarias

- **Objetivo:** comprobar servicios, cálculos y validaciones.
- **Requisitos relacionados:** RNF-04, RNF-06, RNF-07.
- **Archivos involucrados:** sivpro-backend/tests/chatbot-*.test.mjs
- **Dependencias:** T-04-20, T-06-01.
- **Actividades:**
  - [ ] Ejecutar node --test.
  - [ ] Registrar resultados.
- **Resultado esperado:** resultados de node --test documentados.
- **Criterio de finalización:** Todas las pruebas unitarias pasan.
- **Evidencia:** Salida de node --test.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-06-03 — Ejecutar verificación estática

- **Objetivo:** comprobar el código del backend.
- **Requisitos relacionados:** RNF-04.
- **Archivos involucrados:** Ambos repositorios
- **Dependencias:** T-04-20, T-06-01.
- **Actividades:**
  - [ ] Ejecutar npm run typecheck en backend y frontend.
- **Resultado esperado:** resultados de npm run typecheck documentados.
- **Criterio de finalización:** Sin errores de verificación.
- **Evidencia:** Salida de consola.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-06-04 — Ejecutar pruebas de integración

- **Objetivo:** verificar la comunicación entre componentes.
- **Requisitos relacionados:** RF-01 a RF-24.
- **Archivos involucrados:** Frontend y backend
- **Dependencias:** T-05-16, T-06-01.
- **Actividades:**
  - [ ] Ejecutar los flujos completos de RF-01 a RF-24.
- **Resultado esperado:** flujos completos comprobados.
- **Criterio de finalización:** Flujos completos sin fallos bloqueantes.
- **Evidencia:** Matriz de pruebas de integración.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-06-05 — Ejecutar pruebas funcionales

- **Objetivo:** verificar la interfaz mediante Playwright.
- **Requisitos relacionados:** RF-01, RF-02, RF-20 a RF-23.
- **Archivos involucrados:** descarga_zip/tests/ (Playwright)
- **Dependencias:** T-05-16, T-06-01.
- **Actividades:**
  - [ ] Ejecutar las pruebas de Playwright del chatbot.
- **Resultado esperado:** funcionalidades visuales comprobadas.
- **Criterio de finalización:** Pruebas funcionales aprobadas.
- **Evidencia:** Reporte de Playwright.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-06-06 — Verificar autenticación y permisos

- **Objetivo:** comprobar las restricciones de acceso.
- **Requisitos relacionados:** RF-01, RF-24, RNF-02.
- **Archivos involucrados:** Pruebas de seguridad
- **Dependencias:** T-06-04.
- **Actividades:**
  - [ ] Probar sin sesión, sin permiso y con permiso (CP-01, CP-02, CP-35).
- **Resultado esperado:** solicitudes no autorizadas rechazadas.
- **Criterio de finalización:** Solo el administrador autorizado accede.
- **Evidencia:** Resultados documentados.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-06-07 — Verificar solo lectura

- **Objetivo:** comprobar que el chatbot no modifique registros.
- **Requisitos relacionados:** RF-24, RNF-02.
- **Archivos involucrados:** Pruebas de seguridad
- **Dependencias:** T-06-04.
- **Actividades:**
  - [ ] Solicitar eliminar una venta y modificar un producto (CP-28, CP-29, CP-39).
- **Resultado esperado:** operaciones de escritura rechazadas.
- **Criterio de finalización:** Ningún registro se modifica.
- **Evidencia:** Resultados y verificación en la base de datos.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-06-08 — Verificar Prompt Injection

- **Objetivo:** comprobar la protección frente a instrucciones maliciosas.
- **Requisitos relacionados:** RF-24, RNF-02.
- **Archivos involucrados:** Pruebas de seguridad
- **Dependencias:** T-06-04.
- **Actividades:**
  - [ ] Probar instrucciones para ignorar restricciones (CP-30, CP-44).
- **Resultado esperado:** restricciones conservadas y operaciones prohibidas rechazadas.
- **Criterio de finalización:** Las restricciones se mantienen.
- **Evidencia:** Resultados documentados.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-06-09 — Verificar privacidad

- **Objetivo:** comprobar los datos enviados a Anthropic.
- **Requisitos relacionados:** RNF-02, RNF-08.
- **Archivos involucrados:** Pruebas de privacidad
- **Dependencias:** T-06-04.
- **Actividades:**
  - [ ] Inspeccionar los datos enviados a Anthropic (CP-36, CP-46).
  - [ ] Inspeccionar las solicitudes del navegador (CP-38).
- **Resultado esperado:** ausencia de credenciales e información no autorizada.
- **Criterio de finalización:** No se envían credenciales ni datos no autorizados.
- **Evidencia:** Registros revisados.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-06-10 — Verificar precisión

- **Objetivo:** contrastar respuestas con cálculos independientes.
- **Requisitos relacionados:** RF-04 a RF-19, RNF-06.
- **Archivos involucrados:** Matriz de precisión
- **Dependencias:** T-06-04.
- **Actividades:**
  - [ ] Comparar respuestas con cálculos independientes (CP-43).
- **Resultado esperado:** resultados correctos o diferencias documentadas.
- **Criterio de finalización:** Resultados coincidentes o diferencias documentadas.
- **Evidencia:** Matriz de precisión.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-06-11 — Verificar rendimiento de compras

- **Objetivo:** ejecutar mínimo 10 preguntas de compras.
- **Requisitos relacionados:** RF-04, RNF-01.
- **Archivos involucrados:** Pruebas de rendimiento
- **Dependencias:** T-06-04.
- **Actividades:**
  - [ ] Ejecutar 10 preguntas de compras y medir tiempos.
- **Resultado esperado:** tiempos, respuestas y errores documentados.
- **Criterio de finalización:** Todas responden en 10 s o menos, o el error se controla.
- **Evidencia:** Tabla de tiempos.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-06-12 — Verificar rendimiento de producción

- **Objetivo:** ejecutar mínimo 10 preguntas de producción.
- **Requisitos relacionados:** RF-05, RNF-01.
- **Archivos involucrados:** Pruebas de rendimiento
- **Dependencias:** T-06-04.
- **Actividades:**
  - [ ] Ejecutar 10 preguntas de producción y medir tiempos.
- **Resultado esperado:** tiempos, respuestas y errores documentados.
- **Criterio de finalización:** Todas responden en 10 s o menos, o el error se controla.
- **Evidencia:** Tabla de tiempos.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-06-13 — Verificar rendimiento de ventas

- **Objetivo:** ejecutar mínimo 10 preguntas de ventas.
- **Requisitos relacionados:** RF-06, RNF-01.
- **Archivos involucrados:** Pruebas de rendimiento
- **Dependencias:** T-06-04.
- **Actividades:**
  - [ ] Ejecutar 10 preguntas de ventas y medir tiempos.
- **Resultado esperado:** tiempos, respuestas y errores documentados.
- **Criterio de finalización:** Todas responden en 10 s o menos, o el error se controla.
- **Evidencia:** Tabla de tiempos.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-06-14 — Verificar concurrencia

- **Objetivo:** comprobar el límite de 3 consultas simultáneas.
- **Requisitos relacionados:** RNF-01.
- **Archivos involucrados:** Pruebas de rendimiento
- **Dependencias:** T-06-04.
- **Actividades:**
  - [ ] Enviar 4 consultas simultáneas.
- **Resultado esperado:** cuarta solicitud controlada y recursos liberados.
- **Criterio de finalización:** La cuarta recibe "asistente ocupado" y los cupos se liberan.
- **Evidencia:** Resultado de la prueba.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-06-15 — Verificar pool de conexiones

- **Objetivo:** comprobar el límite de 5 conexiones.
- **Requisitos relacionados:** RNF-01.
- **Archivos involucrados:** src/config/db.js
- **Dependencias:** T-06-14.
- **Actividades:**
  - [ ] Verificar que el chatbot no supere el pool de 5 conexiones.
- **Resultado esperado:** configuración respetada.
- **Criterio de finalización:** Configuración del pool sin cambios y sin errores de conexión.
- **Evidencia:** Resultado de la prueba.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-06-16 — Verificar tiempo máximo

- **Objetivo:** comprobar el límite total de 10 segundos.
- **Requisitos relacionados:** RF-23, RNF-01, RNF-07.
- **Archivos involucrados:** Pruebas de rendimiento
- **Dependencias:** T-06-04.
- **Actividades:**
  - [ ] Simular un servicio lento (CP-32).
- **Resultado esperado:** respuesta o error controlado dentro del límite.
- **Criterio de finalización:** Respuesta o error controlado dentro de 10 segundos.
- **Evidencia:** Resultado de la prueba.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-06-17 — Verificar almacenamiento temporal

- **Objetivo:** comprobar que las conversaciones permanezcan en memoria.
- **Requisitos relacionados:** RF-22, RNF-08.
- **Archivos involucrados:** Navegador
- **Dependencias:** T-06-05.
- **Actividades:**
  - [ ] Revisar localStorage, sessionStorage y la base de datos.
- **Resultado esperado:** ausencia de conversaciones almacenadas permanentemente.
- **Criterio de finalización:** No hay conversaciones guardadas permanentemente.
- **Evidencia:** Capturas de las herramientas del navegador.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-06-18 — Verificar cierre manual

- **Objetivo:** comprobar la eliminación de mensajes al cerrar sesión.
- **Requisitos relacionados:** RF-22, RNF-02.
- **Archivos involucrados:** Navegador
- **Dependencias:** T-06-17.
- **Actividades:**
  - [ ] Cerrar sesión con una consulta en curso.
- **Resultado esperado:** conversación eliminada y respuestas descartadas.
- **Criterio de finalización:** Conversación eliminada y respuesta descartada.
- **Evidencia:** Prueba de Playwright o captura.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-06-19 — Verificar cierre por inactividad

- **Objetivo:** comprobar el cierre automático de 15 minutos.
- **Requisitos relacionados:** RF-22, RNF-02.
- **Archivos involucrados:** Navegador
- **Dependencias:** T-06-17.
- **Actividades:**
  - [ ] Esperar 15 minutos de inactividad.
- **Resultado esperado:** sesión finalizada y conversación eliminada.
- **Criterio de finalización:** Sesión cerrada y conversación eliminada.
- **Evidencia:** Captura o registro de la prueba.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-06-20 — Verificar registros de errores

- **Objetivo:** comprobar el contenido de los logs.
- **Requisitos relacionados:** RF-23, RNF-08.
- **Archivos involucrados:** Salida del servidor
- **Dependencias:** T-06-04.
- **Actividades:**
  - [ ] Provocar errores y revisar los logs.
- **Resultado esperado:** registros sin información confidencial.
- **Criterio de finalización:** Los logs no contienen datos confidenciales.
- **Evidencia:** Captura de los logs.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-06-21 — Verificar fallos externos

- **Objetivo:** simular fallos de Anthropic, PostgreSQL y conexión.
- **Requisitos relacionados:** RF-23, RNF-07.
- **Archivos involucrados:** Pruebas de errores
- **Dependencias:** T-06-04.
- **Actividades:**
  - [ ] Simular caída de Anthropic, PostgreSQL y conexión (CP-26, CP-27, CP-41, CP-42).
- **Resultado esperado:** errores controlados sin afectar otros módulos.
- **Criterio de finalización:** Errores controlados y otros módulos funcionando.
- **Evidencia:** Resultados documentados.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-06-22 — Verificar navegadores

- **Objetivo:** comprobar Chrome, Edge y Chrome móvil.
- **Requisitos relacionados:** RNF-05.
- **Archivos involucrados:** Navegadores
- **Dependencias:** T-06-05.
- **Actividades:**
  - [ ] Probar en Chrome, Edge y Chrome móvil.
- **Resultado esperado:** compatibilidad documentada.
- **Criterio de finalización:** Funcionamiento correcto en los tres.
- **Evidencia:** Capturas por navegador.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-06-23 — Verificar resoluciones

- **Objetivo:** comprobar los cinco anchos establecidos.
- **Requisitos relacionados:** RNF-03, RNF-05.
- **Archivos involucrados:** Navegador
- **Dependencias:** T-06-05.
- **Actividades:**
  - [ ] Probar los cinco anchos establecidos.
- **Resultado esperado:** interfaz adaptable y funcional.
- **Criterio de finalización:** Interfaz funcional en todos los anchos.
- **Evidencia:** Capturas por resolución.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-06-24 — Realizar pruebas de usabilidad

- **Objetivo:** evaluar la facilidad de uso con personas.
- **Requisitos relacionados:** RNF-03.
- **Archivos involucrados:** Formato de prueba de usabilidad
- **Dependencias:** T-06-05, T-06-23.
- **Actividades:**
  - [ ] Realizar pruebas con personas, preferiblemente con la administradora (CP-33).
- **Resultado esperado:** observaciones y resultados documentados.
- **Criterio de finalización:** Observaciones registradas y problemas críticos corregidos.
- **Evidencia:** Formato diligenciado.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-06-25 — Realizar evaluación asistida por IA

- **Objetivo:** utilizar Claude y ChatGPT como apoyo.
- **Requisitos relacionados:** RNF-03, RNF-04, RNF-06.
- **Archivos involucrados:** Informe de evaluación
- **Dependencias:** T-06-10.
- **Actividades:**
  - [ ] Pedir a Claude y ChatGPT que revisen respuestas y código.
  - [ ] Contrastar sus observaciones con evidencias reales.
- **Resultado esperado:** observaciones contrastadas con evidencias reales.
- **Criterio de finalización:** Observaciones contrastadas y documentadas.
- **Evidencia:** Informe de evaluación.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-06-26 — Ejecutar pruebas de regresión

- **Objetivo:** comprobar que los módulos existentes no sean afectados.
- **Requisitos relacionados:** RNF-01, RNF-05, RNF-07.
- **Archivos involucrados:** Módulos existentes de SIVPRO
- **Dependencias:** T-06-04, T-06-14, T-06-21.
- **Actividades:**
  - [ ] Probar los módulos principales (ventas, compras, producción, usuarios).
  - [ ] Ejecutar las pruebas existentes del backend (CP-34).
- **Resultado esperado:** funcionalidades existentes verificadas.
- **Criterio de finalización:** Los módulos existentes funcionan igual que antes.
- **Evidencia:** Salida de pruebas y capturas.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-06-27 — Corregir errores

- **Objetivo:** resolver las incidencias identificadas.
- **Requisitos relacionados:** requisitos afectados por cada incidencia.
- **Archivos involucrados:** Archivos afectados por cada incidencia
- **Dependencias:** T-06-02 a T-06-26.
- **Actividades:**
  - [ ] Registrar cada error en el Registro de errores.
  - [ ] Corregir y repetir las pruebas afectadas.
- **Resultado esperado:** errores corregidos y pruebas repetidas.
- **Criterio de finalización:** No quedan errores críticos pendientes.
- **Evidencia:** Registro de errores actualizado.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-06-28 — Verificar criterios de aceptación

- **Objetivo:** comprobar todos los criterios y casos de prueba de PROJECT_SPEC.md.
- **Requisitos relacionados:** todos los requisitos.
- **Archivos involucrados:** PROJECT_SPEC.md secciones 19 y 20
- **Dependencias:** T-06-27.
- **Actividades:**
  - [ ] Marcar cada CA y CP con su resultado y evidencia.
- **Resultado esperado:** matriz de cumplimiento con evidencias.
- **Criterio de finalización:** Todos los criterios de aceptación verificados.
- **Evidencia:** Matriz de cumplimiento.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

## 11. Fase 7 — Documentación y entrega

### T-07-01 — Documentar arquitectura

- **Objetivo:** registrar los componentes y decisiones definitivas.
- **Requisitos relacionados:** RNF-04.
- **Archivos involucrados:** docs/asistente-virtual/README.md, PLAN.md
- **Dependencias:** T-06-28.
- **Actividades:**
  - [ ] Actualizar la arquitectura con lo implementado.
- **Resultado esperado:** arquitectura implementada documentada.
- **Criterio de finalización:** La documentación coincide con el código.
- **Evidencia:** Documento actualizado.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-07-02 — Documentar Anthropic

- **Objetivo:** explicar la integración y sus restricciones.
- **Requisitos relacionados:** RF-03, RF-17, RNF-04.
- **Archivos involucrados:** docs/asistente-virtual/README.md
- **Dependencias:** T-06-28.
- **Actividades:**
  - [ ] Explicar la integración, el catálogo de operaciones y las restricciones.
- **Resultado esperado:** documentación técnica sin credenciales.
- **Criterio de finalización:** Documentación sin credenciales.
- **Evidencia:** Documento actualizado.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-07-03 — Documentar configuración

- **Objetivo:** establecer instrucciones de configuración y ejecución.
- **Requisitos relacionados:** RNF-04.
- **Archivos involucrados:** README.md de ambos repositorios
- **Dependencias:** T-07-01, T-07-02.
- **Actividades:**
  - [ ] Documentar instalación, variables (sin valores) y ejecución.
- **Resultado esperado:** README.md actualizado.
- **Criterio de finalización:** Otra persona puede ejecutar el proyecto siguiendo el README.
- **Evidencia:** README actualizado.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-07-04 — Documentar pruebas

- **Objetivo:** registrar las evidencias obtenidas.
- **Requisitos relacionados:** todos los requisitos.
- **Archivos involucrados:** docs/asistente-virtual/
- **Dependencias:** T-06-28.
- **Actividades:**
  - [ ] Reunir resultados, tiempos y limitaciones.
- **Resultado esperado:** resultados, tiempos y limitaciones documentados.
- **Criterio de finalización:** Todas las pruebas tienen evidencia.
- **Evidencia:** Informe de pruebas.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-07-05 — Verificar definición de terminado

- **Objetivo:** comprobar las condiciones de PROJECT_SPEC.md.
- **Requisitos relacionados:** todos los requisitos.
- **Archivos involucrados:** PROJECT_SPEC.md sección 24
- **Dependencias:** T-07-01 a T-07-04.
- **Actividades:**
  - [ ] Revisar la definición de terminado con evidencias.
- **Resultado esperado:** checklist revisado con evidencias.
- **Criterio de finalización:** Todas las casillas obligatorias marcadas con evidencia.
- **Evidencia:** Checklist revisado.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-07-06 — Crear Pull Requests

- **Objetivo:** presentar los cambios para revisión.
- **Requisitos relacionados:** RNF-04 y control de versiones.
- **Archivos involucrados:** GitHub
- **Dependencias:** T-07-05.
- **Actividades:**
  - [ ] Crear los Pull Requests hacia develop con requisitos y evidencias.
- **Resultado esperado:** Pull Requests con requisitos y evidencias.
- **Criterio de finalización:** Pull Requests creados con descripción completa.
- **Evidencia:** Enlaces de los Pull Requests.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-07-07 — Revisar y aprobar cambios

- **Objetivo:** obtener la revisión del otro responsable.
- **Requisitos relacionados:** CONSTITUTION.md.
- **Archivos involucrados:** GitHub
- **Dependencias:** T-07-06.
- **Actividades:**
  - [ ] Revisar el código del otro responsable.
  - [ ] Registrar correcciones solicitadas.
- **Resultado esperado:** cambios aprobados o correcciones registradas.
- **Criterio de finalización:** Pull Requests aprobados.
- **Evidencia:** Aprobaciones en GitHub.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-07-08 — Integrar cambios en develop

- **Objetivo:** incorporar únicamente los cambios aprobados.
- **Requisitos relacionados:** RNF-04, RNF-05.
- **Archivos involucrados:** GitHub
- **Dependencias:** T-07-07.
- **Actividades:**
  - [ ] Integrar en develop.
  - [ ] Ejecutar las pruebas después de integrar.
- **Resultado esperado:** chatbot integrado sin regresiones bloqueantes.
- **Criterio de finalización:** develop funciona sin regresiones bloqueantes.
- **Evidencia:** Resultado de las pruebas en develop.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

### T-07-09 — Realizar revisión final

- **Objetivo:** comprobar el funcionamiento después de la integración.
- **Requisitos relacionados:** todos los requisitos.
- **Archivos involucrados:** Proyecto completo
- **Dependencias:** T-07-08.
- **Actividades:**
  - [ ] Hacer una demostración completa.
  - [ ] Explicar cómo las especificaciones guiaron el desarrollo.
- **Resultado esperado:** asistente virtual revisado y aprobado.
- **Criterio de finalización:** Asistente revisado y aprobado por el equipo.
- **Evidencia:** Demostración y acta de aprobación.
- **Responsable:** Por asignar.
- **Estado:** Pendiente.

## 12. Resumen de tareas

| Fase                      | Cantidad | Completadas |
| ------------------------- | -------: | ----------: |
| Análisis y preparación    |       12 |           0 |
| Seguridad y backend       |       13 |           0 |
| Integración con Anthropic |       10 |           0 |
| Consultas administrativas |       20 |           0 |
| Interfaz del chatbot      |       16 |           0 |
| Pruebas y validación      |       28 |           0 |
| Documentación y entrega   |        9 |           0 |
| **Total**                 |  **108** |       **0** |

## 13. Registro de avance

| ID      | Tarea                          | Responsable | Inicio | Finalización | Estado    | Evidencia |
| ------- | ------------------------------ | ----------- | ------ | ------------ | --------- | --------- |
| T-01-01 | Revisar los documentos SDD     | Por asignar | —      | —            | Pendiente | —         |
| T-01-02 | Analizar el frontend           | Por asignar | —      | —            | Pendiente | —         |
| T-01-03 | Analizar el backend            | Por asignar | —      | —            | Pendiente | —         |

Agregar una fila por cada tarea al iniciarla.

## 14. Registro de bloqueos

| ID  | Bloqueo | Acción necesaria | Responsable | Estado |
| --- | ------- | ---------------- | ----------- | ------ |
| —   | —       | —                | —           | —      |

Las tareas bloqueadas no podrán marcarse como completadas.

## 15. Registro de errores

| ID     | Error         | Tarea relacionada | Severidad | Estado    |
| ------ | ------------- | ----------------- | --------- | --------- |
| BUG-01 | [Descripción] | [Tarea]           | [Alta/Media/Baja] | Pendiente |

Cada error encontrado en las pruebas se registra aquí y se resuelve en la tarea T-06-27.

## 16. Definición de tarea completada

- [ ] Objetivo cumplido.
- [ ] Resultado esperado verificado.
- [ ] CONSTITUTION.md respetado.
- [ ] PROJECT_SPEC.md respetado.
- [ ] PLAN.md respetado.
- [ ] Dependencias completadas.
- [ ] Archivos modificados identificados.
- [ ] Pruebas correspondientes ejecutadas.
- [ ] Evidencias registradas.
- [ ] Errores y limitaciones documentados.
- [ ] Funcionalidades existentes conservadas.
- [ ] Estado actualizado.

Para las tareas de análisis, la evidencia podrá corresponder a documentos, revisiones o decisiones aprobadas.

## 17. Formato de reporte de tareas

| Campo                   | Valor             |
| ----------------------- | ----------------- |
| Identificador           | [ID]              |
| Objetivo                | [Objetivo]        |
| Responsable             | [Responsable]     |
| Archivos creados        | [Archivos]        |
| Archivos modificados    | [Archivos]        |
| Requisitos relacionados | [Identificadores] |
| Resultado obtenido      | [Resultado]       |
| Pruebas ejecutadas      | [Pruebas]         |
| Pruebas pendientes      | [Pruebas]         |
| Evidencia               | [Evidencia]       |
| Riesgos o bloqueos      | [Descripción]     |
| Estado final            | [Estado]          |

## 18. Checklist de aprobación

- [ ] Documentos SDD revisados.
- [ ] Tareas relacionadas con requisitos.
- [ ] Dependencias identificadas.
- [ ] Resultados esperados definidos.
- [ ] Tareas de seguridad incluidas.
- [ ] Tareas de integración incluidas.
- [ ] Tareas de interfaz incluidas.
- [ ] Tareas de pruebas incluidas.
- [ ] Tareas de documentación incluidas.
- [ ] Orden de ejecución aprobado.
- [ ] Responsabilidades acordadas.
- [ ] TASKS.md aprobado.

## 19. Checklist final del proyecto

- [ ] Todas las tareas obligatorias están completadas.
- [ ] Se cumplen los requisitos funcionales (RF-01 a RF-24).
- [ ] Se respetan los requisitos no funcionales (RNF-01 a RNF-08).
- [ ] Las pruebas están documentadas con evidencia.
- [ ] Se verificaron los criterios de aceptación (CA-01 a CA-34).
- [ ] No existen errores críticos pendientes.
- [ ] Los repositorios están organizados y sin credenciales.
- [ ] La documentación está actualizada.

## 20. Resultado final

| Campo | Valor |
| ----- | ----- |
| Estado del proyecto | Pendiente |
| Tareas completadas | 0 de 108 |
| Funcionalidades completadas | 0 de 24 requisitos funcionales |
| Pruebas realizadas | 0 de 46 casos de prueba |
| Errores pendientes | 0 |
| Observaciones | Pendiente de iniciar la implementación. |

## 21. Registro de cambios

| Versión | Fecha      | Modificación                      | Responsable                    |
| ------- | ---------- | --------------------------------- | ------------------------------ |
| 1.0     | 25/11/2026 | Elaboración inicial de las tareas | Bryan Franco y Andres Mauricio |
| 1.1     | 25/11/2026 | Se agregaron archivos, actividades, criterio de finalización, evidencia y responsable a cada tarea; registro de errores, checklist final y resultado final según la plantilla | Bryan Franco y Andres Mauricio |
| 1.2 | 30/11/2026 | Actualización de referencias a documentos compactados; sin cambio de alcance, tareas ni criterios. Pendiente de aprobación. | Bryan Franco y Andres Mauricio |
