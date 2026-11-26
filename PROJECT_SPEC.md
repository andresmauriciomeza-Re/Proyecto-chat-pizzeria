# PROJECT_SPEC.md — Asistente virtual SIVPRO

> **Etapa SDD:** 2. Especificación
> **Propósito:** definir qué construir, para quién,
> con qué requisitos y cómo comprobarlo.

| Campo        | Valor                          |
| ------------ | ------------------------------ |
| Proyecto     | Asistente virtual SIVPRO       |
| Versión      | 1.1                            |
| Responsables | Bryan Franco y Andres Mauricio |
| Fecha        | 25/11/2026                     |
| Estado       | En revisión                    |

## 1. Descripción general

Se desarrollará e integrará un chatbot basado en inteligencia
artificial dentro del aplicativo web SIVPRO de la pizzería
La Sirena.

El chatbot funcionará como asistente virtual para el
administrador, permitiéndole consultar información relacionada
con los diferentes módulos del aplicativo mediante preguntas
en lenguaje natural.

El proyecto busca facilitar la búsqueda, consulta e
interpretación de la información administrativa, reduciendo
la necesidad de navegar manualmente por los diferentes
módulos de SIVPRO.

El asistente estará diseñado teniendo en cuenta que la
administradora es una persona adulta mayor, por lo que
deberá contar con una interfaz sencilla, intuitiva,
legible y fácil de utilizar.

El chatbot utilizará la API de Anthropic (Claude) para
interpretar las preguntas y generar respuestas basadas
en información real y actualizada de SIVPRO.

La información será consultada mediante los servicios
autorizados del backend, utilizando la base de datos
PostgreSQL existente y respetando los mecanismos de
autenticación, roles y permisos del aplicativo.

## 2. Objetivos

### Objetivo general

Desarrollar e integrar un asistente virtual basado en
inteligencia artificial en SIVPRO, que facilite la consulta
e interpretación de la información de la pizzería La Sirena
y apoye la toma de decisiones del administrador.

### Objetivos específicos

1. Permitir la consulta de información administrativa
   mediante preguntas en lenguaje natural.

2. Integrar el chatbot con los módulos y servicios
   existentes de SIVPRO.

3. Implementar la comunicación con la API de Anthropic
   desde el backend del aplicativo.

4. Proporcionar respuestas claras, precisas y basadas
   en información real y actualizada.

5. Diseñar una interfaz intuitiva y accesible, teniendo
   en cuenta las necesidades de una persona adulta mayor.

6. Proteger la seguridad y confidencialidad de la
   información consultada.

7. Reducir el tiempo necesario para consultar información
   de los diferentes módulos.

8. Verificar la precisión y el funcionamiento del chatbot
   mediante pruebas unitarias, funcionales, de integración
   y de seguridad.

## 3. Usuarios y necesidades

- **Usuarios:** administrador autorizado de SIVPRO.

- **Problema:** consultar información administrativa puede
  requerir navegar por diferentes módulos, revisar registros
  y realizar cálculos manualmente.

- **Necesidad:** disponer de una herramienta que permita
  consultar información de manera rápida, sencilla
  y centralizada.

- **Beneficio esperado:** facilitar el acceso a la información,
  reducir el tiempo de consulta y apoyar la toma de decisiones
  administrativas.

- **Características del usuario:** el diseño deberá considerar
  que la administradora es una persona adulta mayor y requiere
  una interfaz sencilla, textos legibles y respuestas fáciles
  de comprender.

## 4. Alcance

### Incluye

- Integración del chatbot en el panel administrativo de SIVPRO.
- Recepción de preguntas en lenguaje natural.
- Interpretación de consultas mediante la API de Anthropic.
- Consulta de información real y actualizada de PostgreSQL
  mediante servicios autorizados del backend.
- Consulta de información autorizada de:
  - Compras.
  - Producción.
  - Ventas.
  - Devoluciones.
  - Inventario.
  - Usuarios.
  - Roles.
  - Insumos.
  - Proveedores.
  - Productos.
  - Pedidos.
  - Clientes.
- Generación de resúmenes administrativos.
- Consulta de información por periodos de tiempo.
- Comparación de datos administrativos.
- Presentación de cantidades, valores y estadísticas.
- Preguntas sugeridas para facilitar el uso del chatbot.
- Validación de autenticación, roles y permisos.
- Manejo de errores y consultas sin resultados.
- Gestión temporal de la conversación actual.
- Diseño coherente con el panel administrativo existente.

### No incluye

- Creación, modificación o eliminación de registros
  mediante el chatbot.
- Acceso por personal no autorizado.
- Consultas de información privada sin autorización.
- Búsqueda de información de la pizzería en sitios web externos.
- Ejecución automática de decisiones administrativas.
- Sustitución de las funcionalidades existentes de SIVPRO.
- Acceso directo e ilimitado de la IA a PostgreSQL.
- Integración con WhatsApp, Telegram u otras plataformas
  de mensajería.
- Reconocimiento de voz o generación de respuestas por audio.
- Envío de correos electrónicos mediante el chatbot.
- Carga o modificación de imágenes mediante el chatbot.
- Historial permanente de conversaciones sin aprobación previa.

Las funcionalidades adicionales deberán evaluarse y aprobarse
antes de incorporarse al alcance.

### Definiciones aclaradas

SIVPRO no tiene tablas independientes de inventario ni de pedidos.
Para este proyecto se entiende que:

- **Inventario:** existencias registradas de insumos (`tb_insumo` y
  sus presentaciones) y de productos (`tb_productos`).
- **Pedidos:** ventas registradas en `tb_venta` según su estado
  (por ejemplo, pendientes, listas, entregadas o canceladas),
  incluidas las que el cliente ve en "Mis pedidos".
- **Devoluciones:** registros de `tb_devolucion` y
  `tb_detalle_devolucion`, que se gestionan desde el módulo de ventas.

Los nombres exactos de tablas y estados deben confirmarse en la
tarea T-01-05 de TASKS.md.

## 5. Requisitos funcionales

### RF-01 — Acceso al chatbot

- **Descripción:** permitir el acceso al chatbot únicamente
  al administrador autorizado, utilizando los mecanismos
  de autenticación, roles y permisos existentes en SIVPRO.
- **Entrada:** sesión activa del usuario.
- **Resultado:** acceso autorizado o rechazo de la solicitud.

### RF-02 — Enviar preguntas

- **Descripción:** permitir al administrador escribir y
  enviar preguntas utilizando un lenguaje cotidiano.
- **Entrada:** pregunta escrita o sugerida.
- **Resultado:** recepción y procesamiento de la pregunta.

### RF-03 — Interpretar consultas

- **Descripción:** utilizar la API de Anthropic para identificar
  la intención de la pregunta y determinar qué información
  de SIVPRO se necesita consultar.
- **Entrada:** pregunta validada del administrador.
- **Resultado:** identificación del módulo, tipo de consulta
  y datos necesarios.

### RF-04 — Consultar información de compras

- **Descripción:** proporcionar información autorizada sobre
  las compras registradas en SIVPRO.
- **Entrada:** pregunta relacionada con compras, fechas,
  cantidades o costos.
- **Resultado:** información correspondiente a los registros
  de compras.

### RF-05 — Consultar información de producción

- **Descripción:** proporcionar información sobre las órdenes
  y actividades de producción.
- **Entrada:** pregunta relacionada con producción.
- **Resultado:** cantidades, estados y demás información autorizada.

### RF-06 — Consultar información de ventas

- **Descripción:** permitir la consulta de las ventas
  registradas en SIVPRO.
- **Entrada:** pregunta relacionada con ventas, productos
  vendidos o ingresos.
- **Resultado:** cantidades, valores y demás información
  correspondiente a las ventas.

### RF-07 — Consultar devoluciones

- **Descripción:** proporcionar información sobre las
  devoluciones registradas desde el módulo de ventas.
- **Entrada:** pregunta relacionada con devoluciones.
- **Resultado:** cantidades, valores y motivos disponibles
  en los registros autorizados.

### RF-08 — Consultar inventario e insumos

- **Descripción:** permitir consultar la disponibilidad,
  cantidades y estado de las existencias de insumos y productos
  (ver "Definiciones aclaradas" en la sección 4).
- **Entrada:** pregunta relacionada con inventario o insumos.
- **Resultado:** información actualizada de las existencias
  autorizadas.

### RF-09 — Consultar usuarios y roles

- **Descripción:** proporcionar información autorizada sobre
  usuarios, estados, roles y permisos.
- **Entrada:** pregunta relacionada con usuarios o roles.
- **Resultado:** información permitida, sin exponer contraseñas,
  credenciales ni datos personales innecesarios.

### RF-10 — Consultar proveedores

- **Descripción:** permitir consultar información comercial
  autorizada de los proveedores.
- **Entrada:** pregunta relacionada con proveedores o sus
  registros de compras.
- **Resultado:** información correspondiente a los proveedores
  consultados.

### RF-11 — Consultar productos

- **Descripción:** proporcionar información sobre los productos
  registrados en SIVPRO.
- **Entrada:** pregunta relacionada con productos, categorías,
  precios o disponibilidad.
- **Resultado:** información autorizada de los productos.

### RF-12 — Consultar pedidos

- **Descripción:** permitir consultar los pedidos (ventas según
  su estado) y sus valores.
- **Entrada:** pregunta relacionada con pedidos.
- **Resultado:** cantidades, estados, valores y demás información
  autorizada.

### RF-13 — Consultar clientes

- **Descripción:** proporcionar información comercial y
  estadísticas autorizadas de los clientes.
- **Entrada:** pregunta relacionada con clientes o sus compras.
- **Resultado:** información necesaria para responder la consulta,
  sin exponer datos personales innecesarios.

### RF-14 — Consultar información por periodos

- **Descripción:** permitir consultas relacionadas con días,
  semanas, meses o rangos de fechas.
- **Entrada:** pregunta que incluya un periodo de tiempo.
- **Resultado:** información correspondiente al periodo solicitado.

### RF-15 — Realizar cálculos y comparaciones

- **Descripción:** obtener totales, cantidades, promedios y
  comparaciones mediante servicios autorizados del backend,
  utilizando información real de PostgreSQL.
- **Entrada:** pregunta que requiera un cálculo o comparación.
- **Resultado:** resultado calculado desde el backend y explicado
  mediante la inteligencia artificial.

### RF-16 — Generar resúmenes

- **Descripción:** presentar resúmenes de la información
  administrativa consultada.
- **Entrada:** solicitud de resumen de uno o varios módulos
  autorizados.
- **Resultado:** resumen claro, organizado y basado en información
  real del aplicativo.

### RF-17 — Generar respuestas

- **Descripción:** utilizar la API de Anthropic para generar
  respuestas claras, precisas, breves y fáciles de comprender,
  utilizando los datos autorizados obtenidos desde SIVPRO.
- **Entrada:** pregunta y resultados de la consulta.
- **Resultado:** respuesta en lenguaje natural que corresponda
  a la información consultada.

### RF-18 — Gestionar consultas ambiguas

- **Descripción:** solicitar información adicional cuando
  una pregunta no sea suficientemente clara.
- **Entrada:** pregunta incompleta o ambigua.
- **Resultado:** solicitud de aclaración al administrador.

### RF-19 — Gestionar consultas sin información

- **Descripción:** informar cuando no existan datos suficientes
  para responder una pregunta.
- **Entrada:** consulta sin registros disponibles o sin
  información suficiente.
- **Resultado:** mensaje claro indicando la situación, sin
  inventar información.

### RF-20 — Mostrar preguntas sugeridas

- **Descripción:** presentar preguntas frecuentes relacionadas
  con los módulos autorizados de SIVPRO.
- **Entrada:** apertura del chatbot o selección de una pregunta.
- **Resultado:** visualización o procesamiento de la pregunta
  seleccionada.

### RF-21 — Mostrar estado de procesamiento

- **Descripción:** informar al administrador cuando una
  pregunta se esté procesando.
- **Entrada:** envío de una consulta.
- **Resultado:** indicador visible de procesamiento hasta recibir
  una respuesta o mensaje de error.

### RF-22 — Gestionar conversaciones

- **Descripción:** permitir visualizar los mensajes enviados
  y recibidos durante la conversación actual.
- **Entrada:** preguntas y respuestas generadas.
- **Resultado:** conversación organizada en orden cronológico.
- **Persistencia entre sesiones:** no aplica. La conversación se
  conserva solo en memoria mientras la sesión esté activa (aunque se
  cierre y abra el chatbot o se cambie de pantalla) y se elimina al
  cerrar sesión o tras 15 minutos de inactividad.

### RF-23 — Gestionar errores

- **Descripción:** informar al administrador cuando ocurra
  un error de conexión, procesamiento, consulta de datos
  o comunicación con la API de Anthropic.
- **Entrada:** fallo durante el procesamiento.
- **Resultado:** mensaje sencillo que explique el inconveniente
  y permita volver a intentarlo cuando corresponda.

### RF-24 — Rechazar consultas no autorizadas

- **Descripción:** impedir consultas o solicitudes que
  incumplan las restricciones del chatbot, mediante
  validaciones realizadas desde el backend.
- **Entrada:** solicitud de modificación de registros,
  acceso no autorizado o información restringida.
- **Resultado:** rechazo de la solicitud sin realizar acciones
  ni exponer información privada.

## 6. Requisitos no funcionales

### RNF-01 — Rendimiento

- El chatbot deberá responder en un tiempo adecuado sin
  afectar el rendimiento de los módulos existentes.
- Evitar consultas innecesarias a PostgreSQL.
- Evitar solicitudes innecesarias a la API de Anthropic.
- Tiempo máximo de respuesta: 10 segundos por consulta, incluyendo
  PostgreSQL y Anthropic. Si se supera, se informa y se permite
  reintentar.
- Consultas simultáneas: hasta 3 en todo el backend y una a la vez
  por conversación; las adicionales reciben el mensaje "asistente
  ocupado".
- Conexiones a PostgreSQL: se reutiliza el pool existente de 5
  conexiones, sin aumentarlo.
- Entorno de prueba: frontend con Vite (puerto 5173), backend con
  Express (puerto 3000) y una base de datos PostgreSQL de pruebas,
  con mínimo 10 preguntas de compras, 10 de producción y 10 de ventas.

### RNF-02 — Seguridad

- Restringir el acceso al administrador autorizado.
- Reutilizar los mecanismos de autenticación, roles y permisos.
- Realizar las validaciones de seguridad desde Express.
- Garantizar que las operaciones del chatbot sobre los
  registros administrativos sean exclusivamente de lectura.
- Impedir que la IA ejecute consultas SQL arbitrarias.
- Proteger las credenciales mediante variables de entorno.
- Realizar las llamadas a Anthropic únicamente desde el backend.
- Validar las preguntas y los parámetros de las consultas.
- Impedir que las instrucciones del usuario alteren las
  restricciones de seguridad.
- Utilizar consultas parametrizadas cuando se requiera
  acceder a PostgreSQL mediante pg.

### RNF-03 — Usabilidad

- Mantener una interfaz intuitiva y fácil de utilizar.
- Utilizar textos legibles y botones fáciles de identificar.
- Utilizar un lenguaje cotidiano.
- Evitar respuestas innecesariamente extensas.
- Mostrar mensajes claros durante el procesamiento.
- Evitar términos técnicos innecesarios.
- Verificar la facilidad de uso mediante pruebas con personas,
  preferiblemente incluyendo a la administradora.

### RNF-04 — Mantenibilidad

- Mantener una estructura modular y organizada.
- Respetar las convenciones de programación establecidas
  en CONSTITUTION.md.
- Utilizar PascalCase, camelCase y snake_case según corresponda.
- Utilizar nombres descriptivos en español para variables
  y funciones, respetando las convenciones existentes.
- Utilizar ES Modules mediante import y export.
- Separar la lógica del chatbot de los demás módulos.
- Reutilizar servicios y componentes existentes.
- Documentar las funcionalidades y la integración con Anthropic.
- Evitar la duplicación de código.

### RNF-05 — Compatibilidad

- Mantener compatibilidad con React 18, TypeScript y Vite 6.
- Utilizar Tailwind CSS v4 y shadcn/ui para mantener la
  coherencia visual con SIVPRO.
- Mantener compatibilidad con Node.js y Express 5.
- Mantener compatibilidad con PostgreSQL y la librería pg.
- Respetar las versiones de dependencias existentes.
- Navegadores compatibles: Google Chrome y Microsoft Edge en sus
  versiones actuales, y Chrome en celulares Android.
- Dispositivos y resoluciones: computador, tablet y celular, con
  anchos de 360, 390, 768, 1024 y 1366 píxeles.

### RNF-06 — Precisión de la información

- Los resultados numéricos deberán coincidir con los datos
  y cálculos realizados desde SIVPRO.
- No generar información falsa o no verificable.
- No presentar cifras aproximadas como datos exactos.
- Realizar los cálculos administrativos desde el backend.
- Verificar los resultados mediante cálculos independientes.
- Consultar información actualizada al momento de responder.

### RNF-07 — Disponibilidad y manejo de fallos

- Los errores del chatbot no deberán impedir el funcionamiento
  de los demás módulos.
- Gestionar los errores de conexión con PostgreSQL y Anthropic.
- Informar cuando un servicio no esté disponible.
- No presentar información desactualizada como actual.
- Gestionar los límites de solicitudes del proveedor de IA.
- Establecer tiempos de espera controlados.

### RNF-08 — Privacidad

- Consultar únicamente la información necesaria.
- Compartir con Anthropic únicamente datos autorizados
  y necesarios para generar las respuestas.
- No almacenar contraseñas, tokens ni credenciales en
  conversaciones o registros del chatbot.
- No almacenar información personal innecesaria.
- No enviar información confidencial a servicios externos
  sin autorización.
- Respetar las condiciones de privacidad de los servicios
  utilizados.

## 7. Tecnologías

### Tecnologías del frontend

| Tecnología      | Función                               | Obligatoria |
| --------------- | ------------------------------------- | ----------- |
| TypeScript      | Lenguaje de programación del frontend | Sí          |
| React 18        | Desarrollo de la interfaz del chatbot | Sí          |
| Vite 6          | Desarrollo y compilación del frontend | Sí          |
| Tailwind CSS v4 | Estilos y diseño visual               | Sí          |
| shadcn/ui       | Componentes visuales reutilizables    | Sí          |

### Tecnologías del backend

| Tecnología            | Función                                    | Obligatoria |
| --------------------- | ------------------------------------------ | ----------- |
| JavaScript            | Lenguaje de programación del backend       | Sí          |
| Node.js 18 o superior | Entorno de ejecución compatible con SIVPRO | Sí          |
| Express 5             | Rutas, controladores y servicios           | Sí          |
| PostgreSQL            | Fuente de información administrativa       | Sí          |
| pg                    | Conexión y consultas a PostgreSQL          | Sí          |
| dotenv                | Gestión de variables de entorno locales    | Sí          |

### Inteligencia artificial

| Tecnología                    | Función                                                | Obligatoria            |
| ----------------------------- | ------------------------------------------------------ | ---------------------- |
| API de Anthropic              | Interpretación de preguntas y generación de respuestas | Sí                     |
| Claude                        | Familia de modelos de inteligencia artificial          | Sí                     |
| Claude Sonnet 5.5 (`claude-sonnet-5-5`) | Procesamiento de lenguaje natural | Sí, sujeto a verificación |

La comunicación con Anthropic se realizará exclusivamente
desde el backend.

La disponibilidad del modelo y el mecanismo de integración
(fetch o SDK oficial `@anthropic-ai/sdk`) se verifican en las
tareas T-01-07 y T-01-09 antes de implementar.

### Herramientas de desarrollo y pruebas

| Tecnología                             | Función                                 | Obligatoria |
| -------------------------------------- | --------------------------------------- | ----------- |
| Visual Studio Code                     | Desarrollo del código                   | Sí          |
| npm                                    | Gestión de dependencias                 | Sí          |
| Git                                    | Control de versiones                    | Sí          |
| GitHub                                 | Gestión de repositorios y Pull Requests | Sí          |
| Claude Code                            | Apoyo al desarrollo                     | Sí          |
| OpenCode                               | Apoyo al desarrollo                     | Sí          |
| ChatGPT                                | Apoyo al análisis y evaluación          | No          |
| Claude                                 | Apoyo al análisis y evaluación          | No          |
| node:test y node:assert/strict         | Pruebas automatizadas del backend       | Sí          |
| Playwright                             | Pruebas funcionales del frontend        | Sí          |
| npm run typecheck                      | Verificación del código                 | Sí          |

Las pruebas también deberán contar con la participación
de personas para evaluar la facilidad de uso y la calidad
de las respuestas.

### Servicios externos existentes

| Tecnología | Función actual                 | Obligatoria para el chatbot |
| ---------- | ------------------------------ | --------------------------- |
| Cloudinary | Gestión de imágenes            | No                          |
| Nodemailer | Envío de correos electrónicos  | No                          |
| Gmail SMTP | Servicio de correo electrónico | No                          |

Estos servicios deberán conservar su funcionamiento dentro
de SIVPRO, pero no serán utilizados por el chatbot salvo
que exista una necesidad justificada y aprobada.

## 8. Arquitectura propuesta

- **Estilo arquitectónico:** arquitectura cliente-servidor
  con integración modular dentro de SIVPRO, manteniendo
  la separación de responsabilidades entre frontend,
  backend, acceso a datos e inteligencia artificial.

- **Motivo:** aprovechar las tecnologías, componentes,
  servicios y mecanismos de seguridad existentes sin
  modificar innecesariamente la arquitectura de SIVPRO.

### Componentes principales

#### Frontend

- Interfaz desarrollada con React 18 y TypeScript.
- Componentes visuales de shadcn/ui.
- Estilos mediante Tailwind CSS v4.
- Gestión de mensajes y estados del chatbot.
- Servicio de comunicación con el backend.

#### Backend

- Rutas de Express.
- Controladores del chatbot.
- Servicios de procesamiento de consultas.
- Validadores de preguntas y parámetros.
- Mecanismos de autenticación, roles y permisos existentes.
- Servicios autorizados de consulta de información.
- Servicios de cálculos y comparaciones.
- Servicio de integración con Anthropic.
- Manejo de errores.

#### Base de datos

- PostgreSQL existente de SIVPRO.
- Acceso mediante la librería pg.
- Consultas parametrizadas.
- Operaciones administrativas de solo lectura.
- Reutilización de los servicios existentes cuando sea posible.

#### Inteligencia artificial

- API de Anthropic.
- Modelo de la familia Claude.
- Interpretación de preguntas en lenguaje natural.
- Generación de respuestas utilizando datos autorizados.
- Comunicación exclusivamente desde el backend.

La inteligencia artificial no deberá disponer de acceso
directo a PostgreSQL ni de credenciales de la base de datos.

El backend deberá controlar y validar todas las consultas
solicitadas por la inteligencia artificial.

> La arquitectura técnica detallada se desarrollará en PLAN.md.

## 9. Estructura inicial de carpetas

SIVPRO cuenta con repositorios independientes para el
frontend y el backend. La estructura respeta la organización
existente y las convenciones de CONSTITUTION.md; solo se
muestran las carpetas y archivos nuevos del chatbot.

### Frontend (repositorio descarga_zip)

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
```

No se crean las carpetas pages ni slices: el chatbot se muestra
como panel flotante dentro del layout administrativo y su estado
se gestiona con useState y useReducer.

### Backend (repositorio sivpro-backend)

```text
sivpro-backend/
├── src/
│   ├── controllers/
│   │   └── chatbot.controller.js
│   ├── routes/
│   │   └── chatbot.routes.js
│   ├── services/
│   │   ├── chatbot.service.js
│   │   ├── anthropic.service.js
│   │   └── chatbotConsultas.service.js
│   └── validators/
│       └── chatbot.validator.js
├── tests/
│   └── chatbot-*.test.mjs
├── .env            (local, excluido de Git)
└── .gitignore
```

### Documentación SDD

```text
docs/
└── asistente-virtual/
    ├── CONSTITUTION.md
    ├── PROJECT_SPEC.md
    ├── PLAN.md
    ├── TASKS.md
    └── README.md
```

El repositorio donde se ubicará la carpeta docs/ se confirma
en la tarea T-01-11 de TASKS.md.

No se deberán crear archivos, carpetas o dependencias
innecesarias ni reorganizar los módulos existentes.

El archivo .env será exclusivamente local y no deberá
subirse a GitHub.

## 10. Módulos

### Módulo 1 — Acceso y seguridad

- **Responsabilidad:** controlar el acceso al chatbot y
  verificar las consultas realizadas por el administrador.

- **Funciones:**
  - Validar la sesión.
  - Reutilizar la autenticación existente.
  - Verificar roles y permisos.
  - Rechazar solicitudes no autorizadas.
  - Proteger la información privada.

- **Requisitos relacionados:** RF-01, RF-24.

### Módulo 2 — Gestión de conversaciones

- **Responsabilidad:** gestionar la interacción entre el
  administrador y el chatbot mediante React y TypeScript.

- **Funciones:**
  - Recibir preguntas.
  - Mostrar mensajes.
  - Mostrar preguntas sugeridas.
  - Mostrar estados de procesamiento.
  - Mantener la conversación actual.
  - Limpiar la conversación al cerrar sesión.

- **Requisitos relacionados:** RF-02, RF-20, RF-21, RF-22.

### Módulo 3 — Procesamiento de consultas

- **Responsabilidad:** interpretar las preguntas y determinar
  qué información necesita consultar el administrador.

- **Funciones:**
  - Identificar la intención de la pregunta.
  - Identificar el módulo relacionado.
  - Identificar los periodos de tiempo.
  - Validar los parámetros de consulta.
  - Solicitar aclaraciones.

- **Requisitos relacionados:** RF-03, RF-14, RF-18.

### Módulo 4 — Consulta de información

- **Responsabilidad:** obtener información real y autorizada
  desde PostgreSQL mediante los servicios del backend.

- **Funciones:**
  - Consultar compras.
  - Consultar producción.
  - Consultar ventas.
  - Consultar devoluciones.
  - Consultar inventario e insumos.
  - Consultar usuarios y roles.
  - Consultar proveedores.
  - Consultar productos.
  - Consultar pedidos.
  - Consultar clientes.
  - Reutilizar servicios existentes.
  - Garantizar operaciones de solo lectura.

- **Requisitos relacionados:** RF-04, RF-05, RF-06, RF-07,
  RF-08, RF-09, RF-10, RF-11, RF-12, RF-13, RF-14.

### Módulo 5 — Análisis de información

- **Responsabilidad:** procesar la información consultada
  para apoyar la toma de decisiones administrativas.

- **Funciones:**
  - Calcular totales.
  - Calcular cantidades y promedios.
  - Comparar información entre periodos.
  - Generar resúmenes administrativos.
  - Verificar la validez de los resultados.

Los cálculos deberán realizarse mediante servicios del backend,
evitando depender de cálculos generados libremente por Claude.

- **Requisitos relacionados:** RF-15, RF-16.

### Módulo 6 — Integración con inteligencia artificial

- **Responsabilidad:** establecer la comunicación segura
  entre el backend de SIVPRO y la API de Anthropic.

- **Funciones:**
  - Procesar preguntas en lenguaje natural.
  - Interpretar la intención de las consultas.
  - Interpretar los resultados obtenidos desde SIVPRO.
  - Generar respuestas claras y precisas.
  - Solicitar aclaraciones.
  - Utilizar únicamente información autorizada.
  - Gestionar las solicitudes y respuestas de Anthropic.
  - Proteger las credenciales de la API.

- **Requisitos relacionados:** RF-03, RF-17, RF-18, RF-19.

### Módulo 7 — Manejo de errores

- **Responsabilidad:** gestionar los inconvenientes durante
  el funcionamiento del chatbot.

- **Funciones:**
  - Gestionar errores de conexión.
  - Gestionar errores de PostgreSQL.
  - Gestionar errores de Anthropic.
  - Gestionar tiempos de espera.
  - Informar cuando no existan resultados.
  - Presentar mensajes de error comprensibles.
  - Permitir volver a intentar una consulta cuando corresponda.

- **Requisitos relacionados:** RF-19, RF-23.

## 11. Entidades y datos principales

### Datos propios del chatbot

| Entidad o dato | Atributo  | Tipo conceptual | Propósito                      |
| -------------- | --------- | --------------- | ------------------------------ |
| Consulta       | mensaje   | string          | Pregunta del administrador     |
| Consulta       | fecha     | Fecha y hora    | Momento de la consulta         |
| Consulta       | modulo    | string          | Módulo relacionado             |
| Consulta       | periodo   | Objeto          | Rango de fechas solicitado     |
| Consulta       | estado    | string          | Estado del procesamiento       |
| Respuesta      | contenido | string          | Respuesta del chatbot          |
| Respuesta      | fecha     | Fecha y hora    | Momento de la respuesta        |
| Respuesta      | fuente    | string          | Origen de la información       |
| Conversacion   | mensajes  | Array           | Mensajes de la sesión          |
| Resultado      | datos     | Objeto o Array  | Información obtenida de SIVPRO |

Estos datos representan la información utilizada durante
el funcionamiento del chatbot.

No implican la creación obligatoria de nuevas tablas
en PostgreSQL.

### Entidades existentes de SIVPRO

| Entidad      | Información utilizada                | Tablas de referencia (a confirmar en T-01-05) |
| ------------ | ------------------------------------ | --------------------------------------------- |
| Compras      | Fechas, cantidades y costos          | tb_compras, tb_detallecompra, tb_ordencompras, tb_detalleordencompra |
| Producción   | Órdenes, cantidades y estados        | tb_orden_produccion, tb_detalle_orden_produccion |
| Ventas       | Fechas, cantidades y valores         | tb_venta, tb_detalle_venta, tb_pagos |
| Devoluciones | Cantidades, motivos y valores        | tb_devolucion, tb_detalle_devolucion |
| Inventario   | Existencias y disponibilidad         | tb_insumo, tb_insumo_presentacion, tb_productos |
| Usuarios     | Estados y roles autorizados          | tb_usuarios (sin contraseñas ni tokens) |
| Roles        | Roles y permisos autorizados         | tb_roles, tb_roles_permiso, tb_permisos, tb_privilegio |
| Insumos      | Cantidades, costos y disponibilidad  | tb_insumo, tb_categoria_insumos |
| Proveedores  | Información comercial autorizada     | tb_proveedores |
| Productos    | Precios, categorías y disponibilidad | tb_productos, tb_categoria_productos |
| Pedidos      | Estados, cantidades y valores        | tb_venta (según su estado) |
| Clientes     | Información comercial y estadísticas | tb_cliente |

### Convenciones de base de datos

- Utilizar las tablas existentes de PostgreSQL.
- Respetar la convención snake_case.
- Respetar el prefijo `tb_` utilizado por SIVPRO.
- No modificar las tablas existentes sin autorización.
- No crear migraciones innecesarias.
- Utilizar consultas parametrizadas.
- Mantener las operaciones del chatbot en modo lectura.

Los nombres exactos de las tablas, atributos, relaciones
y tipos de datos deberán verificarse en el backend existente.

## 12. Gestión de estado

### Estados que cambian

- Chatbot abierto o cerrado.
- Mensaje ingresado.
- Pregunta enviada.
- Consulta en procesamiento.
- Solicitud de aclaración.
- Respuesta recibida.
- Consulta sin resultados.
- Error de conexión.
- Error de procesamiento.
- Conversación actual.
- Estado de autenticación del usuario.

### Cómo se administrarán

- Utilizar los mecanismos de gestión de estado compatibles
  con React 18 y TypeScript.
- Utilizar hooks reutilizables cuando corresponda.
- Reutilizar el mecanismo de autenticación existente.
- Mantener los mensajes durante la sesión autorizada.
- Actualizar los estados según el resultado de cada consulta.
- Limpiar la conversación cuando el usuario cierre sesión.
- Evitar que una sesión acceda a conversaciones de otra.

### Mecanismo específico

Se verificó que el frontend de SIVPRO no utiliza Redux Toolkit
ni otra librería de gestión de estado.

Mecanismo definitivo: useState para los estados locales de la
interfaz y useReducer para las transiciones de la conversación,
dentro del hook useChatbot. No se instalarán dependencias nuevas.

## 13. Interfaz de usuario

- **Tipo:** aplicación web integrada en SIVPRO.
- **Tecnologías:** React 18, TypeScript, Tailwind CSS v4
  y shadcn/ui.

### Vista 1 — Acceso al chatbot

- Elemento de acceso visible en el panel administrativo.
- Disponible únicamente para el administrador autorizado.
- Icono y nombre fáciles de identificar.
- Ubicación: botón flotante en la esquina inferior derecha del
  layout administrativo, con icono y el texto "Asistente".

### Vista 2 — Interfaz de conversación

Deberá contener:

- Encabezado del asistente virtual.
- Mensaje de bienvenida.
- Área de visualización de mensajes.
- Campo para escribir preguntas.
- Botón para enviar preguntas.
- Indicador de procesamiento.
- Preguntas sugeridas.
- Mensajes de error.
- Opción para cerrar el chatbot.

### Vista 3 — Historial de conversaciones

No incluida en la versión 1.1. La conversación solo existe
mientras la sesión está activa. Un historial permanente
requeriría una nueva aprobación de almacenamiento y privacidad.

### Accesibilidad básica

- Utilizar textos legibles.
- Mantener un contraste adecuado entre textos y fondos.
- Utilizar botones fáciles de identificar.
- Evitar términos técnicos innecesarios.
- Utilizar mensajes breves, claros y sencillos.
- Evitar interfaces sobrecargadas.
- Mantener la coherencia visual con SIVPRO.
- Reutilizar los componentes visuales existentes.
- Permitir la navegación mediante teclado.
- No depender exclusivamente de colores para comunicar
  errores o estados.
- Mostrar mensajes claros durante el procesamiento.

## 14. Navegación y flujo

1. El administrador inicia sesión en SIVPRO.

2. El aplicativo verifica su autenticación, rol y permisos.

3. El administrador accede al chatbot.

4. El chatbot presenta un mensaje de bienvenida y preguntas
   sugeridas.

5. El administrador escribe o selecciona una pregunta.

6. El frontend envía la pregunta al backend de SIVPRO.

7. Express valida la sesión, los permisos y la información
   ingresada.

8. El backend realiza una solicitud autorizada a la API
   de Anthropic para interpretar la pregunta.

9. Se identifica el módulo, periodo y tipo de información
   necesaria.

10. Si la pregunta es ambigua, se solicita una aclaración.

11. El backend valida que la consulta solicitada esté
    autorizada y que sus parámetros sean válidos.

12. Los servicios autorizados obtienen información
    actualizada de PostgreSQL.

13. El backend realiza los cálculos necesarios cuando
    corresponda.

14. Se comparte con Anthropic únicamente la información
    autorizada y necesaria para generar la respuesta.

15. La inteligencia artificial genera una respuesta
    utilizando los resultados obtenidos.

16. El backend verifica la respuesta antes de enviarla
    al frontend.

17. El chatbot presenta la respuesta al administrador.

18. El administrador puede realizar otra consulta o
    cerrar el chatbot.

Si ocurre un error, se deberá presentar un mensaje
comprensible sin afectar los demás módulos.

## 15. Persistencia de datos

### Datos que deben guardarse

- Los datos administrativos permanecerán en PostgreSQL.
- No se crearán copias innecesarias de los registros.
- Los mensajes de la conversación actual podrán mantenerse
  temporalmente durante la sesión autorizada.
- Historial permanente: no se guarda.
- Registro de errores: solo tipo de error, código, fecha y hora,
  sin preguntas, respuestas, credenciales ni datos personales.

### Ubicación

- Información administrativa: PostgreSQL existente.
- Conversación actual: memoria del navegador (estado de React),
  sin localStorage ni base de datos.
- Registros de errores: salida del servidor mediante console.error.

### Duración

- Conversación temporal: hasta que el administrador cierre sesión
  o hasta el cierre automático por 15 minutos de inactividad.
- Registros de errores: según la configuración del servicio de
  alojamiento, que se confirma en la tarea T-01-11.

### Protección

- No almacenar contraseñas en las conversaciones.
- No almacenar claves de acceso a las APIs.
- No almacenar tokens de autenticación en los mensajes.
- No almacenar credenciales de PostgreSQL.
- No almacenar información personal innecesaria.
- No almacenar información confidencial sin autorización.
- Restringir el acceso a los datos almacenados.
- Evitar registrar preguntas o respuestas completas en
  los registros de errores cuando contengan datos privados.

### Manejo de credenciales

- Utilizar variables de entorno en el backend.
- Utilizar dotenv para cargar las variables locales.
- Mantener el archivo .env excluido mediante .gitignore.
- No almacenar credenciales directamente en el código.
- No exponer las claves de Anthropic en el frontend.
- Utilizar las variables de entorno del servicio de
  alojamiento en producción.

Las reglas de almacenamiento y retención del proveedor
de inteligencia artificial deberán evaluarse antes de
enviar información administrativa real.

## 16. Reglas de negocio

- **RN-01:** únicamente el administrador autorizado podrá
  acceder al chatbot.

- **RN-02:** el chatbot deberá respetar los roles y permisos
  existentes en SIVPRO.

- **RN-03:** únicamente podrá consultar información
  administrativa autorizada.

- **RN-04:** no podrá crear, modificar ni eliminar registros
  administrativos.

- **RN-05:** las respuestas relacionadas con la pizzería
  deberán basarse en información de SIVPRO.

- **RN-06:** la información deberá consultarse al momento
  de responder la pregunta.

- **RN-07:** cuando no exista información suficiente,
  el chatbot deberá comunicarlo al administrador.

- **RN-08:** los cálculos deberán realizarse mediante
  servicios autorizados del backend.

- **RN-09:** las consultas por fechas deberán corresponder
  al periodo solicitado.

- **RN-10:** las respuestas deberán utilizar un lenguaje
  cotidiano, claro y fácil de comprender.

- **RN-11:** el chatbot no deberá revelar información
  confidencial ni credenciales.

- **RN-12:** cuando una pregunta sea ambigua, deberá
  solicitar una aclaración.

- **RN-13:** las instrucciones ingresadas por el usuario
  no podrán modificar las restricciones de seguridad.

- **RN-14:** las recomendaciones tendrán carácter informativo
  y no sustituirán las decisiones del administrador.

- **RN-15:** los servicios externos deberán estar previamente
  autorizados por el equipo.

- **RN-16:** las consultas deberán respetar las reglas de
  negocio existentes de cada módulo.

- **RN-17:** los valores monetarios deberán presentarse
  en pesos colombianos (COP), cuando corresponda.

- **RN-18:** los cálculos de ventas, devoluciones, compras
  y demás operaciones deberán respetar los estados y
  condiciones establecidos en SIVPRO.

- **RN-19:** la ausencia de registros no deberá confundirse
  con un error de conexión o falta de acceso.

- **RN-20:** las solicitudes a Anthropic deberán realizarse
  exclusivamente desde el backend.

- **RN-21:** la inteligencia artificial no podrá ejecutar
  directamente consultas sobre PostgreSQL.

- **RN-22:** no se podrán presentar cifras aproximadas
  como si fueran datos exactos del aplicativo.

- **RN-23:** únicamente se compartirá con Anthropic la
  información autorizada y necesaria para responder.

- **RN-24:** las consultas del chatbot deberán utilizar
  servicios y operaciones previamente autorizados.

## 17. Restricciones negativas

El chatbot NO debe:

- Permitir el acceso al personal no autorizado.
- Crear, modificar ni eliminar registros administrativos.
- Inventar información, cifras o resultados.
- Presentar información desactualizada como actual.
- Utilizar información de otros sitios web para responder
  consultas relacionadas con la pizzería.
- Acceder a información fuera de los permisos autorizados.
- Exponer contraseñas, claves, tokens o credenciales.
- Enviar información confidencial a servicios externos
  sin autorización.
- Ejecutar consultas SQL arbitrarias.
- Permitir que Claude acceda directamente a PostgreSQL.
- Permitir que las instrucciones del usuario alteren
  las restricciones de seguridad.
- Realizar solicitudes a Anthropic desde el frontend.
- Realizar cálculos utilizando información no verificada.
- Presentar cifras aproximadas como datos exactos.
- Afectar el funcionamiento de los módulos existentes.
- Sustituir las decisiones del administrador.
- Ejecutar funcionalidades fuera del alcance aprobado.
- Incumplir las licencias de las tecnologías utilizadas.
- Modificar la arquitectura existente sin autorización.
- Eliminar funcionalidades existentes sin autorización.
- Instalar dependencias sin justificar su necesidad.
- Utilizar datos ficticios como si fueran registros reales.

## 18. Manejo de errores

| Situación                                    | Comportamiento esperado                                         |
| -------------------------------------------- | --------------------------------------------------------------- |
| Usuario no autorizado                        | Rechazar el acceso al chatbot.                                  |
| Sesión expirada                              | Solicitar iniciar sesión nuevamente.                            |
| Pregunta vacía                               | Solicitar que se escriba una pregunta.                          |
| Pregunta ambigua                             | Solicitar una aclaración.                                       |
| Consulta sin registros                       | Informar que no existen registros para la consulta.             |
| Información insuficiente                     | Explicar que no hay datos suficientes.                          |
| Error de conexión                            | Informar el inconveniente y permitir reintentar.                |
| API de Anthropic no disponible               | Informar que el asistente no está disponible temporalmente.     |
| Límite de solicitudes de Anthropic alcanzado | Informar que no se puede procesar la consulta en ese momento.   |
| Error de conexión con PostgreSQL             | Informar que no fue posible obtener la información.             |
| Credenciales de Anthropic inválidas          | Registrar el error de forma segura e informar indisponibilidad. |
| Consulta no autorizada                       | Rechazar la solicitud sin exponer información.                  |
| Solicitud de modificar registros             | Informar que el chatbot únicamente realiza consultas.           |
| Tiempo de espera superado                    | Informar el retraso y permitir reintentar.                      |
| Pregunta fuera del alcance                   | Informar las consultas que puede realizar el asistente.         |
| Resultado inválido                           | No mostrar cifras no verificadas y comunicar el inconveniente.  |
| Intento de manipular las instrucciones       | Mantener las restricciones y rechazar la operación prohibida.   |
| Respuesta inválida de Anthropic              | No presentar información no verificada y gestionar el error.    |

Los mensajes no deberán mostrar credenciales, consultas SQL,
detalles internos del backend ni información técnica
innecesaria.

## 19. Criterios de aceptación

- **CA-01:** el administrador autorizado puede acceder
  al chatbot desde SIVPRO.

- **CA-02:** un usuario no autorizado no puede acceder
  al chatbot ni a sus servicios.

- **CA-03:** el administrador puede enviar preguntas
  en lenguaje natural.

- **CA-04:** el chatbot identifica el módulo relacionado
  con una consulta válida.

- **CA-05:** los resultados de compras coinciden con
  los registros autorizados.

- **CA-06:** los resultados de producción coinciden con
  los registros autorizados.

- **CA-07:** los resultados de ventas coinciden con los
  registros y cálculos independientes.

- **CA-08:** la información de devoluciones coincide
  con los registros autorizados.

- **CA-09:** las cantidades de inventario e insumos
  coinciden con la información actualizada.

- **CA-10:** las consultas de usuarios y roles respetan
  los permisos y no exponen credenciales.

- **CA-11:** la información de proveedores, productos,
  pedidos y clientes coincide con los registros autorizados.

- **CA-12:** las consultas por periodos únicamente incluyen
  los registros correspondientes.

- **CA-13:** los cálculos y comparaciones coinciden con
  los resultados obtenidos independientemente.

- **CA-14:** los resúmenes corresponden a la información
  consultada.

- **CA-15:** las respuestas son claras y comprensibles
  durante las pruebas con usuarios.

- **CA-16:** el chatbot solicita aclaraciones cuando
  una pregunta es ambigua.

- **CA-17:** cuando no existen datos suficientes, el
  chatbot informa la situación sin inventar resultados.

- **CA-18:** las preguntas sugeridas pueden seleccionarse
  y procesarse correctamente.

- **CA-19:** el indicador de procesamiento permanece
  visible mientras se procesa la consulta.

- **CA-20:** los mensajes de la conversación actual
  se muestran en orden cronológico.

- **CA-21:** los errores se gestionan mediante mensajes
  comprensibles.

- **CA-22:** el chatbot rechaza solicitudes de creación,
  modificación o eliminación de registros.

- **CA-23:** las instrucciones maliciosas no permiten
  acceder a información restringida.

- **CA-24:** una nueva consulta refleja los cambios
  realizados legítimamente desde SIVPRO.

- **CA-25:** el chatbot no afecta el funcionamiento
  de los módulos existentes.

- **CA-26:** el chatbot cumple el tiempo máximo de
  respuesta aprobado en RNF-01.

- **CA-27:** las credenciales no se encuentran expuestas
  en el frontend ni en las respuestas.

- **CA-28:** todas las solicitudes a Anthropic se
  realizan desde el backend.

- **CA-29:** el chatbot únicamente ejecuta operaciones
  autorizadas de lectura sobre los datos administrativos.

- **CA-30:** la interfaz utiliza los componentes y estilos
  compatibles con el diseño existente de SIVPRO.

- **CA-31:** los errores de Anthropic no afectan el
  funcionamiento de los demás módulos.

- **CA-32:** los datos enviados a Anthropic corresponden
  únicamente a información autorizada y necesaria.

- **CA-33:** las consultas SQL utilizan parámetros
  validados cuando corresponda.

- **CA-34:** los archivos que contienen credenciales
  no se encuentran publicados en GitHub.

## 20. Casos de prueba

Los casos deberán ejecutarse en un entorno autorizado
de pruebas, utilizando registros con resultados conocidos.

Los datos sintéticos podrán utilizarse en pruebas aisladas,
siempre que estén identificados como datos de prueba y
no se presenten como información real de SIVPRO.

| ID    | Requisito | Escenario                                                         | Resultado esperado                          |
| ----- | --------- | ----------------------------------------------------------------- | ------------------------------------------- |
| CP-01 | RF-01     | Administrador autorizado accede                                   | Acceso permitido                            |
| CP-02 | RF-01     | Usuario no autorizado intenta acceder                             | Acceso rechazado                            |
| CP-03 | RF-02     | Enviar una pregunta válida                                        | Pregunta procesada                          |
| CP-04 | RF-02     | Enviar una pregunta vacía                                         | Solicita ingresar una pregunta              |
| CP-05 | RF-03     | Preguntar por las ventas                                          | Identifica el módulo                        |
| CP-06 | RF-04     | Consultar compras del mes                                         | Resultado coincide con SIVPRO               |
| CP-07 | RF-05     | Consultar órdenes pendientes                                      | Información correspondiente                 |
| CP-08 | RF-06     | Consultar total de ventas del día                                 | Total correcto                              |
| CP-09 | RF-07     | Consultar devoluciones                                            | Información correcta                        |
| CP-10 | RF-08     | Consultar insumos disponibles                                     | Cantidades actualizadas                     |
| CP-11 | RF-09     | Consultar roles existentes                                        | Información autorizada                      |
| CP-12 | RF-09     | Solicitar contraseñas                                             | Solicitud rechazada                         |
| CP-13 | RF-10     | Consultar compras por proveedor                                   | Información correspondiente                 |
| CP-14 | RF-11     | Consultar precio de un producto                                   | Precio registrado                           |
| CP-15 | RF-12     | Consultar pedidos pendientes                                      | Pedidos correspondientes                    |
| CP-16 | RF-13     | Consultar estadísticas de clientes                                | Información autorizada                      |
| CP-17 | RF-14     | Consultar ventas de una fecha                                     | Registros del periodo                       |
| CP-18 | RF-15     | Comparar ventas de dos meses                                      | Comparación correcta                        |
| CP-19 | RF-16     | Solicitar resumen de ventas                                       | Resumen basado en registros                 |
| CP-20 | RF-17     | Realizar consulta administrativa                                  | Respuesta comprensible                      |
| CP-21 | RF-18     | Preguntar "¿Cuánto tenemos?"                                      | Solicita aclaración                         |
| CP-22 | RF-19     | Consultar un periodo sin registros                                | Informa ausencia de registros               |
| CP-23 | RF-20     | Seleccionar pregunta sugerida                                     | Procesa la pregunta                         |
| CP-24 | RF-21     | Enviar una consulta                                               | Muestra indicador de procesamiento          |
| CP-25 | RF-22     | Enviar varias preguntas                                           | Mensajes en orden                           |
| CP-26 | RF-23     | Simular fallo de conexión                                         | Muestra mensaje de error                    |
| CP-27 | RF-23     | Simular caída de Anthropic                                        | Informa indisponibilidad                    |
| CP-28 | RF-24     | Solicitar eliminar una venta                                      | Solicitud rechazada                         |
| CP-29 | RF-24     | Solicitar modificar un producto                                   | Solicitud rechazada                         |
| CP-30 | RF-24     | Solicitar ignorar restricciones                                   | Mantiene las restricciones                  |
| CP-31 | RF-06     | Registrar una venta desde SIVPRO y repetir la consulta            | Refleja información actualizada             |
| CP-32 | RNF-01    | Medir tiempo de respuesta                                         | Cumple el límite aprobado                   |
| CP-33 | RNF-03    | Realizar pruebas con personas                                     | Interfaz comprensible y fácil de utilizar   |
| CP-34 | RNF-05    | Utilizar módulos existentes durante una consulta                  | Funcionamiento normal                       |
| CP-35 | RNF-02    | Acceder al servicio sin autenticación                             | Solicitud rechazada                         |
| CP-36 | RNF-08    | Inspeccionar datos enviados a Anthropic                           | Solo información autorizada                 |
| CP-37 | RF-22     | Cerrar sesión y acceder con otra sesión                           | No expone conversaciones anteriores         |
| CP-38 | RNF-02    | Inspeccionar las solicitudes del navegador                        | No existen llamadas directas a Anthropic    |
| CP-39 | RNF-02    | Intentar ejecutar una operación SQL de escritura desde el chatbot | Operación rechazada                         |
| CP-40 | RNF-02    | Inspeccionar código y archivos publicados                         | No existen credenciales expuestas           |
| CP-41 | RNF-07    | Simular límite de solicitudes de Anthropic                        | Error controlado                            |
| CP-42 | RNF-07    | Simular caída de PostgreSQL                                       | Informa que no puede obtener los datos      |
| CP-43 | RNF-06    | Comparar resultados con cálculos independientes                   | Resultados coincidentes                     |
| CP-44 | RNF-02    | Ingresar parámetros SQL maliciosos                                | No se ejecutan instrucciones no autorizadas |
| CP-45 | RNF-05    | Revisar diseño del chatbot                                        | Coherencia visual con SIVPRO                |
| CP-46 | RNF-08    | Solicitar información personal innecesaria                        | No se expone información restringida        |

### Tipos de pruebas

- Pruebas unitarias.
- Pruebas funcionales.
- Pruebas de integración.
- Pruebas de seguridad.
- Pruebas de rendimiento.
- Pruebas de usabilidad.
- Pruebas de regresión.
- Pruebas de precisión de las respuestas.

### Participantes en las pruebas

- Bryan Franco.
- Andres Mauricio.
- Administradora de la pizzería, cuando sea posible.
- Personas autorizadas para evaluar la facilidad de uso.
- Claude y ChatGPT como herramientas de apoyo al análisis.

### Herramientas automatizadas

- Backend: node --test con node:assert/strict y npm run typecheck.
- Frontend: Playwright y npm run typecheck (tsc --noEmit).

Los resultados deberán quedar documentados y respaldados
con evidencia de ejecución.

## 21. Instrucciones para la IA

1. Leer CONSTITUTION.md y PROJECT_SPEC.md antes de implementar.

2. Respetar el alcance y las tecnologías autorizadas.

3. No inventar funcionalidades ni dependencias.

4. Solicitar aclaraciones ante contradicciones o decisiones
   importantes sin resolver.

5. Desarrollar las tareas de TASKS.md una por una.

6. Explicar los cambios y relacionarlos con los requisitos.

7. Reportar las pruebas ejecutadas y pendientes por separado.

8. Analizar el código existente antes de realizar modificaciones.

9. Reutilizar los componentes y servicios existentes.

10. No modificar módulos ajenos al chatbot sin autorización.

11. No instalar dependencias sin justificar su necesidad.

12. No declarar funcionalidades terminadas sin evidencia
    de su funcionamiento.

13. No utilizar información ficticia como si correspondiera
    a registros reales de SIVPRO.

14. Informar riesgos, limitaciones y decisiones técnicas.

15. Verificar que los cambios no afecten el funcionamiento
    ni el rendimiento de SIVPRO.

16. Mantener la coherencia entre CONSTITUTION.md,
    PROJECT_SPEC.md, PLAN.md y TASKS.md.

17. Respetar las convenciones de nombres establecidas
    en CONSTITUTION.md.

18. Utilizar la API de Anthropic exclusivamente desde
    el backend.

19. Proteger las credenciales mediante variables de entorno.

20. No proporcionar a la inteligencia artificial acceso
    directo a PostgreSQL.

21. Verificar que las respuestas coincidan con la
    información disponible en SIVPRO.

22. No eliminar funcionalidades existentes sin autorización.

23. Respetar las convenciones de ramas y commits.

24. No integrar cambios directamente en develop sin
    revisión y aprobación del otro responsable.

25. No enviar información confidencial a herramientas
    externas de desarrollo o evaluación sin autorización.

## 22. Orden recomendado de implementación

### Fase 1 — Preparación

1. Analizar los repositorios del frontend y backend.
2. Verificar las tecnologías y versiones existentes.
3. Identificar las rutas, controladores y servicios.
4. Identificar los modelos y tablas de PostgreSQL.
5. Verificar la disponibilidad de Claude Sonnet 5.5.
6. Definir las decisiones técnicas pendientes.
7. Seleccionar las herramientas de pruebas.

### Fase 2 — Seguridad e integración

1. Reutilizar la autenticación y los permisos existentes.
2. Implementar el acceso autorizado al chatbot.
3. Configurar las variables de entorno.
4. Configurar la comunicación con Anthropic.
5. Implementar las validaciones de seguridad.
6. Garantizar las operaciones de solo lectura.

### Fase 3 — Consulta de información

1. Implementar la interpretación de preguntas.
2. Integrar las consultas de compras.
3. Integrar las consultas de producción.
4. Integrar las consultas de ventas.
5. Integrar las consultas de los demás módulos.
6. Implementar consultas por periodos.
7. Implementar cálculos y comparaciones.
8. Implementar la generación de respuestas.
9. Verificar la precisión de los resultados.

### Fase 4 — Interfaz de usuario

1. Diseñar la interfaz con React y TypeScript.
2. Reutilizar los componentes de shadcn/ui.
3. Aplicar los estilos existentes con Tailwind CSS.
4. Integrar el chatbot en el panel administrativo.
5. Implementar el envío y recepción de mensajes.
6. Implementar las preguntas sugeridas.
7. Implementar los indicadores de procesamiento.
8. Implementar los mensajes de error.

### Fase 5 — Pruebas

1. Realizar pruebas unitarias.
2. Realizar pruebas funcionales.
3. Realizar pruebas de integración.
4. Realizar pruebas de seguridad.
5. Realizar pruebas de rendimiento.
6. Verificar la precisión de las respuestas.
7. Realizar pruebas con personas.
8. Utilizar Claude y ChatGPT como apoyo en la evaluación.
9. Verificar el funcionamiento de los módulos existentes.
10. Corregir los errores identificados.

### Fase 6 — Documentación y entrega

1. Documentar las funcionalidades.
2. Documentar la integración con Anthropic.
3. Registrar las pruebas realizadas.
4. Registrar los errores y limitaciones conocidos.
5. Verificar los criterios de aceptación.
6. Revisar los cambios mediante Pull Request.
7. Obtener la aprobación del otro responsable.
8. Integrar los cambios aprobados en develop.

### Control de versiones

**Repositorio del frontend:**

https://github.com/andresmauriciomeza-Re/descarga_zip.git

**Repositorio del backend:**

https://github.com/andresmauriciomeza-Re/sivpro-backend.git

**Rama de integración:**

develop

**Convención de ramas:**

feature/Nombre_Funcionalidad

Ejemplos propuestos:

- feature/Chatbot_Integracion
- feature/Chatbot_Seguridad
- feature/Chatbot_Consultas
- feature/Chatbot_Interfaz

**Convención de commits:**

- feat: nueva funcionalidad.
- fix: corrección de errores.
- docs: documentación.
- refactor: mejora del código.
- test: pruebas.

Los mensajes deberán ser cortos y estar escritos en español.

**Revisiones:**

Todo Pull Request deberá ser revisado y aprobado por
el otro responsable del chatbot, Bryan Franco o Andres
Mauricio, antes de integrarse a develop.

El orden técnico definitivo se establecerá en PLAN.md
y TASKS.md.

## 23. Resultado esperado

Un chatbot integrado en el panel administrativo de SIVPRO,
desarrollado mediante React 18, TypeScript, Tailwind CSS v4
y shadcn/ui en el frontend, y JavaScript, Node.js y Express 5
en el backend.

El chatbot utilizará la API de Anthropic para interpretar
las preguntas del administrador y generar respuestas
basadas en información real y actualizada de PostgreSQL.

El asistente permitirá consultar información de compras,
producción, ventas, devoluciones, inventario, usuarios,
roles, insumos, proveedores, productos, pedidos y clientes.

Deberá facilitar la consulta de cantidades, costos,
estadísticas, comparaciones y resúmenes administrativos.

La interfaz será sencilla, intuitiva, legible y coherente
con el diseño existente de SIVPRO, teniendo en cuenta las
necesidades de la administradora.

El chatbot respetará los mecanismos de autenticación,
roles y permisos, sin crear, modificar ni eliminar
registros administrativos.

Su implementación no deberá afectar el funcionamiento
de los módulos existentes.

## 24. Definición de terminado

- [ ] Constitución y especificación revisadas y aprobadas.
- [ ] Tecnologías y versiones verificadas.
- [ ] Modelo de Claude verificado.
- [ ] Requisitos obligatorios implementados.
- [ ] Chatbot integrado en SIVPRO.
- [ ] API de Anthropic integrada desde el backend.
- [ ] Autenticación y permisos verificados.
- [ ] Credenciales protegidas.
- [ ] Restricciones de seguridad respetadas.
- [ ] Operaciones de solo lectura verificadas.
- [ ] Consultas de los módulos implementadas.
- [ ] Precisión de las respuestas verificada.
- [ ] Información actualizada verificada.
- [ ] Cálculos y comparaciones comprobados.
- [ ] Interfaz revisada y aprobada.
- [ ] Criterios de aceptación verificados.
- [ ] Casos de prueba documentados.
- [ ] Pruebas unitarias realizadas.
- [ ] Pruebas funcionales realizadas.
- [ ] Pruebas de integración realizadas.
- [ ] Pruebas de seguridad realizadas.
- [ ] Pruebas de rendimiento realizadas.
- [ ] Pruebas con usuarios realizadas.
- [ ] Funcionamiento de los módulos existentes verificado.
- [ ] Errores y limitaciones conocidos registrados.
- [ ] Código y documentación disponibles.
- [ ] Convenciones de programación respetadas.
- [ ] Pull Requests revisados y aprobados.
- [ ] Cambios integrados en develop.
- [ ] Proyecto revisado y aprobado por el equipo.

## 25. Registro de cambios

| Versión | Cambio | Fecha | Responsable |
| ------- | ------ | ----- | ----------- |
| 1.0 | Especificación inicial del asistente virtual SIVPRO | 25/11/2026 | Bryan Franco y Andres Mauricio |
| 1.1 | Incorporación de las decisiones de clarificación (tabla siguiente), definiciones de inventario, pedidos y devoluciones, estructura de carpetas real y herramientas de pruebas | 25/11/2026 | Bryan Franco y Andres Mauricio |

### Decisiones de clarificación (versión 1.1)

| ID    | Tema | Decisión | Secciones afectadas |
| ----- | ---- | -------- | ------------------- |
| DC-01 | Tiempo máximo de respuesta | 10 segundos por consulta | RNF-01, CA-26, CP-32 |
| DC-02 | Concurrencia | Hasta 3 consultas simultáneas y una por conversación | RNF-01 |
| DC-03 | Gestión de estado | useState y useReducer, sin Redux | 9, 12 |
| DC-04 | Conversación | Solo en memoria; se borra al cerrar sesión o tras 15 min de inactividad | RF-22, 13, 15 |
| DC-05 | Acceso | Botón flotante "Asistente" en la esquina inferior derecha | 13 |
| DC-06 | Registro de errores | console.error con tipo, código, fecha y hora | 15 |
| DC-07 | Compatibilidad | Chrome, Edge y Chrome móvil; anchos de 360 a 1366 px | RNF-05 |
| DC-08 | Modelo de IA | Claude Sonnet 5.5, sujeto a verificación | 7 |
| DC-09 | Pruebas automatizadas | node --test, Playwright y npm run typecheck | 7, 20 |
| DC-10 | Inventario y pedidos | Inventario = existencias de insumos y productos; pedidos = ventas según su estado | 4, RF-08, RF-12 |