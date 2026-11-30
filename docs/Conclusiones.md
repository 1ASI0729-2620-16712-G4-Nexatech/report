# Conclusiones

## Conclusiones y recomendaciones

### Conclusiones generales

1. **Sobre el Problem Statement.** Las entrevistas de descubrimiento confirmaron el vacío planteado en la sección 1.2.2.1: las agencias pierden la visibilidad del grupo al ingresar en zonas sin cobertura y solo se enteran de un problema cuando alguien logra comunicarlo. Al cierre del proyecto, VitalTrek aborda ese vacío de extremo a extremo en los productos desplegados: la agencia configura la ruta con sus checkpoints y ventanas de tiempo, el Field Guide inicia el tour y sincroniza en cada checkpoint la telemetría capturada sin cobertura, el servidor evalúa las lecturas y genera Early Warning Alerts, y la agencia gestiona el incidente, notifica al personal mediante un servicio externo y cierra el tour con su Tour Summary.

2. **Sobre los assumptions.** Los assumptions de usuario se sostuvieron en la validación: las agencias valoraron el registro al paso por el checkpoint frente a sus protocolos en papel y hojas de cálculo, y todos los turistas indicaron que preferirían una agencia que use la solución. Dos assumptions se ajustaron: la interfaz debía usar las unidades de planificación de la agencia (horas y días) y no las del modelo técnico (minutos), y el manifiesto debía admitir información de salud, que las agencias recogen antes de cada salida. Ambos ajustes se implementaron en el Sprint 4.

3. **Sobre los Hypothesis Statements.** La validación con usuarios respaldó de forma cualitativa la H1 (configuración de ruta, checkpoints y ventanas de tiempo): los tres participantes del Segmento 1 completaron la configuración y la compararon favorablemente con su práctica actual. Las hipótesis H2 a H5 y H7 (sincronización en checkpoints, motor de reglas, dashboard con alertas, notificación al guía y Tour Summary) quedaron implementadas y verificadas funcionalmente en el Sprint 4, pero no se sometieron a sesiones de validación con usuarios, porque su integración con las Web Applications se completó después de las entrevistas. La H6 se validó parcialmente con los turistas, que descargaron la información del tour para consultarla sin señal; la consulta offline de Route Notes por el Field Guide (US19) no se planificó en ningún Sprint. La H8 (monetización) quedó fuera del MVP, como se definió en la sección 1.2.1.

4. **Sobre los criterios de éxito.** Los criterios de la sección 1.2.2.1 (consultas por tramo, reducción del 40 % en el tiempo de detección de retrasos, 70 % de alertas con acción registrada, 25 % de renovación y 85 % de percepción de seguridad alta) se definieron para un piloto con agencias reales y no pueden medirse en el alcance académico del proyecto. El producto final sí deja la instrumentación necesaria para medirlos: cada alerta y cada incidente registran sus transiciones con autor y fecha, y el Tour Summary consolida checkpoints, alertas e incidentes por expedición.

5. **Sobre la arquitectura.** La separación en bounded contexts definida en el Design-Level EventStorming se mantuvo durante la implementación y se amplió con el contexto IAM. Los siete bounded contexts del RESTful Web Services se comunican mediante fachadas de capa anticorrupción y se reflejan en las capas `domain`, `application`, `infrastructure` y `presentation` de las Web Applications, lo que permitió que cada integrante liderara un contexto completo sin bloquear al resto.

6. **Sobre el producto final.** Al cierre del Sprint 4 (TB2) se encuentran desplegadas las versiones finales de los tres productos: el Landing Page `v1.2.0` y las Web Applications `v1.2.0` en Vercel, y el RESTful Web Services `v1.1.0` en Render con MySQL en Railway, con 80 endpoints documentados con OpenAPI y publicados en Scalar. La solución integra el servicio externo Resend para las notificaciones de emergencia, aplica autenticación JWT y autorización por rol y agencia, ofrece internacionalización en inglés y español en los tres productos, y cuenta con 281 pruebas automatizadas en el backend y 43 en las Web Applications.

7. **Sobre el proceso.** La aplicación de GitFlow, Pull Requests revisados, Conventional Commits y Semantic Versioning permitió mantener trazabilidad entre historias de usuario, tasks, ramas, commits y versiones publicadas. Se completaron 4 Sprints con 48 historias y 198 Story Points (30, 28, 57 y 83 Story Points por Sprint). La carga estimada se mantuvo entre 105 y 115 horas en los tres primeros Sprints y creció a 178 horas en el Sprint 4, en el que se integraron cinco bounded contexts de extremo a extremo.

### Recomendaciones y roadmap

1. **Validación de la operación en ruta.** Realizar una nueva ronda de entrevistas de validación, con tres a cinco participantes por segmento, sobre el inicio del tour, la sincronización en checkpoints, la atención de alertas, la gestión de incidentes y el cierre del tour, que no se evaluaron con usuarios.
2. **Piloto con agencias.** Ejecutar un piloto con agencias de Cusco y Áncash para medir los criterios de éxito del Problem Statement con datos reales de operación.
3. **Integración con hardware.** Reemplazar el envío de lotes desde las Web Applications por la captura real de wearables y la sincronización mediante checkpoints Bluetooth, manteniendo el contrato idempotente del API de lotes.
4. **Demandas de los usuarios aún pendientes.** Exportar el historial de cada grupo para aseguradoras y mayoristas, mostrar al turista su ubicación y el avance por tramos, implementar la consulta offline de Route Notes (US19) y permitir que el guía registre el contacto de emergencia de un participante.
5. **Infraestructura.** Migrar el RESTful Web Services a un plan de hosting sin arranque en frío y verificar un dominio propio en Resend para ampliar la lista de destinatarios de las notificaciones.
6. **Modelo de negocio.** Validar el módulo de suscripción con una pasarela de pagos (H8) después de comprobar el valor operativo del MVP en el piloto.

### Conclusiones del Sprint 1

1. El Sprint 1 cumplió su objetivo: se publicó la primera versión del Landing Page de VitalTrek, bilingüe (español e inglés), responsive y desplegada en Vercel, con las 11 historias comprometidas (US01 a US06, US33 y TS01 a TS04) y los 30 Story Points planificados.

2. La descomposición de las historias en 21 tasks de entre 4 y 8 horas (105 horas en total) y la matriz de líderes y colaboradores permitieron repartir el trabajo en paralelo y sin bloqueos, con una carga entre 17 y 28 horas por integrante.

3. Las decisiones de calidad se tomaron desde el inicio: tokens de estilo centralizados, adaptación a los anchos de 360, 768, 1024 y 1440 px, paridad de claves entre los idiomas, contraste según WCAG 2.1 AA, acceso directo al contenido principal, metadatos SEO y validación del marcado con el W3C. Esto dejó una base de interfaz y de identidad visual reutilizable en las Web Applications.

4. El Landing Page cumple su función de captación: presenta la propuesta de valor por segmento, los planes, el equipo, el formulario de solicitud de información y el tratamiento de datos personales. En la validación, todos los participantes comprendieron el monitoreo por checkpoints en zonas sin cobertura; las observaciones se limitaron a la falta de un formulario de contacto visible para uno de los participantes.

5. La retrospectiva identificó que la integración del trabajo se concentró al final del Sprint, lo que dificultó revisar los cambios con anticipación. Como acción de mejora, desde el Sprint 2 se adoptaron feature branches y Pull Requests revisados, y desde el 7 de septiembre de 2026 se aplican las convenciones de commits y de nombres de ramas.

### Conclusiones del Sprint 2

1. El Sprint 2 cumplió su objetivo para TB1: se entregó la primera versión de las Web Applications con Vue 3 y Vite, desplegada en Vercel, que cubre la preparación completa de una expedición (rutas, checkpoints, ventanas de tiempo esperadas, grupos, asignación de guía y manifiesto) y la consulta del progreso estimado. Se completaron las 7 historias comprometidas, equivalentes a 28 Story Points y 109 horas en 20 tasks.

2. El uso de una Fake API con json-server permitió desarrollar y validar la interfaz y las reglas de negocio (rechazo de nombres de ruta duplicados, órdenes de checkpoint repetidos, ventanas con límites inconsistentes, fechas pasadas, documentos duplicados y capacidad excedida) antes de contar con el backend, y redujo el riesgo de la integración posterior.

3. La arquitectura por capas (`domain`, `application`, `infrastructure` y `presentation`), junto con los assemblers y los stores de Pinia, aisló el acceso a datos del resto de la aplicación. Esta decisión permitió reemplazar la Fake API por el RESTful Web Services en el Sprint 3 sin rehacer las vistas.

4. El Sprint 2 incorporó la internacionalización con vue-i18n, la selección de espacio de trabajo según el rol (Operations Administrator y Field Guide) y mensajes de validación localizados. La retroalimentación de TB1 mostró que el Landing Page aún tenía aspectos de Responsive Web Design y de contenido por mejorar, y que debía evidenciarse la participación de todos los integrantes; ambos puntos se atendieron en el Sprint 3.

5. Como limitación, el seguimiento de progreso (US20) se apoyó en datos simulados y la aplicación no incluía autenticación real ni persistencia productiva. El dashboard sirvió para validar la presentación del tramo actual, del último checkpoint y de la antigüedad de la sincronización, pero no puede considerarse evidencia del funcionamiento con telemetría real.

### Conclusiones del Sprint 3

1. El Sprint 3 cumplió su objetivo: se implementó y desplegó el RESTful Web Services con ASP.NET Core 10, Entity Framework Core y MySQL, y se integró con las Web Applications ya publicadas. Se completaron las 13 historias comprometidas (TS06, TS07, TS09 y US07 a US16), equivalentes a 57 Story Points, el sprint de mayor alcance del proyecto, casi el doble de los anteriores.

2. El backend se organizó en bounded contexts con capas de dominio, aplicación, infraestructura e interfaces. Cada integrante asumió al menos un contexto completo (IAM y Expedition Setup, Safety Monitoring, Incident Response, Tour Closure y Checkpoint Sync), con fachadas ACL entre contextos y migraciones versionadas, lo que dejó evidencia individual verificable y una base preparada para integrar la telemetría de los wearables.

3. La seguridad se resolvió desde el inicio: contraseñas cifradas con BCrypt, tokens JWT firmados con HS256, autorización por rol y por agencia, y aislamiento de los datos de cada agencia en todas las consultas. Las credenciales se retiraron de los archivos versionados y se gestionan mediante variables de entorno en Render.

4. La documentación con OpenAPI y Scalar, con respuestas estandarizadas (`201`, `400`, `401`, `403`, `404` y `409`) y descripciones localizadas, permitió probar el servicio desplegado desde el navegador y facilita su consumo por las Web Applications y por futuros clientes.

5. El despliegue con Docker en Render, MySQL administrado en Railway y Vercel para el frontend, con migraciones y datos de demostración aplicados al iniciar, permitió publicar tres productos versionados con GitFlow y Semantic Versioning. La integración del frontend se limitó a IAM y Expedition Setup; el seguimiento en campo, la sincronización de checkpoints, las alertas, los incidentes y el cierre del tour se muestran como funcionalidades de un próximo sprint.

6. Las entrevistas de validación, realizadas sobre las versiones desplegadas, aportaron los primeros hallazgos con usuarios reales. Validaron el flujo de configuración de expediciones y el registro de la preparación del turista, y revelaron mejoras de usabilidad sobre funcionalidades ya entregadas en los sprints anteriores, que se incorporan al Product Backlog para la entrega final.

### Conclusiones del Sprint 4

1. El Sprint 4 cumplió su objetivo: se completó la operación en ruta de VitalTrek y se integró de extremo a extremo con las Web Applications. Se completaron las 17 historias comprometidas (US17, US18, US20 a US32, TS08 y TS10), equivalentes a 83 Story Points, descompuestas en 31 tasks y 178 horas.

2. Cada integrante implementó su bounded context tanto en el RESTful Web Services como en las Web Applications, con una feature branch y un Pull Request por contexto. Esto atendió la acción de mejora de la retrospectiva del Sprint 3, en la que la integración con el frontend había quedado pendiente.

3. La operación sin cobertura se resolvió con contratos idempotentes: la telemetría, los lotes de sincronización y las acciones de evacuación incluyen identificadores de cliente, de modo que un reenvío desde una zona sin señal no duplica registros. La evaluación de riesgo se trasladó al servidor, que evalúa cada lote sincronizado y revisa periódicamente las sesiones activas, y cada alerta conserva su regla y su evidencia.

4. La integración del servicio externo Resend cumple el requisito de acceso a un servicio de terceros. Las credenciales se gestionan solo mediante variables de entorno en Render y los envíos se limitan a una lista de destinatarios autorizados del personal de la agencia.

5. Las seis observaciones de la evaluación heurística de la sección 5.3.3 se corrigieron en este Sprint, lo que cerró el ciclo entre la validación con usuarios y la implementación. Las pruebas automatizadas crecieron de 63 a 281 en el backend y de 12 a 43 en las Web Applications.

6. Como oportunidad de mejora, la integración de los bounded contexts se concentró entre el 25 y el 29 de noviembre, y las funcionalidades de operación en ruta no pudieron validarse con usuarios antes del cierre del proyecto.

## Video About-the-Team

El Video About-the-Team resume el proceso de trabajo de NexaTech durante los cuatro Sprints del proyecto VitalTrek. Incluye escenas de las sesiones de trabajo del equipo (Sprint Planning, sesiones de EventStorming, entrevistas y revisiones de Pull Requests), acompañadas de una narración en voz en off que explica cómo se organizó el trabajo con Scrum, GitFlow y la distribución de un bounded context por integrante. En la segunda parte, cada integrante presenta ante cámara su testimonio sobre las actividades realizadas, el logro del ABET – EAC – Student Outcome 5 y las competencias desarrolladas en el curso. El video se incrusta en el Landing Page.

| Elemento | Información |
| --- | --- |
| Nombre del video | upc-pre-202620-1asi0730-16712-nexatech-about-the-team-sprint-4 |
| Duración | PENDIENTE-DURACION |
| Microsoft Stream | [Ver video](PENDIENTE-URL-STREAM-ABOUT-THE-TEAM) |
| YouTube (incrustado en el Landing Page) | [Ver video](PENDIENTE-URL-YOUTUBE-ABOUT-THE-TEAM) |

![Captura del Video About-the-Team](../assets/images/conclusions/about-the-team.png)

*Figura C-1. Video About-the-Team de NexaTech.*

**Secuencia de contenido**

| Inicio (hh:mm:ss) | Sección | Contenido |
| --- | --- | --- |
| 00:00:00 | Presentación | Presentación de NexaTech y del producto VitalTrek. |
| PENDIENTE | Proceso de trabajo | Retrospectiva del equipo con escenas de las sesiones de trabajo de los cuatro Sprints y narración en voz en off. |
| PENDIENTE | Testimonio — Cayanchi Avila, Milenko Rubén | Actividades realizadas, logro del Student Outcome y competencias desarrolladas. |
| PENDIENTE | Testimonio — Herrera Enriquez, Diego Fernando | Actividades realizadas, logro del Student Outcome y competencias desarrolladas. |
| PENDIENTE | Testimonio — León Naupari, Jorge Mateo | Actividades realizadas, logro del Student Outcome y competencias desarrolladas. |
| PENDIENTE | Testimonio — Mendoza Blanco, Ariel Roberto | Actividades realizadas, logro del Student Outcome y competencias desarrolladas. |
| PENDIENTE | Testimonio — Rodriguez Rojas, Miler Alexander | Actividades realizadas, logro del Student Outcome y competencias desarrolladas. |
| PENDIENTE | Cierre | Logros alcanzados por el equipo y agradecimientos. |
