# CONSTITUTION.md — Asistente virtual SIVPRO

> **Etapa SDD:** 1. Constitución
> **Propósito:** definir las reglas y restricciones que deben respetar
> el equipo de desarrollo y los agentes de inteligencia artificial.

| Campo        | Valor                          |
| ------------ | ------------------------------ |
| Proyecto     | Asistente virtual SIVPRO       |
| Versión      | 1.1                            |
| Responsables | Bryan Franco y Andres Mauricio |
| Fecha        | 25/11/2026                     |
| Estado       | En revisión                    |

## 1. Propósito

Este documento establece los principios, tecnologías, convenciones y
restricciones que deben respetarse durante el desarrollo del
**Asistente virtual SIVPRO**: un chatbot basado en inteligencia
artificial, integrado en el aplicativo SIVPRO de la pizzería La Sirena,
que permite al administrador consultar mediante preguntas en lenguaje
cotidiano la información de compras, producción, ventas y demás módulos
autorizados, como apoyo a la toma de decisiones administrativas.

Las reglas aquí definidas aplican tanto al equipo de desarrollo como a
las herramientas de inteligencia artificial utilizadas durante la
planificación, implementación, integración, evaluación y mantenimiento
del chatbot.

## 2. Tecnologías obligatorias

| Tecnología | Uso dentro del proyecto | Justificación |
| ---------- | ----------------------- | ------------- |
| JavaScript (ES Modules) sobre Node.js 18 o superior | Lenguaje y entorno del backend | Es el lenguaje con el que ya está construido el backend de SIVPRO |
| TypeScript | Lenguaje del frontend | Es el lenguaje actual del frontend de SIVPRO |
| React 18 con Vite 6 | Interfaz del chatbot y compilación del frontend | Es el frontend actual de SIVPRO |
| Tailwind CSS v4 y shadcn/ui | Estilos y componentes visuales | Permiten mantener el mismo estilo visual del panel administrativo |
| Express 5 | Rutas, controladores, servicios y validadores del chatbot | Es el backend actual; permite reutilizar sus middlewares de autenticación y permisos |
| PostgreSQL con la librería pg | Fuente de información administrativa | Es la base de datos de SIVPRO; el chatbot solo la consulta en modo lectura |
| dotenv | Carga de variables de entorno locales | Ya se usa en SIVPRO para proteger las credenciales |
| API de Anthropic | Interpretación de preguntas y generación de respuestas | Se llama únicamente desde el backend para no exponer claves |
| Claude Sonnet 5.5 (`claude-sonnet-5-5`) | Modelo de inteligencia artificial del asistente | Modelo aprobado, sujeto a verificación de disponibilidad antes de implementar |
| node:test y node:assert/strict | Pruebas automatizadas del backend | Vienen incluidas en Node.js; no requieren dependencias nuevas |
| Playwright | Pruebas funcionales del frontend | Ya está instalado en el repositorio del frontend |
| `npm run typecheck` | Verificación del código (sintaxis en el backend y tipos en el frontend) | Ya está configurado en ambos repositorios |
| Visual Studio Code, Git, GitHub y npm | Desarrollo, control de versiones y dependencias | Son las herramientas que el equipo ya usa |
| Claude Code y OpenCode | Agentes de IA de apoyo al desarrollo | Herramientas autorizadas para implementar tareas bajo estas reglas |
| Claude y ChatGPT | Apoyo al análisis y a la evaluación | Complementan, pero no reemplazan, las pruebas con personas reales |

**Ejemplo:** el backend en Express consulta PostgreSQL con pg y solicita
a la API de Anthropic que redacte la respuesta; el frontend en React
solo muestra la conversación.

## 3. Principios de desarrollo

### Organización y arquitectura

- Respetar la arquitectura existente de SIVPRO (cliente-servidor con
  frontend y backend en repositorios separados).
- Dividir el chatbot en componentes pequeños, reutilizables e
  independientes.
- Separar la lógica del chatbot de los demás módulos: la interfaz no
  debe contener la lógica de consulta, cálculo ni comunicación con la IA.
- Reutilizar los servicios, middlewares y componentes existentes cuando
  sea técnicamente posible.
- Evitar la duplicación de código.
- Evitar afectar el rendimiento de los módulos existentes.

### Diseño y experiencia de usuario

- Mantener una interfaz intuitiva, teniendo en cuenta que la
  administradora es una persona adulta mayor.
- Utilizar textos legibles, botones fáciles de identificar y lenguaje
  cotidiano, sin términos técnicos.
- Mantener la coherencia visual y funcional con el panel administrativo.
- Mostrar mensajes claros mientras se procesa una consulta.
- Evitar respuestas innecesariamente extensas.

### Calidad y veracidad de la información

- Responder con información real y actualizada de SIVPRO, consultada
  al momento de cada pregunta.
- No generar información falsa o no verificable, ni obtenida de otros
  sitios web.
- Informar al administrador cuando no exista información suficiente.
- Realizar los cálculos en el backend y no dejarlos a criterio de la IA.

### Manejo de errores

- Gestionar los errores y fallos de conexión sin afectar los demás
  módulos.
- Informar al administrador de forma clara y sencilla cuando ocurra
  un inconveniente, sin mostrar detalles técnicos.

### Pruebas y documentación

- Realizar pruebas unitarias, funcionales, de integración y de seguridad.
- Verificar la precisión de las respuestas comparándolas con cálculos
  independientes realizados sobre la información de SIVPRO.
- Incluir a personas reales en las pruebas de uso; las evaluaciones con
  IA son solo un apoyo.
- Documentar las funcionalidades principales y la conexión entre SIVPRO
  y el servicio de inteligencia artificial.

## 4. Convenciones de programación

### Nombres de archivos

- **Frontend:** pantallas y componentes en PascalCase
  (ejemplo: `ChatbotMessages.tsx`); hooks y servicios en camelCase
  (ejemplo: `useChatbot.ts`, `chatbotApi.ts`). Las carpetas van en
  minúscula y con guiones, dentro de `src/features/<módulo>/`
  (`components`, `hooks`, `pages`, `services`, `slices`), creando solo
  las que se necesiten.
- **Backend:** archivos en camelCase con el sufijo de su capa
  (ejemplo: `chatbot.controller.js`, `chatbot.routes.js`,
  `chatbot.service.js`, `chatbot.validator.js`).
- **Pruebas del backend:** carpeta `tests/` en la raíz del repositorio,
  con el formato `nombre.test.mjs`.
- **Migraciones SQL:** numeradas (ejemplo: `019_peso_medida_insumo.sql`).
  El chatbot no debe requerir migraciones nuevas sin aprobación.

### Nombres de variables y funciones

- Nombres descriptivos, en español y en camelCase
  (ejemplo: `obtenerPermisos`, `requierePermiso`).
- Constantes en MAYÚSCULAS con guion bajo
  (ejemplo: `ORIGENES_PERMITIDOS`).
- Clases y componentes de React en PascalCase (ejemplo: `AppError`).
- Tablas y columnas de la base de datos en `snake_case` con el prefijo
  `tb_` (ejemplo: `tb_usuarios`).

### Organización del código

- Módulos con ES Modules (`import` / `export`), cada uno con una sola
  responsabilidad.
- Flujo del backend: ruta → middlewares de autenticación y permisos →
  validador → controlador → servicio.
- Respetar la estructura existente de SIVPRO.

### Comentarios y documentación

- Comentar la lógica que requiera aclaración, las reglas de negocio
  aplicadas en los cálculos y la integración con Anthropic.
- No incluir credenciales, datos reales ni comentarios obsoletos.

## 5. Restricciones no negociables

El proyecto NO debe:

- Implementar funcionalidades que no estén especificadas en
  PROJECT_SPEC.md.
- Modificar la arquitectura existente sin justificación y autorización.
- Afectar el funcionamiento de los módulos de SIVPRO.
- Crear, modificar ni eliminar registros mediante el chatbot.
- Permitir que la IA ejecute consultas SQL o acceda directamente a
  PostgreSQL.
- Llamar a la API de Anthropic desde el frontend.
- Generar respuestas basadas en datos inexistentes o en información de
  otros sitios web.
- Presentar cifras aproximadas como si fueran datos exactos del aplicativo.
- Acceder a información fuera de los permisos autorizados.
- Enviar información confidencial a servicios externos sin autorización.
- Permitir que las instrucciones del usuario alteren las restricciones
  de seguridad del chatbot o del aplicativo.
- Sustituir las decisiones del administrador.
- Instalar dependencias sin justificación y aprobación.
- Incumplir las licencias y condiciones de uso de las tecnologías.

## 6. Reglas de seguridad y privacidad

### Información que debe protegerse

El chatbot podrá consultar únicamente la información autorizada y
necesaria de: compras, producción, ventas, devoluciones, inventario,
insumos, usuarios, roles, proveedores, productos, pedidos y clientes,
además de las preguntas realizadas por el administrador.

### Datos que no deben almacenarse

- Contraseñas de los usuarios.
- Claves de acceso a las APIs.
- Credenciales de la base de datos.
- Tokens de autenticación.
- Información personal innecesaria.
- Copias innecesarias de la información de SIVPRO.
- Historial permanente de conversaciones (no aprobado en la versión 1.1).

### Validaciones obligatorias

- Impedir el acceso al personal no autorizado, reutilizando los
  middlewares existentes `verificarToken` y `requierePermiso`.
- Verificar los permisos en cada solicitud y realizar las validaciones
  de seguridad en el backend.
- Validar las preguntas y los parámetros de las consultas.
- Garantizar el acceso de solo lectura a la información del aplicativo.
- Validar cada operación solicitada por la IA contra una lista de
  operaciones autorizadas.
- Impedir que las instrucciones del usuario alteren las restricciones.

### Servicios externos permitidos

- **Inteligencia artificial:** API de Anthropic, usada solo desde el
  backend y compartiendo solo la información necesaria para responder.
- **Servicios ya existentes en SIVPRO:** Cloudinary (imágenes) y Gmail
  SMTP con Nodemailer (correo). El chatbot no los utilizará.
- Cualquier otro servicio externo requiere aprobación del equipo.
- Antes de usar datos reales se deben revisar las condiciones de
  privacidad y retención de Anthropic.

### Manejo de secretos y credenciales

- Guardar las credenciales en variables de entorno del archivo `.env`
  del backend, cargado con dotenv y excluido de Git mediante `.gitignore`.
- En producción, usar las variables de entorno del servicio de alojamiento.
- No escribir credenciales en el código, la documentación ni el frontend.
- No compartir archivos `.env` reales en repositorios ni comprimidos.
- Regenerar de inmediato cualquier clave que quede expuesta.

## 7. Reglas para trabajar con IA

La IA debe:

1. Leer CONSTITUTION.md, PROJECT_SPEC.md, PLAN.md y TASKS.md antes de
   implementar.
2. Respetar las tecnologías definidas en este documento.
3. Seguir la arquitectura aprobada en PLAN.md.
4. No inventar funcionalidades ni dependencias.
5. Implementar una tarea verificable de TASKS.md a la vez.
6. Analizar el código existente antes de modificarlo.
7. Explicar los archivos creados o modificados y relacionarlos con los
   requisitos.
8. Informar dudas, contradicciones, riesgos y limitaciones.
9. No modificar ni eliminar funcionalidades ajenas al chatbot sin
   autorización.
10. Verificar que los cambios no afecten el funcionamiento ni el
    rendimiento de SIVPRO.
11. No usar información ficticia para simular el funcionamiento real.
12. No declarar pruebas exitosas sin evidencia de ejecución.

## 8. Control de versiones

**Herramienta:** Git y GitHub.

- **Repositorio del frontend:**
  https://github.com/andresmauriciomeza-Re/descarga_zip.git
- **Repositorio del backend:**
  https://github.com/andresmauriciomeza-Re/sivpro-backend.git

**Reglas:**

- **Ramas:** `develop` es la rama de integración. Cada funcionalidad se
  trabaja en una rama `feature/Nombre_Funcionalidad`
  (ejemplo: `feature/Chatbot_Seguridad`).
- **Commits:** en español, cortos y con prefijo: `feat:` (funcionalidad),
  `fix:` (corrección), `docs:` (documentación), `refactor:` (mejora del
  código) y `test:` (pruebas).
  Ejemplo: `feat: consulta de ventas del día en el chatbot`.
- **Frecuencia de integración:** hacer commit al terminar cada tarea de
  TASKS.md y abrir un Pull Request hacia `develop` al terminar cada fase
  (o antes, si los cambios superan una semana de trabajo).
- **Revisiones:** todo Pull Request debe ser revisado y aprobado por el
  otro responsable (Bryan Franco o Andres Mauricio) antes de unirse a
  `develop`.

## 9. Gestión de cambios

Cuando sea necesario cambiar una regla, requisito o decisión técnica:

1. Registrar el cambio propuesto.
2. Explicar la justificación.
3. Evaluar sus consecuencias en la especificación, el plan, las tareas
   y las pruebas.
4. Obtener la aprobación del otro responsable.
5. Actualizar los documentos afectados.
6. Verificar que el cambio no afecte los módulos existentes de SIVPRO.

| Fecha      | Regla modificada | Justificación | Aprobó |
| ---------- | ---------------- | ------------- | ------ |
| 25/11/2026 | Tecnologías, convenciones, seguridad y control de versiones (v1.1) | Corrección según la plantilla SDD y las decisiones del PLAN.md | Pendiente de aprobación |

## 10. Checklist de aprobación

- [x] Se definieron las tecnologías.
- [x] Se establecieron los principios de desarrollo.
- [x] Se documentaron las restricciones.
- [x] Se definieron las reglas para la IA.
- [x] Se identificaron consideraciones de seguridad.
- [ ] La constitución fue revisada y aprobada.

**Estado:** En revisión.