# Conclusiones y recomendaciones

## Conclusiones

La AV1 cubrió el descubrimiento del problema, la especificación de requisitos y el diseño de la solución. La TB1 sumó el diseño de la experiencia de usuario y el Sprint 1, con el landing page publicado, los servicios RESTful desplegados y una aplicación móvil que recorre el flujo de una junta. La AV2 sumó el Sprint 2, que completó los servicios y llevó a la aplicación los cambios que una junta tiene durante su ciclo, y las primeras entrevistas de validación con el producto en manos de usuarios. La TB2 cerró el Sprint 3: completó las dos historias que quedaban, corrigió lo que encontraron la validación y la revisión de la AV2, y entregó Pozzo en dos aplicaciones, la nativa para Android y la multiplataforma en Flutter, que se instalan desde Firebase App Distribution. Todavía ninguna junta real usa Pozzo, así que las hipótesis del Lean UX Process siguen sin medirse.

**Sobre el Problem Statement.** El problema descrito en la sección Lean UX Problem Statements se confirmó en las seis entrevistas del Capítulo II y volvió a aparecer en las de validación. Las cabezas de junta administran su junta con un cuaderno, una hoja o un Excel, validan los pagos revisando uno por uno sus movimientos de Yape y las capturas del chat, y escriben a dos o tres integrantes en cada ciclo para cobrar. Los participantes mandan sus capturas a un grupo de WhatsApp, ya tuvieron que demostrar un pago que sí habían hecho y llegan a su turno sin saber si el pozo estará completo. Ninguno usa una aplicación dedicada: el sustituto real de Pozzo es el cuaderno y el chat grupal.

**Sobre los assumptions.** Las entrevistas respaldan que las juntas urbanas ya mueven sus aportes por billetera digital y que la cabeza de junta decide cómo se administra el grupo. En la validación, las dos participantes registraron su aporte con el comprobante al primer intento, lo que apoya el User Assumption de que el participante registra su aporte si el paso es breve. El de que la persona rechaza una solución que custodie su dinero tiene menos evidencia de la esperada: solo una participante respondió por sí misma dónde queda su dinero. Siguen sin evidencia el tamaño del mercado peruano y el modelo de ingresos, que dependen de juntas piloto.

**Sobre los Hypothesis Statements.** Las seis hipótesis siguen abiertas, porque ninguna junta real ha usado Pozzo durante un ciclo. Las entrevistas de validación prueban la usabilidad, no las hipótesis. Sí cambiaron la forma de medir la principal (Hypothesis Statement 01): mostraron que los datos que la aplicación lee del comprobante se podían reescribir a mano. Por eso un aporte validado significa hoy que los datos del comprobante, tal como se leyeron, coinciden con lo esperado, y un campo corregido por el participante, o un comprobante cuyos datos se ingresaron a mano, envía el aporte a la revisión de la cabeza. Falta comprobar con juntas piloto que el 80 % de los aportes se valide sin revisión manual con esa regla.

**Sobre el Sprint 1.** El equipo comprometió 55 Story Points y completó 141, porque durante el Sprint incorporó 86 de historias asignadas a los sprints siguientes: el acceso con código SMS, el registro y la validación de aportes, los recordatorios y avisos y el historial de cumplimiento. El Sprint Goal se comprobó en un entorno de prueba, con una junta de muestra de cuatro integrantes. Los servicios quedaron desplegados en Oracle Cloud con 54 endpoints documentados en OpenAPI y 170 pruebas automatizadas, y el landing page quedó publicado en GitHub Pages.

**Sobre el Sprint 2.** El equipo planificó 58 Story Points y completó 51. Quedaron listos la subasta de turnos, la deserción con su reemplazo, el intercambio de turnos, el integrante sin la aplicación, la entrega del pozo con su transferencia, los períodos anteriores, el nuevo ciclo y el enlace para compartir un aporte. Los servicios llegaron a 66 endpoints y 190 pruebas automatizadas, pero la aplicación cerró el Sprint sin pruebas automatizadas de sus flujos; las 34 que los cubren se agregaron después de la revisión de la AV2. No se completaron US27, porque la aplicación y el servicio no cumplían juntos su criterio sobre el monto en efectivo distinto, ni SP03, que no se inició; las dos pasaron al Sprint 3.

**Sobre el Sprint 3.** El equipo planificó 7 Story Points, los de US27 y SP03, y los completó. US27 se dio por terminada cuando el servicio, la aplicación en Kotlin y la de Flutter registraron juntos un monto en efectivo distinto confirmado por la cabeza, y el pozo pasó a sumar lo que entregó cada integrante y no lo que debía; SP03 terminó en enlaces de invitación que abren las dos aplicaciones. El resto del Sprint no sumó Story Points, pero fue la mayor parte del trabajo: las correcciones de la validación, las de la revisión de la AV2, los planes de la junta, el comprobante escrito a mano que pasa a revisión, las pruebas de las dos aplicaciones y la aplicación en Flutter, que llegó a las mismas pantallas, la lectura del comprobante con ML Kit y las notificaciones push. Los servicios quedaron en la versión `v0.2.10`, con 69 endpoints, 119 métodos de pruebas unitarias, 17 de integración y 83 escenarios de aceptación; la aplicación en Kotlin en la `v0.3.4`, con 41 pruebas, y la de Flutter en la `v1.0.4`, con 82. Desde esas versiones, publicar un release en GitHub compila, firma y envía la aplicación a los testers sin pasos manuales.

**Sobre la validación.** Se entrevistó a una cabeza de junta y a dos participantes el 12 de noviembre. De las veinticuatro tareas, ocho se completaron al primer intento y sin ayuda, nueve con una indicación del entrevistador y tres en parte; una no se completó y tres no se realizaron. Las tareas de configuración de la junta se resolvieron solas, y las que tocan el dinero necesitaron más: decidir sobre un comprobante que no coincide, entregar el pozo y saber cuándo y cuánto se cobra. La evaluación heurística reunió trece problemas, cuatro de severidad mayor y todos ellos en el recorrido del dinero. Dos límites reducen el alcance de estos resultados: las funcionalidades del Sprint 2, como la subasta y la deserción, no entraron en las tareas, y el entrevistador dio más indicaciones de las que el método permite. En la segunda ronda, del 1 de diciembre, Elizabeth Díaz recorrió como participante un ciclo completo de una junta con pagos reales por Yape, con Pozzo Flutter instalada desde Firebase App Distribution, y calificó la facilidad de uso con 5 de 5. La sesión confirmó que un aporte escrito a mano pasa a la revisión de la cabeza y que un comprobante repetido no se puede registrar, y encontró cinco problemas: la imagen del comprobante enviada desde Flutter no se guardaba, lo que se corrigió ese mismo día, y otros cuatro que siguen pendientes, el más importante que el nombre de la cabeza en Pozzo no coincidía con el que muestra Yape.

**Sobre las correcciones posteriores a la validación.** En el Sprint 3 se corrigieron doce de los trece problemas, entre ellos los cuatro de severidad mayor: la cabeza puede volver a revisar una decisión mientras el pozo no se entregue, aprobar y rechazar tienen el mismo peso, el aporte con datos corregidos o ingresados a mano pasa a revisión y una entrega que falla ya no deja a la cabeza sin saber si quedó registrada. Sigue pendiente la espera al iniciar la junta. Ninguna de estas correcciones se probó todavía con usuarios.

**Sobre el diseño.** El diseño de la AV1 resistió la implementación. Los cinco Bounded Contexts se convirtieron en módulos de los servicios con las mismas fronteras, Contributions siguió siendo el núcleo, y el proveedor de SMS quedó detrás de la capa anticorrupción prevista en el Context Mapping. Los cambios que pidieron el código y la validación, como la base de datos de los canvases o la regla sobre los datos corregidos de un comprobante, se llevaron de vuelta al Capítulo II, que describe lo que está construido.

**Sobre el trabajo en equipo.** En el Sprint 1 la implementación se concentró en un integrante. En el Sprint 2 la aplicación móvil se repartió entre los cinco y cada pull request de los demás lo revisó el líder de la aplicación antes de integrarlo, pero los servicios y el landing page siguieron a cargo de un solo integrante y sin revisión de otro. En el Sprint 3 la implementación se repartió más: dos integrantes llevaron cambios a los servicios y a las dos aplicaciones, y otros dos construyeron la aplicación en Flutter, aunque no las funcionalidades que se les habían asignado. La revisión en parejas no se cumplió: casi todos los pull requests los integró su propio autor, con la integración continua como única revisión.

## Recomendaciones

Pozzo cierra el ciclo del curso como un producto completo pero sin uso real, y los siguientes pasos van en ese orden: primero medir, después crecer.

**Medir con juntas piloto.** Conseguir dos o tres juntas que usen Pozzo durante un ciclo completo es lo único que permite medir la hipótesis principal y los criterios de éxito del Problem Statement: que al menos el 80 % de los aportes de un ciclo se valide sin que la cabeza revise el comprobante, que la cabeza no envíe recordatorios de cobranza por su cuenta, que toda discrepancia se resuelva consultando la aplicación y que la junta complete el ciclo sin volver al cuaderno. Las juntas deben incluir cabezas de junta, que son quienes deciden si el grupo adopta Pozzo.

**Validar lo que no se probó.** Una ronda de validación con más cabezas de junta debe cubrir la subasta, la deserción y el reemplazo, el intercambio de turnos y el aporte en efectivo, que no entraron en la primera, y en ella el entrevistador solo debe enunciar las tareas. Queda también por resolver la espera al iniciar la junta, el único problema de la evaluación heurística sin corregir.

**Llegar a la tienda.** Hoy las aplicaciones solo se instalan por invitación desde Firebase App Distribution. El siguiente paso es publicar en Google Play y, con la versión en Flutter, en la App Store; para iOS faltan configurar los Universal Links de las invitaciones y las notificaciones por APNs. Mantener dos aplicaciones con las mismas pantallas duplica cada cambio, así que conviene elegir una para seguir: la de Flutter cubre Android e iOS con un solo código.

**Cobrar el plan de pago.** Los planes de la junta funcionan como demostración, sin cobro real. Validar con las juntas piloto si la cabeza paga por más integrantes y por la subasta debe ir antes de integrar una pasarela de pagos, que además obliga a revisar los Términos y Condiciones.

**Repartir y revisar el trabajo.** Los servicios RESTful deben repartirse como ya se repartió la aplicación, y cada pull request debe revisarlo un integrante distinto de su autor; proteger `main` en los repositorios hace que esa revisión sea obligatoria.

# Glosario

Este glosario reúne los términos de metodología, diseño y desarrollo de software que se usan a lo largo del informe. Los términos propios del dominio de las juntas de ahorro (junta, pozo, turno, cabeza de junta, cobertura, historial de cumplimiento y los demás) se definen en la sección Ubiquitous Language y no se repiten aquí (ver Tabla 200).

<table>
  <caption>Glosario de términos de metodología, diseño y desarrollo de software</caption>
  <colgroup><col width="28%"><col width="72%"></colgroup>
  <thead>
    <tr>
      <th>Término</th>
      <th>Definición</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Acceptance Criteria</td>
      <td>Condiciones que una User Story debe cumplir para considerarse terminada. En este informe se redactan en formato Gherkin y en tiempo presente.</td>
    </tr>
    <tr>
      <td>Aggregate</td>
      <td>En Domain-Driven Design, conjunto de entidades y objetos de valor que se tratan como una unidad de consistencia, con una entidad raíz que controla el acceso al resto.</td>
    </tr>
    <tr>
      <td>Anti-corruption Layer</td>
      <td>Patrón de Context Mapping en el que un Bounded Context traduce el modelo de otro antes de usarlo, para que el modelo externo no contamine el propio.</td>
    </tr>
    <tr>
      <td>Assumption</td>
      <td>En Lean UX, creencia que el equipo da por cierta sin haberla comprobado y que debe validarse durante el proyecto. Se clasifican en business, business outcome, user, user outcome and benefit y feature assumptions.</td>
    </tr>
    <tr>
      <td>Big Picture EventStorming</td>
      <td>Sesión de EventStorming orientada a explorar el negocio en su conjunto, identificando eventos, actores, sistemas externos y problemas, sin diseñar todavía la solución.</td>
    </tr>
    <tr>
      <td>Bounded Context</td>
      <td>Límite explícito dentro del cual un modelo de dominio y su lenguaje tienen un significado único. Pozzo define cinco: Contributions, Savings Groups, Compliance History, Notifications e Identity & Access.</td>
    </tr>
    <tr>
      <td>Bounded Context Canvas</td>
      <td>Plantilla que describe un Bounded Context: propósito, reglas de negocio, lenguaje, capabilities, dependencias de entrada y salida y crítica del diseño.</td>
    </tr>
    <tr>
      <td>C4 Model</td>
      <td>Modelo de cuatro niveles para representar la arquitectura de software: contexto, contenedores, componentes y código. En este informe se elabora en Structurizr.</td>
    </tr>
    <tr>
      <td>Candidate Context Discovery</td>
      <td>Sesión en la que, a partir de un EventStorm, se identifican los Bounded Contexts candidatos con técnicas como buscar eventos pivotales o partir del valor de negocio.</td>
    </tr>
    <tr>
      <td>Command Handler</td>
      <td>Clase de la Application Layer que recibe un comando, carga el agregado correspondiente, ejecuta la operación y persiste el resultado.</td>
    </tr>
    <tr>
      <td>Conformist</td>
      <td>Patrón de Context Mapping en el que un Bounded Context adopta el modelo de otro tal como es, sin traducción, porque no tiene poder de negociación sobre él.</td>
    </tr>
    <tr>
      <td>Context Map</td>
      <td>Diagrama que muestra los Bounded Contexts de un sistema y el patrón de relación entre cada par de ellos.</td>
    </tr>
    <tr>
      <td>Customer/Supplier</td>
      <td>Patrón de Context Mapping en el que un Bounded Context proveedor atiende las necesidades de otro cliente, negociando la interfaz entre ambos.</td>
    </tr>
    <tr>
      <td>Domain Event</td>
      <td>Hecho relevante para el negocio que ya ocurrió, expresado en pasado. Es la unidad básica del EventStorming.</td>
    </tr>
    <tr>
      <td>Domain Storytelling</td>
      <td>Técnica de modelado que narra, con pictogramas de actores y objetos de trabajo, cómo colaboran las personas y los sistemas para resolver un caso del negocio. Se usó para visualizar los flujos de mensajes entre Bounded Contexts.</td>
    </tr>
    <tr>
      <td>Domain-Driven Design (DDD)</td>
      <td>Enfoque de diseño de software que centra el modelo en el dominio del negocio y en un lenguaje compartido con los expertos. Tiene un nivel estratégico, que descompone el sistema en Bounded Contexts, y uno táctico, que diseña las clases de cada uno.</td>
    </tr>
    <tr>
      <td>Empathy Map</td>
      <td>Diagrama que resume lo que un User Persona piensa, siente, dice, hace, ve y oye, junto con sus dolores y beneficios esperados.</td>
    </tr>
    <tr>
      <td>Entity</td>
      <td>En Domain-Driven Design, objeto del dominio que se distingue por su identidad y no por sus atributos.</td>
    </tr>
    <tr>
      <td>Epic</td>
      <td>Agrupación de historias que comparten un objetivo. Pozzo define doce: nueve funcionales, una del landing page, una de los servicios RESTful y una de investigación técnica.</td>
    </tr>
    <tr>
      <td>EventStorming</td>
      <td>Taller colaborativo que modela un dominio colocando en una línea de tiempo sus eventos, comandos, actores, políticas y sistemas externos. Se realizó una sesión Big Picture y otra de nivel de diseño.</td>
    </tr>
    <tr>
      <td>Gherkin</td>
      <td>Formato para escribir criterios de aceptación como escenarios con la estructura Dado, Cuando, Entonces (Given, When, Then).</td>
    </tr>
    <tr>
      <td>Hypothesis Statement</td>
      <td>En Lean UX, enunciado comprobable que vincula un resultado de negocio, una persona, un beneficio para esa persona y la funcionalidad que lo habilita. Se formula uno por cada feature assumption.</td>
    </tr>
    <tr>
      <td>Impact Map</td>
      <td>Mapa que conecta un objetivo de negocio con los actores que pueden lograrlo, el cambio de comportamiento que se espera de ellos, los entregables que lo provocan y las User Stories que los implementan.</td>
    </tr>
    <tr>
      <td>Landing Page</td>
      <td>Sitio web estático que presenta el producto, su propuesta de valor y al equipo, y ofrece la vía de acceso a la aplicación.</td>
    </tr>
    <tr>
      <td>Lean UX</td>
      <td>Proceso de diseño de producto que parte de un Problem Statement, explicita assumptions, las convierte en hipótesis y las valida con experimentos antes de construir.</td>
    </tr>
    <tr>
      <td>Open Host Service</td>
      <td>Patrón de Context Mapping en el que un Bounded Context expone un protocolo público y estable para que cualquier otro contexto lo consuma sin acuerdos particulares.</td>
    </tr>
    <tr>
      <td>Product Backlog</td>
      <td>Lista priorizada de todas las historias del producto, ordenada por valor para el negocio y estimada en Story Points.</td>
    </tr>
    <tr>
      <td>Published Language</td>
      <td>Patrón de Context Mapping en el que la comunicación entre contextos usa un lenguaje documentado y compartido, como el esquema de los eventos que un contexto publica.</td>
    </tr>
    <tr>
      <td>Repository</td>
      <td>Abstracción que da acceso a los agregados como si fueran una colección en memoria. Su interfaz se define en la Domain Layer y su implementación en la Infrastructure Layer.</td>
    </tr>
    <tr>
      <td>RESTful API</td>
      <td>Interfaz de servicios web basada en HTTP que expone recursos identificados por URL y los manipula con los verbos estándar del protocolo. Es la forma en que la aplicación móvil se comunica con el backend de Pozzo.</td>
    </tr>
    <tr>
      <td>ROSCA</td>
      <td>Rotating Savings and Credit Association. Denominación académica de la junta de ahorro y de sus equivalentes en otros países.</td>
    </tr>
    <tr>
      <td>Shared Kernel</td>
      <td>Patrón de Context Mapping en el que dos Bounded Contexts comparten una parte del modelo y se comprometen a cambiarla de forma coordinada.</td>
    </tr>
    <tr>
      <td>SMART</td>
      <td>Criterios para formular objetivos: específicos, medibles, alcanzables, relevantes y con plazo definido. Se aplican a los objetivos de negocio del Impact Map y a los objetivos profesionales de los integrantes.</td>
    </tr>
    <tr>
      <td>Spike Story</td>
      <td>Historia orientada a investigar o probar la viabilidad de una tecnología antes de implementar una funcionalidad. No entrega un incremento de producto, sino conclusiones documentadas y, en su caso, un prototipo.</td>
    </tr>
    <tr>
      <td>Sprint</td>
      <td>Período de trabajo de duración fija al final del cual el equipo entrega un incremento del producto. En este proyecto cada sprint corresponde a una entrega del curso.</td>
    </tr>
    <tr>
      <td>Story Points</td>
      <td>Unidad relativa de estimación del esfuerzo de una historia. Este informe usa la escala 1, 2, 3, 5 y 8.</td>
    </tr>
    <tr>
      <td>Structurizr</td>
      <td>Herramienta que genera los diagramas del C4 Model a partir de una descripción textual de la arquitectura.</td>
    </tr>
    <tr>
      <td>SWOT</td>
      <td>Análisis de fortalezas, debilidades, oportunidades y amenazas (FODA), aplicado a la startup y a cada competidor.</td>
    </tr>
    <tr>
      <td>Technical Story</td>
      <td>Historia que describe un componente sin interacción directa con el usuario final, como un servicio RESTful. Se redacta desde el rol Developer y sus criterios de aceptación son escenarios de solicitud y respuesta.</td>
    </tr>
    <tr>
      <td>Ubiquitous Language</td>
      <td>Lenguaje compartido entre el equipo y los expertos del dominio, usado sin ambigüedad en las conversaciones, los documentos y el código.</td>
    </tr>
    <tr>
      <td>User Journey Map</td>
      <td>Representación del recorrido de un User Persona a través de una experiencia, con sus acciones, pensamientos y emociones en cada etapa. Se elaboraron en su versión As-Is.</td>
    </tr>
    <tr>
      <td>User Persona</td>
      <td>Arquetipo que representa a un segmento objetivo, construido a partir de las características comunes halladas en las entrevistas.</td>
    </tr>
    <tr>
      <td>User Story</td>
      <td>Descripción breve de una funcionalidad desde la perspectiva de quien la usa, con la estructura "Como... deseo... para..." y sus criterios de aceptación.</td>
    </tr>
    <tr>
      <td>User Task Matrix</td>
      <td>Cuadro que registra las tareas que cada User Persona realiza para cumplir sus objetivos, con su frecuencia e importancia, independientemente de que exista la solución.</td>
    </tr>
    <tr>
      <td>Value Object</td>
      <td>En Domain-Driven Design, objeto del dominio definido solo por sus atributos, sin identidad propia e inmutable.</td>
    </tr>
  </tbody>
</table>

# Bibliografía

<!-- pdf:only
::: {#refs}
:::
-->

# Anexos

## Anexo A. Product Backlog en Trello

El Product Backlog se administra en Trello, en el tablero público "Pozzo - Product Backlog". El tablero tiene una lista por sprint y una tarjeta por historia, en el mismo orden de la tabla del Product Backlog: las 46 User Stories, las 8 Technical Stories y las 3 Spike Stories. El título de cada tarjeta lleva el código, el título y los Story Points de la historia; la descripción reproduce la posición en el backlog, la épica, el rol, la historia en el formato "Como... deseo... para..." y los criterios de aceptación en Gherkin. El nombre de cada lista indica el sprint, la entrega del curso a la que corresponde y la suma de Story Points planificados.

Enlace público del tablero: <https://trello.com/b/fRocSVZA/pozzo-product-backlog> (ver Figura 184)

![Product Backlog de Pozzo en Trello](images/closing/product_backlog_trello.png)

<!-- pdf:only
\newpage
-->

## Anexo B. Tablero de Miro del diseño estratégico

Los artefactos del Strategic-Level Domain-Driven Design se elaboraron en un único tablero de Miro, organizado en filas de frames que siguen el orden del proceso: el EventStorming de nivel de diseño en cuatro tramos (acceso, configuración de la junta, registro y validación de aportes, entrega y cierre), los tres pasos del Candidate Context Discovery, las tres historias de Domain Storytelling, los cinco Bounded Context Canvases y el Context Map con sus alternativas. Las capturas que ilustran el capítulo de Requirements Development and Software Solution Design provienen de ese tablero.

Enlace del tablero: <https://miro.com/app/board/uXjVHm8In_g=/?share_link_id=3138613697> (ver Figura 185)

![Tablero de Miro del diseño estratégico de Pozzo](images/closing/miro_eventstorming.png)

<!-- pdf:only
\newpage
-->

## Anexo C. Fuentes de los diagramas de arquitectura

Los diagramas de arquitectura del capítulo de Requirements Development and Software Solution Design no se dibujaron a mano: se generan a partir de archivos de texto que viven en la carpeta `docs/architecture/` del repositorio del informe (<https://github.com/kerolabs/pozzo-doc/tree/develop/docs/architecture>) y se versionan junto con el texto. Los diagramas del C4 Model (contexto, contenedores, componentes y despliegue) se describen en el lenguaje de Structurizr y se renderizan con Structurizr; los diagramas de clases del Domain Layer y los de base de datos se describen en PlantUML, y cada esquema de base de datos lleva además su definición en SQL para PostgreSQL. Las imágenes resultantes son las que aparecen en el capítulo. Mantener los diagramas como texto permite revisarlos en las Pull Requests igual que cualquier otro cambio, ver quién modificó qué y regenerarlos cuando el diseño cambia sin volver a dibujarlos (ver Tabla 201).

<table>
  <caption>Fuentes de los diagramas de arquitectura y su archivo en el repositorio</caption>
  <colgroup><col width="34%"><col width="22%"><col width="44%"></colgroup>
  <thead>
    <tr>
      <th>Artefacto</th>
      <th>Herramienta</th>
      <th>Archivo en el repositorio</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Diagramas C4 de contexto, contenedores y despliegue, y diagramas de componentes de los cinco Bounded Contexts</td>
      <td>Structurizr DSL, renderizado con Structurizr</td>
      <td>docs/architecture/workspace.dsl</td>
    </tr>
    <tr>
      <td>Diagrama de clases del Domain Layer de Contributions</td>
      <td>PlantUML</td>
      <td>docs/architecture/uml/contributions-domain.puml</td>
    </tr>
    <tr>
      <td>Diagrama de clases del Domain Layer de Savings Groups</td>
      <td>PlantUML</td>
      <td>docs/architecture/uml/savings-groups-domain.puml</td>
    </tr>
    <tr>
      <td>Diagrama de clases del Domain Layer de Compliance History</td>
      <td>PlantUML</td>
      <td>docs/architecture/uml/compliance-history-domain.puml</td>
    </tr>
    <tr>
      <td>Diagrama de clases del Domain Layer de Notifications</td>
      <td>PlantUML</td>
      <td>docs/architecture/uml/notifications-domain.puml</td>
    </tr>
    <tr>
      <td>Diagrama de clases del Domain Layer de Identity &amp; Access</td>
      <td>PlantUML</td>
      <td>docs/architecture/uml/identity-access-domain.puml</td>
    </tr>
    <tr>
      <td>Diagrama de base de datos de Contributions y su DDL</td>
      <td>PlantUML y SQL (PostgreSQL 16)</td>
      <td>docs/architecture/db/contributions.puml, docs/architecture/db/contributions.sql</td>
    </tr>
    <tr>
      <td>Diagrama de base de datos de Savings Groups y su DDL</td>
      <td>PlantUML y SQL (PostgreSQL 16)</td>
      <td>docs/architecture/db/savings_groups.puml, docs/architecture/db/savings_groups.sql</td>
    </tr>
    <tr>
      <td>Diagrama de base de datos de Compliance History y su DDL</td>
      <td>PlantUML y SQL (PostgreSQL 16)</td>
      <td>docs/architecture/db/compliance_history.puml, docs/architecture/db/compliance_history.sql</td>
    </tr>
    <tr>
      <td>Diagrama de base de datos de Notifications y su DDL</td>
      <td>PlantUML y SQL (PostgreSQL 16)</td>
      <td>docs/architecture/db/notifications.puml, docs/architecture/db/notifications.sql</td>
    </tr>
    <tr>
      <td>Diagrama de base de datos de Identity &amp; Access y su DDL</td>
      <td>PlantUML y SQL (PostgreSQL 16)</td>
      <td>docs/architecture/db/identity_access.puml, docs/architecture/db/identity_access.sql</td>
    </tr>
  </tbody>
</table>

## Anexo D. Videos de Exposiciones

Para cada entrega el equipo grabó su exposición, con la presentación junto a los artefactos y a los integrantes ante la cámara. La Tabla 202 reúne el enlace privado de cada video, publicado en el OneDrive del docente, y su duración.

<table>
  <caption>Videos de exposición de cada entrega</caption>
  <colgroup><col width="14%"><col width="66%"><col width="20%"></colgroup>
  <thead>
    <tr>
      <th>Entrega</th>
      <th>Enlace del video</th>
      <th>Duración</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>AV1</td>
      <td>[[PENDIENTE: enlace privado del video de exposición de la AV1]]</td>
      <td>[[PENDIENTE: duración]]</td>
    </tr>
    <tr>
      <td>TB1</td>
      <td>[[PENDIENTE: enlace privado del video de exposición de la TB1]]</td>
      <td>[[PENDIENTE: duración]]</td>
    </tr>
    <tr>
      <td>AV2</td>
      <td>[[PENDIENTE: enlace privado del video de exposición de la AV2]]</td>
      <td>[[PENDIENTE: duración]]</td>
    </tr>
    <tr>
      <td>TB2</td>
      <td>[[PENDIENTE: enlace privado del video de exposición de la TB2]]</td>
      <td>[[PENDIENTE: duración]]</td>
    </tr>
  </tbody>
</table>
