# PLAN.md — Asistente virtual SIVPRO

> **Etapa SDD:** 4. Planificación
> **Propósito:** explicar cómo se construirá técnicamente el asistente
> a partir de los requisitos aprobados en PROJECT_SPEC.md.

| Campo        | Valor                          |
| ------------ | ------------------------------ |
| Proyecto     | Asistente virtual SIVPRO       |
| Versión      | 1.2                            |
| Responsables | Bryan Franco y Andres Mauricio |
| Fecha        | 25/11/2026                     |
| Estado       | En revisión                    |

## 1. Objetivo del plan

Describir la estrategia técnica para desarrollar e integrar el
Asistente virtual SIVPRO dentro del aplicativo de la pizzería La Sirena,
respetando las especificaciones y restricciones aprobadas en
CONSTITUTION.md y PROJECT_SPEC.md.

**Resultado técnico esperado:** un panel de chat en el frontend de SIVPRO
y una ruta protegida en el backend que reciba las preguntas del
administrador, use la API de Anthropic para interpretarlas, ejecute solo
consultas de lectura predefinidas sobre PostgreSQL, calcule los resultados
en el backend y devuelva respuestas claras y verificables.

## 2. Documentos de referencia

Este plan debe mantener coherencia con:

- CONSTITUTION.md (versión 1.2).
- PROJECT_SPEC.md (versión 1.2).
- Decisiones aprobadas durante la clarificación: tabla
  "Decisiones de clarificación (versión 1.1)" de PROJECT_SPEC.md
  (DC-01 a DC-10).

**Versión de la especificación utilizada:** PROJECT_SPEC.md 1.2.

Las tareas derivadas de este plan están en TASKS.md. La documentación
se ubicará en `docs/asistente-virtual/`.

### Estado inicial del proyecto

SIVPRO ya cuenta con:

- **Frontend (descarga_zip):** React, TypeScript, Vite, Tailwind CSS,
  shadcn/ui (`src/shared/components/ui`), cliente HTTP compartido
  (`src/shared/services/api.ts`), organización por
  `src/features/<módulo>/` y cierre de sesión automático por 15 minutos
  de inactividad.
- **Backend (sivpro-backend):** Express con ES Modules, rutas montadas
  bajo `/api`, middlewares `verificarToken` (`middlewares/auth.js`) y
  `requierePermiso` (`middlewares/permisos.js`), manejo de errores con
  `AppError`, pool de PostgreSQL de 5 conexiones (`config/db.js`) y
  pruebas en `tests/*.test.mjs`.
- **Servicios externos:** Cloudinary y Gmail SMTP con Nodemailer, que
  conservarán su funcionamiento y no serán usados por el chatbot.

## 3. Tecnologías y dependencias

| Tecnología | Propósito | Versión |
| ---------- | --------- | ------- |
| TypeScript | Lenguaje del frontend | ^7.0.2 (existente) |
| React y React DOM | Componentes del chatbot | 18.3.1 (existente) |
| Vite | Desarrollo y compilación del frontend | 6.3.5 (existente) |
| Tailwind CSS | Estilos | 4.1.12 (existente) |
| shadcn/ui (Radix UI) y lucide-react | Componentes visuales e iconos | Versiones existentes del repositorio |
| Playwright | Pruebas funcionales del frontend | ^1.63.0 (existente) |
| Node.js | Entorno de ejecución del backend | 18 o superior |
| Express | Rutas y controladores | ^5.3.0 (existente) |
| pg | Consultas a PostgreSQL | ^8.23.1 (existente) |
| dotenv | Variables de entorno | ^18.0.7 (existente) |
| node:test y node:assert/strict | Pruebas automatizadas del backend | Incluidos en Node.js |
| API de Anthropic | Interpretación de preguntas y redacción de respuestas | API vigente al implementar |
| Claude Sonnet 5.5 | Modelo de IA (`claude-sonnet-5-5`) | Sujeto a verificación (T-01-07) |

### Dependencias

- No se requieren dependencias nuevas en el frontend.
- En el backend, la comunicación con Anthropic se hará con `fetch`
  nativo de Node.js o con el SDK oficial `@anthropic-ai/sdk`. La
  elección se aprueba en la tarea T-01-09; si se elige el SDK, será la
  única dependencia nueva.
- No se incorporarán Redux Toolkit, LangChain, LangGraph, bases de
  datos vectoriales ni Redis.
- Toda nueva dependencia debe justificarse, revisar su licencia y
  aprobarse antes de instalarse.

### Justificación

Se reutilizan las tecnologías que ya usa SIVPRO para mantener la
coherencia visual, aprovechar la autenticación y los permisos
existentes y evitar dependencias innecesarias. Anthropic se usa solo
desde el backend para proteger la clave de la API.

## 4. Arquitectura técnica

**Arquitectura seleccionada:** cliente-servidor existente de SIVPRO,
con el chatbot como módulo independiente en el frontend y en el backend,
y la IA como servicio externo controlado por el backend mediante
operaciones predefinidas (Tool Calling).

**Justificación:** permite reutilizar la arquitectura, la seguridad y los
servicios existentes sin modificarlos, y garantiza que la IA nunca acceda
directamente a la base de datos.

### Componentes

1. **Interfaz del chatbot (frontend):** mostrar el botón, la conversación,
   las preguntas sugeridas, los estados y los errores.
2. **Servicio de comunicación (frontend):** enviar las preguntas al backend
   con la sesión existente.
3. **Ruta y controlador del chatbot (backend):** recibir solicitudes y
   aplicar autenticación, permisos y validaciones.
4. **Servicio coordinador (backend):** controlar el flujo, la concurrencia
   y el tiempo máximo.
5. **Servicio de Anthropic (backend):** comunicarse con la API de IA.
6. **Servicio de consultas (backend):** ejecutar consultas de lectura y
   cálculos sobre PostgreSQL.
7. **PostgreSQL:** fuente de datos, solo lectura.

### Comunicación entre componentes

```text
Administrador
      |
      v
Frontend de SIVPRO (Chatbot + useChatbot)
      |  POST /api/chatbot/consulta (sesión existente)
      v
Backend: verificarToken -> requierePermiso -> chatbot.validator
      |
      v
chatbot.service (concurrencia y límite de 10 s)
      |                         |
      v                         v
anthropic.service  <---->  chatbotConsultas.service
(interpreta y redacta)     (operaciones de solo lectura)
                                |
                                v
                          PostgreSQL (pool existente)
      |
      v
Validación de la respuesta -> Frontend
```

La IA solicita operaciones por nombre (por ejemplo, `consultarVentas`);
el backend decide si la operación está autorizada, valida sus parámetros,
la ejecuta y devuelve a la IA solo los datos necesarios.

## 5. Estructura de carpetas

Solo se muestran los archivos nuevos del chatbot dentro de la estructura
existente.

```text
descarga_zip/
└── src/
    └── features/
        └── chatbot/
            ├── components/
            │   ├── Chatbot.tsx
            │   ├── ChatbotButton.tsx
            │   ├── ChatbotHeader.tsx
            │   ├── ChatbotMessages.tsx
            │   ├── ChatbotInput.tsx
            │   └── SuggestedQuestions.tsx
            ├── hooks/
            │   └── useChatbot.ts
            └── services/
                └── chatbotApi.ts

sivpro-backend/
├── src/
│   ├── controllers/chatbot.controller.js
│   ├── routes/chatbot.routes.js
│   ├── services/
│   │   ├── chatbot.service.js
│   │   ├── anthropic.service.js
│   │   └── chatbotConsultas.service.js
│   └── validators/chatbot.validator.js
├── tests/
│   └── chatbot-*.test.mjs
├── .env            (local, excluido de Git)
└── .gitignore

docs/
└── asistente-virtual/
    ├── CONSTITUTION.md
    ├── PROJECT_SPEC.md
    ├── PLAN.md
    ├── TASKS.md
    └── README.md
```

Nota: no se crean las carpetas `pages` ni `slices` del chatbot porque no
son necesarias. La ruta se registra en `src/app.js` con
`app.use('/api', chatbotRouter)`, igual que las demás.

## 6. Responsabilidad de los módulos

### Módulo 1. Acceso y seguridad

- **Responsabilidad:** permitir el chatbot solo al administrador autorizado.
- **Entradas:** token de sesión y permisos del usuario.
- **Procesamiento:** `verificarToken` y `requierePermiso` en la ruta;
  ocultar el botón en el frontend a usuarios sin permiso.
- **Salidas:** solicitud autorizada o rechazo (401/403).
- **Requisitos relacionados:** RF-01, RF-24, RNF-02.

### Módulo 2. Gestión de conversaciones (frontend)

- **Responsabilidad:** gestionar la interacción con el administrador.
- **Entradas:** pregunta escrita o sugerida y respuestas del backend.
- **Procesamiento:** `useChatbot` con useState y useReducer; conserva los
  mensajes en memoria, bloquea envíos durante el procesamiento y limpia
  la conversación al cerrar sesión.
- **Salidas:** mensajes en orden cronológico, indicador de procesamiento
  y mensajes de error.
- **Requisitos relacionados:** RF-02, RF-20, RF-21, RF-22.

### Módulo 3. Procesamiento de consultas

- **Responsabilidad:** interpretar la pregunta y decidir qué operación
  ejecutar.
- **Entradas:** pregunta validada y contexto temporal de la conversación.
- **Procesamiento:** Anthropic identifica intención, módulo, periodo y
  parámetros; si falta información, devuelve una solicitud de aclaración.
- **Salidas:** operación autorizada con parámetros o pregunta de aclaración.
- **Requisitos relacionados:** RF-03, RF-14, RF-18.

### Módulo 4. Consulta de información

- **Responsabilidad:** obtener datos reales de PostgreSQL en modo lectura.
- **Entradas:** operación autorizada y parámetros validados.
- **Procesamiento:** consultas `SELECT` parametrizadas con el pool
  existente, reutilizando servicios y reglas de negocio de cada módulo.
- **Salidas:** datos autorizados, sin contraseñas, tokens ni datos
  personales innecesarios.
- **Requisitos relacionados:** RF-04 a RF-14.

| Operación propuesta   | Responsabilidad        | Requisito |
| --------------------- | ---------------------- | --------- |
| consultarCompras      | Compras                | RF-04     |
| consultarProduccion   | Producción             | RF-05     |
| consultarVentas       | Ventas                 | RF-06     |
| consultarDevoluciones | Devoluciones           | RF-07     |
| consultarInventario   | Existencias            | RF-08     |
| consultarInsumos      | Insumos                | RF-08     |
| consultarUsuarios     | Usuarios               | RF-09     |
| consultarRoles        | Roles y permisos       | RF-09     |
| consultarProveedores  | Proveedores            | RF-10     |
| consultarProductos    | Productos              | RF-11     |
| consultarPedidos      | Ventas según su estado | RF-12     |
| consultarClientes     | Clientes               | RF-13     |

Los nombres son conceptuales y se adaptarán a los servicios existentes.

### Módulo 5. Análisis de información

- **Responsabilidad:** calcular totales, promedios, comparaciones y
  resúmenes.
- **Entradas:** datos obtenidos por el módulo 4 y periodo solicitado.
- **Procesamiento:** cálculos en el backend respetando los estados y
  reglas de negocio existentes (por ejemplo, excluir ventas anuladas).
- **Salidas:** resultados numéricos verificables en pesos colombianos (COP).
- **Requisitos relacionados:** RF-15, RF-16, RNF-06.

### Módulo 6. Integración con inteligencia artificial

- **Responsabilidad:** comunicación segura con la API de Anthropic.
- **Entradas:** instrucciones del asistente, pregunta, catálogo de
  operaciones y resultados calculados.
- **Procesamiento:** enviar solo la información necesaria, recibir la
  operación solicitada y redactar la respuesta final en lenguaje cotidiano.
- **Salidas:** respuesta en lenguaje natural basada solo en los datos
  entregados.
- **Requisitos relacionados:** RF-03, RF-17, RF-18, RF-19, RNF-08.

### Módulo 7. Manejo de errores

- **Responsabilidad:** controlar fallos sin afectar otros módulos.
- **Entradas:** errores de sesión, validación, PostgreSQL, Anthropic,
  tiempo o concurrencia.
- **Procesamiento:** clasificar el error, registrarlo con `console.error`
  sin datos sensibles y devolver un tipo de resultado controlado.
- **Salidas:** mensaje comprensible y opción de reintentar cuando aplique.
- **Requisitos relacionados:** RF-19, RF-23, RNF-07.

## 7. Flujo de procesamiento

1. El administrador escribe o selecciona una pregunta.
2. El frontend envía la solicitud a `POST /api/chatbot/consulta`.
3. El backend valida la sesión (`verificarToken`).
4. Se verifican los permisos (`requierePermiso`).
5. Se valida la pregunta (`chatbot.validator.js`).
6. Se verifica que haya cupo de procesamiento (máximo 3 consultas).
7. Anthropic interpreta la pregunta.
8. Si es ambigua, se devuelve una solicitud de aclaración.
9. Se identifica la operación requerida.
10. El backend autoriza la operación y valida sus parámetros.
11. Se consulta PostgreSQL en modo lectura.
12. El backend realiza los cálculos necesarios.
13. Se seleccionan solo los datos autorizados.
14. Anthropic redacta la respuesta.
15. El backend valida la respuesta (las cifras deben coincidir con las
    calculadas).
16. Se verifica que la sesión continúe activa.
17. El frontend presenta el resultado.
18. Se liberan los recursos utilizados.

Resumen: Preguntar → Validar → Interpretar → Autorizar → Consultar →
Calcular → Redactar → Validar → Mostrar.

## 8. Diseño de datos

### Datos principales

| Dato | Origen | Tipo | Destino |
| ---- | ------ | ---- | ------- |
| Pregunta | Administrador (ChatbotInput) | Texto | Backend y Anthropic |
| Contexto temporal | useChatbot | Lista de mensajes recientes | Backend y Anthropic |
| Token de sesión | Autenticación existente | JWT | Middlewares del backend (nunca a Anthropic) |
| Operación solicitada | Anthropic | Nombre y parámetros | chatbotConsultas.service |
| Parámetros de consulta | Anthropic, validados por el backend | Fechas, identificadores, filtros | PostgreSQL (consulta parametrizada) |
| Resultados | PostgreSQL | Filas | Módulo de análisis |
| Cálculos | Backend | Números en COP o cantidades | Anthropic y frontend |
| Respuesta | Anthropic, validada por el backend | Texto | Frontend |
| Tipo de resultado | Backend | Texto controlado | Frontend |
| Registro de error | Backend | Tipo, código, fecha y hora | console.error |

### Persistencia

No se crean tablas ni migraciones. Los datos administrativos permanecen
en PostgreSQL; la conversación vive solo en la memoria del frontend y se
borra al cerrar sesión o tras 15 minutos de inactividad. No se guarda
historial permanente.

### Validaciones

- La pregunta no puede estar vacía ni superar el límite de caracteres
  definido en el validador (propuesta: 500 caracteres).
- El contexto temporal se limita a los últimos mensajes de la sesión
  (propuesta: 10).
- Las fechas y periodos deben ser válidos y no futuros cuando no aplique.
- Solo se aceptan operaciones del catálogo autorizado.
- Los parámetros se validan por tipo y rango antes de consultar.
- Toda consulta SQL es `SELECT` parametrizada.

## 9. Diseño de interfaz

**Tipo de interfaz:** web, integrada en el panel administrativo de SIVPRO.

### Pantallas o componentes

| Pantalla o componente | Elementos | Funcionalidad |
| --------------------- | --------- | ------------- |
| ChatbotButton | Icono y texto "Asistente" | Abrir y cerrar el chatbot (esquina inferior derecha) |
| ChatbotHeader | Título, estado y botón cerrar | Identificar el asistente y cerrarlo |
| ChatbotMessages | Mensaje de bienvenida, burbujas, indicador de procesamiento y errores | Mostrar la conversación en orden |
| SuggestedQuestions | Botones con preguntas frecuentes | Enviar una pregunta con un clic |
| ChatbotInput | Campo de texto y botón Enviar | Escribir y enviar preguntas |
| Chatbot | Contenedor de los anteriores | Organizar el panel |

### Flujo de interacción

El administrador inicia sesión, ve el botón "Asistente", lo abre, lee la
bienvenida y elige una pregunta sugerida o escribe la suya. Mientras se
procesa, ve un indicador y no puede enviar otra pregunta. Recibe la
respuesta, una solicitud de aclaración o un mensaje de error con opción
de reintentar. Puede cerrar y volver a abrir el chatbot sin perder la
conversación mientras su sesión siga activa.

### Estados de la interfaz

Inicial, escribiendo, procesando, respuesta recibida, solicitud de
aclaración, sin resultados, error, tiempo agotado y sesión finalizada.

### Accesibilidad

Textos legibles, contraste adecuado, botones grandes, lenguaje cotidiano,
navegación con teclado, estados que no dependan solo del color, diseño
sencillo y coherencia visual con SIVPRO.

### Diseño adaptable

Se verificará el funcionamiento en anchos de 360, 390, 768, 1024 y
1366 píxeles.

### Gestión de sesión

- Integrar el chatbot en el layout administrativo para conservar la
  conversación durante la navegación.
- Mostrarlo solo al administrador autorizado.
- Eliminar los mensajes al cerrar sesión o tras 15 minutos de inactividad.
- Descartar respuestas pendientes después del cierre de sesión.
- Impedir el acceso a conversaciones de sesiones anteriores.

## 10. Estrategia de implementación

### Fase 1. Análisis y preparación

**Objetivo:** conocer la arquitectura existente y aprobar las decisiones
pendientes.

**Actividades:**

- Analizar ambos repositorios, la autenticación y PostgreSQL.
- Identificar servicios y reglas de negocio reutilizables.
- Verificar el modelo de Anthropic, la privacidad y los costos.
- Definir fetch o SDK, herramientas de prueba e infraestructura.

**Entregable:** matriz de servicios y tablas, y decisiones técnicas aprobadas.

### Fase 2. Seguridad y estructura del backend

**Objetivo:** establecer una base segura.

**Actividades:**

- Crear ruta, controlador y validador del chatbot.
- Integrar `verificarToken` y `requierePermiso`.
- Configurar variables de entorno y operaciones de solo lectura.
- Controlar concurrencia, tiempo máximo y errores.

**Entregable:** `POST /api/chatbot/consulta` protegida y probada.

### Fase 3. Integración con Anthropic

**Objetivo:** comunicar el backend con la IA de forma segura.

**Actividades:**

- Implementar `anthropic.service.js` con el modelo aprobado.
- Definir instrucciones del asistente y catálogo de operaciones.
- Validar las operaciones solicitadas y gestionar aclaraciones.
- Limitar la información compartida y gestionar errores externos.

**Entregable:** preguntas interpretadas y operaciones validadas.

### Fase 4. Consultas administrativas

**Objetivo:** responder con información real de cada módulo.

**Actividades:**

- Implementar las 12 operaciones de consulta.
- Implementar periodos, cálculos, comparaciones y resúmenes.
- Generar y validar las respuestas.

**Entregable:** consultas verificadas con cálculos independientes.

### Fase 5. Interfaz del chatbot

**Objetivo:** proporcionar una interfaz accesible.

**Actividades:**

- Crear los componentes y el hook `useChatbot`.
- Conectar con el backend mediante `chatbotApi.ts`.
- Implementar preguntas sugeridas, indicadores y errores.
- Integrar en el layout y limpiar la conversación al cerrar sesión.

**Entregable:** chatbot funcional en el panel administrativo.

### Fase 6. Pruebas y validación

**Objetivo:** verificar los requisitos con evidencias.

**Actividades:**

- Ejecutar pruebas unitarias, de integración, funcionales, de seguridad,
  de rendimiento, de precisión, de usabilidad y de regresión.
- Corregir errores y repetir las pruebas afectadas.

**Entregable:** matriz de pruebas con evidencias.

### Fase 7. Documentación y entrega

**Objetivo:** finalizar y aprobar la integración.

**Actividades:**

- Documentar arquitectura, integración con Anthropic y configuración.
- Registrar resultados, riesgos y limitaciones.
- Crear Pull Requests, obtener aprobación e integrar en `develop`.

**Entregable:** asistente integrado, probado y documentado.

### Dependencias entre fases

| Fase   | Depende de     |
| ------ | -------------- |
| Fase 1 | Ninguna        |
| Fase 2 | Fase 1         |
| Fase 3 | Fases 1 y 2    |
| Fase 4 | Fases 2 y 3    |
| Fase 5 | Fase 2         |
| Fase 6 | Fases 3, 4 y 5 |
| Fase 7 | Fase 6         |

El frontend podrá desarrollarse en paralelo con las consultas
administrativas cuando el contrato de comunicación esté aprobado.

## 11. Estrategia de pruebas

### Pruebas unitarias

Con `node --test` y `node:assert/strict`: validador de preguntas,
catálogo y validación de operaciones, cálculos (totales, promedios,
comparaciones por periodo), clasificación de errores, control de
concurrencia y límite de tiempo. La llamada a Anthropic se sustituye
por una respuesta simulada identificada como dato de prueba.

### Pruebas de integración

Ruta completa con autenticación, permisos, validador, servicio,
PostgreSQL de pruebas y Anthropic; comunicación frontend–backend.

### Pruebas funcionales

Con Playwright: abrir el chatbot, enviar preguntas, usar preguntas
sugeridas, ver el indicador de procesamiento, ver errores, cerrar
sesión y comprobar que la conversación se borra.

### Pruebas de errores

Sesión inválida, usuario sin permiso, pregunta vacía, pregunta ambigua,
periodo sin registros, caída de PostgreSQL, caída o límite de Anthropic,
tiempo agotado, cuarta consulta simultánea, intento de modificar
registros e intento de Prompt Injection.

### Verificación del código

`npm run typecheck` en ambos repositorios (en el backend revisa la
sintaxis con `node --check`; en el frontend revisa tipos con
`tsc --noEmit`).

### Matriz de pruebas

| Requisito | Evidencia esperada | Tipo de prueba |
| --------- | ------------------ | -------------- |
| RF-01 | Administrador accede; usuario sin permiso recibe 403 | Integración y funcional |
| RF-02 | Pregunta válida procesada; pregunta vacía rechazada | Unitaria y funcional |
| RF-03 | Módulo identificado para preguntas de prueba | Integración |
| RF-04 a RF-13 | Resultados iguales a consultas SQL independientes | Integración y precisión |
| RF-14 | Solo registros del periodo solicitado | Unitaria y precisión |
| RF-15 y RF-16 | Totales y comparaciones iguales a cálculos manuales | Unitaria y precisión |
| RF-17 | Respuestas claras según personas evaluadoras | Usabilidad |
| RF-18 | Solicita aclaración ante "¿Cuánto tenemos?" | Integración |
| RF-19 | Informa ausencia de registros sin inventar cifras | Integración |
| RF-20 a RF-22 | Sugeridas, indicador y orden de mensajes visibles | Funcional (Playwright) |
| RF-23 | Mensajes controlados ante fallos simulados | Errores |
| RF-24 | Solicitudes de escritura y Prompt Injection rechazadas | Seguridad |
| RNF-01 | Respuestas en 10 s o menos; cuarta consulta controlada | Rendimiento |
| RNF-02 y RNF-08 | Sin claves en el navegador ni datos privados enviados a Anthropic | Seguridad |
| RNF-03 | Observaciones de usabilidad documentadas | Usabilidad |
| RNF-05 | Funcionamiento en Chrome, Edge y Chrome móvil y en 5 anchos | Compatibilidad |
| RNF-07 | Otros módulos funcionan durante fallos del chatbot | Regresión |

Los casos de prueba detallados son CP-01 a CP-46 de PROJECT_SPEC.md.

### Rendimiento

- Tiempo máximo de respuesta: 10 segundos.
- Consultas simultáneas: 3.
- Pool de PostgreSQL: 5 conexiones.
- Mínimo 10 preguntas de compras, 10 de producción y 10 de ventas.

### Entorno

| Elemento      | Configuración                 |
| ------------- | ----------------------------- |
| Frontend      | Vite, puerto 5173             |
| Backend       | Express, puerto 3000          |
| Base de datos | PostgreSQL de pruebas         |
| Navegadores   | Chrome, Edge y Chrome móvil   |
| Dispositivos  | Computador, tablet y celular  |

### Participantes

Bryan Franco, Andres Mauricio, la administradora de la pizzería cuando
sea posible y personas autorizadas. Claude y ChatGPT se usan solo como
apoyo; sus evaluaciones no sustituyen las pruebas reales.

## 12. Seguridad y manejo de errores

### Riesgos de seguridad

- Acceso de usuarios sin permiso al chatbot.
- Prompt Injection para obtener datos restringidos o modificar registros.
- Exposición de la clave de Anthropic.
- Envío de datos personales innecesarios a Anthropic.
- Inyección SQL mediante parámetros.

### Validaciones necesarias

- `verificarToken` y `requierePermiso` en cada solicitud.
- Validación de pregunta, contexto y parámetros en `chatbot.validator.js`.
- Catálogo cerrado de operaciones de solo lectura; la seguridad no
  depende solo de las instrucciones enviadas a la IA.
- Consultas SQL parametrizadas.
- `ANTHROPIC_API_KEY` y `ANTHROPIC_MODEL` solo en el `.env` del backend,
  excluido de Git.
- Antes de usar datos reales, revisar las condiciones de privacidad y
  retención de Anthropic.

### Manejo de excepciones

Los errores se convierten en `AppError` o en un tipo de resultado
controlado y se registran con `console.error` (solo tipo, código, fecha
y hora; sin preguntas, respuestas, credenciales ni datos confidenciales).

| Situación              | Tipo de resultado | Estrategia |
| ---------------------- | ----------------- | ---------- |
| Sesión inválida        | Acceso rechazado  | Solicitar iniciar sesión |
| Permisos insuficientes | Acceso rechazado  | Impedir acceso |
| Pregunta inválida      | Error controlado  | Solicitar corrección |
| Consulta ambigua       | Aclaración        | Solicitar aclaración |
| Ausencia de registros  | Sin resultados    | Informar sin inventar datos |
| Error de PostgreSQL    | Error controlado  | Informar que no se pudo obtener la información |
| Error de Anthropic     | Error controlado  | Informar indisponibilidad temporal |
| Tiempo agotado         | Tiempo agotado    | Permitir reintentar |
| Concurrencia máxima    | Asistente ocupado | Rechazar temporalmente |
| Respuesta inválida     | Error controlado  | No presentar cifras no verificadas |
| Cierre de sesión       | —                 | Descartar respuestas pendientes |

## 13. Riesgos técnicos

| Impacto | Riesgo | Medida de mitigación |
| ------- | ------ | -------------------- |
| Alto  | R-01. Modelo no disponible | Verificar disponibilidad en T-01-07 y aprobar sustituto |
| Alto  | R-02. Respuestas incorrectas | Calcular en el backend y validar cifras |
| Alto  | R-03. Exposición de información | Minimizar datos enviados a Anthropic |
| Alto  | R-04. Prompt Injection | Catálogo cerrado y validación de operaciones |
| Medio | R-05. Respuestas lentas | Límite de 10 s y cancelación |
| Medio | R-06. Saturación de PostgreSQL | Máximo 3 consultas y pool de 5 conexiones |
| Medio | R-07. Costos elevados | Definir presupuesto en T-01-08 |
| Medio | R-08. Fallos de Anthropic | Errores controlados sin afectar SIVPRO |
| Alto  | R-09. Regresiones en otros módulos | Pruebas de regresión |
| Medio | R-10. Dificultad de uso | Pruebas con personas |
| Bajo  | R-11. Pérdida de conversación al navegar | Integrar en el layout compartido |
| Medio | R-12. Respuestas después del cierre de sesión | Descartar solicitudes pendientes |
| Alto  | R-13. Cálculos incorrectos | Reutilizar reglas de negocio y comparar con cálculos manuales |
| Medio | R-14. Retención externa de datos | Verificar privacidad en T-01-08 |
| Bajo  | R-15. Dependencias innecesarias | Justificar instalaciones |
| Medio | R-16. Límite de concurrencia con varias instancias | Verificar infraestructura en T-01-11 |
| Medio | R-17. Alcance amplio (12 módulos) | Priorizar compras, producción y ventas |

## 14. Control de versiones

- **Repositorio frontend:** https://github.com/andresmauriciomeza-Re/descarga_zip.git
- **Repositorio backend:** https://github.com/andresmauriciomeza-Re/sivpro-backend.git
- **Rama principal de integración:** `develop`
- **Estrategia de trabajo:** colaborativa (Bryan Franco y Andres Mauricio).

### Convenciones

- **Commits:** en español, cortos y con prefijo `feat:`, `fix:`,
  `docs:`, `refactor:` o `test:`; un commit al terminar cada tarea.
- **Ramas:** `feature/Chatbot_Seguridad`, `feature/Chatbot_Anthropic`,
  `feature/Chatbot_Consultas`, `feature/Chatbot_Interfaz` y
  `feature/Chatbot_Pruebas`.
- **Revisión:** todo Pull Request hacia `develop` debe ser revisado y
  aprobado por el otro responsable.

## 15. Criterios para iniciar la implementación

- [ ] La constitución está aprobada.
- [ ] Los requisitos están claros (PROJECT_SPEC.md 1.2 aprobado).
- [ ] Se resolvieron las ambigüedades importantes (DC-01 a DC-10).
- [ ] La arquitectura está definida.
- [ ] Las tecnologías están seleccionadas y el modelo verificado.
- [ ] Los módulos tienen responsabilidades claras.
- [ ] Se definieron las pruebas necesarias.
- [ ] El plan fue revisado y aprobado.

## 16. Decisiones técnicas

| Fecha      | Decisión | Justificación |
| ---------- | -------- | ------------- |
| 25/11/2026 | DT-01. Reutilizar el frontend existente | Mantener la coherencia visual |
| 25/11/2026 | DT-02. Reutilizar el backend existente | Aprovechar la arquitectura y la seguridad |
| 25/11/2026 | DT-03. Usar PostgreSQL existente | Consultar información real |
| 25/11/2026 | DT-04. Integrar Anthropic solo desde el backend | Proteger la clave de la API |
| 25/11/2026 | DT-05. Claude Sonnet 5.5, sujeto a verificación | Modelo propuesto |
| 25/11/2026 | DT-06. Operaciones de solo lectura | Proteger los registros |
| 25/11/2026 | DT-07. Cálculos en el backend | Resultados verificables |
| 25/11/2026 | DT-08. useState y useReducer | Sin dependencias adicionales |
| 25/11/2026 | DT-09. Conversaciones en memoria | Evitar almacenamiento permanente |
| 25/11/2026 | DT-10. Reutilizar `verificarToken` y `requierePermiso` | Mantener la seguridad existente |
| 25/11/2026 | DT-11. Límite de 10 segundos | Controlar tiempos de espera |
| 25/11/2026 | DT-12. Hasta 3 consultas simultáneas | Controlar el consumo de recursos |
| 25/11/2026 | DT-13. Pool existente de 5 conexiones | Respetar la configuración actual |
| 25/11/2026 | DT-14. Playwright | Pruebas funcionales |
| 25/11/2026 | DT-15. node --test | Pruebas automatizadas |
| 25/11/2026 | DT-16. console.error sin datos sensibles | Registrar errores técnicos |
| 25/11/2026 | DT-17. Operaciones predefinidas (Tool Calling) | Impedir consultas SQL arbitrarias |
| 25/11/2026 | DT-18. Botón flotante | Facilitar el acceso al asistente |

### Decisiones pendientes de verificación

| Decisión | Tarea que la resuelve |
| -------- | --------------------- |
| Disponibilidad e identificador del modelo | T-01-07 |
| Presupuesto, privacidad y retención de Anthropic | T-01-08 |
| fetch o SDK oficial | T-01-09 |
| Servicios reutilizables y reglas de negocio | T-01-06 |
| Tablas, relaciones y estados de PostgreSQL | T-01-05 |
| Permiso exacto que habilita el chatbot | T-01-04 |
| Infraestructura, instancias, retención de logs y repositorio de documentación | T-01-11 |
| Viabilidad del límite de 10 segundos | T-01-12 y T-06-16 |
| Formato de respuestas y alcance de recomendaciones | T-01-12 |

## 17. Resultado esperado

Al terminar, el frontend tendrá el módulo `src/features/chatbot/` con un
botón flotante "Asistente" y un panel de conversación integrado en el
layout administrativo, gestionado con useState y useReducer. El backend
tendrá la ruta protegida `POST /api/chatbot/consulta` con su
controlador, validador y servicios, que usa Anthropic para interpretar y
redactar, y consultas de solo lectura sobre PostgreSQL para obtener y
calcular los datos.

La implementación deberá cumplir los criterios de aceptación CA-01 a
CA-34 de PROJECT_SPEC.md, sin crear tablas, sin exponer credenciales,
sin modificar registros y sin afectar los módulos existentes de SIVPRO,
con evidencias de prueba registradas en TASKS.md.

## Registro de cambios

| Versión | Fecha      | Modificación | Responsable |
| ------- | ---------- | ------------ | ----------- |
| 1.0     | 25/11/2026 | Elaboración inicial del plan técnico | Bryan Franco y Andres Mauricio |
| 1.1     | 25/11/2026 | Reorganización según la plantilla PLAN.md: versiones reales, módulos con entradas y salidas, diseño de datos, matriz de pruebas, impacto de riesgos, fechas de decisiones, criterios de inicio y resultado esperado | Bryan Franco y Andres Mauricio |
| 1.2 | 30/11/2026 | Actualización de referencias a documentos compactados; sin cambio de alcance, tareas ni criterios. Pendiente de aprobación. | Bryan Franco y Andres Mauricio |
