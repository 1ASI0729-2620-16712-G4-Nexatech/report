# Capítulo IV: Product Design

Este capítulo establece las decisiones de diseño que guían la experiencia digital de **VitalTrek**. La propuesta busca comunicar seguridad, claridad operativa y confianza en el contexto del turismo de aventura en rutas remotas del Perú. Las decisiones se aplican primero al Landing Page desarrollado para AV1 y sirven como base para las futuras Web Applications de operadores y guías.

## 4.1. Style Guidelines

VitalTrek utiliza un sistema visual sobrio, accesible y consistente. La identidad combina referencias de montaña y naturaleza con señales de seguridad y monitoreo tecnológico, evitando una estética turística genérica o recreativa. La interfaz debe transmitir calma, precisión y preparación ante escenarios de conectividad limitada.

### 4.1.1. General Style Guidelines

#### Branding y tono de comunicación

La marca VitalTrek comunica **safe adventure beyond signal**: el usuario debe percibir que la plataforma acompaña la operación de una expedición aun cuando no exista cobertura móvil continua. El tono es profesional, sereno, directo y empático. Se evitan mensajes alarmistas, promesas de monitoreo celular permanente y lenguaje técnico innecesario para visitantes no especializados.

La interfaz usa inglés como idioma predeterminado (`en_US`) y ofrece español latinoamericano (`es_419`) mediante i18n. Los términos de negocio definidos en el Ubiquitous Language, como *Route*, *Checkpoint*, *Expedition Group* y *Early Warning Alert*, se conservan cuando facilitan la precisión del dominio.

<br>![Logo de VitalTrek](../assets/images/chapter-4/logo.jpg)<br>

#### Principios de diseño

| Principio                     | Aplicación en VitalTrek                                                                                                           |
| ----------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| Seguridad comprensible        | La información crítica se presenta con jerarquía clara, etiquetas explícitas y acciones reconocibles.                             |
| Claridad antes que decoración | Cada sección y componente comunica un objetivo concreto; se evita saturar las pantallas con elementos visuales no funcionales.    |
| Offline-aware                 | El contenido explica que la telemetría se almacena offline y se sincroniza en checkpoints; no promete conectividad continua.      |
| Confianza y trazabilidad      | Se muestran procesos, estados y beneficios con mensajes verificables y consistentes.                                              |
| Inclusión                     | Tipografía legible, contraste suficiente, navegación por teclado, textos alternativos y contenido disponible en inglés y español. |

#### Paleta de color

| Token        | Color     | Uso principal                                                                             |
| ------------ | --------- | ----------------------------------------------------------------------------------------- |
| Forest Green | `#0F3D2E` | Color institucional, encabezados oscuros, footer y superficies de alta jerarquía.         |
| Alpine Teal  | `#1C7C7D` | Elementos interactivos secundarios, indicadores de estado y enlaces destacados.           |
| Safety Amber | `#F2A93B` | Call-to-action prioritarios, indicadores de atención y acentos visuales.                  |
| Off-white    | `#F7F4EA` | Fondo principal y superficies claras.                                                     |
| Charcoal     | `#1E2423` | Texto principal y contraste sobre fondos claros.                                          |
| Mist         | `#D9E2DC` | Bordes, divisores y fondos de baja jerarquía.                                             |
| Alert Red    | `#C94B42` | Alertas críticas en las futuras aplicaciones operativas; no se usa como color decorativo. |

El color nunca es el único medio para comunicar un estado. Una alerta, error o confirmación debe combinar color, ícono, etiqueta textual y, cuando corresponda, una descripción de la acción requerida.

#### Tipografía

| Uso                 | Familia             |    Peso | Tamaño desktop | Tamaño móvil |
| ------------------- | ------------------- | ------: | -------------: | -----------: |
| Display / Hero      | Sora, sans-serif    |     700 |          56 px |        40 px |
| H1                  | Sora, sans-serif    |     700 |          48 px |        36 px |
| H2                  | Sora, sans-serif    |     600 |          36 px |        28 px |
| H3                  | Sora, sans-serif    |     600 |          24 px |        22 px |
| Texto de cuerpo     | DM Sans, sans-serif |     400 |          16 px |        16 px |
| Texto de apoyo      | DM Sans, sans-serif | 400–500 |          14 px |        14 px |
| Botones y etiquetas | DM Sans, sans-serif |     600 |       14–16 px |     14–16 px |

Los encabezados utilizan Sora por su estructura contemporánea y legible. DM Sans se utiliza en cuerpos de texto, formularios y controles por su claridad en tamaños pequeños. La altura de línea mínima es `1.5` para párrafos y `1.2` para títulos.

#### Espaciado, forma y composición

La interfaz se construye sobre una escala base de 4 píxeles: `4, 8, 12, 16, 24, 32, 48, 64 y 96 px`. Esta escala se aplica a márgenes, paddings, separación entre secciones y componentes.

- Contenedor máximo de contenido: `1200 px`.
- Margen horizontal mínimo: `24 px` en desktop y `16 px` en móvil.
- Radio de borde: `8 px` para controles y `16 px` para tarjetas.
- Bordes: `1 px` en Mist para componentes claros.
- Sombras: discretas y funcionales, usadas solo para separar superficies interactivas.
- Las secciones alternan fondos Off-white, blanco y Forest Green para sostener la jerarquía de lectura.

#### Imágenes e iconografía

Las imágenes deben representar trekking, rutas de montaña, grupos organizados y operación responsable. Se priorizan fotografías o ilustraciones de apariencia documental, con overlays que aseguren legibilidad del texto. Se evitan íconos genéricos de turismo como aviones, palmeras o brújulas decorativas.

La iconografía debe ser lineal, simple y consistente. Todo ícono que comunique una acción debe tener etiqueta visible o un nombre accesible mediante `aria-label`.

#### Accesibilidad general

- Contraste mínimo de texto y controles según WCAG AA.
- Texto alternativo descriptivo para imágenes informativas.
- Foco visible para enlaces, botones, selector de idioma y campos de formulario.
- Navegación completa mediante teclado.
- Etiquetas explícitas para formularios; no usar únicamente placeholders.
- Estados de error descritos con texto claro y asociando el mensaje al campo correspondiente.

### 4.1.2. Web Style Guidelines

#### Diseño responsive

El Landing Page es mobile-first y se adapta a los principales anchos de pantalla.

| Breakpoint   | Rango         | Comportamiento esperado                                                                  |
| ------------ | ------------- | ---------------------------------------------------------------------------------------- |
| Mobile       | 320–767 px    | Una columna, menú colapsado, CTAs a ancho completo cuando sea necesario.                 |
| Tablet       | 768–1023 px   | Dos columnas en secciones de beneficios y tarjetas adaptadas.                            |
| Desktop      | 1024–1439 px  | Grid de 12 columnas, navegación completa y composición horizontal del hero.              |
| Wide desktop | 1440 px o más | Contenido limitado por el contenedor de 1200 px para evitar líneas excesivamente largas. |

#### Componentes web

| Componente         | Regla visual e interacción                                                                                                              |
| ------------------ | --------------------------------------------------------------------------------------------------------------------------------------- |
| Header             | Navegación persistente, logo enlazado al inicio, selector de idioma y CTA visible en desktop. En móvil se transforma en menú colapsado. |
| Botón primario     | Fondo Safety Amber, texto Charcoal, etiqueta con verbo de acción; por ejemplo, `Request a demo`.                                        |
| Botón secundario   | Fondo transparente o Forest Green, borde visible y etiqueta descriptiva; por ejemplo, `See how it works`.                               |
| Enlace             | Texto Alpine Teal o Forest Green, subrayado o indicador visible al foco y hover.                                                        |
| Tarjeta            | Fondo claro, borde Mist, radio de 16 px, título, texto breve e ícono o imagen funcional.                                                |
| Formulario         | Etiqueta sobre cada campo, validación visible, mensaje de éxito y errores comprensibles.                                                |
| Selector de idioma | Control accesible que muestra el idioma activo y permite alternar entre `EN` y `ES`.                                                    |
| Footer             | Enlaces a contacto, redes, términos y condiciones, privacidad, idioma y derechos de la startup.                                         |

#### Estados de interacción

- **Hover:** variación sutil de tono o elevación en controles interactivos.
- **Focus:** contorno visible de al menos 3 px en Alpine Teal o Safety Amber, con contraste suficiente.
- **Active:** reducción sutil de elevación o variación del color de fondo.
- **Disabled:** menor opacidad, cursor no interactivo y explicación cuando una acción no está disponible.
- **Loading:** indicador textual o visual que no bloquee la comprensión del contenido.
- **Error:** Alert Red acompañado de una explicación y una forma de corregir el problema.

#### Contenido y microcopy

Los textos de interfaz deben ser breves, específicos y orientados a la acción. Se priorizan verbos claros: `Request a demo`, `Explore plans`, `View safety process` y `Contact us`. Los mensajes no deben atribuir al producto capacidades no implementadas ni afirmar que existe seguimiento continuo por red celular.


#### Accessibility (a11y)

VitalTrek implementa los siguientes estándares de accesibilidad en la web:

- **ARIA landmarks**: `role="navigation"` en navbar, `role="contentinfo"` en footer, `role="dialog"` en modal, `role="tablist"` y `role="tabpanel"` en el toggle de planes.
- **aria-labelledby**: cada `<section>` referencia su `<h2>` correspondiente por ID.
- **aria-live**: región `role="status"` anuncia cambios de idioma a screen readers.
- **aria-selected**: los botones de tab de planes actualizan `aria-selected="true/false"` dinámicamente.
- **aria-expanded**: el botón hamburger reporta el estado del menú mobile.
- **aria-hidden**: todos los SVGs decorativos están marcados como `aria-hidden="true"`.
- **focus-visible**: outline naranja de 2px en todos los elementos interactivos para navegación por teclado.
- **Semántica HTML**: se usan `<nav>`, `<section>`, `<footer>`, `<address>`, `<figure>`, `<blockquote>`, `<figcaption>` según su propósito semántico.
- **Textos alternativos**: todas las imágenes tienen `alt` descriptivo; las decorativas tienen `alt=""`.

#### Internationalization (i18n)

La interfaz web soporta dos locales:

| Locale                 | Código   | Idioma por defecto |
| ---------------------- | -------- | ------------------ |
| English                | `en-US`  | Sí                 |
| Latin American Spanish | `es-419` | No                 |

El sistema i18n se implementa mediante atributos `data-i18n` en el HTML y un objeto `translations` en `main.js`. La función `toggleLanguage()` actualiza `document.documentElement.lang`, todos los elementos `[data-i18n]`, el pill del botón de idioma y anuncia el cambio mediante `aria-live`. El modal de Join también responde al toggle de idioma. El idioma predeterminado al cargar la página es inglés, conforme al statement del proyecto.

## 4.2. Information Architecture

La arquitectura de información de **VitalTrek** organiza el contenido del Landing Page y de las futuras Web Applications para que los dos segmentos objetivo definidos en la sección 1.3, **Agencias y Operadores de Turismo de Aventura** y **Turistas de Aventura**, así como los actores operativos que se desprenden de ellos (Operations Administrator y Field Guide, dentro del primer segmento), encuentren lo que necesitan con el mínimo esfuerzo. Esta decisión resulta especialmente sensible en un producto cuyo valor central es la seguridad operativa en zonas remotas: un administrador que tarda en ubicar una alerta, o un guía que no encuentra una nota de ruta sin conexión, representa un riesgo real para la integridad de un turista y no solo una fricción de usabilidad.

En esta primera entrega, la arquitectura se materializa principalmente en el Landing Page, dirigido a visitantes de ambos segmentos que aún evalúan el producto: agencias que buscan profesionalizar su operación, representadas por Vanessa Quispe, y turistas que buscan seguridad durante su recorrido, representados por Sebastian Rojas. Las decisiones para el Operations Dashboard y el Field Guide Workspace, las dos Web Applications descritas en el 4.1, quedan planteadas como base de diseño para los siguientes sprints, ya que sustentan los Epics EP02 a EP05 del Product Backlog: configuración del tour, operación offline, checkpoint y supervisión, e incidentes y cierre.

### 4.2.1. Organization Systems

La organización visual de VitalTrek combina jerarquía, secuencia y matriz según el tipo de contenido. El Hero, la propuesta de valor y los CTAs del Landing Page siguen una organización jerárquica apoyada en la escala tipográfica definida en el 4.1 (Sora para títulos, Safety Amber para las acciones prioritarias), de modo que lo más urgente se perciba antes que el contenido de soporte; el mismo criterio se aplicará en el encabezado del Operations Dashboard, donde el estado de las expediciones activas y las alertas deben mostrarse antes que el detalle histórico. La sección *How it works* del Landing Page, en cambio, sigue una organización secuencial porque describe un proceso real del dominio que solo tiene sentido en un orden fijo: configurar el tour, operar sin conexión, sincronizar en el checkpoint, evaluar el riesgo y responder. Ese mismo criterio secuencial regirá la configuración de una Route dentro del Operations Dashboard (US07 a US10) y la preparación del wearable antes de iniciar el tour (US15 a US17), ya que registrar estos pasos fuera de orden generaría configuraciones incompletas o inseguras. La organización matricial se reserva para comparar elementos homogéneos bajo los mismos criterios, como ocurre en la comparación de planes del Landing Page y como ocurrirá en la futura vista de expediciones activas del Operations Dashboard, donde cada fila será un Expedition Group y cada columna un atributo compartido (Route, Field Guide asignado, último checkpoint, estado).

Respecto a los esquemas de categorización, el contenido se agrupa principalmente por tópicos y por audiencia. Las secciones *How it works*, *For operators*, *Safety* y *Plans* del Landing Page, y los futuros módulos *Routes and checkpoints*, *Expedition groups*, *Alerts* y *Reports* del Operations Dashboard, agrupan cada uno un concepto cerrado del Ubiquitous Language, evitando que un mismo dato quede disperso entre secciones. La categorización por audiencia diferencia el contenido dirigido a Agencias y Operadores de Turismo de Aventura del contenido dirigido a Turistas de Aventura en el Landing Page, y dentro de las aplicaciones separa el Operations Dashboard, de uso del Operations Administrator, del Field Guide Workspace, de uso del Field Guide, porque ambos roles trabajan en contextos distintos: uno supervisa desde una base con conexión y el otro opera en campo, muchas veces sin cobertura. La categorización cronológica se reserva para contenido cuya utilidad depende del momento en que ocurrió: el historial de check-in por checkpoint de un Expedition Group, la lista de Early Warning Alerts e Incidents, siempre del más reciente al más antiguo y con lo no atendido destacado, y el Tour Summary que se genera al cierre de cada tour. Por último, la categorización alfabética se limita a listados pequeños y sin urgencia temporal, como el directorio de Rescue Entity disponibles para escalamiento o la lista de integrantes del equipo en la sección *Team* del Landing Page, donde ordenar por nombre resulta más natural que cualquier otro criterio.

### 4.2.2. Labeling Systems

Las etiquetas de VitalTrek buscan el mínimo número de palabras posible sin perder claridad, reutilizan los términos ya fijados en el Ubiquitous Language (Route, Checkpoint, Expedition Group, Early Warning Alert, Tour Summary) y se presentan en inglés por defecto, con equivalente en español latinoamericano mediante i18n, tal como establece el 4.1. Se evitan etiquetas de implementación interna o ambiguas: por ejemplo, se usa *Sync at checkpoint* y no *Sync job*, y *Early Warning Alert* y no *Alert record*.

| Área                     | Etiqueta (inglés)        | Equivalente `es_419`        | Propósito                                                                    |
| ------------------------ | ------------------------ | --------------------------- | ---------------------------------------------------------------------------- |
| Landing — navegación     | `Home`                   | `Inicio`                    | Volver al inicio del Landing Page.                                           |
| Landing — navegación     | `How it works`           | `Cómo funciona`             | Explicar el proceso completo del producto.                                   |
| Landing — navegación     | `For operators`          | `Para operadores`           | Mostrar beneficios dirigidos a Agencias y Operadores de Turismo de Aventura. |
| Landing — navegación     | `Safety`                 | `Seguridad`                 | Explicar el enfoque de alertas tempranas y continuidad offline.              |
| Landing — navegación     | `Plans`                  | `Planes`                    | Comparar la propuesta comercial.                                             |
| Landing — CTA            | `Request a demo`         | `Solicitar demostración`    | Captar prospectos y abrir el formulario de contacto (US05).                  |
| Landing — CTA secundaria | `See how it works`       | `Ver cómo funciona`         | Llevar al visitante al proceso operativo.                                    |
| Operations Dashboard     | `Active expeditions`     | `Expediciones activas`      | Consultar Expedition Groups en ruta (US20, US23).                            |
| Operations Dashboard     | `Routes and checkpoints` | `Rutas y puntos de control` | Configurar Route, Checkpoint y Expected Time Window (US07 a US09).           |
| Operations Dashboard     | `Alerts`                 | `Alertas`                   | Revisar Early Warning Alerts priorizadas (US25, US26).                       |
| Operations Dashboard     | `Reports`                | `Reportes`                  | Consultar el Tour Summary de tours finalizados (US32).                       |
| Field Guide Workspace    | `Current tour`           | `Tour actual`               | Ver el Expedition Group y la Route asignados (US13).                         |
| Field Guide Workspace    | `Group check-in`         | `Registro del grupo`        | Registrar el Tourist Manifest y activar los wearables (US12, US15, US16).    |
| Field Guide Workspace    | `Offline route notes`    | `Notas de ruta offline`     | Consultar Route Notes sin conexión (US19).                                   |
| Field Guide Workspace    | `Alerts and incidents`   | `Alertas e incidentes`      | Confirmar Incidents y coordinar la respuesta (US27, US30).                   |
| Field Guide Workspace    | `Tour closure`           | `Cierre del tour`           | Finalizar el Adventure Tour (US31).                                          |

Los estados de las entidades operativas se etiquetan siguiendo el mismo vocabulario que ya usan las User Stories, de modo que un Operations Administrator y un Field Guide reconozcan la misma palabra en la interfaz que en el proceso real: un Adventure Tour puede estar en preparación, Active (US17) o Finished (US31); un Incident pasa de reportado a Confirmed (US27) y, si escala, a Emergency Declared (US28). Ningún estado se comunica únicamente por color, en línea con el principio de accesibilidad ya definido en el 4.1.

### 4.2.3. SEO Tags and Meta Tags

**Landing Page (`index.html`)**

| Elemento                              | Valor propuesto                                                                                                                               |
| ------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| `title`                               | `VitalTrek \| Safer adventure tours beyond signal`                                                                                            |
| `meta name="description"`             | `VitalTrek helps adventure tour operators monitor expeditions, synchronize offline telemetry at checkpoints, and act on early safety alerts.` |
| `meta name="keywords"`                | `adventure tourism safety, trekking monitoring, offline telemetry, checkpoint synchronization, tour operator, Peru`                           |
| `meta name="author"`                  | `NexaTech`                                                                                                                                    |
| `meta name="robots"`                  | `index, follow`                                                                                                                               |
| `link rel="canonical"`                | `https://landing-page-phi-one-54.vercel.app/`                                                                                                 |
| `meta property="og:title"`            | `VitalTrek \| Safer adventure tours beyond signal`                                                                                            |
| `meta property="og:description"`      | `Offline-aware safety operations for adventure tours in remote mountain routes.`                                                              |
| `meta property="og:type"`             | `website`                                                                                                                                     |
| `meta property="og:locale"`           | `en_US`                                                                                                                                       |
| `meta property="og:locale:alternate"` | `es_419`                                                                                                                                      |
| `meta name="twitter:card"`            | `summary_large_image`                                                                                                                         |
| Idiomas                               | `hreflang="en-US"` para inglés y `hreflang="es-419"` para español latinoamericano.                                                            |

La imagen usada en `og:image` debe incluir el logo de VitalTrek y un fondo de montaña sobrio, coherente con la paleta Forest Green y Off-white definida en el 4.1, sin texto pequeño ni información sensible.

**Web Applications (Operations Dashboard y Field Guide Workspace)**

Estas vistas son privadas y no deben indexarse, por lo que comparten `meta name="robots" content="noindex, nofollow"` y `meta name="author" content="NexaTech"`, variando solo el `title` y la `description` según la vista:

| Vista                                     | `title`                          | `meta name="description"`                                                                                |
| ----------------------------------------- | -------------------------------- | -------------------------------------------------------------------------------------------------------- |
| Login                                     | `Sign in — VitalTrek`            | `Sign in to your VitalTrek account to manage tours, monitor expeditions and respond to safety alerts.`   |
| Operations Dashboard — Active expeditions | `Active expeditions — VitalTrek` | `Monitor active Expedition Groups, their last checkpoint and current risk status after synchronization.` |
| Operations Dashboard — Alerts             | `Alerts — VitalTrek`             | `Review prioritized Early Warning Alerts and respond before a risk becomes an emergency.`                |
| Field Guide Workspace — Current tour      | `Current tour — VitalTrek`       | `Access your assigned Expedition Group, manifest and offline route notes for the active tour.`           |

### 4.2.4. Searching Systems

El Landing Page no incorpora un buscador global, dado que su contenido es breve, secuencial y ya es accesible mediante la navegación por anclas descrita en el punto anterior; incorporar búsqueda en esta etapa añadiría complejidad sin un beneficio proporcional para el visitante.

Las futuras Web Applications sí requieren búsqueda y filtros, ya que el volumen de expediciones, alertas y rutas que un Operations Administrator o un Field Guide deben supervisar crece de forma considerable en temporada alta.

| Módulo                 | Búsqueda / filtros                                                                                                                    | Resultado esperado                                                                                                                                   |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| Active expeditions     | Texto libre por nombre de Expedition Group; filtros por Route, Field Guide asignado y estado (en ruta, retrasado, con alerta activa). | Lista de grupos coincidentes con su último checkpoint, tramo actual y nivel de riesgo, ordenada por prioridad de atención.                           |
| Alerts                 | Filtros por prioridad, tipo (Delay, Anomaly, Route Deviation), estado (activa o revisada) y Expedition Group.                         | Cola de Early Warning Alerts ordenada por criticidad y recencia, con la causa y el protocolo recomendado visibles sin abrir el detalle.              |
| Routes and checkpoints | Texto libre por nombre de Route; filtros por dificultad y estado (en uso o archivada).                                                | Rutas coincidentes con su número de Checkpoints y duración estimada.                                                                                 |
| Reports                | Filtros por rango de fechas, Route y Expedition Group.                                                                                | Listado de Tour Summary disponibles para revisión operativa, con acceso directo al detalle del recorrido, los checkpoints y los eventos registrados. |

Estos sistemas de búsqueda mantienen el mismo comportamiento en todos los módulos: los filtros aplicados nunca modifican los datos subyacentes y pueden restablecerse en cualquier momento mediante un control de tipo *Clear filters*; cuando una búsqueda no devuelve resultados, el sistema distingue entre la ausencia real de registros y la falta de coincidencias con los filtros aplicados.

### 4.2.5. Navigation Systems

VitalTrek combina navegación global, local, contextual y de utilidad, manteniendo en desktop y en móvil el mismo orden y las mismas opciones, tal como especifica el 4.1.

| Tipo       | Aplicación                                                                                                                                                                                                                                                                                                                   |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Global     | Header persistente del Landing Page con `Home`, `How it works`, `For operators`, `Safety`, `Plans`, selector de idioma y CTA `Request a demo`; menú lateral persistente en el Operations Dashboard y en el Field Guide Workspace, con acceso directo a cada módulo.                                                          |
| Local      | Anclas con scroll suave dentro del Landing Page; dentro de cada módulo de la Web Application, un patrón hub and spoke en el que el módulo (por ejemplo, *Routes and checkpoints*) funciona como hub y cada elemento abre una vista de detalle con un botón de retorno explícito, sin depender del botón atrás del navegador. |
| Contextual | CTAs del hero y de la sección *Plans* que dirigen al formulario de contacto; dentro de una expedición activa, acciones directas como *Register checkpoint* o *Report incident* disponibles sin salir del contexto del grupo.                                                                                                 |
| Utilidad   | Selector de idioma y enlaces a *Terms and Conditions*, *Privacy Policy* y contacto en el footer del Landing Page; acceso a *Settings* y cierre de sesión dentro de la Web Application.                                                                                                                                       |

El recorrido del visitante en el Landing Page sigue la progresión Home, How it works, For operators o Safety según el segmento que lo motive, Plans, Team, Contact / Request a demo y footer, coherente con la organización jerárquica descrita en el punto anterior.

Para las siguientes iteraciones, el Operations Administrator recorrerá el Operations Dashboard iniciando sesión y revisando primero las expediciones activas, para luego configurar rutas y checkpoints (US07 a US10), crear y asignar Expedition Groups (US11, US13), evaluar el riesgo y revisar las Early Warning Alerts (US24 a US26), declarar una emergencia y notificar a los contactos correspondientes cuando sea necesario (US28, US29), y finalmente consultar el Tour Summary de los tours cerrados (US32). El Field Guide, por su parte, recorrerá el Field Guide Workspace desde el tour que tiene asignado, registrando el manifiesto y activando los wearables del grupo (US12, US15, US16), iniciando el Adventure Tour (US17), consultando las Route Notes sin conexión durante un Coverage Gap (US19), registrando el check-in y sincronizando la telemetría en cada checkpoint (US21, US22), confirmando incidentes y coordinando una evacuación si el caso lo requiere (US27, US30), y cerrando el tour al finalizar el recorrido (US31). Este recorrido por rol queda definido como especificación de diseño para el desarrollo de ambas aplicaciones, ya que en AV1 solo se implementa el Landing Page. En todos los casos la navegación conserva un enlace de salto al contenido principal, estados de foco visibles y compatibilidad completa con teclado y lector de pantalla, según la accesibilidad general ya definida en el 4.1.

## 4.3. Landing Page UI Design.

La Landing Page de **VitalTrek** presenta la propuesta de valor, funcionamiento, beneficios, planes y medios de contacto para agencias y turistas de aventura. Su diseño aplica las Style Guidelines y la Information Architecture definidas, utilizando una interfaz responsive, accesible y disponible en inglés y español. Los call-to-action permiten consultar los planes, conocer el proceso de seguridad y solicitar una demostración.

### 4.3.1. Landing Page Wireframe.
El wireframe establece la estructura, jerarquía y distribución inicial del contenido de la Landing Page de VitalTrek. La navegación sigue una secuencia vertical que permite conocer la propuesta de valor, comprender el problema, revisar el funcionamiento de la solución, comparar planes y solicitar una demostración.

![Wireframe general de la Landing Page](../assets/images/chapter-4/wireframes/wireframe-vitaltrek.png)

*Figura 4.1. Wireframe desktop de la Landing Page de VitalTrek.*

**Encabezado, Hero y métricas**

![Wireframe del Hero](../assets/images/chapter-4/wireframes/hero-metrics.png)

*Figura 4.2. Estructura del encabezado, Hero y métricas.*

El encabezado contiene la navegación principal, el selector de idioma y el CTA. El Hero organiza la propuesta de valor, las acciones principales y una representación del dashboard. Debajo se muestran las métricas principales del producto.

**Problema, solución y funcionamiento**

![Wireframe del problema y funcionamiento](../assets/images/chapter-4/wireframes/problem-how-it-works.png)

*Figura 4.3. Estructura del problema, solución y funcionamiento.*

La información se organiza en columnas para contrastar las limitaciones actuales con la propuesta de VitalTrek. Luego se presenta un flujo secuencial de tres pasos que explica el funcionamiento general.

**Segmentos y funcionalidades**

![Wireframe de segmentos y funcionalidades](../assets/images/chapter-4/wireframes/audiences-features.png)

*Figura 4.4. Distribución de segmentos y funcionalidades.*

Los beneficios para operadores y turistas se separan en dos tarjetas. Las funcionalidades se organizan posteriormente mediante una cuadrícula que facilita su exploración.

**Privacidad y planes**

![Wireframe de privacidad y planes](../assets/images/chapter-4/wireframes/privacy-plans.png)

*Figura 4.X. Estructura de privacidad y comparación de planes.*

La sección de privacidad combina principios de tratamiento de datos con una representación de su flujo. Los planes utilizan tarjetas comparables y destacan una alternativa recomendada mediante mayor jerarquía visual.

**Equipo, preguntas frecuentes y cierre**

![Wireframe de las secciones finales](../assets/images/chapter-4/wireframes/team-faq-footer.png)

*Figura 4.5. Estructura del equipo, preguntas frecuentes, CTA y footer.*

La parte final contiene las tarjetas del equipo, un componente de preguntas frecuentes, el CTA de demostración y el footer con navegación e información legal.

### 4.3.2. Landing Page Mock-up.
El mock-up de la Landing Page aplica la identidad visual de VitalTrek mediante tonos verdes, fondos claros, tipografía de alto contraste y acentos amarillos para los call-to-action. Su contenido sigue una secuencia que presenta el problema, explica la solución, diferencia los segmentos objetivo y conduce al visitante hacia la solicitud de una demostración.

![Mock-up general de la Landing Page](../assets/images/chapter-4/mockups/landing-page-vitaltrek.png)

*Figura 4.6. Mock-up general de la Landing Page de VitalTrek.*

**Hero y métricas principales**

![Hero y métricas](../assets/images/chapter-4/mockups/hero-metrics.png)

*Figura 4.7. Hero y métricas principales.*

El Hero comunica la propuesta de seguridad y monitoreo de VitalTrek, presenta una vista previa del dashboard y ofrece los CTA `Request a demo` y `See how it works`. Las métricas resumen los objetivos de registro en checkpoints, detección de anomalías y funcionamiento offline.

**Problema y propuesta de solución**

![Problema y solución](../assets/images/chapter-4/mockups/problem-solution.png)

*Figura 4.8. Presentación del problema y la solución.*

Esta sección contrasta las limitaciones del monitoreo tradicional con la propuesta de visibilidad basada en checkpoints, sincronización periódica, alertas y operación offline.

**Funcionamiento de VitalTrek**

![Funcionamiento](../assets/images/chapter-4/mockups/how-it-works.png)

*Figura 4.9. Flujo general de funcionamiento.*

El proceso se explica mediante tres pasos: configuración de la ruta, sincronización de datos en campo y respuesta ante riesgos. La disposición secuencial facilita comprender el flujo operativo.

**Segmentos objetivo y funcionalidades**

![Segmentos y funcionalidades](../assets/images/chapter-4/mockups/audiences-features.png)

*Figura 4.10. Contenido dirigido a operadores y turistas.*

La Landing Page diferencia los beneficios para Tour Operators y Adventure Tourists. Posteriormente, presenta las funcionalidades principales mediante tarjetas organizadas en una cuadrícula visual.

**Seguridad y privacidad**

![Seguridad y privacidad](../assets/images/chapter-4/mockups/security-privacy.png)

*Figura 4.11. Tratamiento responsable de los datos.*

Esta sección explica el consentimiento informado, acceso restringido, tratamiento transparente y almacenamiento controlado de datos. También muestra el recorrido de la información desde el wearable hasta la agencia.

**Planes**

![Planes](../assets/images/chapter-4/mockups/plans.png)

*Figura 4.12. Comparación de planes de suscripción.*

Los planes se presentan mediante tarjetas comparables que muestran precio, alcance y características. El plan recomendado utiliza mayor contraste visual para orientar la decisión del representante de la agencia.

**Equipo, preguntas frecuentes y CTA final**

![Equipo y cierre](../assets/images/chapter-4/mockups/team-faq-cta.png)

*Figura 4.13. Equipo, preguntas frecuentes y cierre de la Landing Page.*

La sección final presenta a NexaTech, resuelve dudas mediante un componente de preguntas frecuentes y cierra con un CTA para solicitar una demostración. El footer proporciona acceso a navegación, información legal y cambio de idioma.

## 4.4. Web Applications UX/UI Design.

Los wireframes y mockups aquí presentados muestran la estructura inicial de las vistas principales, priorizando la jerarquía visual, la simplicidad de navegación, la accesibilidad, la escalabilidad futura y la claridad en la presentación de información crítica como rutas, checkpoints, notificaciones y configuraciones del usuario.

### 4.4.1. Web Applications Wireframes.

La sección de wireframes presenta la estructura base de las interfaces web operativas de VitalTrek, orientadas a la supervisión de rutas, el control de expediciones, la asignación de personal y la respuesta ante incidentes. Estas pantallas priorizan la legibilidad, la rapidez operativa y la toma de decisiones en contexto, especialmente cuando el personal trabaja en condiciones de cobertura limitada o con alta carga de riesgo.

**Wireframe 0 - Login - Sign in**

![Wireframe Login](../assets/images/chapter-4/wireframes/WebApplicationWLogin.jpg)

**Wireframe 1 - Dashboard de expediciones**

Este primer wireframe corresponde a un panel principal de control para el Operations Administrator. En la parte izquierda se observa un menú lateral con módulos como “Active Expeditions”, “Route & Checkpoints” y “Emergency Response”, mientras que el cuerpo principal muestra indicadores resumidos sobre expediciones completadas, verificadas y no programadas. La vista se complementa con una tabla histórica de tours y un panel lateral de detalle que permite consultar el estado, los días de recorrido, la cantidad de tripulantes y el nivel de cumplimiento de la ruta. La intención del diseño es ofrecer una visión global del estado operativo sin saturar la pantalla.

![Wireframe 1](../assets/images/chapter-4/wireframes/WebApplicationW1.jpg)

**Wireframe 2 - Espacio de despacho**

Este wireframe presenta la vista de despacho y asignación de personal. Se organiza como un tablero de coordinación donde se puede visualizar el estado de cada grupo de expedición, seleccionar líderes de grupo, asignar asistentes, revisar equipo técnico y confirmar los protocolos de seguridad antes de salir. El diseño prioriza la comparación entre grupos, agrupando información clave como guía principal, asistentes, hardware, radios y cumplimiento de requisitos. Es una vista centrada en la preparación y ejecución operativa del tour.

![Wireframe 2](../assets/images/chapter-4/wireframes/WebApplicationW2.jpg)

**Wireframe 3 - Monitor de alertas e incidentes**

Este wireframe corresponde a la consola de alertas críticas y respuesta a incidentes. La interfaz muestra tarjetas con eventos como retrasos, anomalías biométricas, alertas de pánico y casos activos, así como indicadores detalle de la condición del turista. La vista también incorpora información del guía, del sector y del protocolo de evacuación, y se apoya en controles que permiten tomar decisiones rápidas: activar rescate, notificar a contactos, registrar la causa del incidente o revisar el historial del caso. La pantalla está pensada para que el operador actúe con rapidez en condiciones de emergencia.

![Wireframe 3](../assets/images/chapter-4/wireframes/WebApplicationW3.jpg)

**Wireframe 4 - Configuración de ruta y checkpoints**

Este wireframe muestra la vista de planeación y configuración de una ruta. En el centro se presenta el recorrido geográfico, dividido por checkpoints y con marcadores de elevación, distancia y tiempo estimado. Además, se visualiza la secuencia de puntos de control, los rangos de tiempo esperados y los protocolos que deben activarse en cada etapa. La disposición del contenido permite al usuario entender la ruta como una secuencia lógica, con puntos críticos y ventanas de tolerancia que pueden influir directamente en la seguridad del grupo.

![Wireframe 4](../assets/images/chapter-4/wireframes/WebApplicationW4.jpg)

**Wireframe 5 - Asignación de guías y equipos**

Esta vista está enfocada en la distribución del personal y el equipamiento antes del inicio del tour. El diseño presenta una lista de grupos pendientes y disponibles, junto con una selección de guías certificados, asistentes y unidades de apoyo. En la columna derecha se muestran la asignación de hardware, radios, equipo médico y cierres de seguridad requeridos para cada expedición. Su objetivo es garantizar que cada grupo cuente con la persona adecuada y con los medios necesarios para operar sin contratiempos.

![Wireframe 5](../assets/images/chapter-4/wireframes/WebApplicationW5.jpg)

**Wireframe 6 - Consola de alertas y resolución**

El último wireframe concentra el estado operativo global con una perspectiva más ejecutiva. En la parte superior se listan alertas activas, incidencias biométricas y casos resueltos; en el bloque central se muestra un caso crítico con información del turista, el estado fisiológico, protocolo recomendado y acciones a ejecutar. El panel lateral incluye instrucciones para el equipo de campo, contactos de emergencia, mapeo del recorrido, y un resumen del último escenario operativo. Esta vista es clave para priorizar atención, cerrar incidentes y conservar trazabilidad del evento.

![Wireframe 6](../assets/images/chapter-4/wireframes/WebApplicationW6.jpg)

### 4.4.2. Web Applications Wireflow Diagrams.

El wireflow de TB1 representa el recorrido del Operations Administrator para preparar una expedición y consultar su estado. La sesión, los datos de sincronización y el nivel de riesgo se simulan en esta primera versión frontend.

```mermaid
flowchart LR
    A[Operations Dashboard] --> B[Routes]
    B --> C[Create Route]
    C --> D[Add Checkpoints]
    D --> E[Set Expected Time Windows]
    E --> F[Create Expedition Group]
    F --> G[Assign Field Guide]
    G --> H[Active Expeditions]
    H --> I[Group Detail: last checkpoint, progress and simulated risk]
```

*Figura 4.15. Wireflow de la primera versión Frontend Web Applications para TB1.*

### 4.4.3. Web Applications Mock-ups.
Los mock-ups representan la evolución visual de los wireframes anteriores, aplicando la identidad gráfica de VitalTrek y refinando la jerarquía de información para que cada pantalla se perciba como una herramienta operativa clara, profesional y confiable. Aquí se incorporan componentes visuales más definidos, estados de riesgo, etiquetas funcionales y un sistema de navegación que facilita la lectura rápida de información crítica.


**Mock-up 0 - Login - Sign in**

![Mock-up 0](../assets/images/chapter-4/mockups/WebApplicationMULogin.jpg)

**Mock-up 1 - Reportes de expedición e historial**

Este mock-up presenta la interfaz de reportes y registros históricos de expediciones. El diseño conserva la estructura de un dashboard operativo, pero con una presentación más pulida: indicadores de cumplimiento, filtros de búsqueda, tabla de eventos y un panel lateral con un resumen del tour seleccionado. La vista comunica de manera clara la evolución del recorrido, el grado de cumplimiento, la verificación de checkpoints y la trazabilidad del historial operativo, ideal para revisión de desempeño y auditoría.

![Mock-up 1](../assets/images/chapter-4/mockups/WebApplicationMU1.jpg)

**Mock-up 2 - Alerta crítica y protocolo de rescate**

Este mock-up enfatiza la respuesta ante una emergencia. La pantalla muestra una alerta crítica activa con detalles del turista afectado, su condición fisiológica, la ruta, el equipo asignado y el protocolo de rescate en curso. El panel derecho centraliza las decisiones operativas: activar rescate, verificar la política de seguridad, contactar a emergencia y coordinar la respuesta. El uso de color, contraste y jerarquía visual ayuda a distinguir la gravedad del evento y a reducir el tiempo de reacción del operador.

![Mock-up 2](../assets/images/chapter-4/mockups/WebApplicationMU2.jpg)

**Mock-up 3 - Seguimiento activo de la flota**

En esta vista se presenta un mapa operativo y un listado de expediciones activas. La interfaz combina indicadores de estado, nivel de riesgo, tiempos estimados y datos de la última sincronización para cada grupo. La parte izquierda muestra la colección de expediciones, mientras que el panel derecho ofrece una vista consolidada de un tour específico con mapa, métricas de salud, checkpoints y condiciones del entorno. Es una pantalla orientada a la supervisión por checkpoints y la gestión de riesgo en campo.

![Mock-up 3](../assets/images/chapter-4/mockups/WebApplicationMU3.jpg)

**Mock-up 4 - Ruta, checkpoints y ventanas de tiempo**

Este mock-up se centra en la configuración técnica de una ruta y la validación de ventanas de tiempo. Se visualiza el recorrido en un gráfico, la secuencia de checkpoints, el tiempo estimado entre puntos, la ruta de evacuación y el estado de sincronización. La pantalla integra información operativa y normativa para asegurar que cada punto del recorrido cumple con los parámetros definidos. Tiene una fuerte intención de control y trazabilidad, permitiendo detectar desviaciones antes de que se conviertan en incidentes.

![Mock-up 4](../assets/images/chapter-4/mockups/WebApplicationMU4.jpg)

**Mock-up 5 - Despacho y asignación de guías**

Esta pantalla refleja la operación de despacho y asignación de personal para una expedición. La vista cuenta con un panel de grupos pendientes, supervisión de guías disponibles, checklist de equipamiento y aprobación de protocolos de seguridad. El diseño facilita la selección del guía adecuado, la validación del hardware, y la coordinación con el equipo de campo antes del inicio del recorrido. Se espera que esta interfaz reduzca errores humanos y acelere la preparación de cada tour.

![Mock-up 5](../assets/images/chapter-4/mockups/WebApplicationMU5.jpg)

**Mock-up 6 - Consola de alertas y resolución de incidentes**

El mock-up final muestra una consola de control para alertas, incidentes y resolución operativa. Las tarjetas superiores resumen eventos críticos, anómalos y resueltos, mientras que el panel central presenta un caso activo con los datos relevantes del turista y la recomendación inmediata del sistema. A la derecha se muestra un esquema operativo con contactos, protocolos y un mapa de ubicación. La composición visual refuerza la prioridad del contenido y facilita que el administrador tome decisiones seguras, rápidas y bien documentadas.

![Mock-up 6](../assets/images/chapter-4/mockups/WebApplicationMU6.jpg)

### 4.4.4. Web Applications User Flow Diagrams.

![Web App User Flow Diagrams](../assets/images/chapter-4/userflow.png)
## 4.5. Web Applications Prototyping.

<div align="center">

| Evidencia                                                                                                                                                                                                                                                                                                                    |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ![Prototyping](../assets/images/chapter-4/Prototyping.png)                                                                                                                                                                                                                                                                   |
| Enlace al video del prototipo.                                                                                                                                                                                                                                                                                               |
| https://upcedupe-my.sharepoint.com/:v:/g/personal/u202319027_upc_edu_pe/IQBPX-HTdjq5RZA-_4hpkDmjAfmUC3SX8J8LOkmJygN2T1I?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=b2y6xM |

</div>


## 4.6. Domain-Driven Software Architecture

### 4.6.1. Design-Level Event Storming

#### Propósito y alcance

El Design-Level EventStorming refina el Big Picture del dominio de VitalTrek y descompone la operación completa de un tour de aventura en seis bounded contexts. A diferencia del nivel anterior, en este nivel cada evento de dominio se acompaña del comando que lo origina, del agregado que lo produce, de las políticas que se disparan a continuación y de los read models que los actores consultan para decidir. El resultado es el insumo directo de los diagramas C4 de las secciones 4.6.2 a 4.6.4, del diseño orientado a objetos de la sección 4.7 y del diseño de base de datos de la sección 4.8.

El recorrido modelado avanza de izquierda a derecha siguiendo la realidad del negocio: la agencia configura la expedición en oficina, el grupo avanza por la ruta sin cobertura mientras el wearable acumula telemetría de forma local, esa telemetría se transmite en ráfaga al alcanzar un checkpoint Bluetooth, el motor de reglas evalúa el riesgo, se levanta una alerta temprana cuando corresponde y, de ser necesario, la alerta escala a una incidencia con evacuación. El tour cierra con la devolución de los wearables y la consolidación del recorrido realizado.

Los nombres de comandos, agregados y eventos reutilizan los términos fijados en el Ubiquitous Language de la sección 2.5, de modo que un mismo concepto se llame igual en la entrevista, en el glosario, en el tablero y en el código.

#### Tablero colaborativo

La sesión se desarrolló en Miro. El tablero está compartido en modo lectura para cualquier persona con el enlace.

**Enlace al tablero:** https://miro.com/app/board/uXjVJsjD3EM=/

![Design-Level Event Storming de VitalTrek](../assets/images/chapter-4/461-event-storming-board.jpg)

#### Código de colores utilizado

| Color          | Elemento        | Convención de nombre                      | Ejemplo en VitalTrek                                                |
| -------------- | --------------- | ----------------------------------------- | ------------------------------------------------------------------- |
| Naranja        | Domain Event    | Verbo en pasado                           | TelemetryIngested                                                   |
| Azul           | Command         | Verbo en imperativo                       | Ingest Telemetry                                                    |
| Amarillo       | Aggregate       | Sustantivo del dominio                    | SyncBatch                                                           |
| Lila           | Policy          | Regla del tipo cuando ocurre X entonces Y | Cuando TelemetryIngested se evalúan las reglas de Safety Monitoring |
| Verde          | Read Model      | Vista que alguien consulta para decidir   | Operations Dashboard                                                |
| Rosado         | External System | Nombre del sistema externo                | Bluetooth Checkpoint                                                |
| Amarillo claro | Actor           | Rol del dominio                           | Operations Administrator                                            |
| Rojo           | Hotspot         | Pregunta abierta del equipo               | ¿Qué pasa si el batch llega horas después del evento?               |

#### Bounded contexts identificados

| Bounded Context          | Fase de la operación | Responsabilidad principal                                                        |
| ------------------------ | -------------------- | -------------------------------------------------------------------------------- |
| BC 01. Expedition Setup  | Oficina              | Configurar el tour, la ruta, los checkpoints y las ventanas de tiempo esperadas. |
| BC 02. Field Tracking    | Campo sin cobertura  | Registrar el avance del grupo y capturar telemetría de forma local.              |
| BC 03. Checkpoint Sync   | Checkpoint Bluetooth | Recibir, validar y ordenar la telemetría transmitida en ráfaga.                  |
| BC 04. Safety Monitoring | Oficina              | Evaluar retrasos, anomalías y desviaciones, y levantar alertas tempranas.        |
| BC 05. Incident Response | Campo y oficina      | Confirmar la incidencia, notificar y escalar a la entidad de rescate.            |
| BC 06. Tour Closure      | Retorno              | Cerrar la expedición, liberar los wearables y consolidar el recorrido.           |
| BC 07. Identity and Access Management (IAM) | Transversal | Registrar agencias y usuarios, autenticar con JWT y autorizar cada operación por rol y por agencia. |

El bounded context IAM corresponde al sub-dominio genérico *Identity and Access Management* indicado para plataformas SaaS. No forma parte del flujo operativo del tour, por lo que no aparece en el tablero de Design-Level EventStorming, pero se incorporó como bounded context independiente durante la implementación del RESTful Web Services (Sprints 3 y 4), ya que todos los demás contextos dependen de la identidad, el rol y la agencia del usuario autenticado.

#### BC 01. Expedition Setup

La agencia define el tour, la ruta, sus checkpoints y las ventanas de tiempo esperadas antes de la salida. Es el único contexto que ocurre íntegramente con conectividad, por lo que concentra toda la configuración de la que dependerá el resto del recorrido.

| Elemento      | Contenido modelado                                                                                                                                        |
| ------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Actor         | Operations Administrator                                                                                                                                  |
| Commands      | Create Adventure Tour, Define Route, Add Checkpoint, Set Expected Time Window, Assign Field Guide, Register Tourist, Assign Wearable Device, Publish Tour |
| Aggregates    | AdventureTour, Route, Checkpoint, ExpeditionGroup                                                                                                         |
| Domain Events | AdventureTourCreated, RouteDefined, CheckpointAdded, ExpectedTimeWindowSet, FieldGuideAssigned, TouristRegistered, WearableDeviceAssigned, TourPublished  |
| Policies      | Cuando TourPublished se genera el Tourist Manifest. Cuando WearableDeviceAssigned se registra el Baseline Range del turista.                              |
| Read Models   | Tour Configuration View, Tourist Manifest                                                                                                                 |

![BC 01. Expedition Setup](../assets/images/chapter-4/461-bc01-expedition-setup.jpg)

#### BC 02. Field Tracking

El grupo avanza por la ruta y el wearable captura telemetría de forma local, sin red. Este contexto explica por qué VitalTrek no promete monitoreo continuo: durante el tramo sin cobertura la información existe, pero todavía no ha llegado a la plataforma.

| Elemento         | Contenido modelado                                                                                                           |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Actores          | Adventure Tourist, Field Guide                                                                                               |
| Commands         | Download Offline Route, Start Expedition, Capture Telemetry, Record Check-in                                                 |
| Aggregates       | ExpeditionGroup, TelemetryRecord, CheckInRecord                                                                              |
| Domain Events    | OfflineRouteDownloaded, ExpeditionStarted, TelemetryCaptured, CheckpointReached, CheckInRecorded, CoverageLost               |
| Policies         | Cuando ExpeditionStarted se activan las Expected Time Windows. Cuando CoverageLost la telemetría se almacena en el wearable. |
| Read Models      | Route Map Offline, Last Known Position                                                                                       |
| External Systems | Wearable Device, Proveedor de mapas                                                                                          |
| Hotspot          | ¿Cada cuánto captura el wearable sin agotar la batería?                                                                      |

![BC 02. Field Tracking](../assets/images/chapter-4/461-bc02-field-tracking.jpg)

#### BC 03. Checkpoint Sync

Al alcanzar un checkpoint Bluetooth, la telemetría acumulada se transmite en ráfaga, se valida y se ordena por marca de tiempo. Este contexto es el punto de entrada real de los datos a la plataforma.

| Elemento        | Contenido modelado                                                                                                          |
| --------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Actor           | Bluetooth Checkpoint, de operación automática                                                                               |
| Commands        | Transmit Telemetry Batch, Validate Batch, Order By Timestamp, Ingest Telemetry, Retry Failed Sync                           |
| Aggregate       | SyncBatch                                                                                                                   |
| Domain Events   | TelemetryBatchReceived, BatchValidated, DuplicateRecordDiscarded, TelemetryIngested, SyncCompleted, SyncFailed              |
| Policies        | Cuando TelemetryIngested se evalúan las reglas de Safety Monitoring. Si SyncFailed se reintenta en el siguiente checkpoint. |
| Read Model      | Sync Status por Checkpoint                                                                                                  |
| External System | Bluetooth Checkpoint                                                                                                        |
| Hotspot         | ¿Qué pasa si el batch llega horas después del evento?                                                                       |

#### BC 04. Safety Monitoring

El motor de reglas compara lo recibido contra la ventana de tiempo esperada, el rango basal del turista y el trazado de la ruta. Es el contexto que convierte datos en una decisión operativa.

| Elemento        | Contenido modelado                                                                                                                    |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| Actores         | Operations Administrator, Field Guide                                                                                                 |
| Commands        | Evaluate Delay, Evaluate Vital Signs, Evaluate Route Deviation, Raise Early Warning Alert, Acknowledge Alert, Dismiss False Alarm     |
| Aggregates      | EarlyWarningAlert, BaselineRange                                                                                                      |
| Domain Events   | DelayDetected, VitalSignAnomalyDetected, RouteDeviationDetected, EarlyWarningAlertRaised, AlertAcknowledged, FalseAlarmDismissed      |
| Policies        | Si vence la Expected Time Window sin check-in se genera DelayDetected. Al levantar una alerta se notifica al guía y al administrador. |
| Read Models     | Operations Dashboard, Alert Inbox                                                                                                     |
| External System | Servicio de notificaciones                                                                                                            |
| Hotspot         | ¿Cuántas falsas alarmas tolera el guía antes de ignorarlas?                                                                           |

#### BC 05. Incident Response

La alerta se confirma en campo y se convierte en una incidencia con clasificación, notificación al contacto de emergencia y, si el caso lo exige, escalamiento a una entidad de rescate y evacuación.

| Elemento         | Contenido modelado                                                                                                                             |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| Actores          | Field Guide, Operations Administrator                                                                                                          |
| Commands         | Declare Incident, Classify Incident, Notify Emergency Contact, Escalate To Rescue Entity, Request Evacuation, Close Incident                   |
| Aggregates       | Incident, EvacuationRequest                                                                                                                    |
| Domain Events    | IncidentDeclared, IncidentClassified, EmergencyContactNotified, RescueEntityNotified, EvacuationRequested, EvacuationCompleted, IncidentClosed |
| Policy           | Si la incidencia es crítica se notifica al Emergency Contact y a la Rescue Entity.                                                             |
| Read Models      | Incident Log, Protocolo de respuesta                                                                                                           |
| External Systems | Rescue Entity, Emergency Contact                                                                                                               |

#### BC 06. Tour Closure

El grupo regresa, se devuelven los wearables y se consolida el recorrido realizado. Es el contexto que cierra el ciclo y alimenta el historial operativo de la agencia.

| Elemento      | Contenido modelado                                                                                             |
| ------------- | -------------------------------------------------------------------------------------------------------------- |
| Actores       | Field Guide, Adventure Tourist                                                                                 |
| Commands      | Finish Expedition, Return Wearable Device, Consolidate Tour Summary, Register Incident Report, Rate Experience |
| Aggregate     | TourSummary                                                                                                    |
| Domain Events | ExpeditionFinished, WearableDeviceReturned, TourSummaryGenerated, IncidentReportRegistered, ExperienceRated    |
| Policy        | Al finalizar la expedición se consolida el resumen y se liberan los wearables.                                 |
| Read Models   | Tour Summary View, Historial de recorridos                                                                     |

#### Trazabilidad con el resto del informe

Los seis bounded contexts se corresponden con los contenedores y componentes descritos en las secciones 4.6.2, 4.6.3 y 4.6.4: Checkpoint Sync se materializa en el componente Telemetry Synchronization, Safety Monitoring en el componente Safety and Alerting e Incident Response en el componente Incident and Emergency Management. Los agregados identificados aquí son la base de las clases de la sección 4.7.1 y de las tablas de la sección 4.8.1: AdventureTour y Route corresponden a routes y checkpoints, ExpeditionGroup a expedition_groups y expedition_members, TelemetryRecord a telemetry_records, EarlyWarningAlert a safety_alerts e Incident a incidents.

Los hotspots registrados en rojo no son omisiones del modelo, sino decisiones pendientes que el equipo debe resolver antes de implementar la lógica correspondiente: la frecuencia de captura del wearable frente al consumo de batería, el tratamiento de la telemetría que llega con horas de retraso y el umbral de falsas alarmas aceptable para el Field Guide.


### 4.6.2. Software Architecture Context Diagram

#### Propósito y alcance

El Software Architecture Context Diagram presenta VitalTrek en el Nivel 1 del modelo C4. Su propósito es definir el límite del sistema e identificar a las personas y sistemas externos que interactúan con la plataforma. No describe aplicaciones internas, base de datos, API ni detalles de implementación; estos elementos se presentan en los diagramas C4 posteriores.

VitalTrek es el sistema de software central. Permite a las agencias de turismo de aventura que operan en rutas montañosas remotas configurar rutas, monitorear expediciones, consultar información de ruta sin conexión, sincronizar telemetría en checkpoints Bluetooth, generar alertas tempranas de seguridad y gestionar incidentes.

El diagrama diferencia los dos segmentos objetivo definidos para VitalTrek. El primer segmento está compuesto por agencias y operadores de turismo de aventura. Se representa mediante dos roles operativos: el Operations Administrator configura rutas y supervisa grupos activos, mientras que el Field Guide acompaña a la expedición en campo y recibe alertas operativas. El segundo segmento está conformado por los Adventure Tourists, quienes consultan rutas, checkpoints y notas de ruta durante el recorrido, incluso cuando existe conectividad limitada. Aunque el primer segmento contiene dos roles, ambos pertenecen a una misma organización cliente: la agencia de turismo.

El diagrama también incluye a Emergency Contacts y Rescue Entities como stakeholders externos. No son segmentos objetivo ni clientes directos, pero pueden recibir notificaciones o coordinar una respuesta cuando se confirma un incidente crítico. El IoT Telemetry Ecosystem representa los wearables y checkpoints Bluetooth que capturan datos de ubicación y signos vitales. En lugar de asumir conectividad continua, el ecosistema sincroniza lotes de telemetría cuando la expedición llega a un checkpoint. El Notification Provider entrega las alertas tempranas y de emergencia, mientras que el Map Provider proporciona mapas base descargables para su consulta offline.

Esta vista establece el límite de responsabilidad de VitalTrek. La plataforma administra la lógica operativa, de seguridad, alertas e incidentes; la captura de telemetría mediante hardware, la entrega de notificaciones y la provisión de mapas base corresponden a sistemas externos.


#### Diagrama de contexto

![Diagrama de contexto](../assets/images/chapter-4/c4/context_diagram.png)
 

### 4.6.3. Software Architecture Container Diagrams

#### Propósito y alcance

El Software Architecture Container Diagram presenta VitalTrek en el Nivel 2 del modelo C4. Un contenedor es una unidad técnica ejecutable o desplegable de forma independiente dentro del sistema, por ejemplo, una aplicación web, una API o una base de datos. Este diagrama descompone el límite del sistema definido en el diagrama de contexto e identifica las tecnologías y comunicaciones de alto nivel entre sus contenedores.

La **Landing Page** pública está implementada con HTML5, CSS3 y JavaScript. Comunica la propuesta de valor de VitalTrek, explica su enfoque de seguridad para el turismo de aventura en zonas remotas, presenta los planes y ofrece un medio para solicitar una demostración o establecer contacto. Se separa de las aplicaciones operativas autenticadas porque es un artefacto público de marketing y forma parte del alcance de AV1.

La **Operations Web Application** es una aplicación web desarrollada con Vue.js y PrimeVue, utilizada por el segmento de agencias. Contiene vistas basadas en roles, no despliegues distintos: los Operations Administrators configuran rutas, checkpoints y grupos; los Field Guides consultan sus grupos asignados, alertas e incidentes. Ambos roles usan una misma aplicación operativa, pero cada uno accede únicamente a las funciones autorizadas para su perfil.

La **Tourist Web Application** es una Progressive Web Application (PWA) con enfoque offline-first. Permite a los Adventure Tourists consultar rutas, checkpoints y notas de ruta. El contenido se sincroniza cuando existe conectividad y permanece disponible mediante almacenamiento local durante la expedición. Este contenedor se comunica con el Map Provider para descargar mapas base destinados a la navegación offline.

La **RESTful API**, desarrollada con ASP.NET Core, Entity Framework Core y C#, centraliza las reglas de negocio de VitalTrek. Gestiona autenticación, operaciones de rutas y expediciones, sincronización de telemetría, evaluación de seguridad, generación de alertas y gestión de incidentes. El IoT Telemetry Ecosystem envía lotes de telemetría a la API al habilitarse la sincronización en checkpoints Bluetooth. La API valida y almacena estos datos antes de evaluarlos según ventanas de tiempo esperadas, rangos basales y desviaciones de ruta.

La **VitalTrek Relational Database**, implementada con MySQL, almacena información de agencias, usuarios, rutas, checkpoints, grupos de expedición, telemetría, alertas, incidentes y notas de ruta. Se utiliza una única tecnología de base de datos para evitar ambigüedad arquitectónica en este diseño inicial.

La API se integra con dos sistemas externos: el Notification Provider, encargado de entregar alertas tempranas y notificaciones de emergencia; y el Map Provider, desde el cual la Tourist Web Application obtiene mapas descargables. El procesamiento de pagos se mantiene fuera del alcance de AV1 y TB1: es una hipótesis comercial posterior al MVP, sin User Story funcional ni capacidad implementada.

#### Diagrama de contenedores

![Diagrama de contenedores](../assets/images/chapter-4/c4/container_diagram.png)


### 4.6.4. Software Architecture Components Diagrams

#### Propósito y alcance

El Software Architecture Components Diagram presenta la RESTful API en el Nivel 3 del modelo C4. Descompone el contenedor de la API en sus componentes internos principales y explica cómo se distribuyen sus responsabilidades. Este nivel no representa clases individuales ni tablas de base de datos; dichos detalles corresponden a las secciones de diseño orientado a objetos y diseño de base de datos.

El componente **Identity & Access Management** autentica usuarios y aplica autorización basada en roles para cuentas de agencias, Operations Administrators y Field Guides. De esta manera, garantiza que la Operations Web Application muestre las capacidades correspondientes a cada perfil.

El componente **Route & Checkpoint Management** gestiona rutas, checkpoints, ventanas de tiempo esperadas, protocolos de seguridad y notas de ruta. También expone el contenido de rutas que la Tourist Web Application sincroniza para su consulta offline. El componente **Expedition Operations** administra grupos de expedición, manifiestos de turistas, asignación de guías y wearables, procesos de check-in y cierre de tours.

El componente **Telemetry Synchronization** recibe lotes de telemetría de ubicación y signos vitales desde el IoT Telemetry Ecosystem. Luego valida, ordena y persiste la información recibida. Este diseño respalda explícitamente el enfoque offline-first de VitalTrek: la telemetría se sincroniza en checkpoints Bluetooth, en lugar de depender de conectividad permanente en rutas montañosas remotas.

El componente **Safety & Alerting** evalúa la telemetría validada considerando reglas de seguridad, ventanas de tiempo esperadas, rangos basales e indicadores de desviación de ruta. Cuando detecta una condición relevante de riesgo, genera una alerta temprana y la envía mediante el Notification Provider. Las alertas críticas pueden escalarse al componente **Incident & Emergency Management**, responsable de gestionar la confirmación del incidente, declaración de emergencia, notificación a contactos de emergencia y coordinación de evacuación.

Todos los componentes de negocio utilizan **Persistence Infrastructure**. Este componente proporciona acceso a datos mediante Entity Framework Core, el DbContext de la aplicación y repositorios. Es el único componente que lee y escribe directamente en MySQL, reduciendo el acoplamiento entre la lógica de negocio y la tecnología de almacenamiento.

El diagrama de componentes traduce los eventos identificados en el Design-Level EventStorming a responsabilidades arquitectónicas. Por ejemplo, la sincronización de telemetría conduce a la evaluación de seguridad; dicha evaluación puede generar una alerta temprana; y una alerta crítica puede iniciar el flujo de gestión de incidentes y emergencias.

#### Diagrama de componentes
![Diagrama de componentes](../assets/images/chapter-4/c4/component_diagram.png)

## 4.7. Software Object-Oriented Design.
Esta sección presenta el diseño orientado a objetos de **VitalTrek**. Los modelos se elaboraron en AV1 como diseño conceptual previo a la implementación, y guiaron la construcción del RESTful Web Services en los Sprints 3 y 4. Las diferencias entre este diseño y la implementación final (por ejemplo, el bounded context IAM y las tablas añadidas en el Sprint 4) se resumen en la sección 4.8.3.

El diseño toma como base las User Stories definidas en el capítulo III, el Ubiquitous Language, los eventos y agregados identificados mediante Design-Level EventStorming, y las responsabilidades establecidas en los diagramas C4. Para mantener límites claros entre responsabilidades, las clases se organizan según los seis bounded contexts identificados: **Expedition Setup**, **Field Tracking**, **Checkpoint Sync**, **Safety Monitoring**, **Incident Response** y **Tour Closure**.

### 4.7.1. Class Diagrams.
Los siguientes diagramas muestran las clases, interfaces, enumeraciones, atributos, métodos, relaciones y multiplicidades que conforman cada bounded context. Los nombres se mantienen en inglés para conservar consistencia con el Ubiquitous Language de VitalTrek y con las convenciones de código establecidas para el proyecto.

#### Expedition Setup Bounded Context

Este bounded context reúne las responsabilidades necesarias para configurar un Adventure Tour antes de su inicio. Comprende la definición de la Route, sus Checkpoints, las Expected Time Windows y el Safety Protocol, además de la creación del Expedition Group, la asignación del Field Guide y el registro de turistas y wearables. Se relaciona principalmente con las User Stories US07 a US16.

![Class Diagram del Expedition Setup Bounded Context](../assets/images/chapter-4/class-diagrams/expedition-setup.png)

*Figura 4.7.1.1. Class Diagram del Expedition Setup Bounded Context.*

`AdventureTour`, `Route` y `ExpeditionGroup` actúan como aggregate roots porque controlan ciclos de vida y reglas diferentes dentro de la configuración. Una `Route` contiene uno o más `Checkpoint`; cada checkpoint posee una `ExpectedTimeWindow` que determina el intervalo esperado de llegada. La ruta puede definir un `SafetyProtocol` aplicable durante la operación.

Un `AdventureTour` utiliza una ruta y organiza uno o más grupos de expedición. Cada `ExpeditionGroup` tiene un `FieldGuide` asignado y contiene registros `ExpeditionMember`, utilizados para asociar al turista con el wearable entregado para esa expedición. El turista mantiene sus `EmergencyContact` y un `BaselineRange` que sirve como referencia durante la evaluación posterior de signos vitales.

Las interfaces `IAdventureTourRepository` e `IRouteRepository` separan el modelo de dominio de la tecnología de persistencia. Las enumeraciones `TourStatus`, `RouteDifficulty` y `DeviceStatus` restringen los estados permitidos y evitan el uso de valores ambiguos.

#### Field Tracking Bounded Context

Este bounded context modela el seguimiento del grupo durante el recorrido, especialmente cuando atraviesa una Coverage Gap. Su responsabilidad es iniciar la expedición, registrar posiciones y signos vitales en el wearable, mantener la telemetría pendiente, consultar información de ruta sin conexión y registrar el paso del grupo por un checkpoint. Se relaciona con las User Stories US17 a US21.

![Class Diagram del Field Tracking Bounded Context](../assets/images/chapter-4/class-diagrams/field-tracking.png)

*Figura 4.7.1.2. Class Diagram del Field Tracking Bounded Context.*

`ExpeditionGroup` es el aggregate root del seguimiento en campo. Mantiene el estado operativo del grupo, su conectividad y la última posición conocida. Durante una Coverage Gap acumula objetos `TelemetryRecord`, que conservan el instante de captura, posición, frecuencia cardíaca, saturación de oxígeno y batería del dispositivo. La separación entre captura y sincronización permite representar el comportamiento offline-first de VitalTrek.

`CheckInRecord` registra el paso del grupo por un checkpoint y conserva la posición y hora observadas. `OfflineRoute` contiene las `RouteNote` descargadas antes de iniciar el recorrido y permite consultarlas sin Internet. `GeoPosition` se representa como value object para reutilizar una estructura geográfica consistente.

`ITelemetryCapturePort` abstrae la captura realizada por el wearable, mientras que `IOfflineRouteStore` abstrae el almacenamiento local de la ruta. `IFieldTrackingRepository` define la persistencia de grupos, registros de telemetría y check-ins sin acoplar el dominio a una base de datos concreta.

#### Checkpoint Sync Bounded Context

Este bounded context administra la recepción y procesamiento de la telemetría acumulada cuando un wearable se conecta con un checkpoint Bluetooth. Incluye la validación del lote, eliminación de duplicados, ordenamiento cronológico, ingesta de registros y control de reintentos. Se relaciona directamente con las User Stories US22 y US23.

![Class Diagram del Checkpoint Sync Bounded Context](../assets/images/chapter-4/class-diagrams/checkpoint-sync.png)

*Figura 4.7.1.3. Class Diagram del Checkpoint Sync Bounded Context.*

`SyncBatch` es el aggregate root y controla el ciclo completo de un lote, desde su recepción hasta su ingesta o fallo. El lote contiene uno o más `TelemetryPacket`, cada uno identificado de forma única y protegido mediante un checksum para detectar datos corruptos. `BatchValidationResult` concentra el resultado de la validación y diferencia registros aceptados, rechazados y errores.

`SyncAttempt` registra cada intento de transmisión y permite conservar trazabilidad cuando la sincronización falla y debe repetirse en un checkpoint posterior. `CheckpointIdentity` valida que el identificador Bluetooth corresponda a un checkpoint conocido.

`ITelemetryIngestionPort` entrega los registros validados al componente responsable de persistir la telemetría. `ISyncBatchRepository` conserva los lotes procesados y permite detectar paquetes duplicados. `ICheckpointRegistry` resuelve la identidad del checkpoint sin introducir dependencias directas con el bounded context de configuración.

#### Safety Monitoring Bounded Context

Este bounded context transforma la telemetría sincronizada en información operativa de seguridad. Evalúa retrasos, alteraciones en signos vitales y desviaciones respecto de la ruta, y genera una Early Warning Alert cuando una regla identifica una condición de riesgo. Se relaciona con las User Stories US24 a US26.

![Class Diagram del Safety Monitoring Bounded Context](../assets/images/chapter-4/class-diagrams/safety-monitoring.png)

*Figura 4.7.1.4. Class Diagram del Safety Monitoring Bounded Context.*

`EarlyWarningAlert` es el aggregate root y controla el tipo, prioridad y estado de una alerta. Sus operaciones permiten reconocerla, resolverla, escalarla o descartarla como False Alarm. Cada alerta conserva una o más instancias de `RiskEvidence` para explicar qué dato produjo la condición de riesgo.

`SafetyEvaluation` ejecuta un conjunto de reglas sobre `RiskEvaluationContext` y produce objetos `RiskEvaluationResult`. La interfaz `IRiskRule` permite aplicar reglas intercambiables sin concentrar toda la lógica en una sola clase. `DelayRule`, `VitalSignsRule` y `RouteDeviationRule` implementan el contrato para evaluar respectivamente la Expected Time Window, el Baseline Range y la distancia respecto del trazado oficial.

`IAlertRepository` abstrae la persistencia de alertas. `IAlertNotificationPort` permite distribuirlas al Operations Administrator y al Field Guide mediante un proveedor externo. Las enumeraciones `AlertType`, `AlertPriority` y `AlertStatus` restringen los valores válidos empleados durante el flujo.

#### Incident Response Bounded Context

Este bounded context gestiona la respuesta cuando una Early Warning Alert es verificada y se confirma una incidencia. Permite clasificar su severidad, declarar una emergencia, notificar a los contactos involucrados y coordinar una evacuación con una Rescue Entity. Se relaciona con las User Stories US27 a US30.

![Class Diagram del Incident Response Bounded Context](../assets/images/chapter-4/class-diagrams/incident-response.png)

*Figura 4.7.1.5. Class Diagram del Incident Response Bounded Context.*

`Incident` es el aggregate root y controla la transición desde una incidencia reportada hasta su confirmación, escalamiento, evacuación y cierre. Puede originarse en una alerta, aunque esa relación es opcional porque el Field Guide también puede declarar manualmente una incidencia observada en campo. Cada incidente se documenta mediante una o más instancias de `IncidentEvidence`.

Cuando la situación requiere evacuar a un turista, el incidente crea una `EvacuationRequest` asociada con una `GeoLocation`. Las comunicaciones se representan mediante `Notification`, que conserva el canal, destinatario y estado de entrega. `EmergencyContact` y `RescueEntity` representan destinatarios externos, mientras que `RescueCoordination` registra las acciones realizadas con la entidad de rescate.

`IIncidentRepository` abstrae la persistencia del agregado. `INotificationPort` desacopla el dominio del proveedor utilizado para enviar correo, SMS, push o comunicaciones telefónicas. Las enumeraciones controlan la severidad, el estado del incidente, el canal de comunicación, la entrega y el estado de evacuación.

#### Tour Closure Bounded Context

Este bounded context controla el cierre formal de la expedición y la consolidación de la información generada durante el recorrido. Incluye la finalización del grupo, devolución de wearables y generación del Tour Summary con checkpoints, alertas e incidencias. Se relaciona principalmente con las User Stories US31 y US32.

![Class Diagram del Tour Closure Bounded Context](../assets/images/chapter-4/class-diagrams/tour-closure.png)

*Figura 4.7.1.6. Class Diagram del Tour Closure Bounded Context.*

`TourClosure` es el aggregate root y coordina las condiciones necesarias para completar el recorrido. Registra las devoluciones mediante `DeviceReturn` y genera un `TourSummary` cuando la expedición termina. La enumeración `DeviceReturnCondition` permite determinar si un wearable puede volver al inventario, necesita mantenimiento o debe registrarse como perdido.

`TourSummary` consolida objetos `CheckpointSummary`, `AlertSummary` e `IncidentSummary`. Estos value objects representan información proveniente de otros bounded contexts sin incorporar directamente sus agregados internos, reduciendo el acoplamiento entre módulos. El resumen incluye duración, distancia, checkpoints completados y cantidad de alertas e incidencias.

`ITourSummarySource` define el contrato para consultar la información necesaria desde los demás bounded contexts. `ITourSummaryRepository` abstrae la persistencia del resumen y `IWearableInventoryPort` comunica la devolución del dispositivo al inventario correspondiente. `ClosureStatus` restringe los estados permitidos durante la consolidación y cierre del tour.

En conjunto, los seis diagramas mantienen separación de responsabilidades y trazabilidad con el flujo operativo definido para VitalTrek. Los aggregate roots controlan las reglas de cada bounded context; las interfaces aíslan el dominio de la infraestructura; y los value objects permiten intercambiar información sin compartir directamente los modelos internos de otros contextos. Este diseño sirvió como base para la implementación del RESTful Web Services con ASP.NET Core, C# y Entity Framework Core, en la que cada bounded context se organiza en las capas `Domain`, `Application`, `Infrastructure` e `Interfaces`, y se comunica con los demás mediante fachadas de capa anticorrupción (ACL).


## 4.8. Database Design.

El diseño de base de datos de VitalTrek define una estructura relacional en MySQL para almacenar de forma consistente la información operativa y de seguridad de las expediciones. El modelo persiste agencias, usuarios, rutas, checkpoints, grupos de expedición, turistas, wearables, telemetría sincronizada, alertas, incidentes y notificaciones. Las relaciones se implementan mediante claves primarias y foráneas, evitando duplicidad y manteniendo la integridad de los datos.


### 4.8.1. Database Diagrams

#### A. Gestión de agencias y usuarios

| Tabla      | Propósito                                                                       | Claves y atributos relevantes                                                                                                                       |
| ---------- | ------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| `agencies` | Representa a la agencia u operador de turismo de aventura cliente de VitalTrek. | `id` (PK), `legal_name` y `email` únicos, teléfono, estado y fecha de creación.                                                                     |
| `users`    | Almacena las cuentas del personal de una agencia.                               | `id` (PK), `agency_id` (FK), nombre, correo único, contraseña cifrada, rol y estado. El rol se limita a `operations_administrator` o `field_guide`. |

Una agencia puede emplear varios usuarios, pero cada usuario pertenece a una única agencia. La autorización basada en roles se implementa mediante el campo `role`; las reglas funcionales definen qué vistas y acciones puede usar cada rol en la Operations Web Application.

#### B. Configuración de rutas y seguridad

| Tabla                   | Propósito                                                                     | Claves y atributos relevantes                                                                                                                            |
| ----------------------- | ----------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `routes`                | Define una ruta operada por una agencia.                                      | `id` (PK), `agency_id` (FK), nombre, descripción, nivel de dificultad, duración estimada y estado.                                                       |
| `route_notes`           | Almacena indicaciones o notas que el turista puede consultar durante la ruta. | `id` (PK), `route_id` (FK), título, contenido y orden de visualización. El par `route_id + display_order` es único.                                      |
| `safety_protocols`      | Guarda el protocolo de seguridad aplicable a una ruta.                        | `id` (PK), `route_id` (FK único), nombre, instrucciones y estado. La restricción única establece un protocolo vigente por ruta en este alcance.          |
| `checkpoints`           | Define los puntos de control físicos de una ruta.                             | `id` (PK), `route_id` (FK), nombre, orden secuencial, coordenadas, identificador Bluetooth único y estado. El par `route_id + sequence_number` es único. |
| `expected_time_windows` | Define la ventana de llegada esperada para cada checkpoint.                   | `id` (PK), `checkpoint_id` (FK único), minuto mínimo, minuto máximo y fecha de creación.                                                                 |

Una agencia puede crear varias rutas. Cada ruta puede contener varias notas, checkpoints y grupos de expedición. Los checkpoints están ordenados dentro de su ruta y poseen un identificador Bluetooth único para asociar la sincronización de telemetría con el punto físico correcto. Cada checkpoint tiene una ventana de tiempo esperada que sirve como insumo para detectar retrasos.

#### C. Participantes y recursos de expedición

| Tabla                | Propósito                                                                     | Claves y atributos relevantes                                                                                                                         |
| -------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| `adventure_tourists` | Registra a los turistas incluidos en expediciones.                            | `id` (PK), nombre, documento único, correo, teléfono, notas médicas y fecha de creación.                                                              |
| `emergency_contacts` | Registra los contactos de emergencia de cada turista.                         | `id` (PK), `tourist_id` (FK), nombre, parentesco, teléfono y correo opcional.                                                                         |
| `wearable_devices`   | Representa los dispositivos wearables disponibles para las expediciones.      | `id` (PK), código único, modelo y estado: disponible, asignado, en mantenimiento o inactivo.                                                          |
| `expedition_groups`  | Representa una salida programada sobre una ruta específica.                   | `id` (PK), `agency_id`, `route_id` y `field_guide_id` como FK; nombre, inicio programado y estado.                                                    |
| `expedition_members` | Representa la participación de un turista en un grupo y su wearable asignado. | `id` (PK), `expedition_group_id`, `tourist_id` y `wearable_device_id` como FK; check-in y estado. El par `expedition_group_id + tourist_id` es único. |

Un grupo de expedición pertenece a una agencia, utiliza una ruta y tiene un Field Guide asignado. Un turista puede participar en diferentes grupos a lo largo del tiempo, mientras que un grupo contiene varios turistas. La tabla `expedition_members` evita repetir información y mantiene el historial de la asignación de wearables por expedición.

#### D. Telemetría y monitoreo de seguridad

| Tabla               | Propósito                                                                       | Claves y atributos relevantes                                                                                                                     |
| ------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| `telemetry_records` | Almacena los datos capturados por un wearable y sincronizados en un checkpoint. | `id` (PK), `expedition_member_id` y `sync_checkpoint_id` como FK; fechas de captura y sincronización, coordenadas, frecuencia cardiaca y batería. |
| `safety_alerts`     | Registra alertas generadas por condiciones de riesgo.                           | `id` (PK), `expedition_group_id` (FK), `telemetry_record_id` opcional (FK), tipo, prioridad, estado, descripción y fechas.                        |

Cada registro de telemetría pertenece a un miembro de expedición y se sincroniza en un checkpoint. Los campos `recorded_at` y `synchronized_at` permiten diferenciar el momento en que el wearable generó el dato del momento en que VitalTrek lo recibió. Una alerta pertenece a un grupo de expedición y puede relacionarse con un registro específico de telemetría. La relación es opcional porque algunas alertas, como una desviación de ruta o un retraso, pueden originarse por reglas calculadas y no por un único dato.

Los tipos de alerta permitidos son `delay`, `route_deviation`, `vital_sign` y `coverage_gap`. Las prioridades son `low`, `medium`, `high` y `critical`; los estados posibles son `open`, `acknowledged`, `resolved` y `escalated`.

#### E. Incidentes, notificaciones y rescate

| Tabla                  | Propósito                                                                                | Claves y atributos relevantes                                                                                                                        |
| ---------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| `incidents`            | Registra un incidente operativo o de seguridad confirmado.                               | `id` (PK), `expedition_group_id` (FK), `safety_alert_id` opcional (FK), severidad, estado, descripción y fechas de declaración/cierre.               |
| `notifications`        | Registra el intento de entrega de una comunicación originada por una alerta o incidente. | `id` (PK), `safety_alert_id`, `incident_id` y `emergency_contact_id` opcionales como FK; dirección del destinatario, canal, estado y fecha de envío. |
| `rescue_coordinations` | Registra acciones de coordinación con una entidad de rescate externa.                    | `id` (PK), `incident_id` (FK), nombre de organización, teléfono, estado, fecha de contacto y notas.                                                  |

Un incidente pertenece a un grupo de expedición. Puede derivarse de una alerta previa o declararse manualmente por un guía u operador; por esa razón `safety_alert_id` es opcional. Los estados de incidente son `reported`, `confirmed`, `emergency_declared` y `closed`.

La tabla `notifications` permite guardar comunicaciones enviadas por correo, push o SMS. Una notificación se relaciona con una alerta o con un incidente. Esta exclusividad debe validarse en la capa de aplicación: una notificación no debería quedar sin origen ni relacionarse a ambos al mismo tiempo. La tabla `rescue_coordinations` no modela una cuenta interna de rescate porque las entidades de rescate son externas a VitalTrek; únicamente registra la coordinación realizada ante un incidente.

### 4.8.2. Relaciones principales y cardinalidades

| Relación                                   |    Cardinalidad | Regla de negocio representada                                                                                                |
| ------------------------------------------ | --------------: | ---------------------------------------------------------------------------------------------------------------------------- |
| `agencies` → `users`                       |           1 : N | Una agencia emplea varios usuarios; cada usuario pertenece a una agencia.                                                    |
| `agencies` → `routes`                      |           1 : N | Una agencia administra varias rutas.                                                                                         |
| `routes` → `route_notes`                   |           1 : N | Una ruta puede tener múltiples notas ordenadas.                                                                              |
| `routes` → `safety_protocols`              |           1 : 1 | Una ruta posee un protocolo de seguridad activo en este alcance.                                                             |
| `routes` → `checkpoints`                   |           1 : N | Una ruta contiene múltiples checkpoints ordenados.                                                                           |
| `checkpoints` → `expected_time_windows`    |           1 : 1 | Cada checkpoint posee una ventana de llegada esperada.                                                                       |
| `routes` → `expedition_groups`             |           1 : N | Una ruta puede ser utilizada por varios grupos en diferentes fechas.                                                         |
| `users` → `expedition_groups`              |           1 : N | Un Field Guide puede estar asignado a varios grupos; la aplicación valida que el usuario tenga ese rol.                      |
| `expedition_groups` ↔ `adventure_tourists` |           N : M | Un grupo contiene varios turistas y un turista puede participar en varios grupos. Se resuelve mediante `expedition_members`. |
| `wearable_devices` → `expedition_members`  | 1 : N histórico | Un wearable puede asignarse a diferentes miembros en expediciones distintas.                                                 |
| `expedition_members` → `telemetry_records` |           1 : N | Un miembro genera múltiples registros de telemetría durante una expedición.                                                  |
| `checkpoints` → `telemetry_records`        |           1 : N | Un checkpoint puede sincronizar múltiples registros de telemetría.                                                           |
| `expedition_groups` → `safety_alerts`      |           1 : N | Un grupo puede generar varias alertas de seguridad.                                                                          |
| `safety_alerts` → `incidents`              |           0 : 1 | Una alerta puede escalar a un incidente; un incidente también puede ser declarado manualmente.                               |
| `incidents` → `notifications`              |           1 : N | Un incidente puede generar varias notificaciones.                                                                            |
| `incidents` → `rescue_coordinations`       |           1 : N | Un incidente puede requerir varias acciones de coordinación con rescate.                                                     |


![Diagrama de base de datos](../assets/images/chapter-4/baseDatos.png)

*Figura 4.8.1. Database Diagram de VitalTrek (diseño de AV1).*

### 4.8.3. Esquema implementado en el RESTful Web Services (versión final)

El diseño de las secciones 4.8.1 y 4.8.2 se elaboró en AV1. Durante los Sprints 3 y 4, la persistencia se implementó con Entity Framework Core sobre MySQL mediante 14 migraciones versionadas en el repositorio [vitaltrek-backend](https://github.com/1ASI0729-2620-16712-G4-Nexatech/vitaltrek-backend), con nombres de tablas y columnas en `snake_case`. El esquema final consta de 23 tablas, agrupadas por bounded context. La tabla siguiente resume ese esquema y las diferencias con el diseño inicial.

| Bounded context | Tablas implementadas | Cambios respecto del diseño de AV1 |
| --- | --- | --- |
| IAM | `agencies`, `users` | El rol admite además `adventure_tourist`; `users` se vincula opcionalmente a un guía (`field_guide_id`) o a un participante mediante su documento de identidad. |
| Expedition Setup | `routes`, `checkpoints`, `expected_time_windows`, `route_notes`, `safety_protocols`, `field_guides`, `expedition_groups`, `manifest_entries`, `wearable_devices`, `participant_preparations` | `adventure_tourists` y `expedition_members` se reemplazan por `manifest_entries` y `participant_preparations`, que concentran el wearable asignado, el contacto de emergencia, el consentimiento y, desde el Sprint 4, la información de salud opcional (`health_notes`). `field_guides` se separa de `users` e incorpora un código operativo único por agencia (`code`). Las ventanas de tiempo se definen por tramo entre dos checkpoints. |
| Field Tracking | `tracking_sessions`, `telemetry_records` | Se agrega la sesión de seguimiento, con una sola sesión activa por grupo. En el Sprint 4, `telemetry_records` incorpora `client_record_id` (índice único por sesión para la ingesta idempotente), `member_id`, `heart_rate`, `battery` y `deviation_meters`. |
| Checkpoint Sync | `checkpoint_passages`, `sync_batches`, `sync_batch_records` | Se agregan el paso por checkpoint (único por sesión y checkpoint) y, en el Sprint 4, los lotes de sincronización offline con índices únicos por `client_batch_id` y por registro. |
| Safety Monitoring | `early_warning_alerts` | Reemplaza a `safety_alerts`. En el Sprint 4 incorpora la regla aplicada (`rule`), la evidencia (`evidence_observed_value`, `evidence_expected_minimum`, `evidence_expected_maximum`, `evidence_unit`, `evidence_source_record_id`) con una clave única (`evidence_key`) y los autores de cada transición. |
| Incident Response | `incidents`, `incident_status_changes`, `evacuation_actions`, `incident_notifications` | `notifications` se reemplaza por `incident_notifications`, que registra el proveedor (Resend), `provider_message_id`, el número de intentos y las fechas de aceptación, entrega o fallo. `rescue_coordinations` se reemplaza por `evacuation_actions`, y el historial de transiciones se guarda en `incident_status_changes`. |
| Tour Closure | `tour_summaries` | Tabla nueva que persiste el resumen del tour calculado en el servidor, con su estado `Draft` o `Published`. |

Las tablas principales de cada bounded context incluyen `agency_id`, que aísla los datos de cada agencia. Entre bounded contexts, las consultas se realizan mediante fachadas ACL; a nivel de base de datos se mantienen solo las claves foráneas necesarias para la integridad, como `tracking_sessions` → `expedition_groups` y `telemetry_records` → `manifest_entries`.
